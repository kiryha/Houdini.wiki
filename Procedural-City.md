# Intro
This project aims to design and implement procedural workflow for city modeling.

[![](https://live.staticflickr.com/65535/53450353109_45c1538e07_o.png)](https://live.staticflickr.com/65535/53450353109_45c1538e07_o.png)

# Procedural Facade Segmentation with a Shape Grammar
## Abstract
Design a procedural system to split a single vertical polygonal wall (facade) into smaller sections using shape grammar rules defined in a user-editable JSON file. The approach treats the facade as an initial shape that is subdivided vertically into floors and then horizontally into facade elements (e.g. wall segments, windows, doors) according to the grammar. This allows a Houdini setup where a single input quad is automatically partitioned floor-by-floor and window-by-window based on rules. 

## Overview
The system workflow is divided into two main stages: 

* **Parsing the Shape Grammar from a JSON definition**,  
* **Geometry Segmentation of the input polygon according to the parsed rules**. 

Below is the high-level process:

* **Input Preparation**: Start with a single vertical quadrilateral polygon representing the building facade. Ensure it’s oriented vertically (height axis) for consistent rule application. Also provide a JSON file containing the shape grammar that defines how to split the facade.

* **Grammar Definition (JSON)**: The JSON describes the facade’s hierarchical split rules. It specifies vertical segmentation (floor heights and floor types) and, for each floor type, a horizontal segmentation pattern. This includes special floor types like a ground floor (with an entrance) and a repeated upper floor pattern. We assume this JSON is authored manually by artist.

* **Vertical Segmentation (Floors/Levels)**: Using the grammar, the system first slices the facade polygon horizontally into floor bands. For example, a rule may carve out one ground floor of a specified height and then repeat an upper-floor slice a given number of times​. This yields separate geometry for each floor of the facade.

* **Horizontal Segmentation (Tiles/Windows)**: Each floor band is then subdivided vertically (along the facade’s width) into smaller segments. According to the grammar, these segments could represent walls, windows, doors, etc., arranged across that floor​. For instance, a ground floor might be split into an entrance region and wall segments, while an upper floor is split into a series of window panels separated by wall columns.

* **Assembly of Segments**: After these splits, the facade is composed of many smaller polygonal pieces, each corresponding to a logical facade element (e.g. a window region or wall panel). At this stage, the segmentation is complete. The next step will be to instantiate detailed pre-modeled geometry.

## Implementation
### Assembly of Segments
#### Key rule
Never scale high‑detail modules (windows, balconies) non‑uniformly.
If the slot doesn’t match, pick a narrower or wider variant, or change the grammar so the maths fits. Only featureless filler panels are allowed to stretch.

#### Core Idea
A split segment is just a slot with a known width × height and a semantic tag (Corner, Wall, Window, Entrance, …). You drop a mesh (the module) into that slot. A module’s nominal size must match the slot size unless the module is flagged as scalable or tileable.

1) Partition  
Grammar cuts the facade into rectangles; each rect knows its size and label.

2) Lookup  
For each label find the module entry in the library (BDF/JSON).

3) Fit check  
If rect.width == module.width → instance directly. If not: Exact ‑ use variant mesh of that label with matching width. Tile ‑ repeat a narrow unit mesh (WallCap, Pipe, Vent…) until filled. ScaleOK ‑ scale along X if the asset is marked scalable (never on detailed windows; safe on plain wall panels).• Fallback ‑ adjust neighbouring flex wall strips; last resort stretch a low‑detail filler mesh. |  

4) Place  
Copy the mesh into the rect, pivot on the left edge, Y‑up, Z‑out.

#### The asset library you need  
* **Fixed‑width meshes** for any element that can’t stretch: windows, doors, corner piers, balcony boxes. Width variants are cheap: same mesh cloned at 1 m, 1.2 m, 1.5 m, 2 m…
* **Scalable meshes for plain surfaces**: blank wall, trim, spandrel panel. Author with clean UVs along X so stretching doesn’t show.
* **Tile‑able meshes**: repeating grille, louvre, vent strip; just repeat until fit.
* **Transition pieces**: left and right “caps” that bluntly hide mismatches (Matrix used WallCapL, WallCapR).

Nothing stops you from generating the mesh procedurally instead of pre‑modeling, but the film/game pipelines usually go with pre‑modeled modules + instancing because it’s fast and art‑directable.




# Workflow R&D
## Building Structure and Shape Grammar
The building shape is defined by the **mass model**, a simplified representation of a building structure.

