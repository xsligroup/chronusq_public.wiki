## Table of contents
 
- [Details](#details)
- [Keywords Summary](#keywords-summary)
- [The `JobType` Keyword](#the-jobtype-keyword)
- [The `NRoots` Keyword](#the-nroots-keyword)
- [Keywords to partition correlation space](#keywords-to-partition-correlation-space)
  - [The `NActOrb` and `NActElec` Keywords](#the-nactorb-and-nactelec-keywords)
  - [The `DAS` Keyword and the DAS spaces](#the-das-keyword-and-the-das-spaces)
  - [The `MaxInterSpaceEx` Keyword and the DAS spaces](#the-maxinterspaceex-keyword)
  - [The `SwapMO` Keyword](#the-swapmo-keyword)
- [Keywords to control CI diagonalization](#keywords-to-control-ci-diagonalization)
  - [The `SparseDavidson` Keyword](#the-sparsedavidson-keyword)
  - [The `CIDiagAlg` Keyword](#the-cidiagalg-keyword)
  - [The `CISigma2EALG` Keyword](#the-cisigma2ealg-keyword)
  - [The `MaxCIIter` and `CIConv` Keywords](#the-maxciiter-and-ciconv-keywords)
- [Keywords to control orbital rotations](#keywords-to-control-orbital-rotations)
  - [The `SCFAlg` Keyword](#the-scfalg-keyword)
  - [The `StateAverage` Keyword](#the-stateaverage-keyword)
  - [The `SAWeights` Keyword](#the-saweights-keyword)
  - [The `MaxSCFIter`, `SCFEneConv` and `SCFGradConv` Keywords](#the-maxscfiter-scfeneconv-and-scfgradconv-keywords)
  - [The `HessDiagScale` Keyword](#the-hessdiagscale-keyword)
  - [The `RotateNegOrbs` Keyword](#the-rotatenegorbs-keyword)
- [Keywords to control properties](#keywords-to-control-properties)
  - [The `OsciStren` Keyword](#the-oscistren-keyword)
  - [The `OsciStren_Order` Keyword](#the-oscistren_order-keyword)
  - [The `OsciStren_InitStates` Keyword](#the-oscistren_initstates-keyword)
  - [The `PrintSpin` Keyword](#the-PrintSpin-keyword)
  - [The `Population` Keyword](#the-population-keyword)
- [Other Keywords](#other-keywords)
  - [The `GenIVO` Keyword](#the-genivo-keyword)
  - [The `PrintMOs` Keyword](#the-printmos-keyword)
  - [The `PrintRDMs` Keyword](#the-printrdms-keyword)
  - [The `SaveOnePDMs` Keyword](#the-SaveOnePDMs-keyword)
  - [The `CUBE` Keyword](#the-cube-keyword)
- [Examples](#examples)
  - [DAS(3,8) solving for the lowest 6 roots](#das38-solving-for-the-lowest-6-roots)
  - [DAS(10,66)-CISD solving for the ground state](#das1066-cisd-solving-for-the-ground-state)
  - [DAS(11,26)-(2,8,2,10)-CISD solving for the lowest 6 roots](#das1126-28210-cisd-solving-for-the-lowest-6-roots)


## Details

The `CI` section handles the Configurational interaction parameters for solving the multi-reference configuration interaction wave functions in the DAS (Distributed Active Space) framework. The DAS framework was specifically developed with HPC computing in mind and is fully MPI compatible. The DAS framework currently supports two-component (GHF, X2C) and four-component (with the Dirac-Coulomb-Breit Hamiltonian) references. This section is a replacement for the legacy `MCSCF` section.


## Keywords Summary

 Keyword | Type | Description | Default | Required |
| ------- | ---- | ----------- | ------- |---------|
| JobType | String | Specific CI job | N/A| Yes| 
| NRoots  | Multiline string | Number of states to compute | 1 | No|
| NActOrb   | Integer | Number of active orbitals  | N/A | Yes|
| NActElec   | Integer | Number of active electrons  | N/A | Yes|
| DAS | Multiline string | The partitioning of the active sapce into DAS spaces | N/A | Yes|
| MaxInterSpaceEx | Integer | The maximium allowed excitations between DAS groups | N/A | Yes|
| SwapMO    | Multiline string | Swaps the ordering of the MOs before a DAS calclation | N/A | No |
| SparseDavidson | Bool | Sparse Davidson sigma build | False | No|
| CIDiagAlg | String | Diagonalization algorithm to solve CI| Default | No|
| CISigma2EALG | String | Sigma two-electron contraction algorithm | Default | No|
| MaxCIIter | Integer | Maximum number of CI iterations in Davidson | 128| No|
| CIConv  | Double float | Convergence threshold for CI vectors in Davidson| $`10^{-6}`$| No|
| MaxDavidsonSpace | Integer | Maximum number of Davidson sub spaces per root | 50 | No |
| NDavidsonGuess | Integer | Guess multiplier for Davidson solver (per root) | 3 | No |
| SCFAlg  | String | Orbital rotation algrithm | AQ2nd | No|
| StateAverage | Bool| Use state average density for orbital rotation | True | No|
| SAWeights | Double float(s) | Manually set weights for state averaging | 1/NRoots | No |
| MaxSCFIter  | Integer | Maximum number of SCF iterations (orbital rotations) | 128| No|
| SCFEneConv  | Double float | Convergence threshold for state energies during orbital rotation | $`10^{-8}`$| No|
| SCFGradConv  | Double float | Convergence threshold for orbital gradient during orbital rotation | $`10^{-4}`$| No|
| HessDiagScale | Double float | Scale factor for orbital-orbital Hessian | 2.0| No|
| RotateNegOrbs | Bool | Turns on the negative-positive orbital rotations for four-component references | True | No|
| OsciStren | Bool | Compute oscillator strength for each state | False | No |
| OsciStren_Order  | Integer| Order of the oscillator strengths | 0 | No |
| OsciStren_InitStates | Integer | Number of ground states | 1 | No |
| PrintSpin | Bool | Print the spin analysis for each state | False | No |
| Population | Bool | Print the population analysis for each state | False | No |
| GenIVO | Bool | Generate improved virtual orbitals | false | No|
| PrintMOs | Integer | Printing of MO information after the DAS calculation | $`0`$ | No | 
| PrintRDMs | Integer, Double precision float | Printing of the RDM information after the DAS calculation | $`0`$ | No |
| SaveOnePDMs | Bool, Double precision float | Saving of PDM information to the bin file after the DAS calculations | False | No |
| CUBE | Multiline | Generates a CUBE file after the DAS calculation | N/A | No |


## The `JobType` Keyword
The `JobType` keyword specifies the type of CI (DAS) calculation to be performed. Valid CI job types are:

* `CASCI`: complete active space configuration interactions 
* `CASSCF`: complete active space self-consistent field

## The `NRoots` Keyword
The `NRoots` keyword controls the number of roots requested. When only an `integer` is provided, that many roots are solved for starting from the ground state. It is also possible to perform an energy specicifc Davdison by providing the floating-point excitation energy in Hartree followed by the integer of the number of roots requested. Multiple energy windows can be specified in a single calculation. Note that for property calculations you usually want to include a few ground state excitations to properly calculate excitation energy.

## Keywords to partition correlation space 
### The `NActOrb` and `NActElec` Keywords
The `NActOrb` keyword specifies the number of total active orbitals. Keep in mind that two- and four-component references are Kramers' unrestricted.

The `NActElec` keyword specifies the number of total active electrons.

### The `DAS` Keyword and the DAS spaces
`DAS` specifies the number of total DAS spaces

DAS spaces should be declared using the following format:
`{[<Number of electrons>e, <Number of orbitals>o, "<Name>", <Multiplier>x], <Max hole>+ or <max electron>-}`

* `[]` is used to declare a DAS space
* `{}` is used to declare a DAS group

 Keyword | Input | Description | Required |
| ------- | ---- | ----------- |--------|
`Number of electrons(e)` | `<Integer>e` | The number of electrons in the DAS space(s) | Yes |
`Number of orbitals(o)` | `<Integer>o`| The number of orbitals in the DAS space(s) | Yes |
`Name` | `"String"`| The name of the DAS space(s) | No |
`Multiplier(x)` | `<Integer>x` | Creates a multiple of the declared DAS space | No |
`Max hole(+) or max electron(-)` | `<Integer>+/-` | The maximum number of holes or the maximum number of electrons allowed in the group of DAS spaces | No |

Multiple DAS spaces can be defined in one DAS group (`{}`) separated by a comma (,).
`{[<Number of electrons>e, <Number of orbitals>o, <Name>, <Multiplier>x], [<Number of electrons>e, <Number of orbitals>o, <Name>, <Multiplier>x], <Max hole>+ or <max electron>-}`

The total number of electrons and orbitals specified in the DAS spaces must match `NActElec` and `NActOrb`. 

### The `MaxInterSpaceEx` Keyword
The `MaxInterSpaceEx` keyword is used to set a maximum excitation level between DAS groups (`{}`). This can be used to disallow all excitations between DAS groups (CAS spaces) when set to 0.

### The `SwapMO` Keyword
The `SwapMO` keyword is the same as [SwapMO](https://urania.chem.washington.edu/chronusq/chronusq_dev/-/wikis/input-sections/scf#the-swapmo-keyword) in the SCF section. The MOs are swapped before the DAS calculation but after the SCF calculation. If MOs are swapped, it is advised to read in the MO coefficients from a previous SCF calculation and to set `SCF/Guess=ReadMO` and `SCF/ALG=Skip` to prevent orbital rotations before the MOs are swapped.

## Keywords to control CI diagonalization
### The `SparseDavidson` Keyword
The `SparseDavidson` keyword specifies if the sparse Davidson sigma build is used. `CIDiagAlg` needs to be `Default` or `Davidson` and `CISigma2EALG` needs to be `Default` or `Simple`.
This should only be used for extremely large number of determinants.

### The `CIDiagAlg` Keyword
The `CIDiagAlg` keyword specifies the algorithm to diagonalize the CI Hamiltonian. Valid algorithms are:
* `Default`: `FullMatrix` if the number of determinants is less than 1,000 otherwise `Davidson`. If `SparseDavidson` is True always `Davidson`
* `FullMatrix`: form the full CI matrix in-core and diagonalize using BLAS
* `Davidson`: use the Davidson algorithm to diagonalize the lowest `NRoots` number of states iteratively. This is useful when only the ground state or a small number of roots are requested. Note that when `NRoots` is larger than half of the total number of configurations, `Davidson` is slower than `FullMatrix`

### The `CISigma2EALG` Keyword
The `CISigma2EALG` keyword specifies the sigma two-electron contraction algorithm. Valid algorithms are:
* `Default`: `KnowlesHandy` except when SparseDavidson is True then `Simple`
* `Simple`
* `KnowlesHandy`
* `OlsenRoos`
* `FrischLi`
* `SmallBlockHamiltonian`
* `LargeBlockHamiltonian`

### The `MaxCIIter` and `CIConv` Keywords
The `MaxCIIter` and `CIConv` keywords are only used in conjunction with the `Davidson` algorithm.
* The `MaxCIIter` keyword specifies the maximum number of Davidson iterations.
* The `CIConv` keyword specifies the convergence threshold measured by the norm of the CI vector residues. 


## Keywords to control orbital rotations

### The `SCFAlg` Keyword
The `SCFAlg` keyword specifies the algorithm to do orbital rotations using the Newton-Raphson approach. Available options now include:
* `AQ2nd`: Approximated Quasi-second order method. The orbital-orbital Hessian matrix is approximated with diagonal one-body terms.
* `Q2nd`: Quasi-second order method. The orbital-orbital Hessian matrix is approximated with exact diagonal terms.
* `2nd`: Second-order method. The full orbital-orbital Hessian matrix is constructed and inverted to construct the rotation matrix. 

### The `StateAverage` Keyword
The `StateAverage` keyword turns on state averaging during the orbital rotations. If more than one root is requested, state averaging is turned on with equal weights. 

### The `SAWeights` Keyword
The `SAWeights` keyword is used to set weights for each state required in state averaging manually. The default is set to be equally weighted, i. e. 1/NRoots. The number of double(s) has to match the number of roots required. If the sum of the weights is not equal to 1, there will be an automatic normalization.

Sample:
```
[CI]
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
The `SCFEneConv` and `SCFGradConv` keywords set the threshold for the energy and gradient changes. The CASSCF is converged when both the energy and gradient changes are below the thresholds.

### The `HessDiagScale` Keyword
The `HessDiagScale` keyword controls the scale of the diagonal elements of the Hessian when doing orbital rotation. This keyword is only valid for the `AQ2nd` and `Q2nd` SCF algorithms. A larger `HessDiagScale` will result in a smaller step size during orbital rotations. This can improve convergence when the Hessian is approximated

### The `RotateNegOrbs` Keyword
The `RotateNegOrbs` keyword controls if negative-positive orbital rotations are performed for four-component references during the orbital rotation. This keyword is only valid for four-component references and is true by default. 

## Keywords to control properties

### The `OsciStren` Keyword
The `OsciStren` keyword is used to compute the oscillator strength between computed CI states. The oscillator strength is printed in the output file and saved to the bin file.

### The `OsciStren_Order` Keyword
The `OsciStren_Order` keyword is used to specify the order corresponding to the multipole expansion. By default, this is `1`, corresponding to the dipole approximation. 

### The `OsciStren_InitStates` Keyword
The `OsciStren_InitStates` keyword is used to specify the number of ground states (multiplicity of the ground state) that should be used for the oscillator strength calculation. By default, this is `1`, corresponding to a singlet ground state.

### The `PrintSpin` Keyword
The `PrintSpin` keyword is used to compute and print a spin analysis for each state.

### The `Population` Keyword
The `Population` keyword is used to compute and print a population analysis for each state.


## Other Keywords
### The `GenIVO` Keyword
The `GenIVO` keyword controls whether to generate improved virtual orbitals after the DAS calculation. Virtual block Fock matrix, with contribution coming from a 'cationic' active space (electron density scaled by $`\frac{n_{e} - 1}{n_{e}}`$), is diagonalized to form less diffusive virtual orbitals. This is useful and recommended for truncating virtual orbitals in later MRCI or RASCI calculations. 

### The `PrintMOs` Keyword
The `PrintMOs` keyword controls printing of MO information after the DAS calculation. This keyword is the same as the [PrintMOs](https://urania.chem.washington.edu/chronusq/chronusq_dev/-/wikis/input-sections/SCF#the-PrintMOs-keyword) in the `SCF` section. 

### The `PrintRDMs` Keyword
The `PrintRDMs` keyword controls printing of the 1-electron reduced density matrix (RDM) after an DAS calculation. The first integer controls the print level, with valid options being:

*`PrintRDMs=0`: RDMs are not printed (default)\
*`PrintRDMs=1`: full 1-RDMs are printed\
*`PrintRDMs=2`: print large diagonal elements of real 1-RDM.

If `PrintRDMs=2`, the code checks to see if the real value of each diagonal element of the 1-RDM is above a threshold (0.10 by default) for each state. The threshold can be set with a second optional double-precision float (e.g., `PrintRDMs=2 0.2`).

### The `SaveOnePDMs` Keyword
The `SaveOnePDMs` keyword controls the saving of the one-electron particle density matrix (PDM) to the bin file after a DAS calculation. The first bool controls whether the PDMs are saved to the bin file. The second entry is a list of integers within parentheses separated by commas (,) or using ranges with a dash (-).

### The `CUBE` Keyword
The `CUBE` keyword controls the generation of the CUBE file after the DAS calculation as outlined in the CUBE section.

## Examples

### DAS(3,8) solving for the lowest 6 roots
```
[CI]
JobType = CASCI
NActOrb = 8
NActElec = 3
DAS = 2
 {[2e,5o,"I"], [1e,3o,"II"]}
NRoots = 6
CIDiagAlg = Davidson
CISigma2EALG = KnowlesHandy
```
#### Input explained: 
Performing a DASCI calculation with 8 orbitals and 3 electrons. The CAS space has been split into 2 DAS spaces. The first DAS space consists of 5 orbitals and 2 electrons. The second DAS space contains 3 orbitals and 1 electron. The lowest 6 roots are requested 

This is equivalent to doing CASCI (see example in the `MCSCF` section).

### DAS(10,66)-CISD solving for the ground state
```
[CI]
JobType = CASCI
NActOrb = 30
NActElec = 10
DAS = 7
 {[5e,5o,"Filled",2x],2+}
 {[0e,4o,"Virtual",5x],2-}
NRoots = 1
CIDiagAlg = Davidson
CISigma2EALG = KnowlesHandy
```
#### Input explained: 
Performing a DASCI calculation with 30 orbitals and 10 electrons. The correlation space has been split into 7 DAS spaces. The first two DAS spaces are the filled orbitals and consist of two DAS spaces, both having 5 orbitals and 5 electrons. This group of DAS spaces allows for a maximum of two holes (2+)
The other 5 DAS spaces consist of 4 virtual orbitals and no electrons in each DAS space. This group of DAS spaces allows for a maximum of two electron excitations (2-). Only the ground state energy is requested, and the Davidson algorithm is used for the CI diagonalization. For the sigma two-electron contraction, the Knowles-Handy algorithm is used.

This is equivalent to doing a CISD calculation.

### DAS(11,26)-(2,8,2,10)-CISD solving for the lowest 6 roots
```
[CI]
JobType = CASCI
NActOrb = 26
NActElec = 11
DAS = 7
 {[4e,4o,"RAS I",2x],2+}
 {[3e,4o,"RAS IIa"],[0e,4o,"RAS IIb"]}
 {[0e,4o,"RAS IIIa",2x],[0e,2o,"RAS IIIb"],2-}
NRoots = 6
CIDiagAlg = Davidson
CISigma2EALG = KnowlesHandy
```
#### Input explained: 

Doing a DASCI calculation with a total of 26 orbitals and 11 electrons using a restricted active space (RAS). There are a total of 7 DAS spaces. The first two DAS spaces are labeled as "RAS I" and make up a group denoted by the {}. These spaces both have 4 electrons and 4 orbitals. The group allows a maximum of 2 holes denoted as (2+). The following two DAS spaces are labeled as "RAS IIa" and "RAS IIb". "RAS IIa" has 4 orbitals and 3 electrons, and "RAS IIb" has 4 orbitals and 0 electrons. The last three DAS spaces are labeled as "RAS IIIa" and "RAS IIIb". The first two DAS spaces both have 4 orbitals and 0 electrons, and the last DAS space has 2 orbitals and 0 electrons. The groups allow for a maximum of two electrons, denoted with (2-). The lowest 6 energy states are requested, and the Davidson algorithm is used for the CI diagonalization. For the sigma two-electron contraction, the Knowles-Handy algorithm is used.

This is equivalent to doing RASCI (see example in the `MCSCF` section).

## Citations
[1] Hang Hu, Shiv Upadhyay, Lixin Lu, Andrew J. Jenkins, Tianyuan Zhang, Agam Shayit, Stefan Knecht, Xiaosong Li; Small tensor product distributed active space (STP-DAS) framework for relativistic and non-relativistic multiconfiguration calculations: Scaling from 109 on a laptop to 1012 determinants on a supercomputer. Chem. Phys. Rev. 1 December 2024; 5 (4): 041404. https://doi.org/10.1063/5.0227122 <br>
[2] Shayit, A., Liao, C., Upadhyay, S. et al. Numerically exact configuration interaction at quadrillion-determinant scale. Nat Commun 16, 11016 (2025). https://doi.org/10.1038/s41467-025-65967-7
