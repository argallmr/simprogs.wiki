# MrSim_LineCut

1D cuts through the simulation domain are made using the `MrSim_LineCut` function.

## Vertical Cut

Below is an example of how to take a 1D vertical cut of `'Te_xx'`. What "vertical" means depends on the `ORIENTATION` property of the simulation object you are creating. For 2D simulations in an `XZ` orientation, the vertical direction is `Z` and the horizontal direction is `X`. Similar definitions hold for `XY` and `YZ` orientations.

```
;Describe the simulation and data domain
theSim = 'Asymm-Scan/By1'
time   = 30
xrange = [250, 500]
zrange = [-30,  30]

;Describe the cuts
name = 'Te_xx'
cuts = [321.0, 435.0]

;Create the plot
win = MrSim_LineCut(theSim, name, cuts, time, $
                    XRANGE = xrange, $
                    ZRANGE = zrange)
```

_Any_ keyword accepted by `MrSim_Create` can be used, so, for example, if you want the units to be `di` instead of `de`, or the coordinate system to be `Magnetopause` instead of `Simulation`, you can.

![Vertical Cuts](https://raw.githubusercontent.com/wiki/argallmr/simprogs/images/Asymm-Scan-By1_LineCut_2Vert_250x500-30z30.png)