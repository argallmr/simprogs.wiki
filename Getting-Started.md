# Setup SimProgs

To be able to use SimProgs, you will need to modify your IDL path and download a couple dependencies. Below, I give three ways for modifying your path on Unix systems in the `bash` environment and provide links to the repositories you will need. For a more comprehensive explanation (that also covers Windows), see the [Coyote Graphics website](http://www.idlcoyote.com/code_tips/installcoyote.php).

## Modifying  Your IDL Path

### `!Path`

To temporarily modify your IDL path, you can type the following:

```
IDL> !Path = !Path + ':' + Expand_Path('+/path/to/simprogs/')
```

### `IDL_STARTUP`

A startup file is a more permanent solution. The startup file is an IDL batch script that is run every time IDL starts. The first step is to create an `idl_startup.pro` file, copy the line above modifying the IDL path, and paste it into the file. The next step is to specify your IDL_STARTUP system variable. Open `~/.bash_profile` and add the following lines:

```
IDL_STARTUP=/path/to/idl_startup.pro
export IDL_STARTUP
```

### `IDL_PATH`

The last approach is to change the `IDL_PATH` system variable. This is much like setting `IDL_STARTUP` except instead of pointing to the startup file, you point directly to the directory you want added to your path.

```
IDL_PATH='<IDL_DEFAULT>':+/path/to/simprogs/
export IDL_PATH
```

## Dependencies
`SimProgs` requires the following repositories to be found in the IDL path as well:
  * [MrWindow](https://github.com/argallmr/mrwindow)
  * Coyote Graphics ([install](http://www.idlcoyote.com/documents/programs.php#COYOTE_LIBRARY_DOWNLOAD)) ([zip file](http://www.idlcoyote.com/programs/zip_files/coyoteprograms.zip))