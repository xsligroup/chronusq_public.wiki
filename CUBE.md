## Table of contents
 
- [Details](#details)
- [Keywords](#keywords)
  - [The `RES` Keyword](#the-res-keyword)
- [Example](#example)

## Details

ChrounsQ applies a built-in Cubegen functionality to visualize particle density and molecular orbitals, controlled by the `CUBE` input section. Cube files will also be generated for quantum protons if used under NEO. 


## Keywords

| Keyword | Type | Description | Required? | Default |
| ------ | ------ | ----------- | ---------- | ----------- |
| `NAME` | String | Nametag of the output file | No | N/A |
| `DEN`  | Boolean | Whether to generate density contours | No | `False` | 
| `ORB`  | Boolean | Whether to generate orbital contours | No | `False` | 
| `MOS`  | Integer(s) | MOs to generate cube files for. | No | N/A (All are generated) |
| `RES`  | String | Resolution of the cube file. | No | `COARSE` | 
| `PADDING`  | Double precision float | Maximum reachout of cube space from molecule dimensions. | No | `3.0` | 
| `POINTS`  | Integer*3 | Manual override of cube meshs | No | Defined by `RES` | 
| `STEPS`  | Double*3 | Manual override of grid steplength | No | Defined by `RES` | 

### The `RES` Keyword
The `RES` keyword has 3 default options: `COARSE`, `MEDIUM` and `FINE`, corresponding to 3/6/12 steps in 1 Å.

## Example

Generate cubes after SCF:
```
[CUBE]
name = filename
orb = true
den = true
MOS = 1,2,40-44
RES = COARSE
```
Generate cubes during `RT`:
```
chronusq: realtime(cubegen=50)
```
This generates cube file for every 50 steps. For RT, cube mesh settings are the same as reference.

