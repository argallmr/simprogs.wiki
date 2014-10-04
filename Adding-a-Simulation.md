# Adding a Simulation

Each simulation has its own configuration program to provide information required by the simulation object. These programs are located in `MrSim_Which.pro` The `MrSim_Which` procedure (at the bottom of the file) determines which simulation is requested, then gathers the information by calling the appropriate function. To add a simulation, use other simulation programs (`MrSim_Which_*`) as a template, then create a new function near the top of the file in the same manner.

The following table shows the information provided by `MrSim_Which` to aid you in adding a new simulation.

Property      | Description                                                 |
--------------|-------------------------------------------------------------|
Name          | Name of the simulation (usually related to its path).       |
Number        | Number of the simulation (consecutive, from last entry).    |
Directory     | Directory in which `.gda` moment and field data is stored.  |
Dimension     | Dimension of the simulation: `'2D'` or `'3D'`.              |
Symmetric     | Symmetric simulation? `'yes'` or `'no'`.                    |
Binary_Info   | Path to the binary `info` file.                             |
Ascii_Info    | Path to the ASCII `info` file.                              |
Ascii_Version | Version of the ASCII `info` file to use (see below)         |
dt*w_ci       | Time step between saves (see below)                         |
eCountFactor  | Multiplication factor for electron counts (see below)       |
eFile         | Path to electron `.bin` file (see below).                   |
fMapDir       | Directory in which to find fMap files (see below).          | 

## More Details
**dt*wci**

Time interval between save points. It converts from the time-index `ti` -- time-slice within the `.gda` file -- and the actual simulation time (normalized by the ion cyclotron frequency) `twci`.

```
twci = ti * dtxwci
```

**eCountFactor**

To save space, normally only half of the electrons are saved. `eCountFactor` in this case would be `2`, meaning that we have to multiply electron counts by a factor of `2` in order to report that actual number. This is important for making particle distribution functions, where we count the number of particles in a given region of (phase-)space.

```
actual_counts = counts * eCountFactor
```

**eFile**

Electrons are saved for a given time-slice (and y-slice for 3D simulations). This makes guessing their names difficult. For each electron file, add an entry so that it can be found.

**fMapDir**

Electron files are often gigantic, so are broken into chunks to save time when reading a small portion of the file. Maps between each chunk and the actual location within the file (i.e. `fMap`'s), are stored as `.sav` files. You can create `fMap`s with `MrSim_Create_fMap`. Update the `fMapDir` to make reading files a lot faster.

**ASCII Version**

If you edit `MrSim_Which` and none of the examples work, it is possible that the parameters in the ASCII info file are in a different order than anticipated. As a temporary solution, use the `BINARY` keyword when calling `MrSim_Create`. This will cause `MrSim_Create` to read the binary `info` file instead of the ASCII version. For a more permanent solution, and to enable all of the features available, look in `MrSim_ReadAsciiInfo.pro` and pick/add the ASCII version that suites your purpose.