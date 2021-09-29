# FFXI line-of-sight meshes

This repository contains triangle meshes for each zone in the FFXI world, which describe the solid objects in each zone that can not be seen through by players or NPCs.

These files are originally based on the collision meshes from the game itself, and as such may contain barriers near edges and other artifacts that should not always come into play with regards to performing line-of-sight checks.

See how to edit the meshes in [[Blender here|Editing in Blender]].

## Preprocessing

The original collision meshes have been preprocessed to reduce the amount of triangles in the mesh by using Blender along with this [process_obj.py](https://github.com/EdenServer/losmeshes/blob/meta/process_obj.py) script. This is done because the collision meshes are massive in size, and contains a lot of detail that isn't necessary when trying just to determine if a sight-line is obstructed or not.

The reduction in the amount of triangles also greatly reduces the memory footprint and time it takes when a program does ray-intersection checks on the model.
