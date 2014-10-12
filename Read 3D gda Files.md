# Read 3D Data

To read a 2D slice from 3D field and moment `gda` files, use `MrSim_Read3Dgda.pro`. It is a function that accepts the following

| Input  | Description |
|:-------|:------------| 
| theSim | Simulation name, number, or object             |
| name   | Name of the data product to read (e.g. `'By'`) |
| tIndex | Time-slice at which the data is to be read.    |

You can also specify various other options

| Keywords     | Description |
|:-------------|:------------| 
| Coord_System | Coordinate system in which to transform data.    |
| Directory    | Directory in which .gda files are saved.         |
| nSmooth      | Number of points to smooth.                      |
| Orientation  | Orientation of the 2D slice.                     |
| Sim_Object   | Returns the simulation object used to read data. |
| XRange       | X-range over which to read the data.             |
| YRange       | Y-range over which to read the data.             |
| ZRange       | Z-range over which to read the data.             |

For more information about each option, see comments in the program.

## Example
To read data in a plane other than the `XZ` plane (the default), we must use a 3D simulation. So, the `'Asymm-3D'` simulation will be used in the following examples. First, let's read data in the XY-plane. By default, the entire simulation domain is read. For a subregion, use the `[XYZ]RANGE` keywords. For the 3rd dimension (in this case, _z_), `ZRANGE[0]` will be used for the location of the slice.

```
;Which data?
name        = 'By'
orientation = 'XY'
time        = 108090
zrange      = [2.4,  15.0]

;Read the data
data = MrSim_Read3Dgda('Asymm-3D', name, time, $
                       ORIENTATION = orientation, $
                       ZRANGE      = zrange)
```

All ranges are specified in units of `de` unless the `ION_SCALE` property is set, in which case ranges must be given in units of `di`. 2D slices can be taken in the XY, XZ, and YZ-planes. Set `ORIENTATION = {'XY' | 'XZ' | 'YZ'}`.

## Alternatives

A lot of information from the `info` files are needed to read data, so ultimately a simulation object has to be made. `MrSim_Read3Dgda` does everything for you, but if you have an object and want to use it to read data, then the `ReadMoment` method will do the job. It can be found in `MrSim3D__Define.pro` and takes exactly the same inputs as `MrSim_Read3Dgda`.


```
;Which data?
name        = 'By'
orientation = 'XY'
time        = 108090
zrange      = [2.4,  15.0]

;Read the data
oSim = MrSim_Create('Asymm-3D')
data = oSim -> ReadMoment(name, time, $
                          ORIENTATION = orientation, $
                          ZRANGE      = zrange)
```
