This list of parameters is what you see when you launch the program with invalid commandline arguments.  
See [this page](https://github.com/ShrineFox/RSTBPatcher/wiki/Using-Parameters) for additional information and usage examples.

```
RSTBPatcher <option> <args>
Options:
-i
--input <filepath> (required)
Specifies the path to the ResourceTable file to use as input.

-o
--output <filepath>
Specifies the path to the ResourceTable file to save the output to.

-m
--mod-dir <directorypath>
Directory containing mod filestructure to update ResourceTable with.

-c
--check <filepath>
Shows the CRC32 and size of a filepath in the RSTB if it exists.

-n
--named <true|false>
When true, the full path will be saved rather than converted to CRC32.

-u
--unknown <true|false>
When true, the unknown value will be set to 1 instead of 0.

-sp
--skipprocessing <true|false>
When true, uncompressed size won't be automatically derived from compressed files, and extensions won't be modified.

-a-p
--a-path <filepath>
The path (or CRC32) of the entry to add to the ResourceTable. If it exists, it will be replaced.

-a-s
--a-size <integer>
The size to reserve for the file. By default, this will be calculated automatically.

-d-p
--d-path
The path (or CRC32) of the entry to delete from the ResourceTable.
```