To refine the building we slice it into individual modular components. We organize modules by **levels**, vertical segments of a building. The level can contain one or more floors.
[![](https://live.staticflickr.com/65535/54198294979_e059d51894_o.jpg)](https://live.staticflickr.com/65535/54198294979_e059d51894_o.jpg)

Base Modules: corner, wall, entrance. Additional Modules: Wall Cap, Transition (designed to be scaled to fill the gaps), Pillar/Column. The **building modules** are generated in a specific size, size is stored in a module dictionary as width and height.
[![](https://live.staticflickr.com/65535/54198328638_32bb219b3c_o.jpg)](https://live.staticflickr.com/65535/54198328638_32bb219b3c_o.jpg)

**Shape Grammar** represents an architectural style so it may be reproduced on buildings (mass models) of different sizes. 

Once building modules are defined, we need to assemble them to create a facade.
[![](https://live.staticflickr.com/65535/54198105671_0e3fa6d482_o.jpg)](https://live.staticflickr.com/65535/54198105671_0e3fa6d482_o.jpg)

Shape grammar includes levels:
[![](https://live.staticflickr.com/65535/54198547860_512742df9f_o.jpg)](https://live.staticflickr.com/65535/54198547860_512742df9f_o.jpg)

The shape grammar is stored in a "**BDF**" JSON file. 

BDF stands for **Building Definition File** and contains building style and assembly data:
[![](https://live.staticflickr.com/65535/54198562855_0987dbc4d4_o.jpg)](https://live.staticflickr.com/65535/54198562855_0987dbc4d4_o.jpg)

```json
{
"levels": 
    "0": {
        "Level_index": 0,
        "Level_height": 3.2,
        "level_repeat": 1,
        "Level_rule": {
            "F0": ["C|(W)C"],
            "F1": ["C|(A)|C", "C|(B)|(C-D)*|(B)|C"],
            "S0": ["C|(W)|C", "(A)"]
            }
    },
"modules": {
    "A": {
        "width": 2.4
    }
  }
}

```

Let's figure out what's going on here.

`levels` — vertical split. The "0", "1", "2", etc. keys tell how many levels each facade has.  
`modules' — module library, definitions of each module.

`F0, F1, S0, etc` — horisontal split, front (F) and side (S) facades definitions..

`"F0": ["C|(W)C"]`  
Front orientation "F", size bucket "0"

* "F0" = front‑facade rule‑set #0
* The list holds one rule‑string, so that exact string is applied when the system sees a face tagged F0.


`F0, F1, F2 …`  
Same face orientation, different size classes.

* All strings are written for the front orientation, but with increasing nominal length.
* At run‑time the solver measures the strip length, expands each grammar, computes the leftover gap, and picks the first rule that fits (or best fit).
    * Short façade → F0
    * Medium → F1
    * Long → F2, etc.
* If you have only one size to support, one entry (e.g., F0) is enough.

`["C|(A)|C", "C|(B)|(C-D)*|(B)|C"]`  
Several strings inside one list = alternative patterns for the same size class.

* Both strings are valid F0 layouts.
* The generator picks one:
    * deterministic (first that fits some secondary constraint), or
    * stochastic (random choice / weighted choice).
* Useful for subtle variation without changing size category.

## Implementation
The  Building Profile is a starting point for building creation that defines building shape. If we extrude the Building Profile on a certain distance (building height) we get the building "**Mass Model**".

Building Profile example:
[![](https://live.staticflickr.com/65535/53939127000_051f6014df_o.jpg)](https://live.staticflickr.com/65535/53939127000_051f6014df_o.jpg)

In Houdini, we split Building Profile into primitives (see Building Profile example image above that has 4 primitives: 0, 1, 2, 3) and each primitive will be a facade base. Extruding the facade base will give us a facade.

# Solaris and USD
#### Import USD to Solaris
* From "Geo" context: **Scene Import (All)** or **Sop Import** nodes.
* From USD File: **Sublayer** or **Asset Reference** nodes

#### Unpack USD
* The **SOP Modify** node, **Unpack USD Primitives to Polygons** check box
* The **SOP Modify** node, go inside, and create the **Unpack USD** node.

#### Export USD from Solaris
The **USD ROP** node, set **Save Style** to **Flatten Stage** 

#### Geometry
In the geometry context, all meshes will be brought into Solaris as a single mesh. Introduce the "name" attribute to split mesh into different pieces.

#### Material assignment
Create material: **Quick Surace Material** and then **Assign Material** or **Material Linker**.
Add node **Name** to geometry nodes to get different objects in USD

#### Subdivide Geometry
Create **Mesh Edit** node, turn ON **Subdivision Scheme**, drag and drop **mesh** primitive to the **Primitives** field. To control the quality of subdivision add **Render Geometry Settings**, set **Dising > Dising Quality**

USD/Solaris geometry prep: define material assignment by Houdini groups (create a group for each material on geometry), then if you add a "Name" node after groups, USD file will contain mesh divided by groups and in Solaris, you will be able to assign materials by those groups.

Remove internal edges of a polygon: Divide SOP > Remove Shared Edges

# References
[1] The Matrix Awakens: Creating a World | Tech Talk | State of Unreal 2022. https://www.youtube.com/watch?v=xLVJP-o0g28