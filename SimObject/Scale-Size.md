# Scale Size #
Now, say we want our units to be `di` instead of `de` (ion as opposed to electron inertial length). For this, use the `ION_SCALE` keyword. Notice that your _x_- and _z_- ranges must change by a factor of `1/sqrt(mi/me)`:

```
time   = 45
xrange = [ 300, 550] / sqrt(1836)
zrange = [-100, 100] / sqrt(1836)
oSim   = MrSim_Create('mime1836/By00', time, /ION_SCALE, XRANGE=xrange, ZRANGE=zrange)
win    = MrSim_ColorSlab(oSim, 'By', C_NAME='Ay')
```

![Ion Scale: 'MiMe1836/By0.0'](https://raw.githubusercontent.com/wiki/argallmr/simprogs/SimObject/images/mime1836-By00_t45_By_300x550-100z100_ion.png)

You can switch back and forth between ion and electron scales with the `SetScale` method.


```
;Create the simulation object
time   = 45
xrange = [ 300, 550]
zrange = [-100, 100]
oSim   = MrSim_Create('mime1836/By00', time, XRANGE=xrange, ZRANGE=zrange)

;Change to ion scales
oSim -> SetScale, /ION_SCALE
win   = MrSim_ColorSlab(oSim, 'By', C_NAME='Ay')
```

**Note** that this option is available only if the ASCII info file exists. It is from there that the value of MI_ME is taken. You can retrieve the mass ratio and any other parameter contained therein with the `GetInfo` method.

```
oSim -> GetInfo, MI_ME=mi_me
print, mi_me
       1836.0000
```