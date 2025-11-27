# Chronus Quantum Free-Format Parser
Last updated on: Nov-26-2025

---

## 1. Introduction

Enable CQ to read reformatted input lines for improved precision and user experience. All you need is just one keyword line.
Now you can use just one single tag `cq` to specify the job type.

---

## 2. Reference and Basis Set.

### 2.1 Quick Start

Here is an example of a self-consistent field (SCF) job with a restricted Hartree-Fock (RHF) reference. The minimum input is `cq = hf`. Here is an input example:

```
#Example input RHF SCF job
cq= hf
charge = 0
mult = 1
geom:
  H   0.  0.  0.
  H   0.  0.  .75
```
In the CQ output file, you will see the original input and the parsed input (with the default basis set is STO-3G):
```
Input File:
===========================================
#Example input RHF SCF job
cq= hf
charge = 0
mult = 1
geom:
  H   0.  0.  0.
  H   0.  0.  .75
===========================================
....
....
....
Parsed Input File:
===========================================
BASIS:
    BASIS: STO-3G
MOLECULE:
    CHARGE: 0
    GEOM:
  H   0.  0.  0.
  H   0.  0.  .75
    MULT: 1
QM:
    JOB: SCF
    REFERENCE: HF

===========================================
```

### 2.2 Specify DFT Functionals and Basis Sets

