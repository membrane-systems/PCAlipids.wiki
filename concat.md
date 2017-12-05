**Description**: Creates a concatenated trajectory.

**Input**: Trajectory file and structure file. Optional: reference structure for alignment, starting frame, frame step.

**Output**: Trajectory file and topology file for single lipid molecule.

**Parameters**:

***Required***:
* -f \<input trajectory file> 
* -t \<input topology file> 

***Optional***:
* -ref \<reference structure>
* -stride \<positive integer; step of reading frames> 
* -dt \<time in ps; number to determine from which frame to read the trajectory>
* -oc \<output trajectory file> - concatenated trajectory
* -oa \<output topology file> - average structure calculated from the concatenated trajectory
* -l \<lipid name> - (example POPC)
* -sf <time in ps> - start frame

**Example**
```bash 
$ pcalipids concat -f trajectory.xtc -t structure.pdb -ref reference.pdb -stride 10 -dt 500 -oc concatenated.xtc 
```

**Source**

[concat.py](https://github.com/membrane-systems/PCAlipids/blob/master/scr/con_traj.py) - source code