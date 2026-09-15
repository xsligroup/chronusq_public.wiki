## Table of contents
 
- [Details](#details)
- [Keywords](#keywords)
- [Example](#example)
  - [X2CB3LYP](#X2CB3LYP)
  - [NEOUKS](#NEOUKS)
  - [Custom Functional](#CUSTOMFUNCTIONAL)
- [References](#references)


## Details

GauXC is a external, open-source DFT-engine that supports RKS, UKS, X2C, and NEO-RKS, NEO-UKS calculations. It can achieve speed-up in XC evaluation on CPU, and can be GPU-Enabled. (Currently the GPU feature is disabled). 
  

## Keywords

| Keyword | Type | Description | Default |
| ------- | ---- | ----------- | ------- |
| `GPU`           | Boolean |  Whether to use GPU    | FALSE                                                
| `GPUMEMFRAC`    | double  |  Float between 0 and 1 | $0.95$   
| `BATCHSIZE`     | size_t  |  Size of each batch    | $4096$
| `BASISTOL`      | double  |  Basis screening threshold | $1e^{10}$
| `OTHERBASISTOL` | double  |  Basis screening threshold applied to every non-electronic subsystem when doing NEO (legacy alias `PBASISTOL`) | $1e^{10}$
| `GRID`          | string  |  fine, ultrafine, superfine, GM3, GM5  | ULTRAFINE
| `PRUNINGSCHEME` | string  |  unpruned, robust, treutler | UNPRUNED
| `XCWEIGHTALG`   | string  |  Becke, SSF, LKO  | BECKE
| `RADIALQUAD`    | string  |  MuraKnowles,MurrayHandyLaming,TreutlerAldrichs | MURRAYHANDYLAMING
| `XCBACKEND`     | string  |  libxc, builtin  | LIBXC
| `INTKERNEL`     | string  |  default, shellbatched (gpu only), incore (gpu only), reference (cpu only) | DEFAULT


## Example

### X2CB3LYP

```python
[Molecule]
charge = +1
mult = 2
geom: 
 O               0.  -0.07579184359              0.
 H     0.866811829    0.6014357793               0.
 H    -0.866811829    0.6014357793               0.

[QM]
reference = X2CB3LYP
job = SCF

[DFTINT]
inhouse = false

[GAUXC]
grid = FINE
XCWEIGHTALG = BECKE
RADIALQUAD  = MURAKNOWLES
PRUNINGSCHEME = UNPRUNED

[SCF]
DIISALG = CDIIS
accuracy = 1e-10

[BASIS]
basis = sto-3g

[MISC]
nsmp = 1
mem = 100 MB
```

### NEO-UKS
```python
[Molecule]
charge = +1
mult = 2
geom: 
 O               0.  -0.07579184359              0.
 H     0.866811829    0.6014357793               0. QP
 H    -0.866811829    0.6014357793               0. QP

[QM]
reference = Real UB3LYP
job = SCF

[QPQM]
reference = REAL UEPC17

[DFTINT]
GAUXC = true
NANG = 590
NRAD = 99
NMACRO = 1

[GAUXC]
XCWEIGHTALG = BECKE

[SCF]
NEO = true
DIISALG = CDIIS
accuracy = 1e-10

[BASIS]
basis = sto-3g

[QPBASIS]
basis = prot-sp

[MISC]
nsmp = 1
mem = 100 MB
```

### Custom Functional (B3LYP)
```python
[QM]
reference = Real UCUSTOM
job = SCF

[DFTINT]
GAUXC = true

[GAUXC]
XHFX=0.2
FUNCTIONAL:
SLATEREXCHANGE 0.08
B88 0.72
VWN5 0.19
LYP 0.81
```



## References

To be added
