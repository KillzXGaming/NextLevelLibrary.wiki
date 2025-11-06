> These are the primary file formats used by LM3 and fed force which load data in the forms of chunks, or regions of data. The .data is ZLIB compressed and the .dict has info to read .data files.

# Header

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 | Uint32 | Identifier. Always 0x5824F3A9 |
| -0x04 | 2 | Uint16 | Flags with unknown purpose. Always 0x0001 |
| -0x06 | 1 | Byte | Compressed if 1, else 0 |
| -0x07 | 1 | Byte | Padding |
| -0x08 | 4 | Uint32 | Largest Block Size |
| -0x0C | 4 | Byte | Block Count |
| -0x0D | 1 | Byte | [File table reference count](https://github.com/KillzXGaming/NextLevelLibrary/wiki/LM2-Dictionary-File-(.dict-.data)#file-table-reference). Always 2 |
| -0x0E | 1 | Byte | External file extension count. May include .efigs or .jp for Metroid Fed Force, typically .data and .debug. |
| -0x0F | 1 | Byte | Padding |
| -0x10 | 24 * COUNT |[File Table References](https://github.com/KillzXGaming/NextLevelLibrary/wiki/LM2-Dictionary-File-(.dict-.data)#file-table-reference) [File table reference count] | [File Table References](https://github.com/KillzXGaming/NextLevelLibrary/wiki/LM2-Dictionary-File-(.dict-.data)#file-table-reference) |
| -0x1C0 | 16 * COUNT | [Blocks](https://github.com/KillzXGaming/NextLevelLibrary/wiki/LM2-Dictionary-File-(.dict-.data)#block) [Block Count] | A [block](https://github.com/KillzXGaming/NextLevelLibrary/wiki/LM2-Dictionary-File-(.dict-.data)#block) list for getting data. |

At the end is a list of the 2 zero terminated strings used for the file extensions of data, .data and .debug.

## File Table Reference

This section simply has indices so the file table to know what blocks to read.
Metroid fed force has 18 of these, LM3 has over 50 due to being 3 versions per language

This struct is 12 bytes *  File table reference count

| Type | Description |
| --- | --- |
| Uint32 | Hash. Determines the localization entry such as "english" or if it's for debugging. |
| Uint16 | File section count. |
| Uint16 | File count. |
| Byte[8] or Byte[16] for LM3 | [Block](https://github.com/KillzXGaming/NextLevelLibrary/wiki/LM2-Dictionary-File-(.dict-.data)#block) indices |

## File Table Info

This section contains information on the file table. The amount of files inside it, and the block the table is inside.
There is one for every table reference (standard, debug). Some can have multiple like cutscene files.

This struct is 4 bytes * File table reference count * File table count

| Type | Description |
| --- | --- |
| Uint16 | File count inside the table. |
| Uint16 | Block index where the table is loaded. |
## Block 

A block loads data in an optionally compressed zlib block of data.

| Type | Description |
| --- | --- |
| Uint32 | Offset |
| Uint32 | Decompressed Size |
| Uint32 | Compressed Size (Zlib if compression in header is used) |
| Byte | Usage type. 0x08 for [chunk table](https://github.com/KillzXGaming/NextLevelLibrary/wiki/LM2-Dictionary-File-(.dict-.data)#chunk-table), 0x80 for file data looked up from chunk table. |
| Byte | Always 0 |
| Byte | Index for what file extension to use. 0 typically is for .data, 1 for .debug. |
| Byte | Unknown Flag. Set to 1 or 0. |

That is all for .dict file itself. 

The chunk data works the same from LM2. 

We first read a file table from File Table Reference section from the block.
The first blocks are always file tables. So if there are 10 file table references, there are 10 blocks that store the data for those.

Then use the block indices from that list to obtain the data based on the chunk flags in the chunk table. 

https://github.com/KillzXGaming/NextLevelLibrary/wiki/LM2-Dictionary-File-(.dict-.data)#chunk-table