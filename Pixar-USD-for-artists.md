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

import random
from pxr import Usd, UsdGeom
import pymel.core as pm


def get_geometry_data(mesh):
    """
    Get points data for each face for USD file record
    """

    points = []  # World position coordinates (tuples) for each geometry point (point3f[] points)
    face_vertex_counts = []  # Number of vertices in each geometry face (int[] faceVertexCounts)
    face_vertex_indices = []  # List of geometry vertex indexes (int[] faceVertexIndices)

    # Get vertex data for each face
    vertex_index = 0
    for face in mesh.faces:
        vertex_indexes = []
        for vertex in face.getVertices():
            position = tuple(mesh.vtx[vertex].getPosition(space='world'))
            points.append(position)
            vertex_indexes.append(vertex_index)
            vertex_index += 1

        face_vertex_counts.append(len(vertex_indexes))
        face_vertex_indices.extend(vertex_indexes)

    return points, face_vertex_counts, face_vertex_indices


def process_geometry(stage, root_xform):
    """
    Iterate over all scene meshes and record them to the USD stage
    """

    for mesh in pm.ls(type='mesh'):

        # Create a USD Mesh primitive for the mesh object
        usd_mesh = UsdGeom.Mesh.Define(stage, root_xform.GetPath().AppendChild(mesh.getParent().name()))

        # Get geometry data
        points, face_vertex_counts, face_vertex_indices = get_geometry_data(mesh)

        # Set the collected attributes for the USD Mesh
        usd_mesh.GetPointsAttr().Set(points)
        usd_mesh.GetFaceVertexCountsAttr().Set(face_vertex_counts)
        usd_mesh.GetFaceVertexIndicesAttr().Set(face_vertex_indices)


def export_geometry():
    """
    Create USD file and record geometry data
    """

    # Create USD stage
    usd_file_path = f'D:/maya_geometry_{random.randint(1, 1000)}.usda'

    # Create USD stage and root object
    stage = Usd.Stage.CreateNew(usd_file_path)
    root_xform = UsdGeom.Xform.Define(stage, '/')

    process_geometry(stage, root_xform)

    # Save the USD stage to the file
    stage.GetRootLayer().Save()
    print(f'>> {usd_file_path}')


export_geometry()
```

# Links
[Pixar USD Documentation](https://openusd.org/release/tut_usd_tutorials.html)