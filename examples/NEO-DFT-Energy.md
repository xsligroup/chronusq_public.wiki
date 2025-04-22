For this example, we will be using nuclear-electronic orbital (NEO) density functional theory in order to compute the energy and normal modes of hydrogen motion in HCN. Note that these protonic excitations will not match experiment quantitatively since we've only allowed evolution of quantum nuclei, but we expect to get a two-to-one peak ratio with respect to bending and stretching modes, respectively. This is meant to introduce how we a) initiate NEO calculations in CQ, b) getting correct ground state self-consistent field (SCF) energies that incorporate nuclear zero-point energy for select nuclei, and c) perform an excited state calculation for both quantum nuclei and electrons simultaneously.

## Input
To start, we should first look at the specification of quantum nuclei in the beginning sections of the calculation. For HCN, we will be treating the hydrogen as a quantum mechanical particle (non-hydrogen nuclei w/ NEO is not yet implemented). The `Molecule` section requires that the final column of your calculation includes a `Q` to specify quantum nuclei. 
For all cases of NEO calculation, you will need to define the `[PROTQM]` section.
For NEO calculations, the reference used will always be real as complex integrals are not yet implemented for NEO, and the nuclear reference will always be unrestricted since quantum nuclei will always assume high-spin configurations. 

```
[Molecule]
charge = 0
mult = 1
geom:
 C                 -2.64293020    0.05096944    0.00000000
 H                 -3.70993020    0.05096944    0.00000000 Q
 N                 -1.49693020    0.05096944    0.00000000

[QM]
reference = B3LYP
job = RESP

[PROTQM]
reference = Real UEPC17
```
To define the basis sets for electronic system, we default to the same definitions as previous examples show. For the NEO case, the same convention is used; however, this is done within the `PBASIS` section, separate from the `BASIS` section as shown below. For this example, we will use the pre-defined 6-31g(d) and prot-sp basis sets for the electronic and quantum proton, respectively.

```
[Basis]
basis = 6-31g(d)

[PBasis]
basis = prot-sp

```
Now, for our calculation specifications, we will need to include a `NEO = TRUE` in each section that we have for the job. We previously defined a Response job in order to compute excited states for our molecule, so both `SCF` and `RESPONSE` sections will include a Boolean for NEO.

```
[SCF]
NEO = TRUE
PROT_GUESS = TIGHT
GUESS = CORE

[RESPONSE]
NEO = TRUE
```
Note that `SCF` has a separate keyword to generate proton guesses. For most purposes, a guess that forces the quantum proton to occupy the tightest orbital will suffice.

### Results

