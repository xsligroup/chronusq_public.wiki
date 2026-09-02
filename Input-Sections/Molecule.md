## Table of contents
 
- [Details](#details)
- [Keywords](#keywords)
  - [The `GEOM` Keyword](#the-geom-keyword)
  - [The `READGEOM` Keyword](#the-readgeom-keyword)
  - [User-Specified Nuclear Charge](#user-specified-nuclear-charge)
  - [Quantum Particle Labels](#quantum-particle-labels)
- [Example](#example)


## Details

The `MOLECULE` input section specifies the molecular information: such as
geometry, (approxmiate) spin multiplicity, and charge. **The `MOLECULE` section is
a required section for all ChronusQ jobs.**

## Keywords

| Keyword | Type | Description | Required? | Default |
| ------ | ------ | ----------- | ---------- | ----------- |
| `CHARGE` | Signed Integer | Overall molecular charge (in electrons) | Yes | N/A |
| `MULT` | Unsigned Integer | Approximate spin multiplicity | No | 0 | 
| `GEOM` | Multiline String | Geometry specification from input file (**in Angstroms**) | Yes if `READGEOM` is `INPUTFILE` | N/A |
| `READGEOM` | String | Location of geometry specification (`INPUTFILE` or `FCHK`)| No | `INPUTFILE` |

### The `GEOM` Keyword

The `GEOM` keyword provides the specification for the position and identity of all atoms in the system. It is a multiline keyword, meaning it expects data to be provided as indented lines after the declaration. The data lines for the `GEOM` keyword are in the format:
```
  ATOMIC_SYMBOL  POSITION_X  POSITION_Y  POSITION_Z
```
Currently, only cartesian coordinates in Angstroms are available. As an example, take this specification of the geometry of ammonia:
```
geom:
  N   -0.00000    0.00000    0.00000
  H    1.01733   -0.06831   -0.01031
  H   -0.31160   -0.66357    0.70776
  H   -0.31160   -0.38951   -0.89427
```
**Note that the geometry must be indented relative to the `GEOM` keyword.**

An optional fifth column may be added to declare a nucleus as a quantum particle for
multicomponent (NEO) calculations. See [Quantum Particle Labels](#quantum-particle-labels).

### Quantum Particle Labels

An optional **fifth column** on a `GEOM` line declares that nucleus to be treated quantum
mechanically, as part of a nuclear-electronic orbital (NEO) calculation:

```
  ATOMIC_SYMBOL  POSITION_X  POSITION_Y  POSITION_Z  LABEL
```

The label names the quantum subsystem that the particle belongs to. All atoms sharing a label form
one subsystem of indistinguishable particles; different labels create separate subsystems. Labels
must begin with a letter and may contain only letters, digits and underscores, and are case
insensitive. The label `E` is reserved for the electrons.

```
geom:
 O     0.0     -0.076    0.0
 H     0.867    0.601    0.0  QP
 H    -0.867    0.601    0.0  QP
```

Each label used here requires a matching set of input sections, such as `[QPQM]` and `[QPBASIS]`,
and requires `SCF.NEO = TRUE`. Using a fifth column without enabling NEO is an error. Ghost centers
(symbol `GH`) must also carry a label saying which subsystem's basis they belong to. See the
[NEO](neo) input section page for the full description.

### The `READGEOM` Keyword

Location to retrieve geometry. Either `INPUTFILE` (default) or `FCHK`.

ChronusQ currently supports reading geometry specification from a Gaussian formatted checkpoint file. If this is desired, set `READGEOM` to `FCHK`. You must also specify the formatted checkpoint file on the invocation of ChronusQ. (See [Running ChronusQ](invocation))

  - `INPUTFILE`: Geometry specification in ChronusQ input file (see example below)
    - The `GEOM` keyword **must** also be specified.
  - `FCHK`: Geometry specification in fhck file from the Gaussian software package
    - The `GEOM` keyword will be ignored.
    - Atoms are assumed to be the default isotope.

### User-Specified Nuclear Charge

When `READGEOM=INPUTFILE`, the user has the option of specifying atomic nuclear charges in the `GEOM` entry. This can be done by adding parentheses after the atomic symbol containing the nuclear charge value. Below is the example given in the `GEOM` Keyword section, but now one H atom has Z=0.5.

```
geom:
  N        -0.00000    0.00000    0.00000
  H(0.5)    1.01733   -0.06831   -0.01031
  H        -0.31160   -0.66357    0.70776
  H        -0.31160   -0.38951   -0.89427
```
 

## Example

```
[Molecule]
charge = 0
mult = 3
geom: 
  O               0.               0.        0.608586
  O               0.               0.       -0.608586
```
