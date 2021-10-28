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
| CIDiagAlg  | String | Diagonalization algorithm to solve CI| FullMatrix | No|
| MaxCIIter  | integer | Maximum number of CI iterations in Davidson | 128| No|
| CIConv  | Double precision float | Convergence threshold for CI vectors in Davidson| $`10^{-6}`$| No|
| SCFAlg  | String | Algorithm to do orbital rotation| AQ2nd | No|
| MaxSCFIter  | integer | Maximum number of SCF iterations (orbital rotation) | 128| No|
| SCFEneConv  | integer | Convergence threshold for state energies during orbital rotation | $`10^{-8}`$| No|
| SCFGradConv  | integer | Convergence threshold for orbital gradient during orbital rotation | $`10^{-4}`$| No|
| HessDiagScale | integer | Scale factor for orbital-orbital Hessian | $`10^{-4}`$| No|
| CASOrbital | integer(s) | CAS Orbitals ids | N/A| No|
| RAS1Orbital | integer(s) | RAS1 Orbitals ids | N/A | No|
| RAS2Orbital | integer(s) | RAS2 Orbitals ids | N/A | No|
| RAS2Orbital | integer(s) | RAS3 Orbitals ids | N/A | No|
| InOrbital | integer(s) | Inactive core Orbitals ids | N/A | No|