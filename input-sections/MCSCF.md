## Table of contents
 
- [Details](#details)
- [Keywords Summary](#keywords-summary)
- [The `JobType` Keyword](#the-jobtype-keyword)
- [Keywords to partition correlation space](#keywords-to-partition-correlation-space)
  - [The `NActO` and `NActE` Keywords](#the-nacto-and-nacte-keywords)
  - [The `RAS1MaxHole` and `RAS3MaxElec` Keywords](#the-ras1maxhole-and-ras3maxelec-keywords)
  - [The `*Orbital` Keywords](#the-orbital-keywords)
  - [The `SwapMO` Keyword](#the-swapmo-keyword)
- [Keywords to control CI diagonalization](#keywords-to-control-ci-diagonalization)
  - [The `CIDiagAlg` Keyword](#the-cidiagalg-keyword)
  - [The `MaxCIIter`, `CIConv` and `EnergySpecific` Keywords](#the-maxciiter-ciconv-and-energyspecific-keywords)
  - [The `ReadCI` Keywords](#the-readci-keywords)
- [Keywords to control orbital rotations](#keywords-to-control-orbital-rotations)
  - [The `SCFAlg` Keyword](#the-scfalg-keyword)
  - [The `SAWeights` Keywords](#the-saweights-keywords)
  - [The `MaxSCFIter`, `SCFEneConv` and `SCFGradConv` Keywords](#the-maxscfiter-scfeneconv-and-scfgradconv-keywords)
  - [The `HessDiagScale` Keyword](#the-hessdiagscale-keyword)
- [Other Keywords](#other-keywords)
  - [The `OsciStren` KeyWord](#the-oscistren-keyword)
  - [The `GenIVO` KeyWord](#the-genivo-keyword)
  - [The `PRINTMOS` Keyword](#the-printmos-keyword)
  - [The `PRINTRDMS` Keyword](#the-printrdms-keyword)
- [Example](#example)
  - [CAS(3,8)-CI with solving lowest 6 roots](#cas38-ci-with-solving-lowest-6-roots)
  - [SA6-CAS(3,8)-SCF with state averaging on lowest 6 roots](#sa6-cas38-scf-with-state-averaging-on-lowest-6-roots)
  - [RAS(11,26)-(2,8,2,10)-CISD with solving lowest 6 roots](#ras1126-28210-cisd-with-solving-lowest-6-roots)
  - [DAS(11,26)-(2,8,2,10)-CISD with solving lowest 6 roots](#das1126-28210-cisd-with-solving-lowest-6-roots)
- [Citations](#citations)


## Details

The `MCSCF` section handles the Multi-Configurational Self-Consistent Field parameters for solving the multi-reference configuration interactions and the optimization of the multi-configurational wave functions.

## Keywords Summary

 Keyword | Type | Description | Default | Required |
| ------- | ---- | ----------- | ------- |---------|
| JobType | String | A specific MCSCF job | N/A| Yes| 
| NRoots  | Integer | Number of states to compute | 1 | No|
| StateAverage | bool| Use state average density for orbital rotation if true | false | No|
| SAWeights | Double precision float(s) | Manually set weights for State Averaging | 1/NRoots | No |
| NActO   | Integer(s) | Number of active orbitals  | N/A | Yes|
| NActE   | Integer | Number of active electrons  | N/A | Yes|
| RAS1MaxHole   | Integer | Maximum number of holes allowed in RAS1 | N/A | if RAS|
| RAS3MaxElec   | Integer | Maximum number of electrons allowed in RAS1 | N/A | if RAS|
| CASOrbital | integer(s) | CAS Orbitals IDs | N/A| No|
| RAS1Orbital | integer(s) | RAS1 orbitals IDs | N/A | No|
| RAS2Orbital | integer(s) | RAS2 orbitals IDs | N/A | No|
| RAS3Orbital | integer(s) | RAS3 orbitals IDs | N/A | No|
| INOrbital | integer(s) | Inactive core orbitals IDs | N/A | No|
| FVOrbital | integer(s) | frozen virtual orbitals IDs | N/A | No|
| SwapMO    | Multiline string | Swap ordering of MOs before MCSCF computations | N/A | No |
| CIDiagAlg  | String | Diagonalization algorithm to solve CI| FullMatrix | No|
| MaxCIIter  | integer | Maximum number of CI iterations in Davidson | 128| No|
| CIConv  | Double precision float | Convergence threshold for CI vectors in Davidson| $`10^{-6}`$| No|
| MaxDavidsonSpace | integer | Maximum number of Davidson sub space per root | 50 | No |
| NDavidsonGuess | integer | Guess multiplier for Davidson solver (per root) | 3 | No |
| EnergySpecific | Multiline string | Define high energy threshold(s) and number(s) of roots | N/A | No |
| ReadCI  | bool | Read in CI vectors and state energies from bin file | false | No |
| SCFAlg  | String | Algorithm to do orbital rotation| AQ2nd | No|
| MaxSCFIter  | integer | Maximum number of SCF iterations (orbital rotation) | 128| No|
| SCFEneConv  | Double precision float | Convergence threshold for state energies during orbital rotation | $`10^{-8}`$| No|
| SCFGradConv  | Double precision float | Convergence threshold for orbital gradient during orbital rotation | $`10^{-4}`$| No|
| HessDiagScale | Double precision float | Scale factor for orbital-orbital Hessian | 2.0| No|
| OsciStren  | integer | Compute oscillator strength among transitions of all states to first N number of states | 0 | No|
| GenIVO | bool | Generate improved virtual orbitals if true | false | No|
| PRINTMOS | Integer | Control printing of MO information after MCSCF procedure | $`0`$ | No | 
| PRINTRDMS | Integer | Control printing of RDM information after MCSCF procedure | $`0`$ |  No|
| PRINTMULT | bool | Control printing of multipole moments | false |  No|

## The `JobType` Keyword
The `JobType` keyword basically specifies the intended computation in the input file, and keywords not related to the specified `JobType` will be ignored. Currently available `JobType`s includes:

* `CASCI`: complete active space configuration interactions.
* `CASSCF`: complete active space self consistent field.
* `RASCI`: restricted active space configuration interactions. 1C-RASCI and using `FullMatrix` is not implemented.

## Keywords to partition correlation space 
    
### The `NActO` and `NActE` Keywords

`NActO` defines the number of active orbitals. For `CAS` jobs, it need only one number, and for `RAS` jobs, it need three numbers (separated by space) to specify number of orbitals in RAS1, RAS2, and RAS3 (in that order). Note that this value should be multiplied by 2 when going from 1 component to 2 or 4 component since 1-component MCSCF is Kramers' restricted and 2- or 4-component MCSCF is Kramers' unrestricted (e.g., He has one occupied orbital for Kramers' restricted but two occupied orbitals for Kramers' unrestricted). 

`NActE` defines the number of total active electrons, it only needs 1 number regardless `CAS` or `RAS` jobs. For `RAS` jobs, RAS1 and RAS3 are assumed occupied and empty at ground state configurations

### The `RAS1MaxHole` and `RAS3MaxElec` Keywords

`RAS1MaxHole` and `RAS3MaxElec` are need to define the maximum excitation levels for `RAS` jobs.

### The `*Orbital` Keywords

The `*Orbital` Keywords (`CASOrbital`, `RAS1Orbital`, `RAS2Orbital`, `RAS2Orbital`, `INOrbital` `FVOrbital`) can be used to select orbital groups using MO id numbers. Valid expression includes:
* multiple numbers separated by space or comma `,`
* a range using two numbers connected by dash `-`

One or more of those keywords can be specified together, with the requirement that the total number of orbitals are same as specified by `NActO`. The orbital space will be partitioned using the explicit specified groups first, and then rest of the ungrouped orbitals will be partitioned in the order of IN, CAS, FV for `CAS` jobs and IN, RAS1, RAS2, RAS3, FV for `RAS` jobs.

for example:
* An `CAS` job with 20 MOs and 10 electrons in total and the following inputs
```
[MCSCF]
...
NActO = 6
NActE = 3
CASOrbital = 4,6, 9-12  
...
```
will results as:
* inactive core orbitals (7 in total) as MO 1, 2, 3, 5, 7 ,8, 13
* active space orbitals (6 in total) as MO 4, 6, 9, 10, 11, 12
* frozen virtual orbitals as MO 14, 15, 16, 17, 18, 19, 20. 

### The `SwapMO` Keyword

Same as [SCF.SwapMO](https://urania.chem.washington.edu/chronusq/chronusq_dev/-/wikis/input-sections/scf#the-swapmo-keyword). Unlike SCF.SwapMO, MCSCF.SwapMO does swapping after SCF procedure but before MCSCF computations. 


## Keywords to control CI diagonalization

### The `CIDiagAlg` Keyword

The `CIDiagAlg` keyword specifies the algorithm to diagonalize CI Hamiltonian. Available options now include:
* `FullMatrix`: form full CI matrix in core and then use BLAS function to perform diagonalization. This option is not implemented for `RAS` jobs at this moment. 
* `Davidson`: use davidson algorithm to iteratively diagonalize the lowest `NRoots` number of states. This is very usefully where only ground state and a few excited states are of interest in  large CI calculations. Note that when `NRoots` is larger than half of the total number of configurations, `Davidson` is actually slower than `FullMatrix`.

### The `MaxCIIter`, `CIConv` and `EnergySpecific` Keywords

The `MaxCIIter`, `CIConv` and `EnergySpecific` keywords are only used in `Davidson` algorithm. `CIConv` is measured by the norm of CI vector residues. As shown below in the example, each line following `EnergySpecific` keyword defines one high energy threshold (in Hartree; the first entry) above ground state and the number of roots requested (the second entry) above the specific threshold. Multiple energy thresholds can be set by multiple lines. Note: when energy specific setting is specified, `NRoots` keyword will define the number of low energy states requested. The total number of roots requested will be the sum of the numbers of low energy roots and roots above each energy level.

Sample:
```
[MCSCF]
NRoots = 2
ENERGYSPECIFIC:
 18.0 18
 44.0 10
```
The output is
```
    Number of Roots Requested:               30
    ......
    Energy specific settings:
    Energy threshold:                        1.800e+01   #Roots:18
    Energy threshold:                        4.400e+01   #Roots:10
    Number of low energy roots:              2
```

### The `ReadCI` Keywords

It is used to read in CI eigenvectors and eigenvalues from bin file(s) to avoid solving the CI problem again. Please make sure the space partitions are the same and the number of roots requested to be not larger than the one used in the previous calculations (bin file).

## Keywords to control orbital rotations

### The `SCFAlg` Keyword

The `SCFAlg` keyword specifies the algorithm to do orbital rotations using Newton Raphson approach. Available options now include:
* `AQ2nd`: Approximated Quasi-second order method. The orbital-orbital Hessian matrix is approximated with diagonal one-body terms.

A few more options are under construction :construction: :
* `Q2nd`: Quasi-second order method. The orbital-orbital Hessian matrix is approximated with exact diagonal terms.
* `2nd`: Second order method. The full orbital-orbital Hessian matrix is constructed and inversed to construct rotation matrix. 

### The `SAWeights` Keywords

It is used to manually set weights for each states required in state averaging. Default is set to be equally weighted, i. e. 1/NRoots. The number of double(s) has to match the number of roots required. If the sum of the weights is not equal to 1, there will be a automatic normalization.

Sample:
```
[MCSCF]
...
NRoots = 6
SAweights = 0.3 0 0.3 0 0.3 0
```
```
Output:
    State Average is ON, with weights:
        State     0:       3.333e-01
        State     1:       0.000e+00
        State     2:       3.333e-01
        State     3:       0.000e+00
        State     4:       3.333e-01
        State     5:       0.000e+00
```

### The `MaxSCFIter`, `SCFEneConv` and `SCFGradConv` Keywords

Use to control orbital rotation iterations. Program finishes when both energy change and gradient change meet the threshold defined by `SCFEneConv` and `SCFGradConv`.

### The `HessDiagScale` Keyword

Use to scale Hessian diagonal elements when doing orbital rotation, and it's only valid for `AQ2nd` and `Q2nd`. A larger `HessDiagScale` will result in a smaller step size during orbital rotations. Sometimes, it helps convergence when using those approximated Hessians.

## Other Keywords

### The `OsciStren` KeyWord

Request oscillator strength calculations between computed CI states. Input is an integer `N`, and transitions of all states to the first `N` number of states will be computed. **Currently only two component calculations are supported.**

### The `GenIVO` KeyWord

Whether to generate improved virtual orbitals after MCSCF completes. Virtual block Fock matrix, with contribution coming from a 'cationic' active space (electron density scaled by $`\frac{n_{e} - 1}{n_{e}}`$), is diagonalized to form a less diffusive virtual orbitals. This is useful and recommended for truncating virtual orbitals in a latter MRCI or RASCI calculations. 

### The `PRINTMOS` Keyword

The `PRINTMOS` keyword controls printing of MO information after an MCSCF calculation. This keyword functions identically to [SCF.PRINTMOS](https://urania.chem.washington.edu/chronusq/chronusq_dev/-/wikis/input-sections/SCF#the-printmos-keyword). 

### The `PRINTRDMS` Keyword

The `PRINTRDMS` keyword controls printing of 1-electron reduced density matrix information after an MCSCF calculation. There are currently only three accepted values for now.

-`MCSCF.PRINTRDMS=0`: does nothing (default)\
-`MCSCF.PRINTRDMS=1`: full 1-RDMs are printed\
-`MCSCF.PRINTRDMS=2`: print large diagonal elements of real 1-RDM.

If `MCSCF.PRINTRDMS=2`, the code checks to see if the real value of each diagonal element of the 1-RDM is above a threshold (0.10 by default) for each state. The threshold can be set with a second optional entry (e.g., `MCSCF.PRINTRDMS=2 0.2`).

Below is an example of the output of `MCSCF.PRINTRDMS=2`. In this example, the user will know that state 1 is dominated by orbitals 1 and 2. ![Screen_Shot_2022-01-10_at_9.27.30_PM](/uploads/5677bbc2255691b76efbd9ef6d8b7c35/Screen_Shot_2022-01-10_at_9.27.30_PM.png) 

## Example
   
### CAS(3,8)-CI with solving lowest 6 roots
```
[MCSCF]
JobType = CASCI
NActO = 8
NActE = 3
NRoots = 6
```
### SA6-CAS(3,8)-SCF with state averaging on lowest 6 roots
```
[MCSCF]
JobType = CASSCF
NActO = 8
NActE = 3
NRoots = 6
StateAverage = true
```
### RAS(11,26)-(2,8,2,10)-CISD with solving lowest 6 roots
```
[MCSCF]
JobType = RASCI
NActO = 8 8 10
NActE = 11
NRoots = 6
RAS1MaxHole = 2
RAS3MaxElec = 2
CIDiagAlg = Davidson
```
#### Input explained: 

Doing a RASCI calculation with 8 orbitals in RAS I, 8 orbitals in RAS II, and 10 orbitals in RAS III. There are a total of 11 electrons in these orbitals. We are looking to get 6 roots. For RAS I it will have a maximum of 2 holes and for RAS III it will have a maximum of 2 electrons. We are going to but using the Davidson algorithm in this calculation.

### DAS(11,26)-(2,8,2,10)-CISD with solving lowest 6 roots
```
[CI]
JOBTYPE = CASCI
NACTORB = 26
NACTELEC = 11
DAS = 7
 {[4e,4o,"RAS I",2x],2+}
 {[3e,4o,"RAS IIa"],[0e,4o,"RAS IIb"]}
 {[0e,4o,"RAS IIIa",2x],[0e,2o,"RAS IIIb"],2-}
NRoots = 6
CIDiagAlg = Davidson
CISIGMA2EALG = KnowlesHandy
```
#### Input explained: 

Doing a DASCI calculation with a total of 26 orbitals and 11 electrons. There are a total of 7 DAS spaces. The first two DAS spaces are label as "RAS I" and make up a group denoted by the {}. These spaces both have 4 electrons and 4 orbitals. The group allows a maximum of 2 holes denoted as (2+). The following two DAS spaces are label as "RAS IIa" and "RAS IIb". "RAS IIa" has 3 electrons and 4 orbitals and "RAS IIb" has 0 electrons and 4 orbitals. This group is equalivant to a CAS space. The last three DAS spaces are label as "RAS IIIa" and "RAS IIIb". The first two of the DAS spaces of this group both have 0 electrons and 4 orbitals and the last DAS space of this group has 0 electrons and 2 orbitals. The group allows a maximum of 2 electrons denoted as (2-). We are looking to get 6 roots. We are going to but using the Davidson algorithm in this calculation.

NOTE: This is equlivant to doing the above RASCI input example calculation wise

## Citations

1. Andrew J. Jenkins, Hongbin Liu, Joseph M. Kasper, Michael J. Frisch, and Xiaosong Li (2019). [Variational Relativistic Two-Component Complete-Active-Space Self-Consistent Field Method](https://pubs.acs.org/doi/10.1021/acs.jctc.9b00011) *Journal of Chemical Theory and Computation*, 2019, 15, 5, 2974–2982.

2. Hang Hu, Andrew J. Jenkins, Hongbin Liu, Joseph M. Kasper, Michael J. Frisch, and Xiaosong Li (2020). [Relativistic Two-Component Multireference Configuration Interaction Method with Tunable Correlation Space](https://pubs.acs.org/doi/10.1021/acs.jctc.9b01290) *Journal of Chemical Theory and Computation*, 2020, 16, 5, 2975–2984.