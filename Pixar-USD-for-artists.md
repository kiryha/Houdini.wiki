# Introduction

Here we will collect knowledge related to the Pixar USD file format.

The goal is to create a "Procedural Modeling Language" (let's call it PROMO for now) similar to Houdini VEX, but much more high-level and powerful and output scene data to the USD. For example, we should easily create a procedural city with PROMO:

```C
include PROMO

city = PROMO.createCity(parameters)
PROMO.saveToUSD(city)
```

This PROMO then can be used as a middle layer in the text-to-3d Large Language Model. 

# USD Python API
In 