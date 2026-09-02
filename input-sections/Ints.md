## Table of contents
 
- [Details](#details)
- [Keywords](#keywords)
  - [The `ALG` Keyword](#the-alg-keyword)
  - [The `TPITRANSALG` Keyword](#the-tpitransalg-keyword)
  - [The `SCHWARTZ` Keyword](#the-schwartz-keyword)
  - [The `RI` Keyword for a Subsystem Section](#the-ri-keyword-for-a-subsystem-section)
  - [The `RI` Keyword for a Pair Interaction Section](#the-ri-keyword-for-a-pair-interaction-section)
  - [The `FINITENUCLEI` Keyword](#the-finitenuclei-keyword)
  - [The `LIBCINT` Keyword](#the-libcint-keyword)
  - [Four-component integral keywords](#four-component-integral-keywords)
- [Example](#example)
  - [Auxiliary basis RI with all ERIs stored](#auxiliary-basis-ri-with-all-eris-stored)
  - [Cholesky decomposition RI with ERIs formed on the fly](#cholesky-decomposition-ri-with-eris-formed-on-the-fly)
  - [NEO Cholesky decomposition, and obtain aux basis from (pp|pp) integrals](#neo-cholesky-decomposition-and-obtain-aux-basis-from-pppp-integrals)
  - [NEO Cholesky decomposition using aux for (ee|ee) and (pp|pp), and print out integral error](#neo-cholesky-decomposition-using-aux-for-eeee-and-pppp-and-print-out-integral-error)
- [References](#references)


## Details

The `INTS` section handles the specification of parameters relevant to the evaluation / contraction of the operator integrals. The `INTS` section is optional, and the default parameters are often sufficient. The defaults are often overly conservative for some applications, and the performance of e.g. the direct electron repulsion integral (ERI) contraction can be drastically altered by a proper toggling of these parameters.

If the calculation is NEO, each quantum subsystem has its own integral section named after its
label, and each *pair* of subsystems has an interaction section named by concatenating the two
labels. For a proton subsystem labelled `QP` these are `[QPINTS]` and `[EQPINTS]`. See the
[NEO](neo) section page for how labels and sections are resolved.

- For a subsystem section such as `[QPINTS]`, all the keywords from the `INTS` section still apply.

- For a pair section such as `[EQPINTS]`, the `RI` keyword takes different values due to the
  asymmetric nature of the (ee|pp) Coulomb integrals. Detailed descriptions can be found below.

Note that only the `[INTS]` section has its keywords validated. A misspelled keyword inside a
subsystem or pair section is silently ignored.

## Keywords

| Keyword | Type | Description | Default |
| ------- | ---- | ----------- | ------- |
| `ALG` | String | ERI contraction algorithm | `DIRECT` |
| `GRADALG` | String | ERI contraction algorithm for gradient integrals| `DIRECT` |
| `TPITRANSALG` | String | TPI AO to MO transformation algorithm | `N6` |
| `SCHWARZ` | Double precision float | Criterion for ERI schwartz screening | $`10^{-12}`$ |
| `RI` (For a subsystem section) | String | Method for the resolution of identity approximation (RI) | `FALSE` |
| `RI` (For a pair interaction section) | String | Method for the resolution of identity approximation (RI) | `AUTO` |
| `RITHRESHOLD` | Double precision float | Criterion for inclusion in the Cholesky decomposition of ERI | $`10^{-4}`$ |
| `RISIGMA` | Double precision float | Cholesky RI sigma for span factor algorithm | $`10^{-2}`$ |
| `RIMINSHRINK` | size_t | Cholesky RI min # of iterations between shrinks for dynamic-all algorithm | $`10`$ |
| `RIMAXQUAL` | size_t | Cholesky RI max # of qualified candidates per iteration for span-factor algorithm | $`1000`$ |
| `RIGENCONTR`| Boolean | Cholesky RI uncontract basis functions to primitives | `TRUE` |
| `RIBUILD4INDEX` | Boolean | Cholesky RI explicitly build 4-index | `FALSE` |
| `RIPRINTERROR` | Boolean | Do Error Analysis for NEO Integrals | `FALSE` |
| `FINITENUCLEI` | String | Toggles use of Gaussian charge distribution instead of point charges to represent nuclei | `DEFAULT` | Cholesky RI explicitly build 4-index | `FALSE`|
| `LIBCINT` | Boolean | Use libcint library to compute integrals | `FALSE` |
| `BARECOULOMB` | Boolean | Do bare Coulomb only in Restricted-Kinetic balance (RKB) | `TRUE` |
| `DIRACCOULOMB`/`DC` | Boolean | Include Dirac-Coulumb terms in four-component calculation | `FALSE` |
| `SSSS` | Boolean | Include the SSSS Dirac-Coulumb terms in four-component calculation | `FALSE` |
| `BREIT` | Boolean | `GAUNT` + `GAUGE` | `FALSE` |
| `GAUNT` | Boolean | Include Gaunt terms in four-component calculation | `FALSE` |
| `GAUGE` | Boolean | Include Gauge terms in four-component calculation  | `FALSE` |



### The `ALG` Keyword

ChronusQ currently supports two types of ERI contraction algorithms:

* `DIRECT`: Direct ERI contraction
  * This is the default in ChronusQ due to the negligible memory requirement and efficiency through screening. However, if the memory required to store the ERI tensor in core is readily available, the INCORE integral contraction will often be much more efficient
* `INCORE`: In-Core ERI contraction
  * The integral contraction is performed in-core using optimized level-3 BLAS operations. The option is wildly memory intensive, but if the memory can be afforded, the option is highly efficient. If this option is chosen and there is not enough memory specified, the job will end and the amount of memory required for the ERI storage will be written to the log file.

### The `TPITRANSALG` Keyword
* `N6`: can be `INCORE` or `DIRECT`. 
  * The first half transformation uses same functions to build Fock matrix in SingleSlater. In the case with `DIRECT` algorithm, Schwartz screening will be applied with transformation.
* `N5`: currently only `INCORE` is implemented. 

### The `SCHWARTZ` Keyword

An upper bound to the magnitude of elements within the ERI tensor is given by:[^1]
```math
|(\mu\nu|\lambda\kappa)| \leq \sqrt{(\mu\nu|\mu\nu)}\sqrt{(\lambda\kappa|\lambda\kappa)}
```
This can be used to prescreen the evaluation of $`(\mu\nu|\kappa\lambda)`$ if the left hand side of the equation is below a certain value. The `SCHWARTZ` keyword gives the user control over this cutoff value.

### The `RI` Keyword for a Subsystem Section

Because the ERI tensor is rank 4, adding more basis functions will cause the number of significant ERIs to scale as $`\mathcal{O}(n^4)`$ where $`n`$ is the number of basis functions. For large systems or large basis sets, this may be computationally intractable. In these cases, one may use an auxiliary basis fit to reproduce the four index ERIs from three and two index integrals, reducing the scaling to $`\mathcal{O}(n^3)`$:[^2]<sup>,</sup>[^3]
```math
(\mu\nu|\lambda\kappa) = \sum_{tu} (\mu\nu|u)(t|u)^{-1}(u|\lambda\kappa)
````
Where $`t`$ and $`u`$ are auxiliary basis functions. There are two main ways to generate this auxiliary basis. The first method is to use a predetermined auxiliary basis.[^2] The second method is to generate this basis on the fly with a Cholesky decomposition.[^3] Both approaches are available in ChronusQ, toggled by the `RI` keyword. The options are:

- `FALSE` (**Default**)
  - Do not do any RI approximation method
- `AUXBASIS`
  - Use the additional basis specified in the [`DFBasis` section](input-sections/basis-and-dfbasis#the-dfbasis-section).
- `CHOLESKY` or `DYNAMICERI`
  - Form an auxiliary basis on the fly from a Cholesky decomposition. The criterion for vectors that are kept by this method is given by the `CDRI_THRESHOLD` keyword. The default algorithm is `DYNAMICERI', put forth by Tianyuan in 2021.[^4] 
- `SPAN_FACTOR`
  - Koch's span-factor algorithm
- `SPAN_FACTOR_REUSE`
  - Span-factor algorithm that reuses residual matrix from previous steps
- `DYNAMIC_ALL`
  - Individual ERI and CD vectors are all dynamically controlled
- `TRADITIONAL`
  - The traditional one-step algorithm


### The `RI` Keyword for a Pair Interaction Section

For NEO calculations, electron-quantum proton Coulomb attraction integrals (ee|pp) can be Cholesky decomposed, using either electronic or protonic auxiliary basis, or both at the same time.  

For now, CQ has 3 options to approximate (ee|pp) integrals.

Option 1: Using electronic aux basis (using M,N as index), formed from (ee|ee)
```math
\left( ee \vert pp \right) \approx \sum_M L_{ee}^{M} L_{pp}^{M}
````

where
```math
L_{ee}^M = \sum_N  \left( ee \vert N \right) \left( N \vert M \right)^{-1/2} \\
L_{pp}^M = \sum_N  \left( pp \vert N \right) \left( N \vert M \right)^{-1/2} 
```

Option 2: Using protonic aux basis (using R,S as index), formed from (pp|pp)
```math
\left( ee \vert pp \right) \approx \sum_R L_{ee}^{R} L_{pp}^{R}
````

where
```math
L_{ee}^R = \sum_S  \left( ee \vert S \right) \left( S \vert R \right)^{-1/2} \\
L_{pp}^R = \sum_S  \left( pp \vert S \right) \left( S \vert R \right)^{-1/2} 
```


Option 3: Using both electronic aux basis (using M,N as index) and protonic aux basis (using R,S as index)
```math
\left( ee \vert pp \right) \approx \sum_M \sum_R L_{ee}^{M} A_{MR} L_{pp}^{R}
````

where
```math
L_{ee}^M = \sum_N  \left( ee \vert N \right) \left( N \vert M \right)^{-1/2} \\
L_{pp}^R = \sum_S  \left( pp \vert S \right) \left( S \vert R \right)^{-1/2} \\
A_{MR} =  \left( M \vert N \right)^{-1/2} \left( N \vert S \right)  \left( S \vert R \right)^{-1/2} 
```

The user have the following options to set for (ee|pp) Cholesky decomposition.

- `AUTO` (**Default**)
  - Check and see if there's any aux basis available from (ee|ee) and (pp|pp). If so, then use those to generate approximate (ee|pp). If there's no aux basis available, then default to 4-index.

- `FALSE`
  - Do not do any RI approximation method. Use 4-index

- `ELEC_AUX`
  - Use aux basis from (ee|ee) to approximate (ee|pp). If (ee|ee) is not a RI/CD object, then force generate one for this purpose. If (ee|ee) in determined to be incore 4-index, then will do CD using the precomputed 4-index TPI to bring some savings.

- `PROT_AUX`
  - Use aux basis from (pp|pp) to approximate (ee|pp). If (pp|pp) is not a RI/CD object, then force generate one for this purpose. If (pp|pp) in determined to be incore 4-index, then will do CD using the precomputed 4-index TPI to bring some savings.

- `ELEC_AND_PROT_AUX`
  - Use aux basis from (ee|ee) and (pp|pp) to approximate (ee|pp). If they are not RI/CD objects, then force generate one for this purpose. If they are determined to be incore 4-index, then will do CD using the precomputed 4-index TPI to bring some savings.


### The `FINITENUCLEI` Keyword

In some relativistic methods, (e.g. scalar-only relativistic corrections or the exact two component method) using point nuclei can introduce singularities in the working equations. In these cases, it is recommended to use finite, sharply peaked charge distributions. ChronusQ will use a Gaussian to approximate the charge distribution for atom $`X`$ according to the following formula:[^5]
```math
\rho_X = Z_X \left ( \frac{\zeta}{\pi} \right)^{\frac{3}{2}}  e^{ - \zeta R^2 } 
```
Where the exponent is given by
```math
\zeta = \frac{3}{2} ( 0.52917721092\mathrm{e}^{-5} \times [ 0.8636 A_X^{\frac{1}{3}} + 0.57 ] )^{-2}
```
and $`A_X`$ is the atomic mass of atom $`X`$.

The options for `FINITENUCLEI` are

- `DEFAULT` (*Default*)
  - Chooses either point or finite nuclear charge distributions based on the Hamiltionian
- `TRUE`
  - Turns on finite nuclei
- `FALSE`
  - Turns off finite nuclei

### The `LIBCINT` Keyword

Libcint library has native support to general contraction basis sets. It is also able to compute integrals necessary in four-component calculations.

The options for `LIBCINT` are

- `FALSE` (*Default*)
  - Use libint library
- `TRUE`
  - Use libcint library

### Four-component integral keywords

`BARECOULOMB`, `DIRACCOULOMB`, `SSSS`, `GAUNT`, `GAUGE` and `BREIT`. See description in the `Keywords` section.

## Example

### Auxiliary basis RI with all ERIs stored

```
[INTS]
alg = incore
ri = auxbasis
```

### Cholesky decomposition RI with ERIs formed on the fly

```
[INTS]
alg = direct
ri = dynamiceri
```

### NEO Cholesky decomposition, and obtain aux basis from (pp|pp) integrals
```
[INTS]
alg = incore
ri  = false
 
[QPINTS]
alg = incore
ri  = dynamiceri
rithreshold = 1e-4
 
[EQPINTS]
alg = incore
#ri=auto can automatically detect what aux basis is available
ri = auto
```

### NEO Cholesky decomposition using aux for (ee|ee) and (pp|pp), and print out integral error
```
[EQPINTS]
alg = incore
ri = combineauxbasis
rireporterror = true
```

## References
[^1]: Häser, M., & Ahlrichs, R. (1989). [Improvements on the direct SCF method.](https://doi.org/10.1002/jcc.540100111) *Journal of Computational Chemistry, 10*(1), 104-111.
[^2]: Kendall, R. A., & Früchtl, H. A. (1997). [The impact of the resolution of the identity approximate integral method on modern ab initio algorithm development.](https://doi.org/10.1007/s002140050249) *Theoretical Chemistry Accounts, 97*(1-4), 158-163.
[^3]: Koch, H., Sánchez de Merás, A., & Pedersen, T. B. (2003). [Reduced scaling in electronic structure calculations using Cholesky decompositions.](https://doi.org/10.1063/1.1578621) *The Journal of chemical physics, 118*(21), 9481-9484.
[^4]: Zhang, T., & Liu, X., & Valeev, E., & Li, X. (2021). [Toward the Minimal Floating Operation Count Cholesky Decomposition of Electron Repulsion Integrals](https://doi.org/10.1021/acs.jpca.1c02317)  *The Journal of Physical Chemistry A, 125*(19), 4258–4265
[^5]: Visscher, L., & Dyall, K. G. (1997). [Dirac–Fock atomic electronic structure calculations using different nuclear charge distributions.](https://doi.org/10.1006/adnd.1997.0751) *Atomic Data and Nuclear Data Tables, 67*(2), 207-224.