To read 3D moment data,

```
name   = 'By'
time   = 108090
yslice = 905
xrange = [400, 600]
zrange = [-40, 40]
oSim   = MrSim_Create('Asymm-3D')
data   = oSim -> ReadMoment(name, time, yslice, xrange, zrange)
```