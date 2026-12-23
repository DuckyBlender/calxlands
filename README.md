# Calxlands for Calcite

A plugin for [Calcite](https://calcitemc.com) servers, Minecraft 26.4.1, that brings back the Far Lands. It doesn't run on Paper: use [FarLands for Paper](https://github.com/DuckyBlender/FarLandsPlugin) there.

Calxlands uses Minecraft 1.17's terrain noise without the fix that hid the Far Lands. Past the border, on all four sides, the noise overflows into walls, stacked shelves and flooded tunnels, up to y=255. Everything else stays modern: biomes, caves, ores, trees and structures.

- The real 1.17 noise, not an imitation, with the corner Far Lands where two sides meet
- Starts where it always did, about 12,550,820 blocks out, or as near as you like
- Continues below y=0 to bedrock at y=-64
- Works with ordinary Minecraft clients
- Runs sandboxed as WebAssembly

**[Download calxlands.calcite](https://github.com/DuckyBlender/calxlands/releases/latest/download/calxlands.calcite)**

## Install

Put `calxlands.calcite` in the server's `plugins/` folder and restart. Use a new world, or go somewhere new: chunks that already exist don't change.

## Config

`plugins/calxlands/config.toml`, made on the first start. Restart to apply:

| Option | Default | What it does |
| --- | --- | --- |
| `start` | `12550816` | Blocks from 0 to the Far Lands, on X and Z in both directions, rounded down to a whole chunk |

For Far Lands you can walk to, use `start = 1000`. It only changes chunks that haven't been generated yet.

Structures are placed as if the Far Lands weren't there, so some end up buried or floating.

## Build

Put this folder beside a copy of Calcite's `plugins/sdk`, so that `../sdk` is the SDK, then:

```sh
calx build --target wasm32 --release calxlands.calx -o plugin.wasm
mkdir -p package/calxlands/assets
cp plugin.toml plugin.wasm package/calxlands/
cp assets/description.md package/calxlands/assets/
calcite --pack-plugin package/calxlands
```

This writes `package/calxlands.calcite`.

## License

[Apache 2.0](LICENSE)
