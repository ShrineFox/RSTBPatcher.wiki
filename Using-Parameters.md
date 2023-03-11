Open with the command prompt and use the following [parameters](https://github.com/ShrineFox/RSTBPatcher/wiki/List-of-Parameters) to add/remove entries to either the CRC32 Table or Named Table.  

# Input & Output Files
```
RSTBPatcher.exe -i ./input/ResourceSizeTable.srsizetable -o ./output/ResourceSizeTable.txt
```
Existing entries will be removed first if their filepath string or CRC32 hash matches.  
  
A Yaz0-encoded input RSTB (``.srsizetable``) will be automatically decoded. Output will be automatically re-encoded with Yaz0 unless the output path's extension is ``.rsizetable``.  
  
Or, if the output extension is ``.txt``, output will be saved as a text file that lists the ``CRC32`` values in hex, as well as their sizes and the unknown value (if present). This ``.txt`` file can be edited manually and used as input to generate a new RSTB file.

## Adding/Updating an Individual CRC32 Entry
```
RSTBPatcher.exe -i ./input/ResourceSizeTable.srsizetable -o ./output/ResourceSizeTable.srsizetable -m ./mod/ -a-p ./mod/Model/PlayerHair00.Nin_NX_NVN.zs
```  
Using ``-a-p`` would add ``Model\PlayerHair00.Nin_NX_NVN`` (after automatically removing the ``.zs`` extension and mod path) to the CRC32 table (as ``0x61685DFC``).  
Any existing ``0x61685DFC`` entry would be removed first. Its new size will be automatically calculated from the local file found in the "mod" folder. In this case, the file ends with ``.zs``, so its ZSTD uncompressed size will be used.  
The path to the mod's root folder is also provided (using ``-m``). This lets the program know what the "root" of the mod folder is. If this information was not supplied, it would instead add ``./mod/Model/PlayerHair00.Nin_NX_NVN.zs`` to the table, which isn't a path the game recognizes (which wouldn't help you at all).  

### Manually Specify Path & Size of an Entry
Alternatively, instead of supplying the mod folder with ``-m``, you could explicitly provide the path (using just ``-a-p``) and size (using ``-a-s``).
```
RSTBPatcher.exe -i ./input/ResourceSizeTable.srsizetable -o ./output/ResourceSizeTable.srsizetable -a-p Model\PlayerHair00.Nin_NX_NVN -a-s 631424
```
If you don't specify a size, it will still attempt to automatically derive it from the local file.  
But in the given case, it won't be looking for a real file on your PC with the path "Model\PlayerHair00.Nin_NX_NVN" and will just take your word for it that the size is 631424 bytes. This might be helpful if you don't have the file on hand, or if it isn't named/organized in a fashion the game would recognize.  

## Adding/Updating a Named Entry
Add ``-n`` to use the Named Table instead of the CRC32 table.  
This stores the filepath as a string (up to 128 bytes) instead of a 4-byte CRC32 hash.

## Adding/Updating Multiple Entries At Once
To add/replace multiple entries, simply specify ``-m`` without ``-a-p`` or ``a-s``.
It will automatically get the size and relative path of each file in the directory and add them to the table.  
  
Example:  
```
-i ./input/ResourceSizeTable.srsizetable -o ./output/ResourceSizeTable.srsizetable -m ./mod/

Reading Resource Table data...
Decompressing RSTB to new file: .\input\ResourceSizeTable.rsizetable
Made path relative to mod directory: Model/PlayerBody.Nin_NX_NVN.zs
Removed .zs extension from path: Model/PlayerBody.Nin_NX_NVN
Got ZSTD decompressed size: 456040
Added 50,000 bytes of padding to entry. Size is now: 506040
Removing existing CRC32 entries: 0xE372591C (3815921948)
Added Entry to CRC32 Table: Model/PlayerBody.Nin_NX_NVN 506040 False
        CRC32: 0xE372591C (3815921948)
Made path relative to mod directory: Model/PlayerEye00.Nin_NX_NVN.zs
Removed .zs extension from path: Model/PlayerEye00.Nin_NX_NVN
Got ZSTD decompressed size: 1159344
Added 50,000 bytes of padding to entry. Size is now: 1209344
Removing existing CRC32 entries: 0x80051A2F (2147818031)
Added Entry to CRC32 Table: Model/PlayerEye00.Nin_NX_NVN 1209344 False
        CRC32: 0x80051A2F (2147818031)
Made path relative to mod directory: Model/PlayerHair00.Nin_NX_NVN.zs
Removed .zs extension from path: Model/PlayerHair00.Nin_NX_NVN
Got ZSTD decompressed size: 631424
Added 50,000 bytes of padding to entry. Size is now: 681424
Removing existing CRC32 entries: 0x61685DFC (1634229756)
Added Entry to CRC32 Table: Model/PlayerHair00.Nin_NX_NVN 681424 False
        CRC32: 0x61685DFC (1634229756)
Saving and compressing new RSTB...
Encoding output file with Yaz0...
Done, RSTB file saved to: ./output/ResourceSizeTable.srsizetable
```

## Deleting an Existing Entry
Use ``-d-p`` to remove a path instead of adding a path.  
Use ``-n`` if you are removing from the Named table, otherwise it will remove entries from the CRC32 table.
  
Example:  
```
RSTBPatcher.exe -i ./input/ResourceSizeTable.srsizetable -o ./output/ResourceSizeTable.srsizetable -d-p Model/PlayerHair00.Nin_NX_NVN.zs

Reading Resource Table data...
Decompressing RSTB to new file: .\input\ResourceSizeTable.rsizetable
Removed .zs extension from path: Model/PlayerHair00.Nin_NX_NVN
Removing existing CRC32 entries: 0x61685DFC (1634229756)
Saving and compressing new RSTB...
Encoding output file with Yaz0...
Done, RSTB file saved to: ./output/ResourceSizeTable.srsizetable
```

## Checking an Existing Entry
Use ``-c`` to check a path. The console will print the current CRC32 (in hex and uint32) value, its size in bytes, and whether the unknown value is set.  
  
Example:  
```
RSTBPatcher.exe -i ./rstb/ResourceSizeTable.srsizetable -c Model/PlayerHair00.Nin_NX_NVN.zs

Reading Resource Table data...
Decompressing RSTB to new file: .\rstb\ResourceSizeTable.rsizetable
Removed .zs extension from path: Model/PlayerHair00.Nin_NX_NVN
Found existing CRC32 entry:
        CRC32 (hex): 0x61685DFC
        CRC32 (uint32): 1634229756
        Size (bytes): 287653
        Unknown: 0
Could not find existing Name entry: Model/PlayerHair00.Nin_NX_NVN
Done, no changes were made so new RSTB was not saved.
``` 

## Skipping processing
If you don't want to use the automatically calculated uncompressed size of a local file, or have the file's extension automatically changed, you can add ``-sp`` to skip processing.
At the moment, this only applies to ``.zs`` files when the size isn't manually specified using ``-a-s``.  
Even with processing skipped, a relative path will still be automatically used when a mod directory is specified with ``-m``. 