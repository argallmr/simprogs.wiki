# Creating the Simulation Object
Knowing the name or number of a simulation, we can create a simulation object with the `MrSim_Create` function. For this example, let's create an object for the `'Asymm-Large-2D-NEW'` simulation for time-index 28 over the region surrounding the X-line

```
oSim = MrSim_Create('Asymm-Large-2D-NEW', 28, XRANGE=[345,390], ZRANGE=[-10,8])
```

Another way of doing this is to create the simulation object, then set the properties:

```
oSim = MrSim_Create('Asymm-Large-2D-NEW')
oSim.time   = 28
oSim.XRANGE = [345,390]
oSim.ZRANGE = [-10,8]
```

This latter method of changing object properties is useful if you decide to focus on a different region or time-slice.

In creating the object, information about the simulation will be printed to the display.

```
% MRSIM2D::INIT: 
    DTxWCI          = 2.00
    # t-slices      = 46
    Simulation Size = 3072 x 1 x 2048
    Sim Size (de)   = 750 x 0 x 250
    m_i / m_e       = 100.000000
```

The `.gda` field and moment files contain 46 time slices, each 750x250de large in the _x_- and _z_-directions, spread over 3072x2048 grid cells. The simulation time, _t_, in term of the ion cyclotron frequency, _wci_, is determined by multiplying, _dtxwci_, by the time slice, _ti_: `t*wci = dtxwci * ti`.

A quick visualization shows what the simulation looks like:

```
oWin = MrSim_ColorSlab(oSim, 'Jey', C_NAME='Ay')
```

![Jey 'Asymm-Large-2D-NEW'](https://raw.githubusercontent.com/wiki/argallmr/simprogs/SimObject/images/asymm-large-2D-new_Jey_345x390-10z8.png)


## Cleaning up
When you are finished with the simulation object, make sure to destroy it to free memory.

```
Obj_Destroy, oSim
```