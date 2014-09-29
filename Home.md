# Creating Distribution Functions

## Creating a Simulation Object

To start, you will need to create a simulation object. The `MrSim_Which` program tells you which simulations are available along with their identifying names and numbers. Simply type

```
IDL> MrSim_Which
```

and it will output

```
 #    D     Asymmetric   Name                 Directory
 1    2D       yes       Asymm-Large-2D       /data2/Asymm-Large-2D/data/
 2    2D       yes       Asymm-Large-2D-NEW   /data2/Asymm-Large-2D-NEW/data/
 3    3D       yes       Asymm-3D             /data2/Asymm-3D/data/
 4    2D       yes       Asymm-2D             /data2/Asymm-2D/data/
 5    2D        no       sim1                 /data1/sim1/data/
 6    2D        no       mime400              /data1/sim1/mime400/data/
 7    2D        no       mime400-b            /data1/sim1/mime400-b/data/
 8    2D        no       data-by0.03-OLD      /data1/sim1/data-by0.03-OLD/data/
 9    2D        no       data-by0.03-NEW      /data1/sim1/data-by0.03-NEW/data/
10    2D       yes       Asymm-Scan/By1       /data2/Asymm-Scan/By1/data/
11    2D       yes       Asymm-Scan/By0       /data2/Asymm-Scan/By0/data/
```

The next step is to create a simulation object with the `MrSim_Create` function using either the name or the number of a simulation. For this example, let's create an object for the `'Asymm-Scan/By0'` simulation for time-index 32 over the region surrounding the X-line

```
IDL> oSim = MrSim_Create('Asymm-Scan/By0', 28, XRANGE=[345,390], ZRANGE=[-10,8])
```

Another way of doing this is to create the simulation object, then set the properties:

```
IDL> oSim = MrSim_Create('Asymm-Scan/By0')
IDL> oSim.time   = 28
IDL> oSim.XRANGE = [345,390]
IDL> oSim.ZRANGE = [-10,8]
```

This latter method of changing object properties is useful if you decide to focus on a different region or time-slice. If you want to view a different simulation, you will have to create a new simulation object. When you are finished with the simulation object, make sure to destroy it to free memory.

```
IDL> Obj_Destroy, oSim
```

## Making Distribution Functions

To make distribution functions, use the `MrSim_eMap` function. You will need to specify the following:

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
bin_center = [435, 2]
bin_hsize  = 0.5
bin_vsize  = 0.5
vgap       = 0.5
hgap       = 0.5

;Create the eMap
IDL> oWin = MrSim_eMap(type, bin_center[0], bin_center[1], bin_hsize, bin_vsize, $
                       SIM_OBJECT = oSim, $
                       NBINS      = nBins, $
                       LAYOUT     = bin_layout, $
                       HGAP       = hgap, $
                       VGAP       = vgap, $
                       IM_WIN     = cWin, $
                       IM_NAME    = 'Dng_e', $
                       C_NAME     = 'Ay')
```
![](https://raw.githubusercontent.com/wiki/argallmr/simprogs/images/asymm-scan-by0_t28_eMap_Vperp1-Vperp2_5x5_0367c00_loc5_1x1de_075bins.png)

You will notice the `IM_WIN`, `IM_NAME`, and `C_NAME` keywords. These are used to create a 2D overview image of the desired quantity (`'Dng_e'` in this case) with white boxes indicating where the distributions were taken. Contours of `'Ay'` are overlayed on the image. 

![2D view of nongyrotropy with distribution functions highlighted.](https://raw.githubusercontent.com/wiki/argallmr/simprogs/images/asymm-scan-by0_t28_eMap_Dng_e_5x5_0367c00_loc5_1x1de_075bins.png)