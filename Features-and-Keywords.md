
# Under Construction!

This wiki page outlines the anatomy of the ChronusQ input file
and provides a list of the current features and associated keywords

# Anatomy of the ChronusQ Input File

The format of the ChronusQ input file loosely follows the INI file format
commonly used in UNIX style configuration files. As the input file parser
has been written by the ChronusQ developers, the adherence to the INI
format is not strict, and users should use with caution. It is suggested that
the user does not stray far from the format shown in this page and in the
Examples page.

Section entries may be generally be expressed as

    [Section]
    var1 = value1
    var2 = value2
    multilinevar1:
      line1
      line2
      line3

<br>
<br>
<br>

## The `MOLECULE` Section

The `MOLECULE` input section specifies the molecular information: such as
geometry, (approxmiate) spin multiplicity, etc. The `MOLECULE` section is
a required section for all ChronusQ jobs and has the following required
keywords:

<table>
   <tr>
     <th> Keyword </th> 
     <th> Type </th>
     <th> Description </th> 
   </tr>
   <tr>
     <td> CHARGE </td>
     <td> Signed Integer </td>
     <td> Overall molecular charge (in electrons) </td>
   </tr>
   <tr>
     <td> MULT </td>
     <td> Unsigned Integer </td>
     <td> Approximate spin multiplicity  </td>
   </tr>
   <tr>
     <td> GEOM </td>
     <td> Multiline String </td>
     <td> Geometry Specification (in Bohr)  </td>
   </tr>
</table>

<br>
Example molecular specification

    [Molecule]
    charge = CHARGE
    mult = MULTIPLICITY
    geom:
      ATOM1  A1_X A1_Y A1_Z
      ATOM2  A2_X A2_Y A2_Z
      ATOM3  A3_X A3_Y A3_Z

<br><br>

## The `BASIS` Section

The `BASIS` section handles the basis set specification for the ChronusQ job. The `BASIS`
section is a required section for all ChronusQ jobs and has the following required
keywords
<table>
   <tr>
     <th> Keyword </th> 
     <th> Type </th>
     <th> Description </th> 
   </tr>
   <tr>
     <td> BASIS </td>
     <td> String </td>
     <td> Basis set keyword </td>
   </tr>
</table>

Currently, ChronusQ only supports basis specifications through keywords. Further, it is not currently possible
to specify multiple basis sets for different atoms. If either of these features are important for your usage of ChronusQ, please open a GitHub issue.

The list of supported basis sets (9/2/2017):
  - Pople Basis Sets:
    - STO-3G, STO-6G, 3-21G, 4-31G, 6-31G, 6-31G(D), 6-31++G(D), 6-311G, 6-311+G(D), 6-311+G(D,P), 6-311+G(2D,P)
  - Dunning Correlation Consistant Basis Sets:
    - cc-pVDZ, cc-pVTZ, cc-pVQZ, cc-pV5Z, cc-pV6Z
  - Aldrichs Basis Sets
    - def2-SVP, def2-SVPD, def2-TZVP

In addition, the `BASIS` section has the following optional keywords:
<table>
   <tr>
     <th> Keyword </th> 
     <th> Type </th>
     <th> Description </th> 
   </tr>
   <tr>
     <td> FORCECART </td>
     <td> Boolean </td>
     <td> Whether to force cartesian functions (spherical by default) </td>
   </tr>
</table>

<br><br><br>

## The `QM` Section

The `QM` section handles the reference and ChronusQ job type specification. The `QM` section 
is a required section for all ChronusQ jobs and has the following required keywords
<table>
   <tr>
     <th> Keyword </th> 
     <th> Type </th>
     <th> Description </th> 
   </tr>
   <tr>
     <td> REFERENCE </td>
     <td> String </td>
     <td> Specification of reference wave function (see notes on REFERENCE below) </td>
   </tr>
   <tr>
     <td> JOB </td>
     <td> String </td>
     <td> ChronusQ job specification (see notes on JOB below) </td>
   </tr>
</table>
<br><br>

### The `REFERENCE` Keyword

The `QM.REFERENCE` keyword allows for specification of the reference wave function for SCF and post-SCF
ChronusQ calculations. ChronusQ currently supports Hartree-Fock and Kohn-Sham reference choices.
The `REFERENCE` keyword may be constructed systematically as

    REFERENCE = [ REAL/COMPLEX ] <R/U/G/X2C><HF/FUNCTIONAL>

The `REAl/COMPLEX` specification is optional, and a cannonical choice will be chosen for the user should it not
be specified (`COMPLEX` for 2-Component references, `REAL` otherwise). The second two keyword fields in the above 
template are not optional, and may be combined freely. 

`R/U/G/X2C` specifies the desired spin symmetry of the reference
wave function: Restricted (S<sup>2</sup> eigenfunction), Unrestricted (S<sub>z</sub> eigenfunction), Generalized (2-Component, no spin symmetry), X2C ("Exact" 2-Component Relativistic, with one-body spin-orbit coupling, no spin symmetry), repectively.  

`HF` will generate a Hartree-Fock wave function, and `FUNCTIONAL` is a place holder to specify a Kohn-Sham wave function with the `FUNCTIONAL` DFT functional. ChronusQ supports the following DFT functionals (9/2/2017):
  - Pure Functionals
    - `SLATER` (Slater LDA exchange functional)
    - `LSDA` (`SLATER` + `VWN3` LDA correlation functional)
    - `B88` (Becke 88 GGA exchange functional)
    - `SVWN5` (`SLATER` + `VWN5` LDA correlation functional)
    - `BLYP` (`B88` + `LYP` GGA correlation functional)
    - `PBEXPBEC` ( `PBE` GGA exchange functional + `PBE` GGA correlation functional)
  - Hybrid Functionals
    - `B3LYP`
    - `PBE0`
    - `BHANDH` 
    - `BHANDHLYP`

<br>

Example `REFERENCE` specification (X2C-B3LYP reference)

    REFERENCE = Complex X2CB3LYP

<br><br>

### The `JOB` Keyword

The `JOB` keyword specifies the ChronusQ job. Currently, ChronusQ supports the following job types (9/2/2017):
  - `SCF` - Runs the SCF optimization for the reference wave function
  - `RT`  - Runs a real time propagation (See the `RT` section).