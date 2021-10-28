## Table of contents

[[_TOC_]]

## Details

The `MCSCF` section handles the Multi-Configurational Self-Consistent Field parameters for solving the multi-reference configuration interactions and the optimization of the multi-configurational wave functions.

## Keywords
 Keyword | Type | Description | Default | Required |
| ------- | ---- | ----------- | ------- |---------|
| JobType | String | A specific MCSCF job | N/A| Yes| 
| NRoots  | Integer | Number of states to compute | 1 | No|
| NActO   | Integer(s) | Number of active orbitals  | N/A | Yes|
| NActE   | Integer | Number of active electrons  | N/A | Yes|
| RAS1MaxHole   | Integer | Maximum number of holes allowed in RAS1 | N/A | if RAS|
| RAS3MaxElec   | Integer | Maximum number of electrons allowed in RAS1 | N/A | if RAS|
| CASOrbital | integer(s) | CAS Orbitals ids | N/A| No|
| RAS1Orbital | integer(s) | RAS1 orbitals ids | N/A | No|
| RAS2Orbital | integer(s) | RAS2 orbitals ids | N/A | No|
| RAS2Orbital | integer(s) | RAS3 orbitals ids | N/A | No|
| INOrbital | integer(s) | Inactive core orbitals ids | N/A | No|
| FVOrbital | integer(s) | frozen virtual orbitals ids | N/A | No|
| SwapMO    | Multiline string | Swap ordering of MOs before MCSCF computations | N/A | No |
| CIDiagAlg  | String | Diagonalization algorithm to solve CI| FullMatrix | No|
| MaxCIIter  | integer | Maximum number of CI iterations in Davidson | 128| No|
| CIConv  | Double precision float | Convergence threshold for CI vectors in Davidson| $`10^{-6}`$| No|
| SCFAlg  | String | Algorithm to do orbital rotation| AQ2nd | No|
| MaxSCFIter  | integer | Maximum number of SCF iterations (orbital rotation) | 128| No|
| SCFEneConv  | Double precision float | Convergence threshold for state energies during orbital rotation | $`10^{-8}`$| No|
| SCFGradConv  | Double precision float | Convergence threshold for orbital gradient during orbital rotation | $`10^{-4}`$| No|
| HessDiagScale | Double precision float | Scale factor for orbital-orbital Hessian | 2.0| No|
| OsciStren  | integer | Compute oscillator strength among transitions of all states to first N number of states | 0 | No|
| GenIVO | bool | Generate improved virtual orbitals if true | false | No|


## Keywords related to correlation space specification
    

## Keywords related to control CI diagonalization


## Keywords related to control orbital rotations


## Other Keywords


## Example
   
   Under construction...
   
## Citations

   Under construction...