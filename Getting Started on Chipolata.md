# Using SimProgs on Chipolata

On Chipolata, you will have to add the following directories to your IDL path:
  * /data1/simprogs
  * /data1/mrwindow
  * /data1/coyote

You can copy and paste the following line into IDL or add it to your `'idl_startup.pro'` file.

```
!Path = !Path + ':' + Expand_Path('+/data1/simprogs/:+/data1/mrwindow/:+/data1/coyote/')
```

Or you can change your IDL_PATH variable to look like

```
IDL_PATH=$IDL_PATH:+/data1/simprogs/:+/data1/mrwindow/:+/data1/coyote/
```