## Module Description

module name: unilib-terrain-materials

This module contains constants for terrain materials and utility methods. Constants are custom class instances that contains material ID, name and average color.
All game materials are present.

## Terrain Materials

All constants are stored in `TerrainMaterials` class, you can call them similar to any other public fields:

```java
int stoneID = TerrainMaterials.STONE.id;
```

You can get required material by its name or known ID:

```java
ULTerrainMaterial material = TerrainMaterials.getByID(1); // can be used when converting terrain data from the game into material
material = TerrainMaterials.getByName("stone"); // Same material as above
```

You can also get different grass types by length:

``` java
int length = 3;
ULTerrainMaterial material = TerrainMaterials.getJungleGrass(length);
```