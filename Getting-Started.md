# Setup SimProgs

To get SimProgs up and running, you will need to add SimProgs to your IDL path and download some utility programs from my general library.

## IDL Path
This section describes how to set your IDL path. Only one of the following methods need be employed. For a comprehensive explanation of how to set your IDL path, see the [Coyote Graphics website](http://www.idlcoyote.com/code_tips/installcoyote.php).

### !Path
There are several ways to add SimProgs to your IDL path. A temporary solution is to set your path within IDL. On a Unix platform, one would type

```
IDL> !Path = !Path + ':' + Expand_Path('+/path/to/simprogs')
```

while on Windows:

```
IDL> !Path = !Path + ';' + Expand_Path('+C:\path\to\simprogs')
```

### IDL_STARTUP
For a more permanent solution, the same line can be added to your `'idl_startup.pro'` file. In doing so, you need to set the `IDL_PATH` environment variable. In `~/.bash_profile`, add the following line

```
IDL_STARTUP=/path/to/idl_startup.pro
export IDL_STARTUP
```

After the first time you set your IDL_STARTUP system variable, you will need to refresh your bash session.

```
$ . ~/.bash_profile
```

Now, whenever IDL starts, it will run your `'idl_startup.pro'` script, automatically setting your path.

### IDL_PATH
Another permanent solution would be to modify the `'IDL_PATH'` system variable. Modify `~/.bash_profile` to contain the following lines.

```
IDL_PATH='<IDL_DEFAULT>'
IDL_PATH=$IDL_PATH:+/path/to/simprogs
export IDL_PATH
```

As with the IDL_STARTUP system variable, after each time you set your IDL_PATH system variable, you will need to refresh your bash session.

```
$ . ~/.bash_profile
```

## Dependencies
SimProgs makes use of many programs from my general IDL library. I suggest downloading or cloning the following repositories:
  * [MrIDLlib](https://github.com/argallmr/MrIDLlib)
  * [MrWindow](https://github.com/argallmr/mrwindow)