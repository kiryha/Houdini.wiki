# Intro
This project aims to design and implement procedural workflow for city modeling.

[![](https://live.staticflickr.com/65535/53450353109_45c1538e07_o.png)](https://live.staticflickr.com/65535/53450353109_45c1538e07_o.png)

# Workflow
## Facades
We split the building into facades. A **facade is** a part of a building between two corners.

## Shape Grammar
We split the facade into levels (floors). Each level design is defined by shape grammar stored in a "**BDF**" JSON file.  

BDF stands for **Building Definition File** and contains building style and assembly data:

```json
{
"levels": 
    "0": {
        "LevelIndex": 0,
        "LevelHeight": 3.2,
        "LevelRule0": ["C|(A)|C", "C|(B)|(C-D)*|(B)|C"]
    },
"modules": {
    "A": {
        "width": 2.4
    }
  }
}

```


# Unsorted

USD/Solaris geometry prep: define material assignment by Houdini groups (create a group for each material on geometry), then if you add "Name" node after groups, USD file will contain mesh divided by groups and in Solaris you will be able to assign materials by those groups.

Remove internal edges of a polygon: Divide SOP > Remove Shared Edges