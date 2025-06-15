PBR Texture Import in Unreal Engine - GitHub FAQ
This FAQ provides answers to common questions about properly importing Physically Based Rendering (PBR) textures into Unreal Engine (UE) for optimal visual quality and performance.

General Questions
Q1: What are the core PBR texture maps and their purposes in Unreal Engine?
A1: The core PBR maps are:

Albedo (Base Color): Represents the diffuse color of a surface.

Normal Map: Fakes geometric detail and surface angles.

Roughness Map: Controls how smooth or rough a surface is, affecting specular highlights.

Metalness Map: Differentiates between metallic and non-metallic surfaces.

Ambient Occlusion (AO) Map: Simulates soft shadows in occluded areas.

Q2: Which file formats are recommended for PBR textures, and which should be avoided?
A2:

Recommended: PNG (.png) and TGA (.tga) are preferred. They are lossless, maintain image quality, and importantly, support alpha channels for transparency.

Avoid: JPG (.jpg) is not recommended. It's a lossy format, introduces visual artifacts, and does not support alpha channels. Using JPG for textures that require transparency will result in the loss of that information.

Q3: What is the importance of color space (sRGB vs. Linear) when importing textures?
A3: Color space is critical for accurate rendering:

sRGB: Use for color maps (e.g., Albedo/Base Color). These are visually interpreted by humans.

Linear: Use for data maps (e.g., Normal, Roughness, Metalness, AO). These maps represent numerical data rather than visual color, so sRGB correction must be unchecked to ensure accurate values.

Import Settings Specifics
Q4: What are the correct import settings for an Albedo (Base Color) Map?
A4:

sRGB: CHECKED

Compression Settings: Default (DXT1/5) or BC7.

Texture Group: World.

Q5: How should a Normal Map be configured upon import?
A5:

sRGB: UNCHECKED (it's a data map)

Compression Settings: Normalmap (this setting is specifically optimized for normal map data).

Texture Group: WorldNormalMap.

Q6: What are the recommended settings for Roughness, Metalness, and Ambient Occlusion (AO) Maps?
A6: All three are data maps and should be configured similarly:

sRGB: UNCHECKED (for all three)

Compression Settings: Grayscale (efficient for single-channel data)

Texture Group: World (for all three)

Texture Resolution & Performance
Q7: How should texture resolution be determined for different objects?
A7: Texture resolution should be optimized based on an object's size and importance in the scene:

Small Objects (e.g., flowers, pebbles, UI icons): 256x256px, 512x512px. (They occupy less screen space).

Medium Objects (e.g., furniture, props): 1024x1024px. (Provides a good balance of detail).

Large Objects / Hero Assets (e.g., buildings, ground, main characters): 2048x2048px, 4096x4096px. (These require higher detail due to their prominence and potential for close-ups).

Compression and Bit Depth
Q8: What does "8-bit conversion" mean in the context of UE, and when should it be done?
A8: 8-bit conversion typically refers to preparing your textures in an external image editor (like Photoshop) before importing them into UE. Most PBR maps are expected to be 8-bit per channel. UE expects this format, and while it can process higher bit-depth textures, it usually outputs them with 8-bit precision suitable for GPU sampling.

Q9: Does Unreal Engine convert textures to JPG for compression?
A9: No, Unreal Engine does not convert your textures to JPG. JPG is a highly lossy format unsuitable for game textures. Instead, UE uses its own internal, GPU-optimized compression algorithms (like DXT, BC7, Grayscale) based on the "Compression Settings" you select during import.

Q10: Why is it crucial to avoid JPG for textures with alpha channels?
A10: JPG format inherently does not support alpha channels. If you use a JPG as a source for a texture that requires transparency (e.g., foliage, decals), all transparency information will be lost, leading to incorrect rendering in Unreal Engine. Always use lossless formats like PNG or TGA for textures with alpha.