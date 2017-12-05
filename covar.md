**Description**: Carry out the PCA of the concatenated trajectory.

**Input**: Concatenated trajectory file and structure file. Optional: two positive integers to defining the range of principal components for the analysis.

**Output**: Files with eigenvalues, eigenvectors, covariance matrix and projections.

**Parameters**:

***Required***:
* -f \<input trajectory file> 
* -t \<input topology file>

***Optional***:
* -first \<number of the first principal component> 
* -last \<number of the last principal component>
* -oeval \<output file with eigenvalues>
* -oevec \<output file with eigenvectors>
* -ocov \<output file with covariance matrix> 
* -op \<output file with projections>

**Default files**:
* covar.dat - covariance matrix
* eigenval.xvg - eigenvalues
* eigenvec.xvg - eigenvectors
* projection.xvg - projections of trajectory on principal components

**Example**

```bash 
$ pcalipids covar -f concatenated.xtc -t average.pdb -first 5 -last 10 -op proj.xvg 
```

**Source**

[covar.py](https://github.com/membrane-systems/PCAlipids/blob/master/scr/PCA.py) - source code