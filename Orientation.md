# Orientation
For simulations in 3D, images of data quantities can be visualized in the XY-, XZ-, and YZ-planes. This involves the `ORIENTATION` property. For this examples below, we will use the `'Asymm-3D'` simulation.

## XZ-Plane

By default, `ORIENTATION='XZ'` so that data is shown in the reconnection plane. To specify the orientation explicitly, use the `ORIENTATION` keyword in `MrSim_Create`.

```
;Create the Simulation Object
name        = 'Jey'
time        = 108090
orientation = 'XZ'
yrange      = [425, 425]
oSim        = MrSim_Create('Asymm-3D', time, YRANGE=yrange, ORIENTATION=orientation)

;Display the data
win = MrSim_ColorSlab(oSim, 'Jey')
```

![Jey in XZ Plane](https://raw.githubusercontent.com/wiki/argallmr/simprogs/SimObject/images/Asymm-3D_t108090_y425_Jey_0x850-175z175.png)

Note that because we did not specify `[XZ]RANGE`, the entire simulation domain was displayed. When selecting a y-position at which to read the 2D data slice, `YRANGE[0]` is used. In this case, `YRANGE[0]=425`. Ranges are specified in units of _de_ unless the `ION_SCALE` property is set, in which case the units are _di_.

## XY-Plane

In a similar manner, data can be displayed in the XY-plane. From the above image, we can see the reconnection current layer to be centered on `Z = 2.4` _de_, so that is where we will take our XY-slice. In this example, though, we will take the approach of setting object properties of the simulation object created in the previous example. Note that we will have to change the y- and z-ranges.

```
;Change Properties
oSim.Orientation = 'XY'
oSim.YRange      = [0.0, 850.0]
oSim.ZRange      = [2.4,  15.0]

;Display the data
win = MrSim_ColorSlab(oSim, 'Jey')
```

![Jey in XY Plane](https://raw.githubusercontent.com/wiki/argallmr/simprogs/SimObject/images/Asymm-3D_t108090_z2-4_Jey_0x850_0y850.png)

## YZ-Plane

Again from the first example, we see the current layer concentrated near `X=470` _de_. We will create our 2D slice in the YZ-plane there. Instead of using a simulation object directly, we will instead use the simulation name to display the data to illustrate the third method of doing so.

```
;Describe the slice to be taken.
name        = 'Jey'
orientation = 'YZ'
time        = 108090
xrange      = [470, 600]
zrange      = [-20,  50]

;Create a figure.
win = MrSim_ColorSlab('Asymm-3D', name, time, $
                      ORIENTATION = orientation, $
                      XRANGE      = xrange, $
                      ZRANGE      = zrange)
```

![Jey in YZ Plane](https://raw.githubusercontent.com/wiki/argallmr/simprogs/SimObject/images/Asymm-3D_t108090_x470_Jey_0y850-20z50.png)