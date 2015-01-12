# Using SimProgs on Chipolata

On Chipolata, you will have to add the following directories to your IDL path:
  * /data1/simprogs
  * /data1/mrwindow
  * /data1/coyote
  * /data1/MrIDLlib

You can copy and paste the following line into IDL or add it to your `'idl_startup.pro'` file. Note that Chipolata is in `tcsh` by default. If you want to work in `bash` (so that you can follow my instructions) you will need to email Mark with a request to switch.

```
!Path = !Path + ':' + Expand_Path('+/data1/simprogs/:+/data1/mrwindow/:+/data1/coyote/:+/data1/MrIDLlib/')
```

Alternatively, you can change your IDL_PATH variable to look like

```
IDL_PATH='<IDL_DEFAULT>'
IDL_PATH=$IDL_PATH:+/data1/simprogs/:+/data1/mrwindow/:+/data1/coyote/:+/data1/MrIDLlib/
export IDL_PATH
```