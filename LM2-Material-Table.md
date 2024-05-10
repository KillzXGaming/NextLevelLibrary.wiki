This format is used to store all the game material presets. The materials themselves are hardcoded in rendering, with the table including additional data like parameters, vertex shader code to use, depth, blend, and some other info.

For a mesh to use these, it simply has to have the material name hash for the preset, then use the same parameters in the material data section.

# Material Table

## Sections

| Type | Description |
| --- | --- |
| 0xB400 | Vertex shader |
| 0xB320| Material Data | 

The material data then has sub sections

## Material

| Type | Description |
| --- | --- |
| 0xB321| Raster flag list. | 
| 0xB322| Depth flag list. | 
| 0xB323| Blend flag list. | 
| 0xB324| Stencil flag list?  | 
| 0xB325| Header |
| 0xB326| Name (as string) | 
| 0xB327| Material parameter indices as bytes. | 
| 0xB328| Material parameter offsets as bytes. | 
| 0xB329| Vertex shader indices as bytes. Always 0 as there is only one vertex shader. | 
| 0xB32A| Vertex shader offsets as bytes. | 
| 0xB32C| Variation ID list in ushorts. | 
| 0xB32D| Variation render order ID list in shorts. | 
| 0xB330| Variation list. | 

The material then has a variation list at chunk 0xB330 which contains data for the material.
Variations can include different depth, raster, blend, parameters, and other changes but still target the same material renderer.

### Material Variant/Sub

| Type | Description |
| --- | --- |
| 0xB331| Render state. | 
| 0xB322| Header | 
| 0xB323| Name (as string) | 
| 0xB324| Parameter offsets | 
| 0xB325| Indices with unknown purpose. | 


### Render state

| Type | Description |
| --- | --- |
| sbyte | RasterizerConfigIndex | 
| sbyte | DepthConfigIndex| 
| sbyte | BlendConfigIndex| 
| byte | RenderSetting1 (3)| 
| byte | RenderSetting2 (2)| 
| byte | RenderSetting3 (0xFF)| 
| byte | RenderSetting4 (0xFF)| 
| byte | RenderSetting5 (0)| 
| uint32 | Unknown | 
| uint32 | Unknown | 
| uint32 | Unknown | 


### Header

| Type | Description |
| --- | --- |
| ushort| VariationID| 
| byte| NumUsedParameters| 
| byte| NumUsedIndices| 
| ushort| Vertex ShaderCode Offset (the shader function offset to start code) | 
| ushort| Geometry ShaderCode Offset (the shader function offset to start code) | 