# Adding a Simulation

Simulations can be added by editing `MrSim_Which.pro`. The primary procedure, `MrSim_Which`, has several helper functions within the file to return simulation-specific information. You must add information to each one of these programs in order for a new simulation to be recognized. The new information and where to add it is outlined in the table below. Once updated, all other programs should operate as normal.

Property     | Function                 | Description                                                 |
-------------|--------------------------|-------------------------------------------------------------|
Name         | MrSim_Which              | Name of the simulation (usually related to its path).       |
Number       | MrSim_Which              | Number of the simulation (consecutive, from last entry).    |
Directory    | MrSim_Which              | Directory in which `.gda` moment and field data is stored.  |
Dimension    | MrSim_Which              | Dimension of the simulation: `'2D'` or `'3D'`.              |
Symmetric    | MrSim_Which              | Symmetric simulation? `'yes'` or `'no'`.                    |
Binary_Info  | MrSim_Which_Binary_Info  | Path to the binary `info` file.                             |
Ascii_Info   | MrSim_Which_Ascii_Info   | Path to the ASCII `info` file.                              |
dt*w_ci      | MrSim_Which_dtxwci       | Time step between saves (see below)                         |
eCountFactor | MrSim_Which_eCountFactor | Multiplication factor for electron counts (see below)       |
eFile        | MrSim_Which_eFile        | Path to electron `.bin` file (see below).                   |
fMapDir      | MrSim_Which_fMapDir      | Directory in which to find fMap files (see below).          |

## Description of Properties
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