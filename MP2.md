## Table of Contents

- [Details](#details)
- [Keywords](#keywords)
  - [The `NOS` Keyword](#the-nos-keyword)
- [Examples](#examples)

## Details

A simple MP2 implementation is available in CQ.  RHF and NEO-RHF references are currently supported.

### Integral Handling
For RHF references, both `INCORE` and `DIRECT` options for integrals are supported.   For NEO, both `INCORE` and `DIRECT` are supported for `INTS` and `PINTS`, but `EPINTS` must be `INCORE`.  If Natural Orbitals are requested, integrals must all be `INCORE`.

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

NEO-MP2 Job.  For NEO-MP2, setting `IGNOREPROTONTWOBODY = TRUE` is recommended.
```
[QM]
reference = Real RHF
job = MP2

[PROTQM]
reference = Real UHF
IGNOREPROTONTWOBODY = TRUE

[MP2]
NOS = TRUE

[INTS]
ALG = INCORE

[PINTS]
ALG = INCORE

[EPINTS]
ALG = INCORE
```