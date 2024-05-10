These are the primary file formats used by LM2/LM3 which load data in the forms of chunks, or regions of data. The .data is ZLIB compressed and the .dict has info to read .data files.

# Header

| Type | Description |
| --- | --- |
| Uint32 | Identifier. Always 0x5824F3A9 |
| Uint16 | Flags with unknown purpose. Always 0x4001 |
| Byte | Compressed if 1, else 0 |
| Byte | Padding |
| Uint32 | Block Count |
| Uint32 | Largest Block Size |
| Byte | File Table Count. Typically 1 |
| Byte | Padding |
| Byte | External .data count. Multiple can be used for debug data. |
| Byte | External file extension count. Should just use .data and sometimes .debug |
| Data File References [External .data count] | 
| Byte [Block Count] | A byte per block with an unknown purpose. | 
| Blocks [Block Count] |  |

## Data File Reference

This section simply has info on external data files to use.
This struct is 12 bytes * External .data count

| Type | Description |
| --- | --- |
| Uint32 | Hash. Either "Standard" or "Debug" |
| Uint32 | Unknown 1 |
| Uint32 | Unknown 2 |

## Block 

A block loads data in an optionally compressed zlib block of data.

| Type | Description |
| --- | --- |
| Uint32 | Offset |
| Uint32 | Decompressed Size |
| Uint32 | Compressed Size (Zlib if compression in header is used) |
| Byte | Usage type. 0x08 for chunk table, 0x80 for file data looked up from chunk table. |
| Byte | Unknown Flag |
| Byte | Index for what file extension to use. 0 typically is for .data, 1 for .debug. |
| Byte | Unknown Flag. Set to 1 if block is used. |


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
| -0x04 | 4 | UInt32| Chunk Header Size. Usually 8 and points to magic identifier. |
| -0x08 | 4 | UInt32| Chunk Header Offset. |
| -0x0C | 2 | UInt16| Chunk Type.|
| -0x0E | 2 | UInt16| Flags. |
| -0x10 | 4 | UInt32| Sub chunk count or size of chunk data depending on flag. |
| -0x14 | 4 | UInt32| Chunk start index or chunk data offset depending on flag. |

After the file chunk table, you need to seek back 2 bytes on the last entry.

Next is the sub chunks which contain the main data.

### Chunk Data

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x00 | 2 | UInt16 | Chunk Type. |
| -0x02 | 2 | UInt16 | Flags. |
| -0x04 | 4 | UInt32| Chunk Size. |
| -0x08 | 4 | UInt32| Chunk Offset. |

The flags value determines which block to index to. 

### Chunk Flags

| Bit Pos | Bit Length | Description |
| --- | --- | --- |
| 8 | 1 | Determines if chunk data is aligned by 16 bytes or not. |
| 12 | 3 | The block to read the file data from .dict |
| 15 | 1 | If chunk has children or not. Uses the size for count, offset for chunk index. |

