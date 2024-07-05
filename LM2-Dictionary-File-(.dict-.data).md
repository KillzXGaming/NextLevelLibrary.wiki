These are the primary file formats used by LM2/LM3 which load data in the forms of chunks, or regions of data. The .data is ZLIB compressed and the .dict has info to read .data files.

# Header

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 | Uint32 | Identifier. Always 0x5824F3A9 |
| -0x04 | 2 | Uint16 | Flags with unknown purpose. Always 0x0401 |
| -0x06 | 1 | Byte | Compressed if 1, else 0 |
| -0x07 | 1 | Byte | Padding |
| -0x08 | 4 | Uint32 | Block Count |
| -0x0C | 4 | Uint32 | Largest Block Size |
| -0x10 | 1 | Byte | File Table Count. Typically 1 |
| -0x11 | 1 | Byte | Padding |
| -0x12 | 1 | Byte | [File table reference count](https://github.com/KillzXGaming/NextLevelLibrary/wiki/LM2-Dictionary-File-(.dict-.data)#file-table-reference). Always 2 |
| -0x13 | 1 | Byte | External file extension count. Should use .data and .debug. Always 2 |
| -0x14 | 12 * COUNT |[File Table References](https://github.com/KillzXGaming/NextLevelLibrary/wiki/LM2-Dictionary-File-(.dict-.data)#file-table-reference) [File table reference count] | [File Table References](https://github.com/KillzXGaming/NextLevelLibrary/wiki/LM2-Dictionary-File-(.dict-.data)#file-table-reference) |
| -0x2C | 4 * File table reference count * File table count ]| FileTableInfo[File table reference count * File table count ] | [File table info](https://github.com/KillzXGaming/NextLevelLibrary/wiki/LM2-Dictionary-File-(.dict-.data)#file-table-info) | 
| -0x34 | 16 * COUNT | [Blocks](https://github.com/KillzXGaming/NextLevelLibrary/wiki/LM2-Dictionary-File-(.dict-.data)#block) [Block Count] | A [block](https://github.com/KillzXGaming/NextLevelLibrary/wiki/LM2-Dictionary-File-(.dict-.data)#block) list for getting data. |

At the end is a list of the 2 zero terminated strings used for the file extensions of data, .data and .debug.

## File Table Reference

This section simply has indices so the file table to know what blocks to read.
LM2 only has 2 of these, with the first one only being used.

This struct is 12 bytes *  File table reference count

| Type | Description |
| --- | --- |
| Uint32 | Hash. Either "standard" or "debug" |
| Byte[8] | [Block](https://github.com/KillzXGaming/NextLevelLibrary/wiki/LM2-Dictionary-File-(.dict-.data)#block) indices. 2, 3, 4, 5, 0, 0, 0, 0 for normal/standard.|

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

### Chunk Table

To get the file data, you read the block and use the one with the chunk table flag.

First it loops though entries with the magic 0x2001301.
Inside these chunks usually contain a identifier and a hash for the object. 
These are the actual files which were packed into the dictionary.

### Chunk File

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 4 | UInt32| Magic. Always 0x2001301 |
| -0x04 | 4 | UInt32| Chunk Header Size. Usually 8 and points to magic identifier |
| -0x08 | 4 | UInt32| Chunk Header Offset |
| -0x0C | 2 | UInt16| [Chunk File Type](https://github.com/KillzXGaming/NextLevelLibrary/wiki/LM2-Dictionary-File-(.dict-.data)#chunk-file-type)|
| -0x0E | 2 | UInt16| [Flags](https://github.com/KillzXGaming/NextLevelLibrary/wiki/LM2-Dictionary-File-(.dict-.data)#chunk-flags) |
| -0x10 | 4 | UInt32| Sub chunk count or size of chunk data depending on flag. |
| -0x14 | 4 | UInt32| Chunk start index or chunk data offset depending on flag. |

After the file chunk table, you need to seek back 2 bytes on the last entry.

Next is the sub chunks which contain the main data.

### Chunk Data

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 2 | UInt16 | [Chunk Data Type](https://github.com/KillzXGaming/NextLevelLibrary/wiki/LM2-Dictionary-File-(.dict-.data)#chunk-data-type) |
| -0x02 | 2 | UInt16 | [Flags](https://github.com/KillzXGaming/NextLevelLibrary/wiki/LM2-Dictionary-File-(.dict-.data)#chunk-flags) |
| -0x04 | 4 | UInt32| Sub chunk count or size of chunk data depending on flag. |
| -0x08 | 4 | UInt32| Chunk start index or chunk data offset depending on flag. |

The flags value determines which block to index to. 

### Chunk Flags

| Bit Pos | Bit Length | Description |
| --- | --- | --- |
| 8 | 1 | Determines if chunk data is aligned by 16 bytes or not. |
| 12 | 3 | The index to the [block index list](https://github.com/KillzXGaming/NextLevelLibrary/wiki/LM2-Dictionary-File-(.dict-.data)#file-table-reference) to read the file data from .dict |
| 15 | 1 | If chunk has children or not. Uses the size for count, offset for chunk index. |

### Chunk File Type

| Value | Type |
| --- | --- |
| -0x10| Room format that stores bounding box, transformation, and room name hash used to filter scene objects. |
| -0x20| Texture Bundles (hash list of grouped textures) |
| -0x21| Models Bundles (hash list of grouped models) |
| -0x30| Cutscene NLB File |
| -0x31| Config File (.txt)|
| -0x1200| Video File (MPEG) |
| -0x1302| Animation Bundles (hash list of grouped animations) |
| -0x3000| Audio Banks (.bnk)|
| -0x5000 | Script File |
| -0x6500 | Game Object Script Table. Determines which script functions to load map objects in. |
| -0x6510| Game Object that stores actor component and params which are later set by scripts by levels. Stored in init.dict |
| -0xB400 | Shader File |
| -0xB500 | Texture File |
| -0xB000 | Model File |
| -0xC107| Static Map Collision |
| -0xC300| Hitboxes |
| -0xD000| Hitboxes (attached to bones) |
| -0x7000| Animation File |
| -0x7010| Font File |
| -0x7020| Message File |
| -0x7100| Skeleton |

### Chunk Data Type


| Value | Type |
| --- | --- |
| -0x1200| Cutscene NLB|
| -0xA251| AudioData1|
| -0xA252| AudioData2|
| -0xA253| AudioData3|
| -0xA254| AudioData4|
| -0xB400| Shader Data|
| -0xB501| Texture Header|
| -0xB502| Texture Data|
| -0xB001| Model 4x4 Matrix |
| -0xB002| Model Header (mesh count and model hash name) |
| -0xB003| Model Mesh Data| 
| -0xB004| Model Vertex Data Buffer Pointers | 
| -0xB005| Model Vertex/Index Buffer Data | 
| -0xB006| Model Material Data | 
| -0xB007| Model Material Param Table | 
| -0xB008| Model Bounding Radius | 
| -0xB009| Model Bounding Box| 
| -0xB100| Skinning Controller| 
| -0xB101| Skinning Controller Bind Model Assign (model name hash to skin/rig) | 
| -0xB102| Skinning Controller 4x4 Matrices | 
| -0xB103| Skinning Controller Hash List (for remapping vertex bones to rigged bones) | 
| -0x7101| Skeleton Header |
| -0x7102| Skeleton Bone Data |
| -0x7103| Skeleton Bone Transform (quat + translation) |
| -0x7104| Skeleton Index List |
| -0x7105| Skeleton Name Hash List |
| -0x7106| Skeleton Parenting indices (shorts) |
| -0xC100| Collision Data (has sub chunks with all the data) | 
| -0xC101| Collision Header | 
| -0xC102| Collision Search | 
| -0xC103| Collision Search Tri Indices | 
| -0xC110| Collision Vertex Positions | 
| -0xC111| Collision Tri Indices | 
| -0xC112| Collision Tri Normals | 
| -0xC113| Collision Tri Normal Indices  | 
| -0xC114| Collision Material Name Hashes | 
| -0xC115| Collision Material Indices | 
| -0xC116| Collision Property Indices | 
| -0x5011| Script Hash Bundle. | 
| -0x5012| Script Data. | 
| -0x5013| Script Header | 
| -0x5014| Script Function Table | 
| -0x5015| Script String Hashes | 
| -0x6500| Game Object Database |
| -0x6501| Game Object List |
| -0x6502| Game Object Script Hashes + Index |
| -0x6503| Game Object Script Hashes |
| -0x6511| Game Object Script Hash Type (has a hash with unknown purpose) |
| -0x6512| Game Object Component Offsets (property offsets where data is in the script) |
| -0x6513| Game Object Component Hashes (property hashes) |
| -0x6514| Game Object Components (property list with hash + offset) |
| -0x6515| Game Object Component Hashes (property hashes) |
| -0x6515| Game Object Parent Hash (has hash for what parent object to inherit |