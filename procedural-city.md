# Intro
This project aims to design and implement procedural workflow for city modeling.

[![](https://live.staticflickr.com/65535/53450353109_45c1538e07_o.png)](https://live.staticflickr.com/65535/53450353109_45c1538e07_o.png)

# Nodes
Remove internal edges of a polygon: Divide SOP > Remove Shared Edges

# Unsorted
USD/Solaris geometry prep: define material assignment by Houdini groups (create a group for each material on geometry), then if you add "Name" node after groups, USD file will contain mesh divided by groups and in Solaris you will be able to assign materials by those groups.