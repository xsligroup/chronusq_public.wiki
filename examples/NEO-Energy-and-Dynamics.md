In this example we will run nuclear-electronic orbital (NEO) calculations, in which selected nuclei
are treated quantum mechanically alongside the electrons. We will start from a plain NEO-Hartree-Fock
energy of water, then add electron-proton correlation to get NEO-DFT, make the protons
distinguishable, set up two chemically distinct quantum species, and finally propagate the coupled
system in real time. For a full description of every keyword involved, see the
[NEO input section page](neo).
<br/><br/>

## A first NEO calculation

Let us start with water, treating both hydrogens quantum mechanically. Here is `water_neo.inp`:

```
[Molecule]
charge = 0
mult = 1
geom:
 O     0.0     -0.076    0.0
 H     0.867    0.601    0.0  QP
 H    -0.867    0.601    0.0  QP

[QM]
reference = Real RHF
job = SCF

[QPQM]
reference = Real UHF

[SCF]
NEO = TRUE
GUESS = CLASSICAL
QP_GUESS = TIGHT
MAXITER = 512

[BASIS]
basis = sto-3g

[QPBASIS]
basis = prot-sp

[INTS]
ALG = INCORE

[QPINTS]
ALG = INCORE

[EQPINTS]
ALG = INCORE

[MISC]
nsmp = 1
mem = 100 MB
```

There is a lot going on here, so let us take it piece by piece.

In the `[Molecule]` section, the two hydrogen lines carry a **fifth column**, `QP`. That is all it
takes to declare a quantum particle. The oxygen has only four columns and so remains a classical
point charge. `QP` is just a label we chose; any name starting with a letter would do. Both
hydrogens carry the *same* label, so they form a single subsystem of two indistinguishable quantum
protons sharing one set of protonic orbitals. This is conventional NEO.

Because we introduced a subsystem called `QP`, the program now expects sections named after it.
`[QPQM]` gives its reference and `[QPBASIS]` gives its basis, exactly mirroring the roles that
`[QM]` and `[BASIS]` play for the electrons. We use `Real UHF` for the protons: a restricted
reference would doubly occupy each protonic orbital, which is not what we want. The proton basis
`prot-sp` is a nuclear basis set, not an electronic one — ordinary electronic basis sets are far too
diffuse to describe a particle 1836 times heavier than an electron.

`[SCF]` is where NEO is actually switched on with `NEO = TRUE`. The two guess keywords matter more
than they might appear. `GUESS = CLASSICAL` tells ChronusQ to first converge an ordinary non-NEO SCF
and use that density to start the electronic subsystem, which is the most robust way to begin.
`QP_GUESS = TIGHT` puts each proton into the most compact function on its own center, localizing it
where it belongs. `TIGHT` is already the default for particle subsystems, but it is worth writing
explicitly while you are learning the input format.

Finally, note the three integral sections. `[INTS]` covers electron-electron integrals and
`[QPINTS]` covers proton-proton integrals, following the same label prefix convention. `[EQPINTS]`
is new: it holds the settings for the **electron-proton** interaction. Every pair of subsystems gets
a section like this, named by concatenating the two labels.
<br/><br/>

## Reading the output

Run it as usual:

```
./chronusq water_neo.inp
```

Before any real work happens, ChronusQ echoes the multicomponent setup it derived from your input.
This block is the single most useful debugging tool in NEO, so it is worth learning to read:

```
  Multicomponent quantum setup:

  Quantum subsystems:
    E  inputLabel=E, particleIndex=-, charge=-1.0000e+00, mass=1.0000e+00 me
      sections: QM=[QM, exists=yes], BASIS=[BASIS, exists=yes], ...
    QP  inputLabel=QP, particleIndex=-, charge=1.0000e+00, mass=1.8362e+03 me
      sections: QM=[QPQM, exists=yes], BASIS=[QPBASIS, exists=yes], ...

  Quantum pair interactions:
    E-QP  inputLabels=E-QP, INTS=[EQPINTS, exists=yes], chargeProduct=-1.0000e+00
```

