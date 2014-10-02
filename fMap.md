**fMaps** are IDL save files that contain pointers into the electron distribution files (eFiles, for short). eFiles can be quite large and reading through them from start to finish takes a long time. By creating an fMap, you break the eFile into smaller chucks and create pointers to each chunk. Then, when it comes time to read data, you can skip ahead in the file and read only the chunks you need.

Below is an example of how to create an fMap for the `'Asymm-3D'` simulation.

```
;eFile name & where to save the fMap
eFile    = '/data2/Asymm-3D/data/electrons-y650.bin'
save_dir = '/home/argall/simulations/Asymm-3D/'

;Read the particle data
MrSim_Create_fMap, eFile, SAVE_DIR=save_dir, /VERBOSE
```

The `VERBOSE` keyword will show you the progress. When finished, it will also tell you the region over which you have particle data.