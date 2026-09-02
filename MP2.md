## Table of Contents

- [Details](#details)
- [Keywords](#keywords)
  - [The `NOS` Keyword](#the-nos-keyword)
- [Examples](#examples)

## Details

A simple MP2 implementation is available in CQ. RHF references are currently supported.

**NEO-MP2 is not currently available.** Requesting an `MP2` job on a multicomponent (NEO) wavefunction stops with *"NEO/multicomponent post-Hartree-Fock (MP2) is not yet implemented."* See the [NEO](neo) section for the job types that do support multicomponent wavefunctions.

### Integral Handling
For RHF references, both `INCORE` and `DIRECT` options for integrals are supported. If Natural Orbitals are requested, integrals must all be `INCORE`.

## Keywords

| Input Value | Description | Default |
| ------ | ------ | ---- |
| `NOS` | Generate MP2 Natural Orbitals | False |

### The NOS Keyword
The `NOS` keyword controls the generation of MP2 natural orbitals from the unrelaxed MP2 density.  Requesting NOs prints the natural orbital occupations to output, and saves these orbitals to bin by overwriting `SCF/MO1`.  NOs are also available for NEO methods.

## Examples

Simple MP2 job control.
```
[QM]
Reference = Real RHF
Job = MP2
```

Requesting MP2 Natural Orbitals
```
[QM]
Reference = Real RHF
Job = MP2

[MP2]
NOS = TRUE

[INTS]
ALG = INCORE
```
