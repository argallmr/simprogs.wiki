# MrSim_LineCut

1D cuts through the simulation domain are made using the `MrSim_LineCut` function.

## Vertical Cut

Below is an example of how to take a 1D vertical cut of `'Te_xx'`. What "vertical" means depends on the `ORIENTATION` property of the simulation object you are creating. For 2D simulations in an `XZ` orientation, the vertical direction is `Z` and the horizontal direction is `X`. Similar definitions hold for `XY` and `YZ` orientations. One or more cut locations may be specified.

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

Any keyword accepted by `MrSim_Create` can be used, so, for example, if you want the units to be `di` instead of `de`, or the coordinate system to be `Magnetopause` instead of `Simulation`, you can.

![Vertical Cuts](https://raw.githubusercontent.com/wiki/argallmr/simprogs/images/Asymm-Scan-By1_LineCut_2Vert_250x500-30z30.png)

## Horizontal Cut

Now I will show how to create a horizontal cut and illustrate a few more features of the program. We can add a legend, change the colors of the 1D profiles, and pick a smaller range than what we chose for the simulation object.

```
;Describe the simulation and data domain
theSim = 'Asymm-Scan/By1'
time   = 30
xrange = [250, 500]
zrange = [-30,  30]

;Describe the cuts
name      = 'Te_xx'
cuts      = [ -1.0,   5.0]
cut_range = [300.0, 450.0]

;Create the plot
win = MrSim_LineCut(theSim, name, cuts, time, $
                    /ADD_LEGEND, $
                    /HORIZONTAL, $
                    CUT_RANGE = cut_range, $
                    XRANGE    = xrange, $
                    ZRANGE    = zrange)
```

![Horizontal Cuts](https://raw.githubusercontent.com/wiki/argallmr/simprogs/images/Asymm-Scan-By1_LineCut_2Horiz_250x500-30z30.png)

## Overplotting Different Quantities

Now let's visualize different quantities along the same 1D cut and within the same set of axes. We will show `'Te_xx'`, `'Te_yy'`, and `'Te_zz'` together. 

```
;Describe the simulation and data domain
theSim = 'Asymm-Scan/By1'
time   = 30
xrange = [250, 500]
zrange = [-30,  30]

;Describe the cuts
names     = ['Te_xx', 'Te_yy', 'Te_zz']
cuts      = 321.0
cut_range = [-15.0,  25.0]
colors    = ['Blue', 'Forest Green', 'Red']

;Create the plot
plot1 = MrSim_LineCut(theSim, names[0], cuts, time, $
                    COLOR      = colors[0], $
                    CUT_RANGE  = cut_range, $
                    SIM_OBJECT = oSim, $
                    XRANGE     = xrange, $
                    ZRANGE     = zrange)

;Do not refresh the plot while adding things (faster)
plot1 -> Refresh, /DISABLE

;Overplot Te_yy and Te_zz
plot2 = MrSim_LineCut(oSim, names[1], cuts, OVERPLOT=plot1, $
                      COLOR=colors[1], CUT_RANGE=cut_range)
plot3 = MrSim_LineCut(oSim, names[2], cuts, OVERPLOT=plot1, $
                      COLOR=colors[2], CUT_RANGE=cut_range)

;Make sure all have the same range
yrange = [min([plot1.YRANGE, plot2.YRANGE, plot3.YRANGE], MAX=yMax), yMax]
plot1.YRANGE = yrange
plot2.YRANGE = yrange
plot3.YRANGE = yrange

;Create a legend
leg = MrLegend(TARGET=plot1, COLORS=colors, TCOLORS=colors, LOCATION=7, TITLE=names, LENGTH=0)

;Refresh the plot
plot1 -> Refresh
```

![Overplotting Different Quantities](https://raw.githubusercontent.com/wiki/argallmr/simprogs/images/Asymm-Scan-By1_LineCut_1Vert_3Overplot_250x500-30z30.png)

## Stack Plots

Now we will display the same three quantities shown in the last example, but instead of showing them in the same set of axes, we will create three separate plots. 

```
;Describe the simulation and data domain
theSim = 'Asymm-Scan/By1'
time   = 30
xrange = [250, 500]
zrange = [-30,  30]

;Describe the cuts
names     = ['Te_xx', 'Te_yy', 'Te_zz']
cuts      = 321.0
cut_range = [-15.0,  25.0]
colors    = ['Blue', 'Forest Green', 'Red']

;Create the plot
plot1 = MrSim_LineCut(theSim, names[0], cuts, time, $
                    COLOR      = colors[0], $
                    CUT_RANGE  = cut_range, $
                    SIM_OBJECT = oSim, $
                    XRANGE     = xrange, $
                    ZRANGE     = zrange)

;Turn refresh off
plot1 -> Refresh, /DISABLE

;Make the window taller
plot1.window -> SetProperty, YSIZE=600

;Plot Te_yy and Te_zz
plot2 = MrSim_LineCut(oSim, names[1], cuts, /CURRENT, $
                      COLOR=colors[1], CUT_RANGE=cut_range)
plot3 = MrSim_LineCut(oSim, names[2], cuts, /CURRENT, $
                      COLOR=colors[2], CUT_RANGE=cut_range)

;Turn refresh to update the window.
plot1 -> Refresh
```

![Stacking Different Quantities](https://raw.githubusercontent.com/wiki/argallmr/simprogs/images/Asymm-Scan-By1_LineCut_1Vert_3Stack_250x500-30z30.png)


## Combining 1D and 2D Data

It is useful to be able to visualize where the cuts are being taken with respect to the overall reconnection geometry. To do this, we use parts of of the "2D Color Image" tutorial. 2D profiles of data quantities will be in the left column. On top of them, we will draw lines where 1D cuts are taken. In the right column will be data along the 1D cuts.

```
;Describe the simulation and data domain. Create the simulation object.
simName = 'Asymm-Scan/By1'
time    = 30
xrange  = [250, 500]
zrange  = [-30,  30]
theSim  = MrSim_Create(simName, time, XRANGE=xrange, ZRANGE=zrange)

;Describe the cuts
names     = ['Te_xx', 'Te_yy', 'Te_zz']
cuts      = [321.0, 435.0]
cut_range = [-15.0,  25.0]
colors    = ['Blue', 'Red']

;Create the first color image
win = MrSim_ColorSlab(theSim, names[0], VERT_LINES=cuts, LINE_COLOR=colors)

;Turn refresh off and make the window bigger
win -> Refresh, /DISABLE
win -> SetProperty, XSIZE=800, YSIZE=600

;Create the rest of the images
!Null = MrSim_ColorSlab(theSim, names[1], /CURRENT, VERT_LINES=cuts, LINE_COLOR=colors)
!Null = MrSim_ColorSlab(theSim, names[2], /CURRENT, VERT_LINES=cuts, LINE_COLOR=colors)

;Plot Te_xx, Te_yy, and Te_zz
!Null = MrSim_LineCut(theSim, names[0], cuts, /CURRENT, $
                      COLOR=colors, CUT_RANGE=cut_range)
!Null = MrSim_LineCut(theSim, names[1], cuts, /CURRENT, $
                      COLOR=colors, CUT_RANGE=cut_range)
!Null = MrSim_LineCut(theSim, names[2], cuts, /CURRENT, $
                      COLOR=colors, CUT_RANGE=cut_range)
                      
;Print the information about the graphics window contents to the command window.
print, win

;Move the line cuts into the second column. Trim empty rows.
win['Cut Te_xx'] -> SetLayout, [2,1]
win['Cut Te_yy'] -> SetLayout, [2,2]
win['Cut Te_zz'] -> SetLayout, [2,3]
win              -> TrimLayout

;Change the margins and space between plots
win -> SetProperty, XGAP=21, YGAP=0.5, OXMARGIN=[10,4]

;Make Pretty
;   - Remove X-Axis title and labels for all but the bottom row
;   - Remove the title from all but the top row
win['Cut Te_xx']   -> SetProperty, XTICKFORMAT='(a1)', XTITLE=''
win['Cut Te_yy']   -> SetProperty, XTICKFORMAT='(a1)', XTITLE='', TITLE=''
win['Cut Te_zz']   -> SetProperty, TITLE=''
win['Color Te_xx'] -> SetProperty, XTICKFORMAT='(a1)', XTITLE=''
win['Color Te_yy'] -> SetProperty, XTICKFORMAT='(a1)', XTITLE='', TITLE=''
win['Color Te_zz'] -> SetProperty, TITLE=''

;Turn refresh to update the window.
win -> Refresh
```

![2D and 1D Plots](https://raw.githubusercontent.com/wiki/argallmr/simprogs/images/Asymm-Scan-By1_LineCut_Color_250x500-30z30.png)


