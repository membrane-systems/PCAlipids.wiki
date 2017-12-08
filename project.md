**Description**: Calculates projections.

**Input**: Concatenated trajectory file, structure file, average structure and eigenvectors. Optional: two positive integers to defining the range of principal components for the analysis.

**Output**: File with projections.

**Parameters**:

**Required**:
* -f \<input trajectory file> 
* -t \<input topology file>
* -ia \<input average structure>
* -ievec \<input eigenvectors>

**Optional**:
* -first \<number of the first principal component> 
* -last \<number of the last principal component>
* -op \<output file with projections>

**Files**:
* proj.xvg - projections of trajectory on principal components

**Example**

```bash 
$ pcalipids project -f concatenated.xtc -t average.pdb -ia ref_struct.pdb -ievec eigenvec.xvg - first 1 -last 10 - op proj.xvg
```

[project.py](https://github.com/membrane-systems/PCAlipids/blob/master/scr/project.py) - source code