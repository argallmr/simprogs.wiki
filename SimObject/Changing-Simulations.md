# Changing Simulations
If you want to change to the `'Asymm-Scan/By1'` simulation, for example, use the `SetSim` method.

```
IDL> oSim -> SetSim, 'Asymm-Scan/By1'
IDL> Print, oSim.SIMNAME
Asymm-Scan/By1
```

You will then need to set the time and ranges of interest

```
oSim.time   = 30
oSim.xrange = [420, 450]
oSim.zrange = [-10, 10]
```

Note that you can do this only for simulations of the same dimension, i.e. from a 2D simulation to another 2D simulation. You cannot change from a 2D simulation to a 3D simulation or vice versa. For that, you will need to create a new simulation object.