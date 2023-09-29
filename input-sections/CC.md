## Table of contents

 
- [Table of contents](#table-of-contents)
- [Details](#details)
- [Compilation notes](#compilation-notes)
- [Keywords](#keywords)
  - [The `TYPE` Keyword](#the-type-keyword)
- [Examples](#examples)
  - [GHF CCSD](#ghf-ccsd)
  - [X2C CCSD](#x2c-ccsd)
- [Citations](#citations)


## Details

The `CC` section handles parameters for coupled cluster (CC) calculations. This is a required section for coupled cluster jobs. Currently, only two-component wavefunctions (GHF/X2CHF) with the singles and doubles approximation are implemented.

To run a GHF/X2C-CCSD calculation, `Job = CC` must be specified in the `[QM]` section.

## Compilation notes

To use CC code, ChronusQ must be compiled with TiledArray.[^1] Currently, only the GCC compiler with MPICH and OpenMPI is tested. There is a known issue trying to use the Intel compilers. If you have all the prerequisites, the following commands show how to compile ChronusQ with TiledArray. 

```
git clone https://urania.chem.washington.edu/chronusq/chronusq_public.git
mkdir chronusq_public/build && cd chronusq_public/build
cmake \
      -DCQ_ENABLE_MPI=ON \
      -DCQ_ENABLE_TA=ON \
      -DCMAKE_CXX_COMPILER=mpicxx \
      -DCMAKE_C_COMPILER=mpicc \
      -DCMAKE_Fortran_COMPILER=mpifort \
      -DCMAKE_BUILD_TYPE=Release \
      ..
make
```

## Keywords

| Keyword | Type | Description | Default |Required? |
| ------- | ---- | ----------- | ------- |--------- |
| `TYPE` | String | A specific Coupled-cluster method | `CCSD` | Yes |
| `USEDIIS` | Bool | Use DIIS in CC iterations or not | `TRUE` | No |
| `NDIIS` | Integer | Number of DIIS vectors kept | `8` | No |
| `ETOL` | Double precision float | Criterion of energy convergence in CC iterations | $`10^{-8}`$ | No |
| `TTOL` | Double precision float | Criterion of amplitude convergence in CC iterations | $`10^{-6}`$ | No |
| `MAXITER` | Integer | Maximum number of CC iterations | `1000` | No |
| `TABLKSIZE` | Integer | TiledArray 1-D block size, controls how TiledArray size of each block | `32` | No |
| `NEVARIATION` | Integer | The difference in the number of electrons between CC and SCF calculation. This enables running CC using the SCF orbital but with a different number of electrons, e.g. using Na<sup>+</sup> cation orbitals for Na atom with `NEVARIATION=1`. | `0` | No |


### The `TYPE` Keyword

ChronusQ currently only supports coupled cluster singles and doubles (`CCSD`).

## Examples

### GHF CCSD

```
[QM]
Reference = GHF
Job = CC

[CC]
Type = CCSD
```

### X2C CCSD

```
[QM]
Reference = X2CHF
Job = CC

[CC]
Type = CCSD
```

## Citations

[^1]: "TiledArray: A general-purpose scalable block-sparse tensor framework", Justus A. Calvin and Edward F. Valeev, https://github.com/valeevgroup/tiledarray