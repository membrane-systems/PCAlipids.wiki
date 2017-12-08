**Description**: Carry out the PCA of the concatenated trajectory.

**Input**: Concatenated trajectory file and structure file.

**Output**: Files with eigenvalues, eigenvectors and covariance matrix.

**Parameters**:

**Required**:
* -f \<input trajectory file> 
* -t \<input topology file>

**Optional**:
* -oeval \<output file with eigenvalues>
* -oevec \<output file with eigenvectors>
* -ocov \<output file with covariance matrix> 

**Files**:
* covar.dat - covariance matrix
* eigenval.xvg - eigenvalues
* eigenvec.xvg - eigenvectors

**Example**

```bash 
$ pcalipids covar -f concatenated.xtc -t average.pdb
```

**Source**

[covar.py](https://github.com/membrane-systems/PCAlipids/blob/master/scr/PCA.py) - source code