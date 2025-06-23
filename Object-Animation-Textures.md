**Object Animation Texture** (*OAT*) is a technique very similar to **Bone Animation Texture** (*BAT*), and to a lesser extent, **Vertex Animation Texture** (*VAT*). *OAT* is based on a single key assumption that opens the door to a new way of thinking: vertices belonging to the same object move in a similar way.

# Theory

Instead of baking offset and normal data for each vertex at every frame—which would result in a lot of duplicated data if the assumption holds true—*OAT* bakes the transform of the object itself. All vertices of a given mesh point to the same texel, and *VAT*-style UV scrolling can be used to play back the object animation. This approach naturally supports multiple objects, just as *VAT* supports multiple vertices.

Conceptually, this is similar to *BAT*, as if all vertices were skinned to a single bone—like a rigid, mechanical mesh. *OAT* removes the need for an armature, bones, and the indirection of sampling a skinning texture to locate the correct texel storing a bone transform. Instead, the object's transforms are baked directly into a texel within one or more textures, and all mesh vertices directly reference this texel via their UVs.

Multiple textures can be used to store position, rotation, scale, and other data. Reconstructing the object’s animation is conceptually similar to reconstructing skeletal animation using *BAT*. The object must first be rotated (and possibly scaled) around its pivot point, and then the positional offset is applied. Typically, the first baked frame contains absolute data representing the object’s rest pose in world or local space, while the following frames store relative transforms to move the object into its animated pose.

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
