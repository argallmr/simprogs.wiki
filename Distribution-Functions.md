## Making Distribution Functions

To make distribution functions, use the `MrSim_eMap` function. You will first need to [create a simulation object](https://github.com/argallmr/simprogs/wiki/Simulation-Object).

Next, `MrSim_eMap` requires you to specify the simulation you want to use, `theSim`, the type of simulation you wish to make, `type`, the location at which the distribution array will be centered, `bin_center`, and the size of each distribution, `half_width`. The possible values from `type` are:

1. `theSim`  - A simulation name, number, or object.
2. `type`    - The type of distribution to make. Options are:
  * `'x-z'`
  * `'x-Vx'`
  * `'z-Vz'`
  * `'Vx-Vy'`
  * `'Vx-Vz'`
  * `'Vy-Vz'`
  * `'Vpar-Vperp'`
  * `'Vpar-Vperp1'`
  * `'Vpar-Vperp2'`
  * `'Vperp1-Vperp2'`
3. `bin_center` - The location of the distribution array. For 2D simulations, this is the `[x,z]` location, while in 3D it is the `[x,y,z]` location.
4. `half_width` - The half-width of each distribution. `[dx,dz]` for 2D simulations and `[dx,dy,dz]` for 3D simulations.

For an array of distributions, you can also use the following keywords:
* `COORDS`   - Place the [x,z] coordinates on each distribution.
* `CIRCLES`  - Draw isotropic circles on the distribution functions.
* `HGAP`     - Horizontal space between distributions.
* `LAYOUT`   - How the distributions in the arrays are distributed: [nCols, nRows]
* `LOCATION` - Which bin is specified by `x` and `z`.
  * `1` - Upper-left
  * `2` - Upper-middle
  * `3` - Upper-right
  * `4` - Center-left
  * `5` - Center-middle
  * `6` - Center-right
  * `7` - Bottom-left
  * `8` - Bottom-middle
  * `9` - Bottom-right
* `LOG`      - Log-scale the electron counts (color axis).
* `NBINS`    - Number of velocity space bins to use when creating each distribution.
* `RANGE`    - Electron count range (color axis)
* `V_VA`     - Normalize velocities to the ion Alfven speed instead of the speed of light.
* `VGAP`     - Vertical space between distributions.
* `XSIZE`    - Horizontal size of the window, in pixels.
* `YSIZE`    - Vertical size of the window, in pixels.

## Example of a Distribution Array

Now for the example. Let us make an eMap of 25 distributions in a 5x5 grid, with each bin being 1x1de square and separated from its neighbor by 0.5de. Each distribution will be made up of 100 velocity space bins. It is important to pass in the simulation object from before.

```
;Describe the simulation
theSim = 'Asymm-Scan/By0'
time   = 28
xrange = [345,390]
zrange = [-10,8]

;Describe the eMap
type       = 'Vperp1-Vperp2'
nBins      = 100
bin_layout = [5,5]
bin_center = [367, 0]
half_width = [0.5, 0.5]
vgap       = 0.5
hgap       = 0.5

;Create the eMap
oWin = MrSim_eMap(theSim, type, bin_center, half_width, time, $
                  NBINS  = nBins, $
                  LAYOUT = bin_layout, $
                  HGAP   = hgap, $
                  VGAP   = vgap, $
                  XRANGE = xrange, $
                  ZRANGE = zrange)
```
![eMap](https://raw.githubusercontent.com/wiki/argallmr/simprogs/images/asymm-scan-by0_eMap_vperp1-vperp2_5x5.png)

## Example of Log-Scale with Specific Range

Next, we create the same set of distributions, but log-scaling the color range and log-scaling the color axis.

```
;Describe the simulation
theSim = 'Asymm-Scan/By0'
time   = 28
xrange = [345,390]
zrange = [-10,8]

;Describe the eMap
type       = 'Vperp1-Vperp2'
nBins      = 100
bin_layout = [5,5]
bin_center = [367, 0]
half_width = [0.5, 0.5]
vgap       = 0.5
hgap       = 0.5
log        = 1
range      = [1, 75]

;Create the eMap
oWin = MrSim_eMap(theSim, type, bin_center, half_width, time, $
                  HGAP   = hgap, $
                  LAYOUT = bin_layout, $
                  LOG    = log, $
                  NBINS  = nBins, $
                  RANGE  = range, $
                  VGAP   = vgap, $
                  XRANGE = xrange, $
                  ZRANGE = zrange)
```
![eMap](https://raw.githubusercontent.com/wiki/argallmr/simprogs/images/asymm-scan-by0_eMap_vperp1-vperp2_5x5_log-range.png)

## Example of Individual Distributions

To specify the locations of each distribution individually, `bin_center` can be a `2xN` or `3xN` array (for 2D or 3D simulations) of distribution function locations. The `LAYOUT` keyword can then be used to organize the distributions within the graphics window. By default, distributions are laid out in as close to a square grid as possible.

```
;Create the simulation object
theSim = MrSim_Create('Asymm-Scan/By0', 28, XRANGE=[345,390], ZRANGE=[-10,8])

;Locations of the Distribution Functions
bin_center = [[367.50, -1.94], $
              [367.50,  0.03], $
              [367.50,  1.49], $
              [373.01,  1.57], $
              [360.70, -1.77], $
              [361.05,  1.91], $
              [374.06, -1.77]]

;Aspects of the Distributions
type       = 'Vperp1-Vperp2'
nBins      = 100
half_width = [0.5, 0.5]
vgap       = 0.5
hgap       = 0.5

;Create the eMap
oWin = MrSim_eMap(theSim, type, bin_center, half_width, $
                  NBINS      = nBins, $
                  LAYOUT     = bin_layout, $
                  HGAP       = hgap, $
                  VGAP       = vgap, $
                  IM_WIN     = cWin, $
                  IM_NAME    = 'Dng_e', $
                  C_NAME     = 'Ay')
```

The default window size is chosen to be a good fit for when `LAYOUT` is `NxN` (i.e. square). If the number of columns does not equal the number of rows in the distribution array, try changing `XSIZE` and `YSIZE` to change the window size.

![eMap using individual locations](https://raw.githubusercontent.com/wiki/argallmr/simprogs/images/Asymm-Scan-By0_eMap_perp1-perp2_single.png)

![2D view of nongyrotropy with distribution function locations highlighted.](https://raw.githubusercontent.com/wiki/argallmr/simprogs/images/Asymm-Scan-By0_eMap_Dng_single.png)