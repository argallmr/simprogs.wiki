## 2D Color Plots

2D color images are made using the `MrSim_ColorSlab` function. With this function, you can also overlay contours, vector fields, and horizontal and vertical lines.

## Simple Example

Below is an example of how to create a 2D color plot of `'Pe_xx'` without first creating a simulation object. On top of the image, I will draw contour lines of `'Ay'`.

```
;Describe the simulation and data domain
theSim = 'Asymm-Scan/By0'
time   = 28
xrange = [320, 420]
zrange = [-20, 20]

;Describe the 2D image we want to create
name   = 'Pe_xx'
c_name = 'Ay'

;Create the plot
win = MrSim_ColorSlab(theSim, name, time, $
                      C_NAME = c_name, $
                      XRANGE = xrange, $
                      ZRANGE = zrange)
```

_Any_ keyword accepted by `MrSim_Create` can be used, so, for example, if you want the units to be `di` instead of `de`, or the coordinate system to be `Magnetopause` instead of `Simulation`, you can.


![Simple Example](https://raw.githubusercontent.com/wiki/argallmr/simprogs/images/Asymm-Scan-By0_ColorSlab_Pexx_320x420-20z20.png)


## Simple Example Using a Simulation Object

Here, I will create the same 2D plot as in the previous example, but this time using a simulation object.

```
;Describe the simulation and data domain, then make the simulation object.
simName = 'Asymm-Scan/By0'
time    = 28
xrange  = [320, 420]
zrange  = [-20, 20]
theSim  = MrSim_Create(simName, time, XRANGE=xrange, ZRANGE=zrange)

;Describe the 2D image we want to create
name   = 'Pe_xx'
c_name = 'Ay'

;Create the plot
win = MrSim_ColorSlab(theSim, name, $
                      C_NAME = c_name, $
                      XRANGE = xrange, $
                      ZRANGE = zrange)
```


## Adding Lines

Often, we want to see how a quantity behaves along a 1D cut through the simulation domain. To illustrate where the 1D cuts occur within the 2D domain, we can draw vertical and horizontal lines on top of the 2D image. 

```
;Describe the simulation and data domain
theSim = 'Asymm-Scan/By0'
time   = 28
xrange = [320, 420]
zrange = [-20, 20]

;Describe the 2D image we want to create
name        = 'Pe_xx'
c_name      = 'Ay'
horiz_lines = [ -6.0,  -1.0,   4.0]
vert_lines  = [350.6, 367.6, 384.6]
line_color  = ['Red', 'Orange', 'Yellow', 'Green', 'Blue', 'Purple']

;Create the plot
win = MrSim_ColorSlab(theSim, name, time, $
                      C_NAME      = c_name, $
                      HORIZ_LINES = horiz_lines, $
                      LINE_COLOR  = line_color, $
                      VERT_LINES  = vert_lines, $
                      XRANGE      = xrange, $
                      ZRANGE      = zrange)
```

Horizontal lines are drawn after vertical lines, so the horizontal line colors are last in the `LINE_COLORS` array.

![2D Image with Lines](https://raw.githubusercontent.com/wiki/argallmr/simprogs/images/Asymm-Scan-By0_ColorSlab_Pexx_lines_320x420-20z20.png)


## Adding Vector Fields

Vector fields such as the electron velocity field can also be added onto the 2D image.

```
;Describe the simulation and data domain
theSim = 'Asymm-Scan/By0'
time   = 28
xrange = [320, 420]
zrange = [-20, 20]

;Describe the 2D image we want to create
name     = 'Pe_xx'
c_name   = 'Ay'
fraction = 0.002
vx_name  = 'Uex'
vy_name  = 'Uez'

;Create the plot
win = MrSim_ColorSlab(theSim, name, time, $
                      C_NAME   = c_name, $
                      FRACTION = fraction, $
                      VX_NAME  = vx_name, $
                      VY_NAME  = vy_name, $
                      XRANGE   = xrange, $
                      ZRANGE   = zrange)
```

![2D Image with Vector Field](https://raw.githubusercontent.com/wiki/argallmr/simprogs/images/Asymm-Scan-By0_ColorSlab_Pexx_vectors_320x420-20z20.png)


## More Than One Image

More than one image can be plotted in a single window. Below, I will display `'ne'`, `'Jey'`, and `'Dng'` stacked vertically in the same window. For this, I will return the simulation object when making the first plot, then use it to make all other plots.

```
;Describe the simulation and data domain
theSim = 'Asymm-Scan/By0'
time   = 28
xrange = [320, 420]
zrange = [-20, 20]

;Overplot contours of 'Ay' for all plots
c_name   = 'Ay'

;Create the plot
win = MrSim_ColorSlab(theSim, 'ne', time, $
                      C_NAME     = c_name, $
                      SIM_OBJECT = oSim, $
                      XRANGE     = xrange, $
                      ZRANGE     = zrange)

;Do not refresh the window while making changes to it (saves time).
win -> Refresh, /DISABLE

;Resize the window to make it taller.
win.YSIZE = 550

;Add a plot of Jey
!Null = MrSim_ColorSlab(oSim, 'Jey', /CURRENT, C_NAME=c_name)

;Add a plot of Dng
!Null = MrSim_ColorSlab(oSim, 'Dng_e', /CURRENT, C_NAME=c_name)

;Refresh the window
win -> Refresh
```

![3 Stacked Images](https://raw.githubusercontent.com/wiki/argallmr/simprogs/images/Asymm-Scan-By0_ColorSlab_3Stack_320x420-20z20.png)


## Complete Example

All graphics and windows are made using the MrWindow library. To illustrate some useful features of that library, I will use the above example as a template in creating four 2D images in a 2x2 layout.

```
;Describe the simulation and data domain
theSim = 'Asymm-Scan/By0'
time   = 28
xrange = [320, 420]
zrange = [-20, 20]

;Overplot contours of 'Ay' for all plots
c_name   = 'Ay'

;Create the plot
win = MrSim_ColorSlab(theSim, 'ne', time, $
                      C_NAME     = c_name, $
                      SIM_OBJECT = oSim, $
                      XRANGE     = xrange, $
                      ZRANGE     = zrange)

;Do not refresh the window while making changes to it (saves time).
; - To see how everything works, omit this line and copy + paste the following lines 1-by-1
win -> Refresh, /DISABLE

;Resize the window to make it taller and wider.
win.XSIZE = 800
win.YSIZE = 550

;Add a plot of Jey
!Null = MrSim_ColorSlab(oSim, 'Jey', /CURRENT, C_NAME=c_name)

;Add a plot of Dng
!Null = MrSim_ColorSlab(oSim, 'Dng_e', /CURRENT, C_NAME=c_name)

;Add a plot of By
!Null = MrSim_ColorSlab(oSim, 'By', /CURRENT, C_NAME=c_name)

;See information about everything in the window (prints to command window)
print, win

;Move Dng and By into the second column. Trim empty rows.
win['Color Dng_e'] -> SetLayout, [2,1]
win['Color By']    -> SetLayout, [2,2]
win                -> TrimLayout

;Increase space between images
win.YGAP = 0.5
win.XGAP = 19

;Do not display X-Axis information for the top row
win['Color ne']    -> SetProperty, XTICKFORMAT='(a1)', XTITLE=''
win['Color Dng_e'] -> SetProperty, XTICKFORMAT='(a1)', XTITLE=''

;Do not display titles on the bottom row
win['Color Jey'].TITLE = ''
win['Color By'].TITLE  = ''

;Refresh the window
win -> Refresh
```

![Complete Example](https://raw.githubusercontent.com/wiki/argallmr/simprogs/images/Asymm-Scan-By0_ColorSlab_Complete_320x420-20z20.png)