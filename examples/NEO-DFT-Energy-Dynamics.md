In this example, we will show how to compute DFT Self-Consistent-Field ground state energy for a basic Nuclear Electronic Orbital (NEO) calculation. This will outline the necessary inputs in order to successfully include quantum nuclei in your calculation, including highlighting the extra input parameters you need. To extend this, we will also show the necessities for NEO-RT and NEO-LR calculations.

## Input

To start, we will show the `[Molecule]` section for a simple calculation of HCN. Here, nuclei we wish to treat quantum-mechanically will be labeled with a 'Q' at the end of the atomic coordinates. 
```
[Molecule]
charge = 0
mult = 1
geom:
 C                 -2.64293020    0.05096944    0.00000000
 H                 -3.70993020    0.05096944    0.00000000 Q
 N                 -1.49693020    0.05096944    0.00000000
```
Currently, CQ only supports use of protons as quantum nuclei. With the 'Q' label present, you will also need to include a `NUCREFERENCE` keyword argument within the `[QM]` section. This can take similar arguments as electronic references, but are limited to non-relativistic calculations. For the protonic functional in a DFT calculation, electron-proton correlation functionals defined by the Hammes-Schiffer group.[^1][][^2]

## References
[^1]. Yang, Yang et al. [Development of a practical multicomponent density functional for electron-proton correlation to produce accurate proton densities]( https://doi.org/10.1063/1.4996038). *J. Chem. Phys.* 147, 114113.

[^2]. Tao Z., Yang Y., and Hammes-Schiffer, S. [Multicomponent density functional theory: Including the density gradient in the electron-proton correlation functional for hydrogen and deuterium](https://doi.org/10.1063/1.5119124). *J. Chem. Phys.* 151, 124102.
