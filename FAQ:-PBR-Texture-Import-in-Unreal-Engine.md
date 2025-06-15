**# PBR Texture Import in Unreal Engine (Concise Guide)**
Correctly importing Physically Based Rendering (PBR) textures into Unreal Engine (UE) is key for realistic materials. This guide covers essential settings for Albedo, Normal, Roughness, Metalness, and Ambient Occlusion maps, texture resolution strategies, and how UE handles compression.

**# 1. Understanding PBR Texture Maps**
PBR textures define how light interacts with surfaces:
Albedo (Base Color): The surface's diffuse color.
Normal Map: Fakes surface detail by providing angle information.
Roughness Map: Controls surface smoothness (0 = smooth, 1 = rough).
Metalness Map: Differentiates metallic (1) from non-metallic (0) surfaces.
Ambient Occlusion (AO) Map: Simulates soft shadows in crevices.

# 2. General Import Guidelines
File Formats:
PNG (.png) and TGA (.tga): Preferred lossless formats, support alpha channels. Use these for all PBR maps, especially if transparency is needed.
JPG (.jpg): NOT recommended. It's lossy, introduces artifacts, and does not support alpha channels. Importing a JPG with intended alpha will lose that information.
Naming: Use consistent conventions (e.g., T_AssetName_MapType_Resolution.png).
Color Space:
sRGB: For color maps (Albedo/Base Color).
Linear: For data maps (Normal, Roughness, Metalness, AO) – uncheck sRGB.

# 3. Specific Map Import Settings in Unreal Engine
When importing, open the texture's properties in the Content Browser and adjust these settings:
3.1. Albedo (Base Color) Map
sRGB: CHECKED
Compression Settings: Default (DXT1/5) or BC7. (Ensure source supports alpha if needed).
Texture Group: World.
3.2. Normal Map
sRGB: UNCHECKED (data map)
Compression Settings: Normalmap (optimized for normals).
Texture Group: WorldNormalMap.
3.3. Roughness Map
sRGB: UNCHECKED (data map)
Compression Settings: Grayscale (efficient for single-channel data).
Texture Group: World.
3.4. Metalness Map
sRGB: UNCHECKED (data map)
Compression Settings: Grayscale.
Texture Group: World.
3.5. Ambient Occlusion (AO) Map
sRGB: UNCHECKED (data map)
Compression Settings: Grayscale.
Texture Group: World.

# 4. Varying Texture Resolutions
Optimize performance by matching resolution to object size and importance:
Small Objects (flowers, pebbles, UI icons): 256x256px, 512x512px. (Less screen space, less detail needed).
Medium Objects (furniture, props): 1024x1024px. (Balanced detail).
Large Objects / Hero Assets (buildings, ground, characters): 2048x2048px, 4096x4096px. (Significant screen space, high detail needed).

# 5. 8-bit Conversion and Compression in Unreal Engine
8-bit Conversion: Perform this in your external image editor (e.g., Photoshop) before importing. Most PBR maps are 8-bit per channel. UE expects this.
JPG Compression in UE: UE does not convert your textures to JPG. It uses its own internal, GPU-optimized compression algorithms (e.g., DXT, BC7, Grayscale) based on your selected "Compression Settings."
Again, never use JPG as a source for textures that require alpha channels, as JPG strips this information.
By following these guidelines, your PBR materials in Unreal Engine will look realistic and perform efficiently. Always use lossless source formats and leverage UE's internal compression.
