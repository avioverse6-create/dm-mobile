# dm-mobile

Mobile C++ deathmatch game.

## First map: DM Arena

The map placement manifest is `assets/maps/dm_arena.json`.

- Playable bounds: 640 × 640 world units.
- Two matching hangars placed symmetrically near the central combat field.
- Continuous ground plane configured with a GTA grass texture reference.
- Mixed trees and groundcover distributed around the perimeter and outer play space.
- Eight varied rock/cliff formations frame the map.
- Central combat area remains open for player-versus-player fights.

## RevolutionX object references

Object IDs, model names and TXD dictionary names are referenced from the [RevolutionX SA:MP Objects catalogue](https://revolutionxserver.de/objects). The linked “objects using this texture” relation is useful for discovering which models depend on a TXD dictionary.

The catalogue page is an index, not a bundle of DFF/TXD binaries. The current commit updates the placement manifest; it does not yet include extracted model or texture files and does not make the scene render by itself.

## Runtime integration still required

The C++ runtime needs to:
1. Load the map JSON.
2. Resolve each GTA model ID to a DFF mesh and TXD texture dictionary.
3. Load the ground material and vegetation textures.
4. Apply transform, scale and collision.
5. Create the ground plane and terrain collision.

The repository currently has no renderer or DFF/TXD asset loader, so this is the map layout stage, not a playable in-game scene yet.
