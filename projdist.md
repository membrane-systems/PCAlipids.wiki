**Description**: Drawing the distribution of projections onto the main components.

**Input**: File with projections.

**Output**: Figures with probability density distributions.

**Parameters**:

**Required**:
* -p \<input file with projections>

**Optional**:
* -first \<number of the first principal component>
* -last \<number of the last principal component>

**Example**:

```bash 
$ pcalipids projdist -p projections -first 1 -last 10
```

[projdist.py](https://github.com/membrane-systems/PCAlipids/blob/master/scr/proj_dist_s.py) - source code