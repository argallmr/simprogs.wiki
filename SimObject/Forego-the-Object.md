## Forego the Object
None of the plotting programs in the `SimProgs` library require a simulation object (but it is faster if you use one). You can use any keyword accepted by `MrSim_Create` to setup the simulation to display data as you wish. As an example, I can create a 2D color plot with just the name (or number) of the simulation.

```
IDL> win = MrSim_ColorSlab('Asymm-Large-2D-NEW', 'By', 18, $
                           C_NAME = 'Ay', $
                           ZRANGE = [130.0, 185.0], $
                           XRANGE = [  6.0,  -4.5], $
                           /ION_SCALE, $
                           COORD_SYSTEM = 'Magnetopause')
```

![Example using the simulation object to create a 2D color image](https://raw.githubusercontent.com/wiki/argallmr/simprogs/SimObject/images/asymm-large-2D-new_By_130x185_6z-4_ion_MP.png)

Another option is to use a plotting routine to create your simulation object for you. Retrieve the simulation object with the `SIM_OBJECT` keyword. Then, the next time you want to plot, pass the already-configured object:

```
IDL> win1 = MrSim_ColorSlab('Asymm-Large-2D-NEW', 'By', 18, $
                            C_NAME = 'Ay', $
                            ZRANGE = [130.0, 185.0], $
                            XRANGE = [  6.0,  -4.5], $
                            /ION_SCALE, $
                            COORD_SYSTEM = 'Magnetopause', $
                            SIM_OBJECT = oSim)
IDL> win2 = MrSim_ColorSlab(oSim, 'Jey', C_NAME='Ay')
```

|  By | Jey |
|:---:|:---:|
|![By](https://raw.githubusercontent.com/wiki/argallmr/simprogs/SimObject/images/asymm-large-2D-new_By_130x185_6z-4_ion_MP.png) | ![Jey](https://raw.githubusercontent.com/wiki/argallmr/simprogs/SimObject/images/asymm-large-2D-new_Jey_130x185_6z-4_ion_MP.png) |