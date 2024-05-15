LM2 game objects are heavily controlled through the use of scripts and components (parameters/properties categorized into structs).

A game object is a file type which then has multiple sub data types.

| Value | Type |
| --- | --- |
| -0x6511| Script hash for which script the game object uses. |
| -0x6512| Component offsets that point to raw structs/data present in a script of a map.  |
| -0x6513| Component hashes. Refer to this list on the currently known hash strings. |
| -0x6514| Second hash list, same as the last section. |
| -0x6515| Property Hashes |
| -0x6516| Property List|
| -0x6517| Parent game object (uses all of the parent's data as a base). |