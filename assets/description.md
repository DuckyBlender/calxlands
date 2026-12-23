# Calxlands

The Far Lands are back.

Calxlands brings back Minecraft 1.17's terrain noise without the fix that hid the Far Lands. Past the border, on all four sides, the noise overflows into walls, stacked shelves and flooded tunnels, up to y=255. Everything else stays modern: biomes, caves, ores, trees and structures.

- The real 1.17 noise, not an imitation, with the corner Far Lands where two sides meet
- Starts where it always did, about 12,550,820 blocks out, or as near as you like
- Continues below y=0 to bedrock at y=-64
- Works with ordinary Minecraft clients
- Runs sandboxed as WebAssembly

Use a new world, or go somewhere new: chunks that already exist don't change.

## Bring them closer

Add a data pack to the world before its chunks generate. For Far Lands 1000 blocks out, make these two files:

`datapacks/farlands/pack.mcmeta`

```json
{"pack":{"description":"Calxlands settings","min_format":129,"max_format":129}}
```

`datapacks/farlands/data/calxlands/worldgen/density_function/start.json`

```json
1000
```

It can be anything from 16 to 1000000, and is rounded down to a whole chunk, so 1000 starts at 992.

Structures are placed as if the Far Lands weren't there, so some end up buried or floating.

A port of [FarLandsPlugin](https://github.com/DuckyBlender/FarLandsPlugin) for Paper.
