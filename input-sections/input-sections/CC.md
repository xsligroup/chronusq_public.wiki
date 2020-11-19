## Table of contents

[[_TOC_]]

## Details

The `CC` section handles parameters for GHF/X2C-CCSD calculations. To use CC code, Chronusq must be compiled with TiledArray[1]. Currently, only gcc compiler with mpi was tested. Suppose you have gcc-compiled libint2 at ~/libint2 and all the prerequisites, the following commands show how to compile CQ with TiledArray.

```
git clone https://urania.chem.washington.edu/chronusq/chronusq_public.git
mkdir chronusq_public/build && cd chronusq_public/build
cmake \
      -DCMAKE_CXX_FLAGS="-O3"\
      -DCQ_ENABLE_MPI=ON\
      -DCQ_SCALAPACK_LIBRARIES="$SCALAPACK_LIBRARY_DIR/libscalapack.a"\
      -DCQ_ENABLE_TA=ON\
      -DCMAKE_CXX_COMPILER=mpicxx\
      -DCMAKE_C_COMPILER=mpicc\
      -DCMAKE_Fortran_COMPILER=mpif90\
      -DCMAKE_BUILD_TYPE=Release\
      -DLibint2_ROOT=~/libint2\
      ..
make -j 12
```

To run tests:

```
make test
```
To run a GHF/X2C-CCSD calculation, "job = CC" must be specified in the [QM] section and "ALG = INCORE" must be set in the [INTS] section.

## Keywords

| Keyword | Type | Description | Default |Required? |
| ------- | ---- | ----------- | ------- |--------- |
| `TYPE` | String | A specific Coupled-cluster method | `CCSD` | Yes |
| `USEDIIS` | Bool | Use DIIS in CC iterations or not | `TRUE` | No |
| `NDIIS` | Integer | Number of DIIS vectors kept | $8$ | No |
| `ETOL` | Double precision float | Criterion of energy convergence in CC iterations | $`10^{-8}`$ | No |
| `TTOL` | Double precision float | Criterion of amplitude convergence in CC iterations | $`10^{-6}`$ | No |
| `MAXITER` | Integer | Maximum number of CC iterations | `1000` | No |
| `NTHREADS` | Integer | Total number of threads used in CC iterations | `4` | No |


### The `TYPE` Keyword

ChronusQ currently only supports Coupled-cluster of singles and doubles(CCSD):

### The `NTHREADS` Keyword
NTHREADS is the total number of threads used by MADNESS[2], MADNESS runtime will use NTHREADS-1 threads. 

## Example

### GHF_CCSD

```
[QM]
reference = GHF
job = CC

[CC]
TYPE = CCSD
NTHREADS = 24

[BASIS]
basis = sto-3g

[SCF]
INCFOCK = off

[INTS]
ALG = INCORE
```

### X2C_CCSD

```
[QM]
reference = X2CHF
job = CC

[CC]
TYPE = CCSD
NTHREADS = 24

[BASIS]
basis = sto-3g

[SCF]
INCFOCK = off

[INTS]
ALG = INCORE
```

## Citations

[1] "TiledArray: A general-purpose scalable block-sparse tensor framework", Justus A. Calvin and Edward F. Valeev, https://github.com/valeevgroup/tiledarray .

[2] Multiresolution Adaptive Numerical Environment for Scientific Simulation, https://github.com/m-a-d-n-e-s-s/madness