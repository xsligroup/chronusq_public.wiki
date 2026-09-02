## Table of contents

- [Details](#details)
- [Declaring quantum particles](#declaring-quantum-particles)
  - [Particle properties](#particle-properties)
- [Subsystem input sections](#subsystem-input-sections)
  - [Nuclear basis sets](#nuclear-basis-sets)
  - [Base label fallback](#base-label-fallback)
- [Keywords](#keywords)
  - [The `REFERENCE` Keyword](#the-reference-keyword)
  - [The `DISTINGUISHABLE` Keyword](#the-distinguishable-keyword)
  - [The `PARTICLECHARGE` and `PARTICLEMASS` Keywords](#the-particlecharge-and-particlemass-keywords)
  - [The `ONECENTERK` Keyword](#the-onecenterk-keyword)
- [Pair interaction sections](#pair-interaction-sections)
- [Ghost basis centers](#ghost-basis-centers)
- [NEO keywords in the `SCF` section](#neo-keywords-in-the-scf-section)
- [NEO keywords in the `RT` and `DYNAMICS` sections](#neo-keywords-in-the-rt-and-dynamics-sections)
- [NEO keywords in the `MCSCF` section](#neo-keywords-in-the-mcscf-section)
- [Cube files](#cube-files)
- [Supported jobs and restrictions](#supported-jobs-and-restrictions)
- [Understanding the output](#understanding-the-output)
- [Examples](#examples)
- [References](#references)

## Details

The nuclear-electronic orbital (NEO) method treats selected nuclei quantum mechanically on the
same footing as the electrons, so that nuclear quantum effects such as zero-point energy,
delocalization and tunneling are captured directly in the wavefunction rather than through the
Born-Oppenheimer potential energy surface.[^1][^2]

ChronusQ implements a **generalized multiparticle framework**. A calculation is built from an
arbitrary number of *quantum subsystems*, each of which is an independent mean-field wavefunction
for one kind of quantum particle with its own charge, mass, basis set, reference and integral
settings. The electrons are simply the subsystem whose label is `E`; there is nothing special about
them beyond being built first. Every pair of subsystems interacts through a Coulomb interaction
determined by the product of their charges.

This design covers conventional NEO (one indistinguishable set of quantum protons) as a special
case, and equally supports several chemically distinct quantum species in the same calculation,
individually distinguishable particles, and exotic particles such as muons or positrons specified
through an explicit charge and mass.

NEO is enabled with a single keyword in the [`SCF`](scf) section:

```
[SCF]
NEO = TRUE
```

Note that, unlike the other pages in this part of the wiki, "NEO" is **not** itself the name of an
input section. There is no `[NEO]` block. Instead, turning NEO on makes several other sections
mandatory: each quantum subsystem you declare contributes its own family of input sections, named
after the label you give it, as described below. This page collects all of them in one place.

## Declaring quantum particles

Quantum particles are declared in the [`MOLECULE`](molecule) `GEOM` block by adding a **fifth
column** to an atom line. That column is a *subsystem label*:

```
[Molecule]
charge = 0
mult = 1
geom:
 O     0.0     -0.076    0.0
 H     0.867    0.601    0.0  QP
 H    -0.867    0.601    0.0  QP
```

Here the oxygen is an ordinary classical point charge, and the two hydrogens are treated quantum
mechanically as members of a subsystem labelled `QP`. Atom lines with only four columns are
classical nuclei exactly as in a conventional calculation.

Labels are free-form, with these rules enforced by the parser:

- A label must begin with a letter.
- It may otherwise contain only letters, digits and underscores.
- Labels are **case insensitive** and are internally converted to upper case, so `qp` and `QP`
  are the same label.
- The label `E` is reserved for the electronic subsystem.

All atoms sharing a label belong to one subsystem. Two atoms with *different* labels belong to two
separate subsystems, which is how several distinct quantum species are requested:

```
geom:
 O     0.000    0.000    0.000
 H     0.867    0.601    0.000  QP1
 H    -0.867    0.601    0.000  QP2
```

These two are genuinely independent subsystems, each with its own wavefunction. They may still
share settings: because section lookup strips trailing digits, `QP1` and `QP2` both fall back to a
common `[QPQM]` and `[QPBASIS]` unless you write `[QP1QM]`, `[QP2QM]` and so on explicitly. See
[Base label fallback](#base-label-fallback).

Using a five-column `GEOM` line without setting `SCF.NEO = TRUE` is an error.

### Particle properties

By default the charge and mass of a subsystem are inferred from the atom carrying the label:

| Quantity | Value inferred from the geometry |
| -------- | -------------------------------- |
| Charge | The atomic number $`Z`$ of the labelled atom, in atomic units |
| Mass | The *nuclear* mass in units of the electron mass |

Hydrogen isotopes use tabulated nuclear masses: `H-1` gives the proton mass
($`1836.15267\ m_e`$), `H-2` the deuteron mass and `H-3` the triton mass. Any other isotope uses
the atomic mass converted to atomic units with the electron contribution removed,
$`m = M_\text{amu}\,(\text{a.u. per amu}) - Z`$. Isotopes are requested with the usual
hyphenated symbol, so a quantum deuteron is written `H-2 x y z QP`.

Both values can be overridden explicitly, which is how non-nuclear particles are set up. See
[The `PARTICLECHARGE` and `PARTICLEMASS` Keywords](#the-particlecharge-and-particlemass-keywords).

## Subsystem input sections

Every label `<L>` used in `GEOM` gets its own family of input sections. The label is simply
prefixed to the ordinary section name:

| Section | Purpose | Required |
| ------- | ------- | -------- |
| `[<L>QM]` | Reference wavefunction and particle properties for this subsystem | Yes |
| `[<L>BASIS]` | Basis set for this subsystem, see [Basis and DFBasis](basis-and-dfbasis) | Yes |
| `[<L>DFBASIS]` | Density fitting / auxiliary basis for this subsystem | No |
| `[<L>GUESSBASIS]` | Basis used to project an initial guess for this subsystem | No |
| `[<L>INTS]` | Integral options within this subsystem, see [Ints](ints) | No |
| `[<L>MCSCF]` | Active space for this subsystem, see [MCSCF](mcscf) | Only for `CI`/`MCSCF` jobs |

The electronic subsystem uses the ordinary unprefixed `[QM]`, `[BASIS]`, `[DFBASIS]`,
`[GUESSBASIS]`, `[INTS]` and `[MCSCF]` sections; it behaves exactly as though its label were the
empty string rather than `E`.

So the water example above needs at minimum:

```
[QM]
reference = Real RHF
job = SCF

[QPQM]
reference = Real UHF

[BASIS]
basis = sto-3g

[QPBASIS]
basis = prot-sp
```

### Nuclear basis sets

A quantum proton needs a *nuclear* basis set, not an electronic one; ordinary electronic basis sets
are far too diffuse to describe a particle nearly two thousand times heavier than an electron.
ChronusQ ships the following, named as usual in `[<L>BASIS]` with `basis = prot-sp` and so on:

| Basis set | Notes |
| --------- | ----- |
| `prot-sp` | Minimal; convenient for testing and small examples |
| `prot-pb4-d`, `prot-pb4-f1`, `prot-pb4-f2` | PB4 family |
| `prot-pb5-d`, `prot-pb5-f`, `prot-pb5-g` | PB5 family |
| `prot-pb6-d`, `prot-pb6-f`, `prot-pb6-g`, `prot-pb6-h` | PB6 family |

Only `prot-sp` and `prot-pb4-d` are exercised by the test suite; the others are available but
untested there. As with electronic basis sets, a path to a Gaussian94-format file may be given
instead, and `DEFINEBASIS`/`BASISDEF` can be used to specify a basis inline. For a particle that is
not a proton you will generally need to supply your own basis this way.

### Base label fallback

Sections are resolved by trying the **exact label first and then the label with trailing digits
stripped**. The stripped form is called the *base label*. For a subsystem labelled `QP0`, the
program looks for `[QP0BASIS]` and falls back to `[QPBASIS]`.

This exists so that a set of numbered particles can share one block of settings instead of
requiring a near-identical section per particle. Ten quantum protons labelled `QP0` through `QP9`
can all be configured by a single `[QPQM]` and `[QPBASIS]` pair, while any individual particle may
still be given its own overriding `[QP3BASIS]` if needed.

> **Watch for typos.** Only `[<L>QM]` has its keywords validated. The `[<L>BASIS]`, `[<L>DFBASIS]`,
> `[<L>GUESSBASIS]`, `[<L>INTS]`, `[<L>MCSCF]` and pair sections are not checked, so a misspelled
> keyword inside them is silently ignored rather than reported. Confirm your settings took effect
> using the setup block described in [Understanding the output](#understanding-the-output).

## Keywords

These keywords belong in a `[<L>QM]` section. Only these five are accepted there; anything else
is rejected as an unrecognized keyword.

| Keyword | Type | Description | Default | Required? |
| ------- | ---- | ----------- | ------- | --------- |
| `REFERENCE` | String | Reference wavefunction for this subsystem | N/A | Yes |
| `DISTINGUISHABLE` | Boolean | Treat each particle carrying this label as its own subsystem | `FALSE` | No |
| `PARTICLECHARGE` | Double precision float | Override the particle charge, in atomic units | Inferred from geometry | No |
| `PARTICLEMASS` | Double precision float | Override the particle mass, in units of the electron mass | Inferred from geometry | No |
| `ONECENTERK` | Boolean | Use the one-center approximation for the exchange contraction | `FALSE` | No |

### The `REFERENCE` Keyword

`REFERENCE` takes the same form as the electronic [`QM.REFERENCE`](qm#the-reference-keyword)
keyword, combining an arithmetic prefix with a reference type, for example `Real UHF` or
`Complex GHF`.

Two rules matter for multiparticle calculations:

- **All subsystems must use the same arithmetic.** Mixing `Real` and `Complex` references across
  subsystems is rejected when the wavefunction is built. A `Complex RHF` electronic reference
  therefore requires `Complex UHF` protons, which is what real-time jobs need.
- **Particle subsystems should be unrestricted or generalized.** A restricted reference doubly
  occupies each spatial orbital, which is not meaningful for a subsystem holding a single
  distinguishable particle. Use `UHF` for the common case, or `GHF` for two-component and
  magnetic-field work.
- **Kohn-Sham references pair with epc functionals.** A density functional reference on a
  positively charged subsystem must be an epc functional; requesting an ordinary functional such as
  `UB3LYP` there fails with *"Proton Kohn Sham references require EPC functionals"*. Conversely an
  epc functional on a negatively charged subsystem fails with *"EPC functionals only valid on proton
  references!"*. A particle subsystem may of course use a Hartree-Fock reference alongside an
  electronic DFT reference.

> **These checks test the sign of the particle charge, not the subsystem label.** A subsystem given
> a negative `PARTICLECHARGE` — the muon example below, for instance — is treated exactly like the
> electrons by all of these rules: it may not use an epc functional, and it *may* use an ordinary
> Kohn-Sham functional. Keep this in mind when setting up negatively charged exotic particles.

For NEO-DFT, the *electron-proton correlation* (epc) functional is requested on the **particle**
subsystem, while the electronic subsystem carries the ordinary exchange-correlation functional:

```
[QM]
reference = Real RB3LYP

[QPQM]
reference = Real UEPC17
```

The electronic functional supplies the intra-particle exchange-correlation term and the epc
functional on a particle subsystem becomes the inter-particle correlation term coupling it to the
electrons. The available epc functionals are:

| Functional | Engine | Notes |
| ---------- | ------ | ----- |
| `EPC17` | In-house | Equivalent to `EPC17_2`; the two names are aliased to whichever engine is active |
| `EPC19` | In-house | Not available through GauXC |
| `EPC17_1` | GauXC | Requires `DFTINT.GAUXC = TRUE` |
| `EPC17_2` | GauXC | Requires `DFTINT.GAUXC = TRUE` |
| `EPC18_1` | GauXC | Requires `DFTINT.GAUXC = TRUE` |
| `EPC18_2` | GauXC | Requires `DFTINT.GAUXC = TRUE` |

`EPC17` and `EPC17_2` name the same functional and are renamed automatically to whichever form the
active engine expects, so either spelling works. There is no per-subsystem DFT grid: the
[`DFTINT`](dftint) section is global and the electronic subsystem's grid is reused for the
inter-particle correlation term. When using GauXC, the [`GAUXC`](gauxc) section's `BASISTOL` sets
the electronic shell tolerance and `OTHERBASISTOL` sets the tolerance applied to every
non-electronic basis.

### The `DISTINGUISHABLE` Keyword

By default, all particles sharing a label form **one** subsystem described by a single
antisymmetric wavefunction, so the two protons of water labelled `QP` are indistinguishable
fermions occupying a common set of protonic orbitals. This is conventional NEO.

Setting `DISTINGUISHABLE = TRUE` is a shorthand that **automatically expands** the label into one
single-particle subsystem per particle. The labels are formed by appending an index, so a label
`QP` on two atoms expands into subsystems `QP0` and `QP1`:

```
[QPQM]
reference = Real UHF
DISTINGUISHABLE = TRUE
```

Each expanded particle then has its own wavefunction, and every pair of them interacts through a
repulsive Coulomb term. Because expansion happens after the sections are resolved, all expanded
particles share the `[QPQM]`, `[QPBASIS]` and `[QPINTS]` settings through the
[base label fallback](#base-label-fallback).

The same result can always be written out by hand, which is what you should do when the particles
genuinely differ (different basis, different mass, or a ghost center):

```
geom:
 H     0.867    0.601    0.0  QP0
 H    -0.867    0.601    0.0  QP1
```

`DISTINGUISHABLE` has no effect on a label carried by only one atom, since a single particle is
already its own subsystem.

### The `PARTICLECHARGE` and `PARTICLEMASS` Keywords

These override the values inferred from the geometry, and are what turn the framework into a
general multiparticle code rather than a proton-specific one. `PARTICLECHARGE` is in atomic units
and `PARTICLEMASS` is in units of the electron mass.

The particle must still be declared on a real `GEOM` line, which is what fixes *where* its basis is
centered; the overrides then replace the charge and mass that would otherwise be inferred from that
atom's identity. Note that a [ghost center](#ghost-basis-centers) cannot be used for this, since
ghosts carry basis functions but never a particle. For example, a quantum muon ($`\mu^-`$, charge
$`-1`$, mass $`206.768\ m_e`$) placed at the position given on the `MU`-labelled line:

```
[MUQM]
reference = Real UHF
PARTICLECHARGE = -1.0
PARTICLEMASS = 206.7682830
```

and a positron (charge $`+1`$, mass $`1.0\ m_e`$):

```
[PSQM]
reference = Real UHF
PARTICLECHARGE = 1.0
PARTICLEMASS = 1.0
```

Note that these paths are not covered by the test suite; validate results carefully against known
references before relying on them.

### The `ONECENTERK` Keyword

Applies the one-center approximation to the exchange contraction for this subsystem. This is most
useful for particle subsystems whose basis is tightly localized on a single center, where
multi-center exchange contributions are negligible.

## Pair interaction sections

Every pair of subsystems interacts, and the integral settings for a pair live in their own section
named by concatenating the two labels with `INTS`:

| Section | Interaction |
| ------- | ----------- |
| `[EQPINTS]` | Electron - `QP` particle |
| `[QPQPINTS]` | `QP` - `QP` particle (present once particles are distinguishable) |
| `[QP1QP2INTS]` | `QP1` - `QP2` particle |

Pair sections are resolved by trying the exact labels in either order and then the base labels in
either order, so a single `[EQPINTS]` covers `E`-`QP0`, `E`-`QP1`, and so on, and a single
`[QPQPINTS]` covers every proton-proton pair. Pair sections are optional; omitting one leaves that
interaction at default integral settings.

A pair section accepts the ordinary [`INTS`](ints) keywords, with one important difference in the
meaning of `RI`. For a symmetric (single-subsystem) section, `RI` selects among `AUXBASIS`,
`TRADITIONAL`, `DYNAMICALL`, `SPANFACTOR`, `DYNAMICERI` (or the equivalent `CHOLESKY`),
`SPANFACTORREUSE` and `READPIVOTS`. For a pair section the choices instead describe *which
auxiliary basis* is used to fit the mixed integrals:

| Value | Meaning |
| ----- | ------- |
| `AUTO` | Choose automatically based on the auxiliary bases available (default for pair sections) |
| `INT1_AUX` (`ELEC_AUX`) | Fit using the first subsystem's auxiliary basis |
| `INT2_AUX` (`PROT_AUX`) | Fit using the second subsystem's auxiliary basis |
| `CONNECTOR` (`ELEC_AND_PROT_AUX`) | Use both auxiliary bases through a connector |
| `COMBINEAUXBASIS` | Combine the two auxiliary bases into one fitting basis |
| `COMBINEMATRIX` | Combine at the matrix level |

`COMBINEAUXBASIS` additionally honors `RICOMBINEBASISTRUNCATE` and `RICOMBINEBASISTHRESH` for
truncating linear dependencies in the combined basis.

The `ALG` keyword works as usual, and mixing algorithms across sections is allowed. Choosing
`DIRECT` for pair sections routes them through a batched inter-particle kernel that evaluates both
directions of every registered pair in a single pass over shell pairs, which is the recommended
setting for large numbers of distinguishable particles:

```
[INTS]
ALG = INCORE

[QPINTS]
ALG = INCORE

[EQPINTS]
ALG = DIRECT

[QPQPINTS]
ALG = DIRECT
```

## Ghost basis centers

A ghost center carries basis functions but no particle, and is written with the symbol `GH`. In a
NEO calculation every ghost **must** be labelled with the subsystem that owns it, using the same
fifth column:

```
geom:
 O     0.000   -0.076    0.000
 H     0.867    0.601    0.000  QP
 H    -0.867    0.601    0.000  QP
 GH    0.000    1.200    0.000  QP
```

The rules the parser enforces are:

- An unlabelled ghost is an error, because the program cannot tell which subsystem's basis it
  should join.
- A ghost labelled with a name that is not a real quantum subsystem is an error.
- Ghosts contribute basis functions only; they carry no charge or mass and never define a
  subsystem of their own.
- **Ghosts cannot be combined with `DISTINGUISHABLE = TRUE`.** Auto-expanded particles are
  anonymous, so a ghost has no way to say which of them owns it. Write the particles out with
  explicit labels instead and tag the ghost with the owning label, e.g. `GH x y z QP0`.
- The default `TIGHT` particle guess is not defined on a ghost center. Use `CORE` for a subsystem
  that has ghost centers.

## NEO keywords in the `SCF` section

These are set in the ordinary [`SCF`](scf) section.

| Keyword | Type | Description | Default | Required? |
| ------- | ---- | ----------- | ------- | --------- |
| `NEO` | Boolean | Enable the multiparticle NEO framework | `FALSE` | Yes, for any NEO job |
| `<L>_GUESS` | String | Initial guess for the subsystem labelled `<L>` | `TIGHT` for particles | No |
| `NEOSTEPWISEOPTIMIZE` | Boolean | Optimize subsystems alternately rather than simultaneously | `FALSE` | No |
| `NEOOPTIMIZEFIRST` | String | Which subsystem the stepwise optimization starts from | `QP` | No |
| `NEOOPTIMIZEONLY` | String | Optimize only this subsystem, freezing the others | None | No |

The electronic guess is taken from the ordinary `SCF.GUESS` keyword. Each other subsystem defaults
to a NEO-specific tight guess that occupies the AO with the tightest exponent on each particle
center, which localizes the particle where it belongs.

`<L>_GUESS` accepts `CORE`, `SAD`, `TIGHT`, `RANDOM`, `READMO`, `READDEN`, `SCF`, `FCHKMO` and
`CLASSICAL`. A guess given for a *base* label applies to every expanded particle, and a guess given
for an exact runtime label overrides it, so `QP_GUESS` sets all protons and `QP0_GUESS` then
overrides the first. Specifying a guess for a label that matches no subsystem is an error.

`CLASSICAL` is only valid for the electronic subsystem. It first converges an ordinary
non-NEO SCF and uses that converged density as the electronic starting point, which is usually the
most robust way to start a NEO calculation:

```
[SCF]
NEO = TRUE
GUESS = CLASSICAL
QP_GUESS = TIGHT
MAXITER = 512
```

`NEOOPTIMIZEONLY` and `NEOOPTIMIZEFIRST` accept only `ELECTRONIC`, `PROTONIC` or `QP`. They cannot
currently target an arbitrary custom label, so they are only useful when the particle subsystem is
actually named `QP`. `NEOOPTIMIZEONLY` and `NEOSTEPWISEOPTIMIZE` are mutually exclusive.

## NEO keywords in the `RT` and `DYNAMICS` sections

Real-time propagation assigns an integrator **per subsystem**. The ordinary [`RT`](rt) `INTALG`
keyword sets the default for every subsystem, and a `<L>_INTALG` keyword overrides it for one:

| Keyword | Type | Description | Default |
| ------- | ---- | ----------- | ------- |
| `INTALG` | String | Propagation algorithm applied to all subsystems | `MMUT` |
| `<L>_INTALG` | String | Propagation algorithm for the subsystem labelled `<L>` | `RT.INTALG` |

```
[RT]
INTALG = RK4
QP_INTALG = RK4
TMAX = 0.5
DELTAT = 0.25
```

As with guesses, a base label applies to every expanded particle and an exact runtime label
overrides it, and naming a subsystem that does not exist is an error. The `BORT` (electronic
Born-Oppenheimer) algorithm is valid only for subsystem `E`.

For Ehrenfest and BOMD jobs the [`DYNAMICS`](dynamics) section additionally accepts `TPB`, which
selects whether the particle basis follows the moving classical nuclei:

| Keyword | Type | Description | Default |
| ------- | ---- | ----------- | ------- |
| `TPB` | Boolean | Traveling proton basis; `FALSE` keeps the particle basis fixed in space | `FALSE` |

## NEO keywords in the `MCSCF` section

Multiparticle CI is requested with `job = CI` and an active space for each subsystem. The
electronic active space uses the ordinary [`MCSCF`](mcscf) section, and each particle subsystem
uses its own `[<L>MCSCF]` section. Because a particle subsystem holds particles rather than
electrons, its active particle count is given with `NACTP` instead of `NACTE`:

```
[MCSCF]
JOBTYPE = CASCI
NACTO = 4
NACTE = 4
NROOTS = 16
CIDIAGALG = DAVIDSON

[QPMCSCF]
NACTO = 4
NACTP = 1
```

| Keyword | Type | Description | Default | Required? |
| ------- | ---- | ----------- | ------- | --------- |
| `NACTO` | Integer | Number of active orbitals for this subsystem | N/A | Yes |
| `NACTP` | Integer | Number of active particles for this subsystem | N/A | Yes, for a particle subsystem |

Unlike the other per-label sections, `[<L>MCSCF]` is matched on the **exact runtime label only and
has no base label fallback**. A label expanded by `DISTINGUISHABLE` therefore needs one section per
expanded particle (`[QP0MCSCF]`, `[QP1MCSCF]`, ...) rather than a single shared `[QPMCSCF]`. For
multiconfigurational work it is usually clearer to write the particles out with explicit labels in
the first place.

Note that multiparticle CI is reached through the `[MCSCF]` section with `job = CI`; the separate
`[CI]` section has no multiparticle support. Two-particle RDMs and transition density matrices are
not yet implemented for multiparticle CI.

## Cube files

The [`CUBE`](cube) section is global and generates a cube file for **every** quantum subsystem, not
just the electrons. Files are named with the subsystem label embedded, and the `NAME` value
upper-cased: `MYCUBE_SCF_DEN_S.cube` for the electronic density and `MYCUBE_SCF_QP0_DEN_S.cube` and
`MYCUBE_SCF_QP1_DEN_S.cube` for two distinguishable protons. Visualizing the protonic density is
usually the quickest way to confirm that a NEO calculation localized its particles sensibly.

Binary data for each subsystem is written under `MULTISS/<label>/` inside the job's `.bin` file.

## Supported jobs and restrictions

| Job | NEO support |
| --- | ----------- |
| `SCF` (HF and DFT) | Supported |
| `RT` | Supported |
| `Ehrenfest`, `BOMD` | Supported |
| `CI` / `MCSCF` | Supported, via multiparticle CAS |
| `MP2` | Not implemented; the job errors out |
| `CC`, `EOMCC` | Not implemented; the job errors out |
| `RESPONSE` | No multiparticle code path; there is no `RESPONSE.NEO` keyword |

`RESPONSE` deserves a warning rather than a simple "no". There is no multiparticle dispatch in the
response code, and there is also no clean guard rejecting the combination, so a `RESP` job on a NEO
wavefunction is liable to fail in a confusing way rather than report that the method is
unavailable. Do not use it.

Further restrictions enforced by the code:

- All subsystems must share the same arithmetic (`Real` or `Complex`).
- X2C is rejected for any subsystem whose particle charge is **non-negative**, which covers ordinary
  quantum nuclei and positrons, with *"X2C for other particles not implemented yet"*. Note that this
  guard tests the charge sign rather than the subsystem label, so a particle subsystem given a
  negative `PARTICLECHARGE` (such as a muon) slips past it and would proceed with an untested
  Hamiltonian combination — do not rely on X2C being rejected there. The matrix-free `mmfX2C`
  variant is blocked with NEO as untested, and relativistic NEO-DFT is not implemented.
- Only the conventional (damping and DIIS) SCF algorithm supports NEO. Newton-Raphson SCF and
  stability analysis are explicitly disabled for multiparticle wavefunctions.
- `NEOSTEPWISEOPTIMIZE` requires exactly two subsystems, since it alternates between them.
- Gradients, and therefore BOMD and Ehrenfest, require every subsystem to be one-component, so no
  GHF or X2C. Gradients are unavailable for RI inter-particle integrals. The epc gradient supports
  a single LDA-type functional such as `EPC17` per pair; `EPC19` has no analytic gradient.
- `DYNAMICS.ONLYMOVEH` is incompatible with NEO.
- `EPC19` is not available through GauXC; `EPC17_1`, `EPC18_1` and `EPC18_2` are GauXC only.
- Ghost centers cannot be combined with `DISTINGUISHABLE = TRUE`, and the `TIGHT` guess is not
  defined on them.

## Understanding the output

A NEO run echoes the resolved multiparticle setup before any integrals are built. This block is
the fastest way to confirm that your labels and sections were picked up as intended:

```
  multiparticle quantum setup:

  Quantum subsystems:
    E  inputLabel=E, particleIndex=-, charge=-1.0000e+00, mass=1.0000e+00 me
      sections: QM=[QM, exists=yes], BASIS=[BASIS, exists=yes], ...
    QP0  inputLabel=QP, particleIndex=0, charge=1.0000e+00, mass=1.8362e+03 me
      sections: QM=[QPQM, exists=yes], BASIS=[QPBASIS, exists=yes], ...
    QP1  inputLabel=QP, particleIndex=1, charge=1.0000e+00, mass=1.8362e+03 me
      sections: QM=[QPQM, exists=yes], BASIS=[QPBASIS, exists=yes], ...

  Quantum pair interactions:
    E-QP0  inputLabels=E-QP, INTS=[EQPINTS, exists=yes], chargeProduct=-1.0000e+00
    E-QP1  inputLabels=E-QP, INTS=[EQPINTS, exists=yes], chargeProduct=-1.0000e+00
    QP0-QP1  inputLabels=QP-QP, INTS=[QPQPINTS, exists=no], chargeProduct=1.0000e+00
```

Check that `exists=yes` appears for the sections you wrote. A misspelled section name shows up here
as `exists=no` and silently leaves that subsystem on defaults rather than raising an error.

The `MultiParticleSS Setup` block that follows reports how each interaction will actually be
evaluated, which is useful when tuning integral algorithms:

```
 Subsystem QP0
   Basis functions: 4
   Particle charge: 1.0000e+00
   Interactions: 2 (recursive chain: 1, batched direct: 1)
   Recursive FockBuilder chain: base -> E
   Batched direct partners: QP0 <-> QP1
```

The SCF then converges all subsystems together and reports a single total energy, tagged to show
that it includes the multiparticle contribution:

```
SCF Completed: E(R-RHF + NEO) = -74.7371260764 Eh after 9 SCF Iterations
```

Orbital eigenvalues, spin information and properties are then printed separately for each
subsystem under a `Subsystem: <label>` heading.

## Examples

A complete worked example, walking through a NEO-HF energy, NEO-DFT with an epc functional,
distinguishable particles, several quantum species, and real-time dynamics, is given in the
[NEO Energy and Dynamics](neo-energy-and-dynamics) example page.

## References

[^1]: Webb, S. P.; Iordanov, T.; Hammes-Schiffer, S. "Multiconfigurational nuclear-electronic orbital approach: Incorporation of nuclear quantum effects in electronic structure calculations." *J. Chem. Phys.* **2002**, *117*, 4106.

[^2]: Pavosevic, F.; Culpitt, T.; Hammes-Schiffer, S. "Multicomponent Quantum Chemistry: Integrating Electronic and Nuclear Quantum Effects via the Nuclear-Electronic Orbital Method." *Chem. Rev.* **2020**, *120*, 4222.
