## Table of contents
 
- [Details](#details)
- [Keywords](#keywords)
  - [The `RES` Keyword](#the-res-keyword)
  - [The `ROOTS` Keyword](#the-roots-keyword)
- [Usage](#usage)
- [Example](#example)

## Details

ChrounsQ applies a built-in Cubegen functionality to visualize particle density and molecular orbitals, controlled by the `CUBE` input section. Cube files will also be generated for quantum protons if used under NEO. 


## Keywords

### Resolution Settings
These keywords control global settings for how Cubes are generated, and must be specified once in the `[CUBE]` input section.  The `[CUBE]` section is **REQUIRED** for generating cubes.

| Keyword | Type | Description | Required? | Default |
| ------ | ------ | ----------- | ---------- | ----------- |
| `RES`  | String | Resolution of the cube file. | No | `COARSE` | 
| `PADDING`  | Double precision float | Maximum reachout of cube space from molecule dimensions. | No | `3.0` | 
| `POINTS`  | Integer*3 | Manual override of cube meshs | No | Defined by `RES` | 
| `STEPS`  | Double*3 | Manual override of grid steplength | No | Defined by `RES` | 

### Cube Control Settings
The following keywords handle which cubes are generated for a given method.  These can be globally specified in the `[CUBE]` section, or in the method specific `[SCF.CUBE]` or `[MCSCF.CUBE]` sections.  

Options set in the `[CUBE]` section become global defaults, but may be overwritten in method specific sections (see examples below)

| Keyword | Type | Description | Required? | Default |
| ------ | ------ | ----------- | ---------- | ----------- |
| `NAME` | String | Nametag of the output file | No | N/A |
| `DEN`  | Boolean | Whether to generate density contours | No | `False` | 
| `ORB`  | Boolean | Whether to generate orbital contours | No | `False` | 
| `MOS`  | Integer(s) | MOs to generate cube files for. | No | N/A (All are generated) |
| `ROOTS`  | Integer(s) | Roots to generate cube files for in MCSCF. | No | `GS` |
| `MAGANDPHASE` | Boolean | For complex orbital, generate magnitude and phase cubes | No | `False` (Real and Imaginary Cubes are generated) |

### The `RES` Keyword
The `RES` keyword has 3 default options: `COARSE`, `MEDIUM` and `FINE`, corresponding to 3/6/12 steps in 1 Å.

### The `ROOTS` Keyword
The `ROOTS` keyword is used for MCSCF calculations to specify which roots should have cubes generated. Available options are:

| Input Value | Description |
| ------ | ------ |
| `GS` | Generates cubes for only the lowest energy root |
| `ALL` | Generates cubes for all CI roots |
| `AVERAGE` | Generates one cube for the State Averaged wavefunction density |
| Integer(s) | A user specified list of CI roots to generate cubes for |

## Examples

Generate cubes after SCF:
```
[CUBE]
NAME = FILENAME
ORB = TRUE
DEN = TRUE
MOS = 1,2,40-44
RES = COARSE
```

Generate cubes after SCF, using the `[SCF.CUBE]` section:
```
[CUBE]
RES = MEDIUM

[SCF.CUBE]
ORB = TRUE
DEN = TRUE
```

Generate MCSCF density cubes, but not SCF:
```
[CUBE]
RES = FINE
DEN = TRUE

[SCF.CUBE]
DEN = FALSE

[MCSCF.CUBE]
NAME = FILENAME
ROOTS = 1-3,5,6
```
this can alternatively be achieved with
```
[CUBE]
RES = FINE

[MCSCF.CUBE]
NAME = FILENAME
DEN = TRUE
ROOTS = 1-3,5,6
```

Generate cubes with a custom resolution.  These resolution settings provide a 1-D cut through the Z axis, with 1000 points spaced 0.01 apart
```
[CUBE]
POINTS = 1,1,1000
STEPS  = 0.0,0.0,0.01
ORB = TRUE
DEN = TRUE
```

Generate cubes during `RT`:
```
chronusq: realtime(cubegen=50)
```
This generates cube file for every 50 steps. For RT, cube mesh settings are the same as reference.