Check three things. The **charge and mass** confirm that the particle was identified correctly:
here the protons came out at $`1836.15\ m_e`$ with charge $`+1`$, inferred automatically from the
`H` in the geometry. The **`exists=yes`** flags confirm your sections were found; a typo in a
section name shows up here as `exists=no` and quietly leaves that subsystem on defaults instead of
raising an error. The **`chargeProduct`** of $`-1`$ confirms that electrons and protons attract.

Since we asked for the classical guess, a complete conventional SCF runs first:

```
SCF Completed: E(R-RHF) = -74.9420603846 Eh after 8 SCF Iterations
```

and then the NEO SCF proper, with the `+ NEO` tag marking it as multicomponent:

```
SCF Completed: E(R-RHF + NEO) = -74.7371260764 Eh after 11 SCF Iterations
```

The NEO energy is *higher* than the classical one. This is expected and is not an error: the two
energies are not on the same scale, because the NEO total energy includes the proton kinetic energy
that the Born-Oppenheimer treatment omits by construction. NEO energies should be compared with
other NEO energies, not with classical ones.

Orbital energies, spin and properties are then reported for each subsystem in turn under
`Subsystem: E` and `Subsystem: QP` headings. The protonic block makes concrete why we asked for an
unrestricted reference. The `prot-sp` basis puts four functions on each of the two centers, giving
eight protonic orbitals, and the two protons occupy alpha spin orbitals only, leaving the beta set
completely empty:

```
Subsystem: QP (charge = 1.00000)

Orbital Eigenenergies (Alpha) / Eh
Occupied: (2)
(  1 -  2)  -9.3206e-01  -9.3206e-01

Virtual: (6)
(  3 -  7)   6.1915e-01   6.1915e-01   6.2185e-01   6.2185e-01   6.3995e-01
(  8    )   6.3995e-01

Orbital Eigenenergies (Beta) / Eh
Occupied: (0)
```

A restricted reference would instead have tried to place two particles in each spatial orbital,
which is not what we want here. The two occupied levels are exactly degenerate, as they must be for
two equivalent protons described by one shared set of orbitals.
<br/><br/>

## Adding electron-proton correlation: NEO-DFT

A NEO-Hartree-Fock wavefunction contains no correlation between the electrons and the quantum
protons, which is well known to leave the protonic density too tightly localized. The fix is an electron-proton correlation (epc) functional. In ChronusQ
the epc functional is requested on the **particle** subsystem, while the electronic subsystem
carries an ordinary exchange-correlation functional:

```
[QM]
reference = Real RB3LYP
job = SCF

[QPQM]
reference = Real UEPC17

[DFTINT]
INHOUSE = True
NRAD = 99
NANG = 590
NMACRO = 1
```

The electronic `RB3LYP` supplies the electron-electron exchange-correlation, and `UEPC17` on the
proton subsystem supplies the electron-proton correlation coupling the two. Note that these two
roles are strictly separated: an epc functional on the electronic subsystem is rejected, and a plain
functional such as `UB3LYP` on a particle subsystem is rejected with *"Proton Kohn Sham references
require EPC functionals"*. A particle subsystem may still use plain `UHF` next to an electronic DFT
reference if you want only the electronic correlation.

Everything else in the input stays the same. With the `[DFTINT]` grid above, this gives a total
energy of about $`-75.2315`$ Hartree, matching the reference value recorded in the ChronusQ test
suite. Swapping `UEPC17` for `UEPC19` uses the newer GGA-level functional and gives about
$`-75.2370`$ Hartree. Note that the DFT grid is global: there is no per-subsystem `[DFTINT]`, and
the electronic grid is reused for the inter-particle term.
<br/><br/>

## Making the protons distinguishable

So far the two protons have been indistinguishable, sharing one antisymmetric wavefunction. Adding
one keyword changes that:

```
[QPQM]
reference = Real UHF
DISTINGUISHABLE = TRUE
```

`DISTINGUISHABLE = TRUE` automatically expands the label into one subsystem per particle, named by
appending an index. The setup block now shows three subsystems and three interactions instead of
two and one:

