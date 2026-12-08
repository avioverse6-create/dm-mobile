# dm-mobile

Mobile C++ deathmatch game.

## First map: DM Arena

The first environment layout is described in [`assets/maps/dm_arena.json`](assets/maps/dm_arena.json).

- Approximate playable bounds: 640 × 640 world units.
- Two matching GTA San Andreas hangars (model ID `16771`).
- Green ground/landscape patches (model ID `6315`).
- Mixed tree placement around the perimeter (IDs `615`–`617`, `654`–`661`).
- Rock/cliff hills around the outside (IDs `6312`, `6313`, `6347`, `6398`, `744`–`747`).
- Central combat area intentionally left mostly open.

## Asset catalogue

Object IDs and model/texture dictionary names were cross-checked against the [RevolutionX SA:MP Objects catalogue](https://revolutionxserver.de/objects). The catalogue is a reference/index; this repository currently contains the placement manifest, not the binary DFF/TXD model files.

The map manifest expects the runtime asset pipeline to resolve each model ID to its mesh, texture dictionary and collision data. No C++ renderer/asset-loader source exists in this repository yet, so the JSON is not wired into a running scene at this stage.

## Next integration step

Implement or connect a map loader that reads `assets/maps/dm_arena.json`, loads the referenced model IDs and TXD dictionaries, applies position/rotation/scale, and creates collision for terrain, hangars and rocks.
