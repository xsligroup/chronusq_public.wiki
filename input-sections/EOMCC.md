## Table of contents

- [Details](#details)
- [Keywords summary](#keywords-summary)
  - [The `EOMTYPE` Keyword](#the-eomtype-keyword)
- [Keywords to control diagonalization procedure](#keywords-to-control-diagonalization-procedure)
  - [The `HBARTYPE` and `DIAGMETHOD` keywords](#the-hbartype-and-diagmethod-keywords)
  - [The `NROOTS` keyword](#the-nroots-keyword)
- [Keywords to control Davidson-Liu iterations](#keywords-to-control-davidson-liu-iterations)
  - [The `DAVIDSONMAXMACROITER` and `DAVIDSONMAXMICROITER` keywords](#the-davidsonmaxmacroiter-and-davidsonmaxmicroiter-keywords)
  - [The `DAVIDSONCHECKRESIDUAL`, `DAVIDSONCHECKEVEC`, and `DAVIDSONCHECKEVAL` keywords](#the-davidsoncheckresidual-davidsoncheckevec-and-davidsoncheckeval-keywords)
  - [The `DAVIDSONRESIDUALCONV`, `DAVIDSONEVECCONV`, and `DAVIDSONEVALCONV` keywords](#the-davidsonresidualconv-davidsonevecconv-and-davidsonevalconv-keywords)
  - [The `DAVIDSONGUESSMULTIPLIER`, `DAVIDSONWHENSC`, and `DAVIDSONSUBSPACEMULTIPLIER` keywords](#the-davidsonguessmultiplier-davidsonwhensc-and-davidsonsubspacemultiplier-keywords)
  - [The `DAVIDSONPRECONDSMALL` keyword](#the-davidsonprecondsmall-keyword)
  - [The `DAVIDSONCONVONGRAMSCHMIDT`, `GRAMSCHMIDTREPEAT`, and `GRAMSCHMIDTEPS` keywords](#the-davidsonconvongramschmidt-gramschmidtrepeat-and-gramschmidteps-keywords)
  - [The `DAVIDSONBIORTHO` and `OSCILLATORSTRENGTH` keywords](#the-davidsonbiortho-and-oscillatorstrength-keywords)
- [Keywords for advanced EOM capabilities](#keywords-for-advanced-eom-capabilities)
  - [The `CCSGUESS` keyword](#the-ccsguess-keyword)
  - [The `SAVEHAMILTONIAN` keyword](#the-savehamiltonian-keyword)
  - [The `RESTARTR`, `RESTARTL`, and `SKIPR` keywords](#the-restartr-restartl-and-skipr-keywords)
- [Examples](#examples)
  - [GHF EOMCCSD](#ghf-eomccsd)
  - [X2C EOMCCSD](#x2c-eomccsd)
- [Citations](#citations)


## Details

The `EOMCC` section handles parameters for equation-of-motion (EOM) coupled-cluster (CC) calculations. This is a required section for EOMCC jobs. Currently, only two-component wavefunctions (GHF/X2CHF) with the singles and doubles approximation are implemented.

To run an EOMCC job, `Job = EOMCC` must be specified in the `[QM]` section. Many of the keywords detailed below pertain to the Davidson-Liu diagonalization procedure, so other ChronusQ functionalities may have similar keywords in other sections 

## Keywords summary

| Keyword                      | Type                        | Description                                                                                            | Default    | Required? |
|------------------------------|-----------------------------|--------------------------------------------------------------------------------------------------------|------------|-----------|
| `EOMTYPE`                    | String                      | Type of EOMCC to run                                                                                   | `EE`       | Yes       |
| `NROOTS`                     | Integer or multiline string | Number of excited states to run. If using energy-specific Davidson, also specify lower threshold       | `1`        | No        |
| `HBARTYPE`                   | String                      | Full matrix (explicit), iterative diagonalization (implicit), or both (debug)                          | `IMPLICIT` | No        |
| `DIAGMETHOD`                 | String                      | Full diagonalization (full), Davidson-Liu (Davidson), or                                               | `DAVIDSON` | No        |
| `CVSCORE`                    | Integer(s)                  | A list of CVS core orbitals                                                                            | None       | No        |
| `IPLEVEL`                    | Integer                     | Set level of theory for IP-EOMCC (2h-1p or 3h-2p) and DIP-EOMCC (3h-1p or 4h-2p)                       | `2`        | No        |
| `DAVIDSONWHENSC`             | Double precision float      | Iteration at which to scale back the number of vectors added                                           | `1`        | No        |
| `DAVIDSONMAXMACROITER`       | Integer                     | Maximum number of Davidson macro iterations (subspace collapse)                                        | `20`       | No        |
| `DAVIDSONMAXMICROITER`       | Integer                     | Maximum number of Davidson micro iterations (subspace growth) per macro iteration                      | `128`      | No        |
| `DAVIDSONCHECKRESIDUAL`      | Bool                        | Toggle checking of residual convergence                                                                | `TRUE`     | No        |
| `DAVIDSONCHECKEVEC`          | Bool                        | Toggle checking of energy $\times$ vector convergence                                                  | `FALSE`    | No        |
| `DAVIDSONCHECKEVAL`          | Bool                        | Toggle checking of eigenvalue convergence                                                              | `TRUE`     | No        |
| `DAVIDSONRESIDUALCONV`       | Double precision float      | Threshold for residual convergence                                                                     | `1e-5`     | No        |
| `DAVIDSONEVECCONV`           | Double precision float      | Threshold for energy $\times$ vector convergence                                                       | `1e-6`     | No        |
| `DAVIDSONEVALCONV`           | Double precision float      | Threshold for eigenvalue convergence                                                                   | `1e-7`     | No        |
| `DAVIDSONSUBSPACEMULTIPLIER` | Integer                     | Maximum number of vector before subspace collapse is triggered                                         | `8`        | No        |
| `DAVIDSONGUESSMULTIPLIER`    | Integer                     | How many vectors are added for the initial guess                                                       | `3`        | No        |
| `DAVIDSONPRECONDSMALL`       | Double precision float      | Definition of small preconditioner denominator to prevent numerical instability                        | `1e-12`    | No        |
| `DAVIDSONCONVONGRAMSCHMIDT`  | Bool                        | Toggle convergence on Gram-Schmidt if no more linearly independent vector can be added to the subspace | `TRUE`     | No        |
| `GRAMSCHMIDTREPEAT`          | Integer                     | Gram-Schmidt procedure is repeated by `GRAMSCHMIDTREPEAT`+1 times                                      | `1`        | No        |
| `GRAMSCHMIDTEPS`             | Double precision float      | Threshold for "zero" inner product in Gram-Schmidt orthogonalization to avoid numerical instability    | `1e-12`    | No        |
| `DAVIDSONBIORTHO`            | Bool                        | Toggle biorthonormalization of L and R vectors                                                         | `TRUE`     | No        |
| `OSCILLATORSTRENGTH`         | Bool                        | Toggle computation of oscillator strength, only available for EOM-CCSD for now                         | `FALSE`    | No        |
| `CCSGUESS`                   | Bool                        | Toggle guess using the CCS Hamiltonian (EOM-CCSD and DIP-EOM only)                                     | `FALSE`    | No        |
| `SAVEHAMILTONIAN`            | Bool                        | Toggle saving of Hamiltonian, if constructed                                                           | `FALSE`    | No        |
| `RESTARTR`                   | Bool                        | Toggle restart for right Davidson, R amplitudes read from binary file                                  | `FALSE`    | No        |
| `RESTARTL`                   | Bool                        | Toggle restart for left Davidson, L amplitudes read from binary file                                   | `FALSE`    | No        |
| `SKIPR`                      | Bool                        | Toggle skip of right Davidson                                                                          | `FALSE`    | No        |


### The `EOMTYPE` Keyword

Currently, ChronusQ can run the following EOMCC methodologies by setting the correct combinations of `TYPE` in `[CC]` and `EOMTYPE` in `[EOMCC]`

| Method           | `[CC]`/`TYPE`      | `EOMTYPE` | Other relevant keyword              | T expansion  | R/L expansion       |
|------------------|--------------------|-----------|-------------------------------------|--------------|---------------------|
| EOMCCSD          | `CCSD` or `DFCCSD` | `EE`      | N/A                                 | T1 + T2      | R0 + R1 + R2        |
| CVS-EOMCCSD*     | `CCSD` or `DFCCSD` | `EE`      | `CVSCORE = ` (set of core orbitals) | T1 + T2      | R0 + R1 + R2        |
| IP-EOMCCSD       | `CCSD` or `DFCCSD` | `IP`      | `IPLEVEL = 2`                       | T1 + T2      | R1h + R2h1p         |
| IP-EOMCCSD(3h2p) | `CCSD` or `DFCCSD` | `IP`      | `IPLEVEL = 3`                       | T1 + T2      | R1h + R2h1p + R3h2p |
| IP-EOMCCSDT      | `CCSDT`            | `IP`      | `IPLEVEL = 3`                       | T1 + T2 + T3 | R1h + R2h1p + R3h2p |
| EA-EOMCCSD       | `CCSD` or `DFCCSD` | `EA`      | N/A                                 | T1 + T2      | R1p + R1h2p         |
| DIP-EOMCCSD      | `CCSD` or `DFCCSD` | `DIP`     | `IPLEVEL = 3`                       | T1 + T2      | R2h + R3h1p         |
| DIP-EOMCCSDT     | `CCSDT`            | `DIP`     | `IPLEVEL = 4`                       | T1 + T2 + T3 | R2h + R3h1p + R4h2p |

\* For CVS-EOMCCSD, the amplitudes take the form $R_{1} = R_{a}^{I}$ and $R_{2} = R_{ab}^{IJ}$, where capital letters indicate core orbitals and small letters span the entire occupied/virtual spaces. 

## Keywords to control diagonalization procedure

### The `HBARTYPE` and `DIAGMETHOD` keywords

The default EOM solver is the multi-root Davidson-Liu diagonalization, invoked by the combination of `HBARTYPE = IMPLICIT` and `DIAGMETHOD = DAVIDSON`.

For test purposes, an EOMCCSD run can request full $\bar{H}$ diagonalization using the keywords `HBARTYPE = EXPLICIT` and `DIAGMETHOD = FULL`. Using `HBARTYPE = DEBUG` will call both the full matrix diagonalization and Davidson-Liu iterative solver.

### The `NROOTS` keyword

The `NROOTS` keyword can be invoked as an integer to simply request $N$ states to be computed. Because all CC/EOMCC calculations are done using the spin orbital basis, the user should account for degenerate roots (2 for doublet states, 3 for triplet states, etc.).

The user than also run energy-specific Davidson to skip several (or many) excited states below a certain threshold. The `NROOTS` keyword should be treated as a multiline string input as follows:
```
[EOMCC]
HbarType = Implicit
DiagMethod = Davidson
NRoots:
 0.5 5 
```
This input example requests 5 excited states with excitation energies >= 0.5 Eh.

## Keywords to control Davidson-Liu iterations

### The `DAVIDSONMAXMACROITER` and `DAVIDSONMAXMICROITER` keywords

`DAVIDSONMAXMACROITER` controls how many macro iterations ("subspace collapse") is allowed.

`DAVIDSONMAXMICROITER` controls how many micro iterations ("subspace growth") is allowed within a single macro iteration.

### The `DAVIDSONCHECKRESIDUAL`, `DAVIDSONCHECKEVEC`, and `DAVIDSONCHECKEVAL` keywords

The `DAVIDSONCHECKxxx` keywords are for checking the Davidson residual vectors (`xxx=RESIDUAL`),
difference between sigma vector and eigenvalue times eigenvector (`xxx=EVEC`),
and eigenvalue between different iterations (`xxx=EVAL`). By default, ChronusQ checks `RESIDUAL` and `EVAL`.

If all three keywords are set to inactive, then the procedure assumes convergence in the very first iteration.
This feature can be used for restart and debugging purposes.

### The `DAVIDSONRESIDUALCONV`, `DAVIDSONEVECCONV`, and `DAVIDSONEVALCONV` keywords

These keywords set the convergence tolerance for the residual, sigma vector vs eigenvalue times eigenvector, and eigenvalues.

### The `DAVIDSONGUESSMULTIPLIER`, `DAVIDSONWHENSC`, and `DAVIDSONSUBSPACEMULTIPLIER` keywords

The `DAVIDSONSUBSPACEMULTIPLIER` keyword set the maximum subspace dimension as `NROOTS` $\times$ `DAVIDSONSUBSPACEMULTIPLIER`.

The `DAVIDSONGUESSMULTIPLIER` keyword makes the each of the first `DAVIDSONWHENSC` iterations to add
`DAVIDSONGUESSMULTIPLIER` times `NROOTS` vector to the subspace,  for faster initial probing of the Hilbert space.
Afterwards, the subspace grows by `NROOTS` in each micro iteration until the subspace hits the maximum allowed dimension.
At this point, the subspace is collapsed (i.e., a single **macro** iteration) to `NROOTS` vector, with the EOM vectors
from the last micro iteration as the new subspace projectors.

### The `DAVIDSONPRECONDSMALL` keyword

The Davidson algorithm can be accelerated using preconditioner, which biases the vectors toward eigenvalues that are close
to the diagonals of the $\bar{H}$ matrix. The preconditioner comes with an energy difference in the denominator, which can
get too close to zero and introduce numerical instability. The `DAVIDSONPRECONDSMALL` keyword zeroes the contribution of
such vectors.

### The `DAVIDSONCONVONGRAMSCHMIDT`, `GRAMSCHMIDTREPEAT`, and `GRAMSCHMIDTEPS` keywords

Throughout the Davidson iterations, one has to ensure that the trial vectors are orthogonal and ChronusQ uses Gram-Schmidt
for this purpose. If the convergence thresholds above are set to be very (extremely) tight, there is a possibility that
there are no more trial vectors to be added, which can be identified during the Gram-Schmidt protocol. The `DAVIDSONCONVONGRAMSCHMIDT`
keyword triggers convergence in the event that there is no more linearly independent vector that can be added to the subspace.

The `GRAMSCHMIDTREPEAT` keyword toggle the repeat of the Gram-Schmidt procedure to ensure numerically sound trial vectors.

The `GRAMSCHMIDTEPS` keyword defines "small" denominators during the Gram-Schmidt procedure to ensure numerical stability.

### The `DAVIDSONBIORTHO` and `OSCILLATORSTRENGTH` keywords

Due to the non-Hermiticity of the CC $\bar{H}$, the left-hand and right-hand eigenvectors are not complex conjugate of each other.
Thus, computing properties other than energies require the computation of left-hand EOM eigenvectors as well. The `OSCILLATORSTRENGTH`
keyword automatically triggers for the left-hand EOM eigenvectors to be computed, followed by oscillator strength calculations
for each state relative to the ground CC state. Currently, this is implemented only for EOMCCSD and CVS-EOMCCSD.

The left- and right-hand EOM eigenvectors are not orthonormal, but they are *biorthonormal*. The `DAVIDSONBIORTHO` keyword
triggers the biorthonormalization using the LU procedure, and is toggled on by default if `OSCILLATORSTRENGTH = TRUE`.

## Keywords for advanced EOM capabilities 

### The `CCSGUESS` keyword

This keyword allows one to diagonalize a CCS Hamiltonian and use the resulting vectors for the initial guess in the Davidson-Liu
procedure.

| Method        | CCS Hamiltonian block |
|---------------|-----------------------|
| (CVS-)EOMCCSD | Singles               |
| DIP-EOMCCSD   | 2-hole                |

### The `SAVEHAMILTONIAN` keyword

If the full Hamiltonian matrix is built using the `HBARTYPE = EXPLICIT` and `DIAGMETHOD = FULL` combination,
this keyword saves the resulting matrix to the binary file.    

### The `RESTARTR`, `RESTARTL`, and `SKIPR` keywords

In order to save the user from headaches during a large production run, ChronusQ automatically saves the R and L vectors
to the binary file at the end of each Davidson *macro* iteration. Subsequent saves overwrite the previously saved vectors.

The `RESTARTR` and `RESTARTL` keywords triggers the restart of right- and left-hand Davidson-Liu solver. The R and L vectors
are read from the binary file, and the onus is on the user to check if converged vectors are used.

The `SKIPR` keyword is useful if a user already has access to converged right-hand Davidson calculations and wish to compute,
e.g., oscillator strength afterwards, or restart left-hand Davidson without going through the right-hand procedure first.

## Examples

The `tests/coupledcluster` directory contains an extensive test suite with many CC and EOMCC examples, and the user is encouraged to check it out.

### GHF EOMCCSD

```
[QM]
Reference = GHF
Job = EOMCC

[CC]
Type = CCSD

[EOMCC]
HbarType = Implicit
DiagMethod = Davidson
NRoots = 8
```

### X2C EOMCCSD

```
[QM]
Reference = X2CHF
Job = EOMCC

[CC]
Type = CCSD

[EOMCC]
HbarType = Implicit
DiagMethod = Davidson
NRoots = 8
```

## Citations

[^1]: "TiledArray: A general-purpose scalable block-sparse tensor framework", Justus A. Calvin and Edward F. Valeev, https://github.com/valeevgroup/tiledarray