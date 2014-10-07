# MrSim_Create #

Once you decide which simulation to view, create a simulation object. For this example, we will use `'MiMe1836/By00'`, a real-mass-ratio symmetric simulation with zero guide-field. In creating the object, information about the simulation will be printed to the display.

```
IDL> oSim = MrSim_Create('mime1836/By00')
% MRSIM2D::INIT: 
    DTxWCI          = 2.00
    # t-slices      = 56
    Simulation Size = 5120 x 1 x 5120
    Sim Size (de)   = 856 x 0 x 856
    m_i / m_e       = 1836.000000
```

The `.gda` field and moment files contain 56 time slices with an 856de extent spread over 5120 cells in the x- and z-directions. The simulation time `t`, in term of the ion cyclotron frequency `wci`, is determined by multiplying dtxwci by the time slice `ti`: `t*wci = dtxwci * ti`.

Let's pick a reasonable time and spacial domain, then create a 2D plot of `By` to see what the simulation looks like:

```
oSim.time   = 45
oSim.xrange = [ 300, 550]
oSim.zrange = [-100, 100]
win         = MrSim_ColorSlab(oSim, 'By', C_NAME='Ay')
```

![By for simulation 'MiMe1836/By0.0'](https://raw.githubusercontent.com/wiki/argallmr/simprogs/images/mime1836-By00_t45_By_300x550-100z100.png)

## Units ##
Now, say we want our units to be `di` instead of `de` (ion as opposed to electron inertial length). For this, use the `ION_SCALE` keyword. Notice that your _x_- and _z_- ranges must change by a factor of `1/sqrt(mi/me)`:

```
time   = 45
xrange = [ 300, 550] / sqrt(1836)
zrange = [-100, 100] / sqrt(1836)
oSim   = MrSim_Create('mime1836/By00', time, /ION_SCALE, XRANGE=xrange, ZRANGE=zrange)
win    = MrSim_ColorSlab(oSim, 'By', C_NAME='Ay')
```

![Ion Scale: 'MiMe1836/By0.0'](https://raw.githubusercontent.com/wiki/argallmr/simprogs/images/mime1836-By00_t45_By_300x550-100z100_ion.png)

Note that you can switch back and forth between ion and electron scales with the `SetScale` method. If the ASCII info file is available, you can retrieve the mass ratio from the `GetInfo` method.


```
time   = 45
xrange = [ 300, 550]
zrange = [-100, 100]
oSim   = MrSim_Create('mime1836/By00', time, XRANGE=xrange, ZRANGE=zrange)
oSim  -> SetScale, /ION_SCALE
win    = MrSim_ColorSlab(oSim, 'By', C_NAME='Ay')
```

If the ASCII info file is available, you can retrieve the mass ratio and any other parameter contained therein with the `GetInfo` method.

```
oSim -> GetInfo, MI_ME=mi_me
print, mi_me
       1836.0000
```

## Coordinate Systems ##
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
| ![Magnetopause Jey 'MiMe1836/By0.0'](https://raw.githubusercontent.com/wiki/argallmr/simprogs/images/mime1836-By00_t45_Jey_300x550-100z100_MP.png) | ![Magnetotail Jey 'MiMe1836/By0.0'](https://raw.githubusercontent.com/wiki/argallmr/simprogs/images/mime1836-By00_t45_Jey_300x550-100z100_tail.png) |

Again, the _x_- and _z_-ranges have changed to reflect the new coordinate system:

```
print, oSim.xRange, oSim.zRange
      -300.00000      -550.00000
      -100.00000       100.00000
```

### Definitions ###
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