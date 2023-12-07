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

We go a bit further with Maya.

# Links
[Pixar USD Documentation](https://openusd.org/release/tut_usd_tutorials.html)