You can also specify other DFT functionals basis sets. Chronus Quantum supported functionals can be found in CQ wiki at [DFT-Functionals](https://github.com/xsligroup/chronusq_public/wiki/qm#dft-functionals). The built-in basis sets are listed in [List of Built-in Basis Sets](https://github.com/xsligroup/chronusq_public/wiki/basis-and-dfbasis#list-of-built-in-basis-sets). Here is an example:

```
#Example input RB3LYP SCF job
cq= b3lyp 6-31G(D)
charge = 0
mult = 1
geom:
  H   0.  0.  0.
  H   0.  0.  .75
```
The parsed input is:
```
Parsed Input File:
=============================
BASIS:
    BASIS: 6-31G(D)
DFTINT:
    GAUXC: TRUE
    INHOUSE: FALSE
MOLECULE:
    CHARGE: 0
    GEOM:
  H   0.  0.  0.
  H   0.  0.  .75
    MULT: 1
QM:
    JOB: SCF
    REFERENCE: B3LYP

=============================
```

### 2.3 X2C Transformation

X2C Hamiltonian is also available. Combine the X2C keyword with HF or DFT functionals to activate X2C. Here is an example of the default standard core-Hamiltonian X2C transformation reference (`cq = x2c-hf`). You can also explicitly specify them sas: `cq = oneelectron-x2c-hf` or `cq = onee-x2c-hf` or `cq = 1e-x2c-hf`. All three inputs are equivalent.
```
#Example input RHF SCF job
cq = x2c-hf
charge = 0
mult = 1
geom:
  H   0.  0.  0.
  H   0.  0.  .75
```
The parsed input is printed as:
```
Parsed Input File:
==========================
BASIS:
    BASIS: STO-3G
MOLECULE:
    CHARGE: 0
    GEOM:
  H   0.  0.  0.
  H   0.  0.  .75
    MULT: 1
QM:
    JOB: SCF
    REFERENCE: X2CHF

==========================
```
To use spin free X2C (one-electron X2C, but only include scalar relativistic effect), set `cq = sf-x2c-hf`. The parsed input is:
```
Parsed Input File:
==========================
BASIS:
    BASIS: STO-3G
MOLECULE:
    CHARGE: 0
    GEOM:
  H   0.  0.  0.
  H   0.  0.  .75
    MULT: 1
QM:
    JOB: SCF
    REFERENCE: X2CHF
    X2CTYPE: SPINFREE

==========================
```
X2C-DFT is available by replacing `hf` by DFT functionals. For example: `cq = onee-x2c-b3lyp`.

### 2.4 Others

By default, GAUXC is on if you use Free-Format Parser. The following functional options are invalid for GAUXC: `B3PW91`, `BHANDHLYP`, and `LSDA`.

----

## 3. Self-Consistent Field (SCF)

### 3.1 Options

The `SCF()` section specifies the SCF parameters for the optimization of the reference wave functions set in the previous section. Here is an example that contains all available options in the `SCF()` section.
```
cq= hf scf(maxcycles=12, accuracy=1e-8, cdiis)
charge = 0
mult = 1
geom:
  H   0.  0.  0.
  H   0.  0.  .75
```
The parsed input is:
```
Parsed Input File:
=========================
BASIS:
    BASIS: STO-3G
MOLECULE:
    CHARGE: 0
    GEOM:
  H   0.  0.  0.
  H   0.  0.  .75
    MULT: 1
QM:
    JOB: SCF
    REFERENCE: HF
SCF:
    ACCURACY: 4
    DIISALG: CDIIS
    MAXITER: 12

=========================
```

<br>

Here is details of the options:

| Option      |Type                    | Description                      | Default |
| ----------- | -----------            | -----------                      | ------- |
| maxcycles   | Integer                | Maximum number of SCF iterations.| 128     |
| accuracy    | Double precision float | The convergence tolerance for the change in total energy (in atomic unit) equals `accuracy`. The convergence tolerance for the maximum change in the one particle density matrix is `accuracy`×100. | 1E-8 |
|cdiis | String |Algorithm for direct inversion of the iterative subspace extrapolation (DIIS). Available options are: `CDIIS` and `CEDIIS`.  `None` will turn off DIIS.  | CEDIIS |

<br>

Hints:
- CEDIIS has not been intensively tested. We suggest using CDIIS.

----

## 4. Linear Response Calculations

### 4.1 Options

The `LR()` section handles job parameters for response calculations in ChronusQ. Here is an example that contains all available options in the `LR()` section.
```
cq = hf lr(nroots=3, demin=0.4, accuracy=1e-4, maxiter=500)
charge = 0
mult = 1
geom:
 C    -2.64407179    1.41201414   -0.01843264
 H    -2.28745902    0.40318942   -0.01850823
 H    -2.28739890    1.91645606   -0.89205887
 H    -3.71407179    1.41207131   -0.01840725
 O    -2.16734141    2.08601945    1.14919102
 H    -2.48729306    2.99113322    1.14925884
```
The parsed input is:
```
Parsed Input File:
=================================================
BASIS:
    BASIS: STO-3G
MOLECULE:
    CHARGE: 0
    GEOM:
 C    -2.64407179    1.41201414   -0.01843264
 H    -2.28745902    0.40318942   -0.01850823
 H    -2.28739890    1.91645606   -0.89205887
 H    -3.71407179    1.41207131   -0.01840725
 O    -2.16734141    2.08601945    1.14919102
 H    -2.48729306    2.99113322    1.14925884
    MULT: 1
QM:
    JOB: RESP
    REFERENCE: HF
RESPONSE:
    CONV: 0.0001
    DEMIN: 0.40000000000000002
    DOFULL: FALSE
    FULLMAT: FALSE
    MAXITER: 500
    NROOTS: 3
    TYPE: RESIDUE

=================================================
```

<br>

Options:

| Option      |Type                    | Description                      | Default |
| ----------- | -----------            | -----------                      | ------- |
| nroots      | Integer                |  Number of desired roots for a linear response job. Not valid when doing a full diagonalization.|      |
| accuracy    | Double precision float | The convergence tolerance for the change in excitation energy (in atomic unit) equals `accuracy`.| 1E-8 |
|dEMin | Double precision float | Minimum energy (in a.u.) for a linear response job.  | 0.0 |
|maxiter | Integer | Maximum number of iterations for a linear response job.  | 500 |

<br>

Hints:
- The `lr()` section will do a full diagonalization by default when `nroots` is not specified.
- If linear response is not converged within `maxiter` number of steps, you will see warning like `GPLHR Failed to Converged in 3 Iterations` (when `maxiter=2`). Please set a proper `maxiter` to ensure convergence (default `maxiter=500` is large enough in most cases).

---

## 5. Configuration Interactions (CI) and Complete Active Space Self Consistent Field (CASSCF)

### 5.1 Options in `ci()` Section

The `ci()` section handles the parameters for solving the multi-reference configuration interactions. Here is an example:
```
cq = cc-pvdz x2c-hf ci(8o,1e,ndas=2,nroots=4,oscistren=2)
charge = 0
mult = 2
geom:
  H 0.  0.  0.
```
The parsed input is:
```
Parsed Input File:
============================================
BASIS:
    BASIS: CC-PVDZ
CI:
    CIDIAGALG: DAVIDSON
    CISIGMA2EALG: KNOWLESHANDY
    DAS: 2
{[4o,1e,"Space 0"]}{[4o,0e,"Space 1"]}
    JOBTYPE: DASCI
    NACTELEC: 1
    NACTORB: 8
    NROOTS: 4
    OSCISTREN: 2
    PRINTRDMS: 2
MOLECULE:
    CHARGE: 0
    GEOM:
  H 0.  0.  0.
    MULT: 2
QM:
    JOB: MCSCF
    REFERENCE: X2CHF

============================================
```

<br>

Options:

- Number of active orbitals must be provided. For example, `8o` assigned 8 active orbitals.
- Number of active electron must be provides. For example, `1e` assigned 1 active electrons.

| Option      |Type                    | Description                      | Default |
| ----------- | -----------            | -----------                      | ------- |
| nroots      | Integer |  Number of states to compute.    |  1      |
| oscistren   | Integer |Compute oscillator strength among transitions of all states to first N number of states.	 | 1 |
|ndas         | Integer |Number of distributed active space (DAS). Please see **Chapter 5.3** for details.  | 1 |

<br>

### 5.2 Options in `dasscf()` Section

The `dasscf()` section handles the parameters for solving the multi-reference configuration interactions and the optimization of the multi-configurational wave functions. Here is an example:

```
cq = cc-pvdz x2c-hf dasscf(8o,1e,ndas=2,nroots=4,maxscfit=150,oscistren=2,stateaverage=true)
charge = 0
mult = 2
geom:
  H 0.  0.  0.
```

- State average option

### 5.3 Details of `ndas` Options


---

## 6. Real Time Dynamics
rt() or realtime()
propagator, MMUT
stepsize
nsteps or maxtime
restart method
autosave
autorestart

## 7. CC
CC()

## 8. NEO
NEO()