```
  Quantum subsystems:
    E    inputLabel=E,  particleIndex=-, charge=-1.0000e+00, mass=1.0000e+00 me
    QP0  inputLabel=QP, particleIndex=0, charge=1.0000e+00, mass=1.8362e+03 me
    QP1  inputLabel=QP, particleIndex=1, charge=1.0000e+00, mass=1.8362e+03 me

  Quantum pair interactions:
    E-QP0    inputLabels=E-QP,  INTS=[EQPINTS, exists=yes],  chargeProduct=-1.0000e+00
    E-QP1    inputLabels=E-QP,  INTS=[EQPINTS, exists=yes],  chargeProduct=-1.0000e+00
    QP0-QP1  inputLabels=QP-QP, INTS=[QPQPINTS, exists=no],  chargeProduct=1.0000e+00
```

Both expanded particles still read their settings from `[QPQM]`, `[QPBASIS]` and `[QPINTS]`, because
sections are resolved by stripping trailing digits from the label. A new proton-proton interaction
`QP0-QP1` has appeared, with `chargeProduct` of $`+1`$ since the two protons repel. We did not write
a `[QPQPINTS]` section, hence `exists=no`, so that pair simply uses default integral settings.

For this particular system the distinguishable calculation converges to
$`-74.7371260764`$ Hartree, **exactly** the indistinguishable result, differing only in taking 9 SCF
iterations instead of 11. That is a useful sanity check rather than a coincidence: the two protons
sit on well-separated centers with a compact `prot-sp` basis, so their orbitals barely overlap and
antisymmetrizing between them changes nothing. Expect the two treatments to diverge when protonic
basis functions on different centers do overlap appreciably.

The reason to reach for distinguishable particles is usually cost rather than physics. With many
quantum protons, treating each one separately lets the inter-particle integrals go through a batched
direct kernel, which is requested by setting the pair sections to `DIRECT`:

```
[EQPINTS]
ALG = DIRECT

[QPQPINTS]
ALG = DIRECT
```

This evaluates both directions of every registered pair in a single pass over shell pairs, and is
the recommended setting once the number of quantum particles becomes large.
<br/><br/>

## Several distinct quantum species

Nothing requires the quantum particles to be the same kind of thing. Giving atoms *different* labels
creates genuinely separate subsystems, each with its own basis, reference and active space. This
formaldehyde input treats the two hydrogens as two individually labelled protons:

```
[Molecule]
charge = 0
mult = 1
geom:
 C                 -0.02448790    0.13966480    0.00000000
 H                  0.50867585   -0.78804012    0.00000000 QP1
 H                 -1.19448790    0.13966480    0.00000000 QP2
 O                  0.60255253    1.23071515    0.00000000

[QM]
reference = Real RHF
job = SCF

[SCF]
NEO = TRUE
GUESS = CLASSICAL
MAXITER = 512

[BASIS]
basis = cc-pvdz

[QP1QM]
reference = Real UHF

[QP1BASIS]
basis = prot-pb4-d

[QP2QM]
reference = Real UHF

[QP2BASIS]
basis = prot-pb4-d

[INTS]
alg = incore

[QP1INTS]
Alg = INCORE

[QP2INTS]
Alg = INCORE

[EQP1INTS]
Alg = INCORE

[EQP2INTS]
Alg = INCORE

[QP1QP2INTS]
Alg = INCORE
```

