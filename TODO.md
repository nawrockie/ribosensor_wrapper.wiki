- port output file handling from dnaorg to ribotyper and use in ribosensor and ribotyper
- --skipsearch should not have to partition the sequence file

- 9/14/18: non-essential sensor files (I think the entire sensor-<n>-out subdirs) should be removed upon exiting, these are a significant fraction of total size of all output files

- 9/14/18: incorporate -p from ribotyper into ribosensor (means I need it in 16S_sensor too)

- See ribotyper TODO wiki page