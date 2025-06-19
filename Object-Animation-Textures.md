**Object animation texture** (OAT) is a process almost identical to **vertex animation texture** (*VAT*). However, it makes *one assumption* that opens the door to a whole new way of thinking: **vertices that are part of the same object all move similarly**.

# Theory

Instead of baking the offset and normal data for each vertex at every frame, which would result in a *lot of duplicated data if this assumption holds true*, **the position of the object itself is baked instead**. All vertices that are part of the same mesh point to the same texel, and similar UV scrolling techniques as *VATs* can be used to play the object animation. This, of course, supports multiple objects, just as *VATs* support multiple vertices.

Furthermore, the **object’s orientation** is baked along with its position. Therefore, the vertices can be translated to follow the object’s initial trajectory, while also being rotated around the object’s position to play the object’s rotation. This involves baking a *quaternion*, which can be packed into a single float using the '*[smallest three](#compendium)*' packing method. As a result, a single, very low-resolution 32-bit RGBA *HDR* texture can be used to store the object’s position in the RGB channels and its orientation in the alpha channel, making it an extremely efficient method for playing vertex animation at the object level. Scaling can also be baked and applied in the vertex shader.

# Documentation

> [!Warning]
> OAT is still being worked on and isn't yet available

## Presets

The OAT tool's configuration and settings can be saved as a preset, which can be easily applied with a single click at any time. Presets can be added or removed using the button located to the right of the OAT tool header.

<p align="center">
  <img src="https://github.com/GhislainGir/BlenderGameToolsDoc/blob/main/Doc/Images/Shared/preset.png?raw=true" alt="preset"/>
</p>

This feature uses Blender's internal preset system, which creates Python files to store all the necessary data. These files are stored in the following directories:

```
- Windows: C:\Users\<your username>\AppData\Roaming\Blender Foundation\Blender\<version number>\scripts\presets\operator\databaker_oat\
- MAC: Library\Application Support\Blender\<version number>\scripts\presets\operator\databaker_oat\
- Linux: ~/.config/blender/<version number>/scripts/presets/operator/databaker_oat/
```

> [!WARNING]
> Preset *.py* files can be copied, pasted, and shared across different computers. However, only install presets from trusted sources, as these files can execute malicious Python code on your machine.