Each label can have its own section family, and each *pair* of subsystems gets its own interaction
section: `[EQP1INTS]`, `[EQP2INTS]` and `[QP1QP2INTS]`. We have written every section out explicitly
here, but since section lookup strips trailing digits, `QP1` and `QP2` would happily share a single
`[QPQM]`, `[QPBASIS]` and `[QPINTS]` if they needed identical settings. This is more verbose than
`DISTINGUISHABLE = TRUE`, but it is the form to use when the particles really differ, when you need
[ghost basis centers](neo#ghost-basis-centers) (which cannot be combined with automatic expansion),
or when each particle needs its own active space in a CI calculation.

This is also the route to particles that are not protons at all. The charge and mass are normally
inferred from the atom carrying the label, but both can be overridden, which is how a muon or a
positron is set up:

```
[MUQM]
reference = Real UHF
PARTICLECHARGE = -1.0
PARTICLEMASS = 206.7682830
```

Deuterium and tritium need no override at all — request the isotope in the geometry and the correct
nuclear mass is used automatically:

```
geom:
 O      0.0     -0.076    0.0
 H-2    0.867    0.601    0.0  QP
 H-2   -0.867    0.601    0.0  QP
```

Be aware that the custom charge and mass paths are not covered by the test suite, so validate them
against known results before trusting them.
<br/><br/>

## Real-time NEO dynamics

Because the protons are part of the wavefunction, they can be propagated in time along with the
electrons. Two changes are needed relative to the SCF input. First, `job = RT`. Second, and easy to
miss, **every subsystem must switch to complex arithmetic**; mixing `Real` and `Complex` references
across subsystems is rejected.

```
[QM]
reference = Complex RHF
job = RT

[QPQM]
reference = Complex UHF
DISTINGUISHABLE = TRUE

[SCF]
NEO = TRUE
GUESS = CLASSICAL
MAXITER = 512

[RT]
INTALG = RK4
QP_INTALG = RK4
TMAX = 0.5
DELTAT = 0.25
```

Each subsystem is propagated with its own integrator. `INTALG` sets the default for everything, and
`<LABEL>_INTALG` overrides it for one subsystem, so `QP_INTALG` here targets the protons. As with
guesses, a base label covers all expanded particles and an exact label such as `QP0_INTALG` would
override an individual one. The `BORT` (electronic Born-Oppenheimer) integrator is the one exception
that may only be used for subsystem `E`.

The preceding SCF is reported with the complex tag, and converges to the same energy as the real
calculation:

```
SCF Completed: E(C-RHF + NEO) = -74.7371260764 Eh after 9 SCF Iterations
```

To apply a field instead of propagating field-free, add a `FIELD` block just as in ordinary electron
dynamics:

```
[RT]
FIELD:
 StepField(0.,0.0001) Electric 0. 0.001 0.
```

For Ehrenfest dynamics, where the classical nuclei move as well, use `job = Ehrenfest` and add a
`[DYNAMICS]` section. The NEO-specific keyword there is `TPB`, which decides whether the protonic
basis travels with the moving nuclei or stays fixed in space:

```
[QM]
reference = complex RB3LYP
job = Ehrenfest

[QPQM]
reference = complex UEPC17

[DYNAMICS]
TMAX   = 10
DELTAT = 2
NNUCPGRAD = 10
NELECPNUC = 10
TPB = true

[RT]
INTALG = mmut
RESTARTSTEP = magnus2
```

Note that Ehrenfest and BOMD need gradients, which restricts you to one-component references — no
`GHF` or X2C — and rules out RI inter-particle integrals. The epc gradient supports a single
LDA-type functional such as `EPC17`; `EPC19` has no analytic gradient.
<br/><br/>

## Visualizing the protonic density

Adding a `[CUBE]` section writes a cube file for **every** subsystem, not just the electrons:

```
[CUBE]
NAME = neocube
DEN = TRUE
RES = COARSE
```

This produces `NEOCUBE_SCF_DEN_S.cube` for the electron density alongside
`NEOCUBE_SCF_QP0_DEN_S.cube` and `NEOCUBE_SCF_QP1_DEN_S.cube` for the two protons; note that the
`NAME` value is upper-cased in the generated filenames. Plotting the protonic density is the
quickest way to confirm that a NEO calculation put its particles where you intended, and to see the
delocalization that motivates the method in the first place. In a real-time job, `RT.SAVECUBE`
writes these cubes periodically along the trajectory, named like `NEOCUBE_RT_0_QP0_DEN_S.cube`.
<br/><br/>

## Where to go next

The [NEO input section page](neo) documents every keyword used above, along with ghost basis
centers, multicomponent CI active spaces, the RI options available for pair integrals, and the
current list of unsupported job types. Note in particular that `MP2`, `CC` and response calculations
are not available for multicomponent wavefunctions.
