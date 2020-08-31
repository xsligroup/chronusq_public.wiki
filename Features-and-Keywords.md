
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

| Keyword | Type | Description |
| ------ | ------ | ----------- |
| `CHARGE` | Signed Integer | Overall molecular charge (in electrons) |
| `MULT` | Unsigned Integer | Approximate spin multiplicity |
| `READGEOM` | String | Location of geometry specification (see `MOLECULE.READGEOM` section below) |
| `GEOM` | Multiline String | Geometry specification from input file (in Angstroms) |

### The `MOLECULE.READGEOM` Keyword

ChronusQ currently supports two locations for geometry specification: the ChronusQ input and a Gaussian fchk file

  - `INPUTFILE`: Geometry specification in ChronusQ input file (see example below)
    - This is the default in ChronusQ.
    - The `GEOM` keyword must also be specified.
  - `FCHK`: Geometry specification in fhck file from the Gaussian software package
    - The `GEOM` keyword will be ignored.
    - Atoms are assumed to be the default isotope.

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
section is a required section for all ChronusQ jobs and must include either the `BASIS` keyword or the
`DEFINEBASIS` and `BASISDEF` keyword pair.

| Keyword | Type | Description |
| ------ | ------ | ----------- |
| `BASIS` | String | Basis set keyword or path |
| `DEFINEBASIS` | Boolean | Whether or not to read the basis definition from the input file |
| `BASISDEF` | Multiline string | Definition of a basis in Gaussian94 format |

