## Table of contents
 
- [Details](#details)
- [Keywords](#keywords)
  - [The `NANG` Keyword](#the-nang-keyword)
  - [The `NRAD` Keyword](#the-nrad-keyword)
  - [The `NMACRO` Keyword](#the-nmacro-keyword)
  - [The `GAUXC` Keyword or The `INHOUSE` Keyword](#The-gauxc-keyword-or-the-inhouse-keyword)
- [Example](#example)
  - [High accuracy grid](#high-accuracy-grid)
  - [Small grid](#small-grid)
- [References](#references)


## Details

The `DFTINT` input section specifies details of the integration grid used in density functional theory calculations. The `DFTINT` section is optional. ChronusQ uses a molecular grid composed of superimposed atomic grids scaled by the Becke weighting scheme.[^1] The atomic grids are products of Lebedev spherical grids[^2] for angular integration and a one dimensional Euler-Maclaurin grid[^3]<sup>,</sup>[^4] for the radial integration.

## Keywords

| Keyword | Type | Description | Default |
| ------- | ---- | ----------- | ------- |
| `EPS` | Double precision float | Screening tolerance on the DFT grid | $`10^{-12}`$ |
| `NANG` | Integer | Number of angular points in DFT grid | $`302`$ |
| `NRAD` | Integer | Number of radial points in DFT grid | $`100`$ |
| `NMACRO` | Integer | Number of radial shells in each DFT batch | $`4`$ |
| `"INHOUSE"` | Boolean | Whether to use CQ's in-house DFT engine | $`TRUE`$ |
| `"GAUXC"` | Boolean | Whether to use GauXC as the DFT engine | $`FALSE`$ |

### The `NANG` Keyword

ChronusQ uses Lebedev spherical grids for the angular portion of the atomic grids.[^1]<sup>,</sup>[^2] These grids integrate spherical harmonics up to a given order (based on the number of points in the grid) and have octahedral symmetry. Because of these constraints, only grids with a certain number of points are permitted. These are the Lebedev grids currently available in ChronusQ:

- Low accuracy: 6, 14, 26, 38, 50, 74, 86, 110, 146, 170
- Moderate accuracy: 194, 230, 266, **302** (Default)
- High accuracy: 590, 974

Setting `NANG` to any of the numbers above will use that Lebedev grid for angular integration.

### The `NRAD` Keyword

ChronusQ uses an Euler-Maclaurin scheme for radial integration. This scheme uses equidistant points on the interval $`[0, 1]`$ that are mapped to the interval $`[0, \infty)`$.[^3]<sup>,</sup>[^4] Any number of points can be used, specified by the `NRAD` keyword.

### The `NMACRO` Keyword

The `NMACRO` keyword controls the number of radial shells per parallel batch during the integration. **For most cases, the default is sufficient.** If specifying number of radial shells with `NRAD`, the user should be sure that `NRAD` is evenly divisible by `NMACRO` for highest efficiency.

### The `GAUXC` Keyword or The `INHOUSE` Keyword

These keywords controls whether to use CQ's in-house DFT engine or use GauXC as the DFT engine. CQ's in-house DFT engine is used by default. Setting `GAUXC=TRUE` or `INHOUSE=FALSE` will enable GauXC engine, which offers speedup in XC due to efficient batching and has GPU capability.
Note that specific GauXC options should be set in `[GAUXC]` section. GauXC will try to use the grid specified in `[DFTINT]` if possible. If grid in `[DFTINT]` section is not set or not available in GauXC, then GauXC will use `ULTRAFINE` grid (NRAD=99,NANG=590) by default.

## Example

### High accuracy grid

```
[DFTInt]
NRad = 300
NAng = 974
NMacro = 12
```

### Small grid

This is related to the "SG-1" grid[^5] but using the same Lebedev grid across all radial shells.

```
[DFTInt]
NRad = 50
NAng = 194
NMacro = 10
```

## References

[^1]: Becke, A. D. (1988). [A multicenter numerical integration scheme for polyatomic molecules.](https://doi.org/10.1063/1.454033) *The Journal of chemical physics, 88*(4), 2547-2553.
[^2]: Lebedev, V. I. (1976). [Quadratures on a sphere.](https://doi.org/10.1016/0041-5553(76)90100-2) *USSR Computational Mathematics and Mathematical Physics, 16*(2), 10-24.
[^3]: Murray, C. W., Handy, N. C., & Laming, G. J. (1993). [Quadrature schemes for integrals of density functional theory.](https://doi.org/10.1080/00268979300100651) *Molecular Physics, 78*(4), 997-1014.
[^4]: Johnson, B. G. (1995). (Development, implementation and applications of efficient methodologies for density functional calculations.)[https://doi.org/10.1016/S1380-7323(05)80036-6] In *Theoretical and computational chemistry* (Vol. 2, pp. 169-219). Elsevier.
[^5]: Gill, P. M., Johnson, B. G., & Pople, J. A. (1993). [A standard grid for density functional calculations.](https://doi.org/10.1016/0009-2614(93)80125-9) *Chemical Physics Letters, 209*(5-6), 506-512.