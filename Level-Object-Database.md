This section stores all the objects to load in a level. The data itself is loaded into referenced script functions.

Sections:

| Value | Size | Type |
| --- | --- | --- |
| -0x6501 | Object[SectionSize / 16]  | Object to load. |
| -0x6502 | Uint32[SectionSize / 4]  | List of script file hashes. |
| -0x6503 | ScriptHashIndex[SectionSize / 8]  | List of script file hashes + index. |

## Object

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x0 | 4 | Uint32 | Name hash |
| -0x4 | 4 | Uint32 | Object type hash |
| -0x8 | 4 | Uint32 | Script function hash to load object data |
| -0xA | 4 | Uint32 | Script file index from 0x6502. |

## ScriptHashIndex

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| -0x0 | 4 | Uint32 | Name hash |
| -0x4 | 4 | Uint32 | Index |