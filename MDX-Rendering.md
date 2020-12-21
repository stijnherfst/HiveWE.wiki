This document describes MDX rendering for both SD and HD modes. The MDX format is fairly complex to load and render. For a binary specification of MDX you can refer to this [excellent description](https://www.hiveworkshop.com/threads/mdx-specifications.240487/) by GhostWolf.

The rendering mode (SD/HD) of a model can differ per geoset as it is dependent on the material. Thus, it is possible to have a model that is partially SD and partially HD such as the following ogre (image by Retera):

![SD/HD fusion](http://g2f.nl/0lyf4e6)

If a material has a (valid?) shader then it is rendered in HD mode, otherwise it is rendered in SD mode.

# GeosetAnimation
Some rendering implementations use an alpha of 0.75 for a geoset as a cutoff where they hide the geoset entirely, but this is not correct. Geoset alphas do not have a cutoff. 

# Materials and Layers
| Filter Mode                     | Behaviour                                                                                                                                                                                                             | Can be used in material layers | Can be used in particle emitters | Opacity (Alpha)   | Draw order        | Depth set | Sort order errors within own geoset |
|---------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------|----------------------------------|-------------------|-------------------|-----------|-------------------------------------|
| None (aka Opaque)               | The geoset draws as solid, with no blend to the frame buffer.                                                                                                                                                         | Yes                            | No                               | Fixed             | Opaque queue      | On        | No                                  |
| Transparent (aka 2 Color Alpha) | The geoset draws as solid except for regions over which the texture map alpha channel is black, where the geoset is completely transparent. The cutoff from transparent to solid is 75% white in the alpha channel.   | Yes                            | No                               | Fixed or animated | Opaque queue      | On        | No                                  |
| Blend                           | Standard filter mode using an 8-bit alpha channel texture and/or opacity channel. New pixel color and the current frame buffer pixel color are blended together using the new pixel alpha value as a blending factor. | Yes                            | Yes                              | Fixed or animated | Transparent queue | Off       | Yes                                 |
| Additive                        | The geoset adds its RGB color values to the frame buffer (saturating at pure white), causing a ghost-like glowing effect. Most spells use this to make glowing effects.                                               | Yes                            | Yes                              | Fixed or animated | Transparent queue | Off       | No                                  |
| AddAlpha                        | Behaves the same as Additive, but cannot be used in particle emitters.                                                                                                                                                | Yes                            | No                               | Fixed or animated | Transparent queue | Off       | No                                  |
| Modulate                        | Pixels' color values are multiplied together; The geoset multiplies its RGB values to the frame buffer, making a semi-transparent darkening of the background.                                                        | Yes                            | Yes                              | Fixed             | Transparent queue | Off       | No                                  |
| Modulate2x                      | The geoset first doubles its initial RGB values, then multiplies them against the frame buffer. This technique causes both brightening and darkening in one pass.                                                     | Yes                            | Yes                              | Fixed             | Transparent queue | Off       | No                                  |
| AlphaKey (aka 2 Bit Alpha)      | Behaves the same as Transparent, but cannot be used in material layers.                                                                                                                                               | No                             | Yes                              | Fixed or animated | Transparent queue | Off       |                                     |

## SD
Every material can seem to have any number of layers each with their own blendmode and properties such as TwoSided. Only the first layer is taken into account when sorting for transparency. So if the blendmode for layer 0 is either None or Transparent then the material is considered opaque. If the blendmode is any of the others such as Blend or Additive then it is considered transparent.

Afaict the only way to draw SD geosets is doing a draw call for every single layer in the geoset its material.

## HD
In HD mode only the first 6 layers are used for actual rendering. They have to be in the right order which is

0. Diffuse
1. Normal
2. ORM
3. Emissive
4. Teamcolor
5. Environment

Except for layer 0, all blendmodes, static alphas and any other properties seem to be ignored. It seems that HD mode layer 0 supports all the flags such as TwoSided and NoDepthTest.

To efficiently render HD materials you should have a shader that takes in the 6 layer textures instead of doing 6 individual draw calls for every layer.

### Diffuse
The diffuse textures are simple [S3TC DXT3/DXT5](https://en.wikipedia.org/wiki/S3_Texture_Compression) textures and your image loading library should easily handle that. It is also possible to directly upload the texture data to the GPU without decompression as most GPUs can use the compressed data natively. The relevant OpenGL function for this is `glCompressedTexImage2D`

### Normal
The normal maps are two channel red green [3Dc/DXN/BC5](https://en.wikipedia.org/wiki/3Dc) textures. Again you can upload these directly to the GPU without decompression. Using the model tangents you can then construct a TBN matrix which you multiply with the light direction in the vertex shader to get the tangent light direction. Then in the fragment shader you sample the normal texture and reconstruct the third (blue) component using the fact that the 3D vector they form should have a total length of 1.
```cpp
vec2 texel = texture(normal, UV).rg;
vec3 normal = vec3(texel, sqrt(1.f - texel.x * texel.x - texel.y * texel.y));
``` 
Then you can dot product this with the tangent light direction to get the final contribution. We add some ambient light because otherwise we would get totally dark sides.
```cpp
float contribution = (dot(normal, tangent_light_direction) + 1.f) * 0.5f;
color.rgb *= clamp(contribution + 0.3f, 0.f, 1.f);
```

### ORM
The orm map has three channels which are occlusion, roughness and metalness.

### Emissive
?

### Teamcolor
A replaceable texture supposed to represent teamcolor. Since its a solid color you don't need to use a texture per se and can just use a uniform or pass it in a buffer.

### Environment
A texture used for the shiny stuff when the ORM texture has metalness.