The `BASIS` keyword may specify a supported basis set (see below) or a path to a file containing a Gaussian94 formatted basis set definition. Note that when specifying a path rather than a keyword, the path is case sensitive.
Currently, multiple basis sets cannot be used for the same atom type. If this feature is important for your usage of ChronusQ, please [open an issue](https://urania.chem.washington.edu/chronusq/chronusq_public/-/issues).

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
     <tr>
     <td> BASISTYPE </td>
     <td> String </td>
     <td> GTO / GIAO basis set </td>
   </tr>
</table>
<br><br>

## GIAO Basis Sets

As of 0.2.1, ChronusQ has support for GIAO basis in both the SCF and RT modules. One may set the
magnitude of the static magnetic field using the ```SCF.FIELD``` keyword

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

### The `QM.REFERENCE` Keyword

The `QM.REFERENCE` keyword allows for specification of the reference wave function for SCF and post-SCF
ChronusQ calculations. ChronusQ currently supports Hartree-Fock and Kohn-Sham reference choices.
The `REFERENCE` keyword may be constructed systematically as

    REFERENCE = [ REAL/COMPLEX ] <R/U/G/X2C><HF/FUNCTIONAL>

The `REAl/COMPLEX` specification is optional, and a cannonical choice will be chosen for the user should it not
be specified (`COMPLEX` for 2-Component / GIAO references, `REAL` otherwise). The second two keyword fields in the above 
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

### The `QM.JOB` Keyword

The `JOB` keyword specifies the ChronusQ job. Currently, ChronusQ supports the following job types (9/2/2017):
  - `SCF`  - Runs the SCF optimization for the reference wave function
  - `RT`   - Runs a real time propagation (See the `RT` section).
  - `RESP` - Runs a response job (See the `Resp` section

<br><br><br>

## The `INTS` Section

The `INTS` section handles the specification of parameters relevant to the evaluation / contraction of the
operator integrals over the CGTO basis. The `INTS` section is optional, and the default parameters are
often sufficient. The defaults are often overly conservative for some applications, and the performance 
of e.g. the direct ERI contraction can be drastically altered by a proper toggling of these parameters.
The `INTS` section takes the following keywords

<table>
  <tr>
     <th> Keyword </th> 
     <th> Type </th>
     <th> Description </th>
     <th> Default Value </th>
  </tr>
  <tr>
    <td> ALG </td>
    <td> String </td>
    <td> ERI contraction algorithm (see notes on INTS.ALG below) </td>
    <td> DIRECT </td>
  </tr>
  <tr>
    <td> SCHWARTZ </td>
    <td> Double Precision Float </td>
    <td> Screening criteria for ERI schwartz screening </td>
    <td> 10<sup>-12</sup> </td>
  </tr>
</table>

<br><br>

### The `INTS.ALG` Keyword

ChronusQ currently supports two types of ERI contraction algorithms:

  - `DIRECT`: Direct ERI contraction
    - This is the default in ChronusQ due to the negligible memory requirement and efficiency through screening.
      However, if the memory required to store the ERI tensor in core is readily available, the INCORE integral
      contraction will often be much more efficient
  - `INCORE`: In-Core ERI contraction
    - The integral contraction is performed in-core using optimized level-3 BLAS operations. The option is wildly
      memory intensive, but if the memory can be afforded, the option is highly efficient. If this option is chosen
      and there is not enough memory specified (See the [notes](#the-misc-section) on the MISC section), the job will end and the amount
      of memory required for the ERI storage will be written to the log file.

<br><br><br>

## The `SCF` Section

The `SCF` section handles the SCF parameters for the optimization of the reference wave functions specified in
`QM.REFERENCE`. The `SCF` section is optional, and the default parameters are often sufficient. However, as
SCF optimizations can often be non-trivial, it may be the case that these parameters must be adjusted for the
optimization. The `SCF` section takes the following keywords

<table>
   <tr>
     <th> Keyword </th> 
     <th> Type </th>
     <th> Description </th>
     <th> Default Value </th>
   </tr>
   <tr>
     <td> ENETOL </td>
     <td> Double Precision Float </td>
     <td> Convergence tolerance for the change in total energy </td>
     <td> 10<sup>-10</sup> </td>
   </tr>
   <tr>
     <td> DENTOL </td>
     <td> Double Precision Float </td>
     <td> Convergence tolerance for the RMS change in the 1PDM </td>
     <td> 10<sup>-8</sup> </td>
   </tr>
   <tr>
     <td> MAXITER </td>
     <td> Unsigned Integer </td>
     <td> Maximum number of SCF iterations </td>
     <td> 128 </td>
   </tr>
   <tr>
     <td> INCFOCK </td>
     <td> Boolean </td>
     <td> Whether or not to perform an incremental Fock build throughout the SCF for improved screening </td>
     <td> TRUE for DIRECT ERI contraction, FALSE otherwise </td>
   </tr>
   <tr>
     <td> NINCFOCK </td>
     <td> Unsigned Integer </td>
     <td> Restart the incremental Fock build after NINCFOCK SCF iterations </td>
     <td> 20 </td>
   </tr>
   <tr>
     <td> DIIS </td>
     <td> Boolean </td>
     <td> Whether or not to perform DIIS extrapolation (CDIIS) </td>
     <td> TRUE </td>
   </tr>
   <tr>
     <td> NKEEP </td>
     <td> Unsigned Integer </td>
     <td> Number of previous SCF iterations to track for DIIS </td>
     <td> 10 </td>
   </tr>
   <tr>
     <td> DAMP </td>
     <td> Boolean </td>
     <td> Whether or not to perform Fock damping </td>
     <td> TRUE </td>
   </tr>
   <tr>
     <td> DAMPPARAM </td>
     <td> Double Precision Float </td>
     <td> Damping parameter </td>
     <td> 10<sup>-7</sup> </td>
   </tr>
   <tr>
     <td> DAMPERROR </td>
     <td> Double Precision Float </td>
     <td> Turn off Fock damping after DAMPERROR energy convergence is achieved </td>
     <td> 10<sup>-1</sup> </td>
   </tr>
   <tr>
     <td> GUESS </td>
     <td> String </td>
     <td> Initial guess for reference wave function. See notes on the GUESS keyword below </td>
     <td> CORE for atoms, SAD for molecules </td>
   </tr>
   <tr>
     <td> FIELD </td>
     <td> Formatted String </td>
     <td> Perform the SCF in the presence of a Field. See notes on the FIELD keyword below. </td>
     <td> None </td>
   </tr>
   <tr>
     <td> ALG </td>
     <td> String </td>
     <td> Algorithm for SCF. See notes on the ALG keyword below. </td>
     <td> CONVENTIONAL </td>
   </tr>
</table>

<br><br>

### The `SCF.GUESS` Keyword

ChronusQ supports several, commonly used guess types for SCF wave functions. As of 8/31/2020, these choices are
  - CORE: The initial Fock matrix is taken to be the core hamiltonian (i.e. 1PDM = 0).
  - SAD: The initial 1PDM is taken to be the Kronecker product of the atomic 1PDM's.
  - RANDOM: Gaussian random noise is added to the core Hamiltonian for the initial Fock matrix (useful for 2-Component SCF)
  - READMO: Read MO coefficients from ChronusQ restart file (specified with `-b`) or old restart file (specified with `-z`).
  - READDEN: Read 1PDM from ChronusQ restart file (specified with `-b`) or old restart file (specified with `-z`).
  - FCHKMO: Read MO coefficients from ChronusQ scratch file (specified with `-s`), where the scratch file should be an fchk file from the Gaussian software package. ChronusQ does not match the default underlying basis representation in Gaussian (e.g., orthogonalization, primitive deletion, etc.) and the recommended Gaussian IOp per basis set is given below.
          
          *  For Dunning correlation-consistant basis sets (e.g., cc-pVDZ): IOp(3/60=-1) 

<br>

### The `SCF.FIELD` Keyword

ChronusQ allows for the specification of a multipole field for the optimization of the SCF reference wave function.
One may specify such a field in the following way:

    Field = <FIELD TYPE> <AMPLITUDES>

For example, to perform the SCF in the presence of an electric dipole field in the X direction of magnitude 0.01 AU,
one would specify

    Field = Electric 0.01 0. 0.

To perform the SCF in the presence of a magnetic dipole field (GIAOs must be enabled) in the Y direction of magnitude 0.01 AU,
one would specify

    Field = Magnetic 0. 0.01 0.

**Note: Currently, ChronusQ only supports Electric/Magnetic Dipole fields for the SCF.**

<br>

### The `SCF.ALG` Keyword

ChronusQ supports several types of SCF algorithm options. As of 8/31/2020, these choices are
  - CONVENTIONAL: 
  - NR: 
  - SKIP: Skips the SCF cycles completely. Useful for analyzing the quality of an SCF guess or for saving time when a post-SCF treatment is desired. 

<br><br><br>

## The `RT` Section

The `RT` section specifies the simulation parameters for the time-propagation of the reference wave function.
The 'RT' section is required for RT jobs (`QM.JOB = RT`), and takes the following required keywords

<table>
   <tr>
     <th> Keyword </th> 
     <th> Type </th>
     <th> Description </th> 
   </tr>
   <tr>
     <td> TMAX </td>
     <td> Double Precision Float </td>
     <td> Simulation length (in AU) </td>
   </tr>
   <tr>
     <td> DELTAT </td>
     <td> Double Precision Float </td>
     <td> Time step (in AU) </td>
   </tr>
</table>

**Note: Currently, ChronusQ only supports the [Modified Midpoint Unitary Transformation (MMUT)](http://doi.org/10.1039/B415849K) algorithm for integration of the TDSCF equations.**

**Note: Currently, ChronusQ will simply take the SCF wave function as the initial conditions for the 
simulation**

Further, the `RT` section takes the following optional keywords
<table>
   <tr>
     <th> Keyword </th> 
     <th> Type </th>
     <th> Description </th>
     <th> Default Value </th>
   </tr>
   <tr>
     <td> IRSTRT </td>
     <td> Unsigned Integer </td>
     <td> Restart the MMUT after IRSTRT steps </td>
     <td> 50 </td>
   </tr>
   <tr>
     <td> FIELD </td>
     <td> Multiline Formatted String </td>
     <td> RT Field specification (See notes on RT.FIELD below) </td>
     <td> None </td>
   </tr>
</table>

<br><br>

### The `RT.FIELD` Keyword

The `RT.FIELD` keyword specifies a time-dependent electromagnetic perturbation for the TDSCF simulation. If the SCF
was run without the presence of a field (See [`SCF.FIELD`](#the-scffield-keyword) keyword), absence of this keyword
will yield a trivial propagation of the SCF wavefunction. This, it is often the case that this keyword must be specified
to obtain meaningful simulation results.

The specification of the RT field is very similar to that of the [`SCF.FIELD`](#the-scffield-keyword), with
a few caveats: 

  - One must specify a time-dependent envelope and 
  - Multiple fields may be specified.

Thus, the total field at a given time is given by

    F(t) = \sum_k e_k(t) a_{kj} O_j

Where `e_k` is the envelope for the `k`-th field, `O_j` is some multipole operator and `a_{kj}` is the amplitude of
`O_j` for the `k`-th field.

In general, this may be specified as
    
    Field:
      <ENVELOPE> <FIELD TYPE> <AMPLITUDES>
      <ENVELOPE> <FIELD TYPE> <AMPLITUDES>
      <ENVELOPE> <FIELD TYPE> <AMPLITUDES>

The `<FIELD TYPE>` and `<AMPLITUDES>` follow the same rules as [`SCF.FIELD`](#the-scffield-keyword). The `<ENVELOPE>`
specification may be given (in general) as,

    <ENVELOPE NAME>(<ENVELOPE PARAM>)

Where `<ENVELOPE PARAM>` is a comma separated list of envelope parameters (see table). As of 9/4/2017, ChronusQ supports the following envelopes:

<table>
  <tr>
    <th> Envelope </th>
    <th> Description </th>
    <th> Parameters </th>
  </tr>
  <tr>
    <td> StepField </td>
    <td> Step Function </td>
    <td> Time On (AU), Time Off(AU)
  </tr>
</table>

Example, Delta pulse electric field in the y-direction

    FIELD:
      StepField(0.,0.00001) Electric 0. 0.0001 0.

The above will generate a single delta pulse field in the y-direction for simulations with `RT.DELTAT` > 0.00001.

**Note: Currently, ChronusQ only supports Electric Dipole fields for the TDSCF.**

<br><br><br>



## The `RESP` Section

The `RESP` section handles job parameters for response calculations in ChronusQ. The `RESP` section is 
optional for response jobs (`QM.JOB = RESP`) and takes the following optional keywords

<table>
   <tr>
     <th> Keyword </th> 
     <th> Type </th>
     <th> Description </th>
     <th> Default Value </th>
   </tr>
  <tr> 
    <td> TYPE </td>
    <td> String </td>
    <td> The response job type. See notes on RESP.TYPE below. </td>
    <td> RESIDUE </td>
  </tr>
  <tr>
    <td> PROPAGATOR </td>
    <td> String </td>
    <td> Quantum propagator to use for the response job. See notes on RESP.PROPAGATOR below </td>
    <td> PARTICLEHOLE </td>
  </tr>
  <tr>
    <td> CONV </td>
    <td> Double </td>
    <td> Residual convergence critera for iterative response job. </td>
    <td> 1e-10 </td>
  </tr>
  <tr>
    <td> MAXITER </td>
    <td> Int </td>
    <td> Maximum number of iterations for iterative response job </td>
    <td> 500 </td>
  </tr>
  <tr>
    <td> FULLMAT </td>
    <td> Boolean </td>
    <td> Whether or not to build the full propagator in memory </td>
    <td> TRUE </td>
  </tr>
  <tr>
    <td> DOFULL </td>
    <td> Boolean </td>
    <td> Whether or not to do the "full" problem, i.e. with (Sca)LAPACK. Implies FULLMAT if true </td>
    <td> TRUE </td>
  </tr>
  <tr>
    <td> DAMP </td>
    <td> Double </td>
    <td> Damping parameter for FDR jobs (see RESP.TYPE keyword). </td>
    <td> 0.0 </td>
  </tr>
  <tr>
    <td> DAMP </td>
    <td> Double </td>
    <td> Damping parameter for FDR jobs (see RESP.TYPE keyword). </td>
    <td> 0.0 </td>
  </tr>
  <tr>
    <td> NROOTS </td>
    <td> Integer </td>
    <td> Number of desired roots for a RESIDUE job (see RESP.TYPE keyword). Only used if DOFULL=FALSE </td>
    <td> 3 </td>
  </tr>
  <tr>
    <td> DEMIN </td>
    <td> Double </td>
    <td> Minimum energy for a RESIDUE job (see RESP.TYPE keyword). Only used if DOFULL=FALSE </td>
    <td> 0.0 </td>
  </tr>
  <tr>
    <td> AOPS </td>
    <td> String </td>
    <td> Output observable operators. See Response Operators section below </td>
    <td> ALLOPS </td>
  </tr>
  <tr>
    <td> BOPS </td>
    <td> String </td>
    <td> Input perturbation operators. See Response Operators section below </td>
    <td> EDL </td>
  </tr>
  <tr>
    <td> BFREQ </td>
    <td> Double Array </td>
    <td> Frequencies for applied BOPs </td>
    <td> 0.0 </td>
  </tr>
</table>

<br><br>

### The `RESP.TYPE` Keyword

ChronusQ Supports two types of response jobs: RESIDUE and FDR.

#### RESIDUE Response Jobs

RESIDUE response jobs diagonalize the Hamiltonian (related to the propagator) to obtain the electronically
excited states

<a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;\mathbf{H}\mathbf{X}&space;=&space;\mathbf{SX}\Omega" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\large&space;\mathbf{H}\mathbf{X}&space;=&space;\mathbf{SX}\Omega" title="\large \mathbf{H}\mathbf{X} = \mathbf{SX}\Omega" /></a>

If `RESP.DOFULL=FALSE`, ChronusQ used [GPLHR](https://arxiv.org/abs/1506.06829) to perform the iterative diagonalization. GPLHR is used because of its robustness for accessing the spectral interior of the Hamiltonian.



#### FDR Response Jobs

FDR (Frequency Dependent Response) response jobs solve the linear inverse propagator problem for input perturbations (B) and output observables (A) (See notes on Response operators below) at a particular frequency.

<a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;\langle\langle&space;\mathscr{A};&space;\mathscr{B}&space;\rangle&space;\rangle_\omega&space;=&space;\mathbf{A}^*&space;(\mathbf{H}&space;-&space;\omega\mathbf{S})^{-1}\mathbf{B}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\large&space;\langle\langle&space;\mathscr{A};&space;\mathscr{B}&space;\rangle&space;\rangle_\omega&space;=&space;\mathbf{A}^*&space;(\mathbf{H}&space;-&space;\omega\mathbf{S})^{-1}\mathbf{B}" title="\large \langle\langle \mathscr{A}; \mathscr{B} \rangle \rangle_\omega = \mathbf{A}^* (\mathbf{H} - \omega\mathbf{S})^{-1}\mathbf{B}" /></a>

If `RESP.DAMP` is set to a parameter "n", the perturbing frequency is replaced with "w + in".

<br><br>

### Response Operators

The `RESP` module accepts the following input and ouput operators for response jobs

<table>
  <tr>
    <th> Keyword <\th>
    <th> Operator> </th>
  </tr>
  <tr>
    <td> EDL </td>
    <td> Electric Dipole (Length gauge) </td>
  </tr>
  <tr>
    <td> EQL </td>
    <td> Electric Quadrupole (Length gauge) </td>
  </tr>
  <tr>
    <td> EOL </td>
    <td> Electric Octupole (Length gauge) </td>
  </tr>
  <tr>
    <td> EDV </td>
    <td> Electric Dipole (Velocity gauge) </td>
  </tr>
  <tr>
    <td> EQV </td>
    <td> Electric Quadrupole (Velocity gauge) </td>
  </tr>
  <tr>
    <td> EOV </td>
    <td> Electric Octupole (Velocity gauge) </td>
  </tr>
  <tr>
    <td> MD </td>
    <td> Magnetic Dipole </td>
  </tr>
  <tr>
    <td> MQ </td>
    <td> Magnetic Quadrupole </td>
  </tr>
</table>

<br><br><br>

### The `MISC` Section

The `MISC` section handles ChronusQ job parameters that are not directly related to the quantum mechanical
calculation, i.e. memory, parallelism, etc. The `MISC` section is optional and takes the following keywords

<table>
 <tr>
     <th> Keyword </th> 
     <th> Type </th>
     <th> Description </th>
     <th> Default Value </th>
   </tr>
  <tr>
    <td> MEM </td>
    <td> String </td>
    <td> Amount of memory to allocate for the ChronusQ job per MPI rank. See notes on MISC.MEM below </td>
    <td> 100 MB </td>
  </tr>
  <tr>
    <td> MEMBLK </td>
    <td> Unsigned Integer </td>
    <td> Memory pool segregation length (see notes on MISC.MEM) in bytes  </td>
    <td> 256 </td>
  </tr>
  <tr>
     <td> NSMP </td>
     <td> Unsigned Integer </td>
     <td> Number of OpenMP threads to use in the ChronusQ job per MPI rank </td>
     <td> 1 (Serial) </td>
  </tr>
</table>

<br><br>

### The `MISC.MEM` Keyword

ChronusQ utilizes a custom built memory manager for all major memory allocations. This is done for a number of reasons:

  - Pool memory allocation is often much more efficient than dynamic allocation from the operating system.
    The ChronusQ memory manager allocates a large pool of memory (of specified length), and then performs
    subsequent memory allocations through a segregation of that memory allocation. Thus ChronusQ only
    asks for a large amount of memory from the operating system once, and then performs all allocations
    out of that allocation internally.

  - Although the cluster computing paradigm allows for other-user-agnostic calculations (i.e. the resources allocated
    for that user are allocated for that user alone, without the risk of other users' jobs interfering), dynamic memory
    allocation can be a problem on shared research/development machines on which many people are working. The reason for
    this is as such: quantum chemical calculations are often not memory intensive at the beginning of a calculation and
    become much more so (i.e. post-SCF, etc) later in the calculation. In the case of complete, dynamic memory allocation,
    there may be enough memory for a user's job when the SCF runs, but then when the user's job asks for more memory
    later in the calculation, there may not be enough memory on the system for the subsequent calculations, especially
    if other user's are running jobs with similar memory requirements. Thus pool memory allocation overcomes this hurdle
    by allocating all of the memory up front, so if there is enough memory allocation for the maximum memory requirement
    of the job, that job is guaranteed to not run out of memory due to the presence of other calculations on the same
    machine. Thus, as ChronusQ is meant to run on both clusters and development machines, we have chosen a Pool memory
    allocation paradigm.

One may specify the amount of memory for the ChronusQ job by specifying
    
    mem = N <B/KB/MB/GB/TB>

