# Introduction

Here we will collect knowledge related to the Pixar USD file format.

The goal is to create a "Procedural Modeling Language" (let's call it PROMO for now) similar to Houdini VEX, but much more high-level and powerful and output scene data to the USD. For example, we should easily create a procedural city with PROMO:

```C
include PROMO

city = PROMO.createCity(parameters)
PROMO.saveToUSD(city)
```

This PROMO can be a middle layer in the **text-to-3d** Large Language Model. 

# USD Python API
## Prerequisites
You will need Python37 and USD Python API. Install Python from the internet. Fortunately, the compiled USD Python API already exists and can be installed with `pip install usd-core`.

## Hello USD World!
Pixar [USD Hello World tutorial](https://openusd.org/release/tut_helloworld.html) is amazing. Once you have USD Python API installed it is easy to build your first USD scene.

We go a bit further and export scene geometry from Maya 2023. Create any polygons in current scene and run this script:

```Python
"""
Export geometry from Maya scene to USD file
"""

import os
from pxr import Usd, UsdGeom
import pymel.core as pm

# Create USD stage
usd_file_path = 'D:/maya_geometry.usda'

if os.path.exists(usd_file_path):
    os.remove(usd_file_path)

# Create USD stage and root object
stage = Usd.Stage.CreateNew(usd_file_path)
root_xform = UsdGeom.Xform.Define(stage, '/')

for mesh in pm.ls(type='mesh'):

    # Initialize geometry data
    vertex_positions = []
    face_vertex_counts = []
    face_vertex_indices = []

    # Create a USD Mesh primitive for the mesh object
    usd_mesh = UsdGeom.Mesh.Define(stage, root_xform.GetPath().AppendChild(mesh.getParent().name()))

    # Iterate over the faces/vertices and collect geometry data
    for face in mesh.faces:
        vertex_indexes = face.getVertices()
        face_vertex_counts.append(len(vertex_indexes))
        for vertex_index in vertex_indexes:
            vertex = mesh.vtx[vertex_index]
            vertex_position = vertex.getPosition()
            vertex_positions.append((vertex_position[0], vertex_position[1], vertex_position[2]))
            face_vertex_indices.append(vertex_index)

    # Set the collected attributes for the USD Mesh
    usd_mesh.GetPointsAttr().Set(vertex_positions)
    usd_mesh.GetFaceVertexCountsAttr().Set(face_vertex_counts)
    usd_mesh.GetFaceVertexIndicesAttr().Set(face_vertex_indices)

# Save the USD stage to the file
stage.GetRootLayer().Save()
```

# Links
[Pixar USD Documentation](https://openusd.org/release/tut_usd_tutorials.html)