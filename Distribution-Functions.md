## Making Distribution Functions

To make distribution functions, use the `MrSim_eMap` function. You will first need to [create a simulation object](https://github.com/argallmr/simprogs/wiki/Simulation-Object):

```
IDL> oSim = MrSim_Create('Asymm-Scan/By0', 28, XRANGE=[345,390], ZRANGE=[-10,8])
```

Next, `MrSim_eMap` requires the following information:

1. The type of distribution to create:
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
2. The location at which the distribution is to be made:
  * `x`
  * `z`
3. The half-height and half-width of the region over which to make the distribution:
  * `dx`
  * `dz`

For an array of distributions, you can also specify:
* `NBINS`    - Number of velocity space bins to use when creating each distribution.
* `LAYOUT`   - How the distributions in the arrays are distributed: [nCols, nRows]
* `HGAP`     - Horizontal space between distributions.
* `VGAP`     - Vertical space between distributions.
* `V_VA`     - Normalize velocities to the ion Alfven speed instead of the speed of light.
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

Now for the example. Let us make an eMap of 25 distributions in a 5x5 grid, with each bin being 1x1de square and separated its neighbor by 0.5de. Each distribution will be made up of 100 velocity space bins. It is important to pass in the simulation object from before.

```
;Describe the eMap
type       = 'Vperp1-Vperp2'
nBins      = 100
bin_layout = [5,5]
bin_center = [367, 0]
bin_hsize  = 0.5
bin_vsize  = 0.5
vgap       = 0.5
hgap       = 0.5

;Create the eMap
oWin = MrSim_eMap(oSim, type, bin_center[0], bin_center[1], bin_hsize, bin_vsize, $
                  NBINS      = nBins, $
                  LAYOUT     = bin_layout, $
                  HGAP       = hgap, $
                  VGAP       = vgap, $
                  IM_WIN     = cWin, $
                  IM_NAME    = 'Dng_e', $
                  C_NAME     = 'Ay')
```
![eMap](https://raw.githubusercontent.com/wiki/argallmr/simprogs/images/asymm-scan-by0_t28_eMap_Vperp1-Vperp2_5x5_0367c00_loc5_1x1de_075bins.png)

You will notice the `IM_WIN`, `IM_NAME`, and `C_NAME` keywords. These are used to create a 2D overview image of the desired quantity (`'Dng_e'` in this case) with white boxes indicating where the distributions were taken. Contours of `'Ay'` are overlayed on the image. 

![2D view of nongyrotropy with distribution functions highlighted.](https://raw.githubusercontent.com/wiki/argallmr/simprogs/images/asymm-scan-by0_t28_eMap_Dng_e_5x5_0367c00_loc5_1x1de_075bins.png)