## Recommended computer specs
+ For every core to be utilized, there should be at lease 1 GB of RAM
+ For large sessions, a drive of at least 1 TB is recommended for storing data in uncompressed HDF5

## Performance
On a laptop with the following specifications:
+ Intel(R) Pentium(R) CPU  N3710  @ 1.60GHz   1.60 GHz
+ 4.00 GB (3.83 GB usable, 2 GB free)
+ 64-bit operating system, x64-based processor
+ Intel(R) GPU

the following can be achieved;

### PIV Challenge 2001 case A (1280x1040 px):
Settings:
+ Local normalization filter: s1 = 2, s2 = 1, values < 0 set to zero
+ Intensity cap: std mult = 2
+ Interrogation windows: 64x64>32x32>16x16
+ Overlap: 32x32>16x16>12x12 (50%>50%>75%)
+ Default pass validation and post-processing

1 core speed: 0.187 millisecond(s)/vector

### PIV Challenge 2003 case A (992x1004 px):
Settings:
+ Local normalization filter: s1 = 2, s2 = 1, values < 0 set to zero
+ Intensity cap: std mult = 2
+ Interrogation windows: 64x64>32x32>16x16
+ Overlap: 32x32>16x16>8x8 (50%>50%>50%)
+ Default advanced settings, pass validation and post-processing

1 core speed: 0.423 millisecond(s)/vector

4 cores speed: 0.251 millisecond(s)/vector