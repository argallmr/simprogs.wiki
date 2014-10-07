## Coordinate Systems #
Often simulations must be displayed in the context of geophysical applications, such as magnetopause or magnetotail reconnection. The `COORD_SYSTEM` property allows you to switch between these systems. For example, to display electron current density at the magnetopause, 

```
time   = 45
xrange = [100, -100]
zrange = [300,  550]
oSim   = MrSim_Create('mime1836/By00', time, COORD_SYSTEM='Magnetopause', XRANGE=xrange, ZRANGE=zrange)
win    = MrSim_ColorSlab(oSim, 'Jey', C_NAME='Ay')
```

Note that `XRANGE` and `ZRANGE` are switched from the simulation coordinates examples above. This is because at the magnetopause _z_ is along the tangential magnetic field. Note also that `XRANGE` is ordered `[max, min]` as the sun is to the left along the positive _x_-axis.

To convert to from our current mangetopause coordinate system to one of the magnetotail:

```
oSim.Coord_System = 'Magnetotail'
win               = MrSim_ColorSlab(oSim, 'Jey', C_NAME='Ay')
```
| Magnetopause  | Magnetotail  |
|---------------|--------------|
| ![Magnetopause Jey 'MiMe1836/By0.0'](https://raw.githubusercontent.com/wiki/argallmr/simprogs/SimObject/images/mime1836-By00_t45_Jey_300x550-100z100_MP.png) | ![Magnetotail Jey 'MiMe1836/By0.0'](https://raw.githubusercontent.com/wiki/argallmr/simprogs/SimObject/images/mime1836-By00_t45_Jey_300x550-100z100_tail.png) |

Again, the _x_- and _z_-ranges have changed to reflect the new coordinate system:

```
print, oSim.xRange, oSim.zRange
      -300.00000      -550.00000
      -100.00000       100.00000
```

## Definitions ##
All coordinate systems depend on how the simulation coordinates are initially configured. It is assumed that

  * **Simulation**
    * `X` points along the tangential **B** field in the upper-half plane.
    * `Z` is positive north of the mid-lane and negative below, and is normal to the tangential **B** field.
    * `Y` completes the right-handed coordinate system, out of the reconnection plane.
    * _Asymmetries_, when introduced, are such that **B** is weaker and density is stronger in the -_z_ half-plane.

With these assumptions, simulation coordinates are transformed as follows

  * **Magnetopause**
    * `Z' = X` points along the tangential **B** field in the magnetosheath, positive toward North.
    * `X' = reverse(Z)` is normal to the tangential **B** field, positive toward sun on left.
    * `Y'  = Y` completes the right-handed coordinate system, and points toward dusk.

  * **Magnetotail**
    * `X' = -X` points along the tangential **B** field in the southern half-plane, more negative away from Earth.
    * `Z' = Z` is normal to the current layer, positive to the north.
    * `Y' = Y` completes the right-handed coordinate system, and points toward dusk.