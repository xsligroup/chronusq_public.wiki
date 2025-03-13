## Table of contents
 
- [Details](#details)
- [Compilation notes](#compilation-notes)
- [Keywords summary](#keywords-summary)
  - [The `TYPE` Keyword](#the-type-keyword)
- [Keywords to control iteration behaviors](#keywords-to-control-iteration-behaviors)
  - [The `ETOL`, `TTOL`, and `MAXITER` keywords](#the-etol-ttol-and-maxiter-keywords)
  - [The `USEDIIS` and `NDIIS` keywords](#the-usediis-and-ndiis-keywords)
  - [The `DENOMSHIFT` keyword](#the-denomshift-keyword)
  - [The `CCSDINIT` keyword](#the-ccsdinit-keyword)
- [Keywords to control non-iterative triples energy corrections](#keywords-to-control-non-iterative-triples-energy-corrections)
  - [Available triples corrections: `PERTT3` and `CRCC`](#available-triples-corrections-pertt3-and-crcc)
  - [The `LOOPABC` keyword](#the-loopabc-keyword)
  - [The `TRIPLESMPI` keyword](#the-triplesmpi-keyword)
  - [The `TRIPLESBEGIN` and `TRIPLESEND` keywords](#the-triplesbegin-and-triplesend-keywords)
- [Keywords for miscellaneous and fine-tuning purposes](#keywords-for-miscellaneous-and-fine-tuning-purposes)
  - [The `TABLKSIZE` keyword](#the-tablksize-keyword)
  - [The `NEVARIATION` and `REBUILDFOCK` keywords](#the-nevariation-and-rebuildfock-keywords)
  - [The `FROZENOCCUPIED` and `FROZENVIRTUAL` keywords](#the-frozenoccupied-and-frozenvirtual-keywords)
  - [The `RESTART` and `SAVE` keywords](#the-restart-and-save-keywords)
  - [The `SKIPSCF` and `SKIPCC` keywords](#the-skipscf-and-skipcc-keywords)
- [Examples](#examples)
  - [GHF CCSD](#ghf-ccsd)
  - [X2C CCSDT](#x2c-ccsdt)
  - [X2C DF-CCSD](#x2c-df-ccsd)
  - [GHF CCSD(T) and CR-CC(2,3) with distributed loop, with 4 lowest orbital frozen](#ghf-ccsdt-and-cr-cc23-with-distributed-loop-with-4-lowest-orbital-frozen)
  - [X2C CCSD for Na starting with Na<sup>+</sup> orbitals](#x2c-ccsd-for-na-starting-with-nasupsup-orbitals)

- [Citations](#citations)


## Details

The `CC` section handles parameters for coupled-cluster (CC) calculations. This is a required section for coupled cluster jobs. Currently, only two-component wave functions (GHF/X2CHF) are implemented.

To run a GHF/X2C-CC calculation, `Job = CC` must be specified in the `[QM]` section.

Excited states are available through the equation-of-motion (EOM) formalism. Please check the corresponding page for the list of EOMCC keywords and capabilities.

## Compilation notes

To use CC code, ChronusQ must be compiled with TiledArray.[^1] Currently, only the GCC compiler with MPICH and OpenMPI is tested. There is a known issue trying to use the Intel compilers. If you have all the prerequisites, the following commands show how to compile ChronusQ with TiledArray. 

```
git clone https://github.com/xsligroup/chronusq_public.git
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

## Keywords summary

| Keyword          | Type                   | Description                                                                                                                                                                                                                                  | Default                                                           | Required? |
|------------------|------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------|-----------|
| `TYPE`           | String                 | A specific coupled-cluster method                                                                                                                                                                                                            | `CCSD`                                                            | Yes       |
| `USEDIIS`        | Bool                   | Use DIIS in CC iterations or not                                                                                                                                                                                                             | `TRUE`                                                            | No        |
| `NDIIS`          | Integer                | Number of DIIS vectors kept                                                                                                                                                                                                                  | `8`                                                               | No        |
| `ETOL`           | Double precision float | Criterion of energy convergence in CC iterations                                                                                                                                                                                             | $`10^{-8}`$                                                       | No        |
| `TTOL`           | Double precision float | Criterion of amplitude convergence in CC iterations                                                                                                                                                                                          | $`10^{-6}`$                                                       | No        |
| `MAXITER`        | Integer                | Maximum number of CC iterations                                                                                                                                                                                                              | `1000`                                                            | No        |
| `TABLKSIZE`      | Integer                | TiledArray 1-D block size, controls how TiledArray size of each block                                                                                                                                                                        | `32`                                                              | No        |
| `NEVARIATION`    | Integer                | The difference in the number of electrons between CC and SCF calculation. | `0`                                                               | No        |
| `DENOMSHIFT`     | Double precision float | Denominator shift for CC Tn update steps, in case of small orbital energy differences                                                                                                                                                        | `0.0`                                                             | No        |
| `PERTT3`         | Bool                   | The CCSD(T) triples correction on top of CCSD                                                                                                                                                                                                | `FALSE`                                                           | No        |
| `CRCC`           | Bool                   | The CR-CC(2,3) triples correction on top of CCSD. Variants C and D are not orbital invariant, so use with caution                                                                                                                            | `FALSE`                                                           | No        |
| `TRIPLESMPI`     | Bool                   | Distribute triples correction loop over multiple MPI ranks                                                                                                                                                                                   | `FALSE`                                                           | No        |
| `TRIPLESBEGIN`   | Integer                | Specify starting TileRange index for triples correction loop (advanced)                                                                                                                                                                      | `0`                                                               | No        |
| `TRIPLESEND`     | Integer                | Specify ending TileRange index for triples correction loop (advanced)                                                                                                                                                                        | `0`; automatically set in CCSD(T)/CR-CC(2,3) run unless specified | No        |
| `LOOPABC`        | Bool                   | Flag to loop over virtual (abc) or occupied (ijk) indices in triples correction                                                                                                                                                              | `TRUE`                                                            | No        |
| `CCSDINIT`       | Bool                   | Perform CCSD and use converged $T_1$ and $T_2$ amplitude to start CCSDT                                                                                                                                                                      | `FALSE`                                                           | No        |
| `RESTART`        | Bool                   | Read T amplitude stored in a binary file from a previous CC run                                                                                                                                                                              | `FALSE` except if `SKIPCC = TRUE`                                 | No        |
| `SAVE`           | Integer                | Save T amplitude upon convergence                                                                                                                                                                                                            | `FALSE`                                                           | No        |
| `FROZENOCCUPIED` | Integer(s)             | List of frozen occupied *spin* orbitals                                                                                                                                                                                                      | None                                                              | No        |
| `FROZENVIRTUAL`  | Integer(s)             | List of frozen virtual *spin* orbitals                                                                                                                                                                                                       | None                                                              | No        |
| `REBUILDFOCK`    | Bool                   | Flag to rebuild the Fock matrix from one- and two-electron integrals and (converged) MO coefficients. Should not be used with mmfX2C because it will result in the wrong Fock matrix.                                                        | `FALSE`; automatically set to `TRUE` if `NEVARIATION != 0`        | No        |
| `SKIPSCF`        | Bool                   | Flag to skip SCF calculation. ChronusQ will read the necessary information from binary file (has to be a different one from the current run).                                                                                                | `FALSE`                                                           | No        |
| `SKIPCC`         | Bool                   | Flag to skip CC calculation.                                                                                                                                                                                                                 | `FALSE`                                                           | No        |


### The `TYPE` Keyword

ChronusQ currently only supports the following types:
* CCSD (`CCSD`)
* CCSD with optimized algorithm for using RI integrals (`DFCCSD`); further optimization in progress
* CCSDT (`CCSDT`)

## Keywords to control iteration behaviors

### The `ETOL`, `TTOL`, and `MAXITER` keywords

The convergence are checked through these keywords:
* `ETOL`: absolute difference of correlation energies obtained in the current and previous iteration
* `TTOL`: the 2-norm of the difference between T amplitudes obtained in the current and previous iteration
* `MAXITER`: the maximum number of iterations

### The `USEDIIS` and `NDIIS` keywords

The direct inversion of iterative subspace (DIIS) procedure can be turned on and off by toggling the `USEDIIS` keyword. The user may need to play around with this, in conjunction with the number of T amplitudes stored for DIIS (`NDIIS`), to help converge difficult calculations.

### The `DENOMSHIFT` keyword

Setting `DENOMSHIFT` to a number greater than 0.0 Eh (0.5 Eh is a reasonable first guess) will help avoid numerical instability, which typically occurs when the HOMO-LUMO gap is very small. Warning: if `DENOMSHIFT` is not 0.0, then the energy at the first iteration is not equal to that of MBPT2.

### The `CCSDINIT` keyword

For a CCSDT run, the `CCSDINIT` keyword may help convergence by first running a CCSD calculation (skipping T3 updates) and using it as an initial guess for the actual CCSDT calculation.

## Keywords to control non-iterative triples energy corrections

### Available triples corrections: `PERTT3` and `CRCC`

ChronusQ can run two types triples correction on top of CCSD:
* CCSD(T) (`PERTT3 = TRUE`)
* CR-CC(2,3) (A-D variants) (`CRCC = TRUE`)

Both methods can be run at the same time. As of the time of this page being written, `PERTT3` is only available for `TYPE = CCSD`, while `CRCC` is available for both `CCSD` and `DFCCSD`.

### The `LOOPABC` keyword

By setting the keyword `LOOPABC` to true or false, the triples correction algorithm will loop over virtual (abc) and occupied (ijk) tiles, respectively. Assuming a usual run where $n_{occ} < $n_{vir}$, then

* `LOOPABC = TRUE`: ChronusQ will loop over a>=b>=c, constructing $block^{3} o^{3}$ objects in each step.
* `LOOPABC = FALSE`: ChronusQ will loop over i>=j>=k, constructing $block^{3} v^{3}$ objects in each step.

### The `TRIPLESMPI` keyword

The triples correction loop can be distributed over multiple MPI ranks. To toggle this on, set `TRIPLESMPI = ON`.

### The `TRIPLESBEGIN` and `TRIPLESEND` keywords

The user may want to consider splitting a very big triples correction loops into multiple runs and manually add the resulting energies. In order to do this, the `TRIPLESBEGIN` and `TRIPLESEND` keywords can be specified to partition the outermost loop beginning and ending as `[TRIPLESBEGIN, TRIPLESEND)`. Note that the indices in the loop refer to the **tile ranges** (`= <no. occupied or virtual spin orbitals> // TABLKSIZE`), not spin orbital indices. For example, consider the following run that tries to cut a big run into three almost even runs.
```
# nocc = 78  --> 8 occupied blocks
# nvir = 256 --> 26 virtual blocks
# total loop step (abc): 26*27*28/6 = 3276

# input 1
...
[CC]
Type = CCSD
TABLKSIZE = 10
CRCC = True
LoopABC = True
TriplesBegin = 0
TriplesEnd = 18 # 1140 steps
...

# input 2
...
[CC]
Type = CCSD
TABLKSIZE = 10
CRCC = True
LoopABC = True
TriplesBegin = 18
TriplesEnd = 23 # 1160 steps
...

# input 3
...
[CC]
Type = CCSD
TABLKSIZE = 10
CRCC = True
LoopABC = True
TriplesBegin = 23
TriplesEnd = 27 # 976 steps
...
```

## Keywords for miscellaneous and fine-tuning purposes

### The `TABLKSIZE` keyword

The TiledArray tensor algebra framework uses tiling to chunk a big tensor into *distributed* tiles. The size of the tile in each dimension is controlled by the `TABLKSIZE` keyword.

Note that when running actual calculation, the size of a single tile **must** fit within the `$MAD_BUFFER_SIZE` environmental variable for efficient (and, likely, least buggy) communication protocol. For example, consider the following calculation setups:
```
# in shell
export MAD_SEND_BUFFERS=64
export MAD_RECV_BUFFERS=64
export MAD_BUFFER_SIZE=20MB
# total buffers: 2 x 64 x 20 MB = 2560 MB = 2.5 GB

# running CCSDT calculation, largest object is T3 (a 6-index object)

# input 1
...
[CC]
TABlkSize = 10
...

# input 2
...
[CC]
TABlkSize = 20
...
```
In input 1 above, each (double complex) T3 tile has the size of $16 \times 10^{6} = 16,000,000$ bytes or 16 MB, which fits within one MADNESS communication buffer. In input 2, however, each T3 tile has the size of $16 \times 20^{6} = 1,024,000,000$ bytes or ~1 GB, which means that the buffer has to be increased or the tile size need to be adjusted. See the "Communication Buffers" at [MPQC's documentation](https://valeevgroup.github.io/mpqc-docs/v4-private/mpqcrunning.html) for more details.

### The `NEVARIATION` and `REBUILDFOCK` keywords

When computing open-shell systems, it may be beneficial to start from the orbitals obtained for a closed-shell reference and adjust the number of the electrons accordingly. The `NEVARIATION` keyword does this by adding or removing the appropriate number of electrons, which toggles the `REBUILDFOCK` on as well to redefine the Fock matrix for the new number of electrons. For example:
* Use Na<sup>+</sup> cation orbitals for Na atom with `NEVARIATION = 1`
* Run OH radical using the OH<sup>-</sup> anion orbitals with `NEVARIATION = -1`.

**WARNING!** `REBUILDFOCK` should not be used with the `X2CTYPE = FOCK` keyword under `[QM]`, because the Fock matrix will be wrong.

### The `FROZENOCCUPIED` and `FROZENVIRTUAL` keywords

The user can set frozen occupied and virtual **spin orbitals** as a list of integers. This can be used for, e.g., correlating a specific set of orbitals in the sub-valence region

### The `RESTART` and `SAVE` keywords

The T amplitudes of a converged CC calculation can be written to and read from the binary file using the `SAVE` and `RESTART` keywords, respectively.

### The `SKIPSCF` and `SKIPCC` keywords

The `SKIPSCF` keyword will cause ChronusQ to read the required integrals and MO coefficients from the binary file. This ensures that there is no orbital rotation or sign change due to the SCF iterations.

The `SKIPCC` keyword will cause ChronusQ to assume a converged CC (and prior SCF) calculation, and continue to the post-CC calculations such as noniterative corrections or EOMCC excited state run.

## Examples

The `tests/coupledcluster` directory contains an extensive test suite with many CC and EOMCC examples, and the user is encouraged to check it out.

### GHF CCSD

```
[QM]
Reference = GHF
Job = CC

[CC]
Type = CCSD
```

### X2C CCSDT

```
[QM]
Reference = X2CHF
Job = CC

[CC]
Type = CCSDT
```

### X2C DF-CCSD

```
[QM]
Reference = X2CHF
Job = CC

[INTS]
RI = Cholesky

[CC]
Type = DFCCSD
```

### GHF CCSD(T) and CR-CC(2,3) with distributed loop, with 4 lowest orbital frozen

```
[QM]
Reference = GHF
Job = CC

[CC]
Type = CCSD
PertT3 = True
CRCC = True
TriplesMPI = True
FrozenOccupied = 1-4
```

### X2C CCSD for Na starting with Na<sup>+</sup> orbitals

```
[MOLECULE]
Charge = 1
Mult = 1
Geom:
 Na  0.0  0.0  0.0 

[QM]
Reference = X2CHF
Job = CC

[CC]
Type = CCSD
NEVariation = 1
```

## Citations

[^1]: "TiledArray: A general-purpose scalable block-sparse tensor framework", Justus A. Calvin and Edward F. Valeev, https://github.com/valeevgroup/tiledarray
