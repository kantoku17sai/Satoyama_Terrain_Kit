# Satoyama Terrain Kit (working title)

> **Early release (textures and documentation only).** The Unity code, tree prefabs and demo scene are being prepared and will be added in a later update. The sections below describe the finished kit.

[日本語版はこちら → README.ja.md](README.ja.md)

A free Unity (URP) kit for building a Japanese **satoyama** landscape. It contains two 100 m × 100 m terrains (a fictional satoyama inspired by the Kanto region of Japan, plus a flat meadow that joins its south edge), a set of terrain layers, undergrowth sprites, tree prefabs, stone-wall textures, small props, and a ready-made demo scene.

**What is a satoyama?** The word (里山) refers to the landscape zone between mountain foothills and farmland, where villagers have traditionally managed a mosaic of woodland, fields, streams and ponds. See the [Wikipedia article on Satoyama](https://en.wikipedia.org/wiki/Satoyama) for background. The kit depicts it as the quiet outskirts of a small country town: coppiced broadleaf woods, cedar plantations, a small stream, a narrow country road and a stone retaining wall. The terrain is fictional and does not depict a real place.

- **No third-party assets.** Code is original; textures were generated with **Nano Banana** (Google Gemini image generation) and post-processed by us. See [AI-generated content](#ai-generated-content).
- **License:** code under MIT; textures free to use in games (commercial use allowed), but not to be redistributed or sold on their own. See [License](#license).

> Status: preparing for release. Screenshots and the package URL will be added at publication.

## Requirements
- Unity 6 (developed on 6000.3)
- Universal Render Pipeline (URP 17)

## Installation (Unity Package Manager) — after release
In **Window → Package Manager → + → Add package from git URL**, enter the repository URL:

```
https://github.com/<user>/<repository>.git
```

## What is included
| Content | Count |
|---|---|
| Terrain heightmaps (satoyama 100 × 100 m, and a meadow 100 × 100 m to its south), 513 × 513, 16-bit PNG | 2 |
| Terrain-layer textures, each with albedo / normal / height / AO / mask: old asphalt road, gravel-and-grass roadside, stream-bed pebbles, stream mud with leaf litter, forest trail, broadleaf leaf litter, cedar leaf litter, grassland (summer and winter variants) | 8 layers |
| Undergrowth sprites (transparent PNG): Japanese pampas grass (susuki), todashiba, knotweed, aster, kaya, aoki, ferns, sedge, and more | about 40 |
| Tree prefabs: Japanese cedar, fir, konara oak, weeping willow, cherry, and others, plus fallen logs and branches | about 190 |
| Stone-wall textures (4 styles) and props: retaining wall, small bridge, stone Buddha statues, stone lantern, transmission tower | — |
| Python scripts that generate a splat map and detail masks from elevation, slope and noise | 2 |
| Demo scene | 1 |

## Quick start
1. Install the package and open the demo scene. Two Terrains are placed side by side: the satoyama in the north and the meadow in the south.
2. Look around in the Scene view. A camera height of about 1.6 m, standing on the road, shows the scale best.
3. To use the kit in your own scene, assign the supplied TerrainLayers to a Terrain and add the undergrowth as Detail prototypes.

## Setup notes and common pitfalls
- **Terrain layers: 8 maximum** per Terrain in URP. The kit uses exactly eight; moss is represented by the mud layer.
- **Create the TerrainData asset first**, then assign terrain layers and call `SetAlphamaps`. If you do it in the other order, the terrain may render as a single flat texture.
- **Detail objects (grass): use `DetailScatterMode.InstanceCountMode` and `DetailRenderMode.Grass`.** With the default coverage mode the sprites may not appear.
- **Heightmaps must be flipped vertically on import.** In the PNGs, the top row is north; Unity's Terrain starts at the south.
- Use a large tile size for the ground textures to hide repetition.
- **Seasons:** summer and winter sets are provided (undergrowth sprites and the grass layer switch together).

## Heightmap format
- 16-bit grayscale PNG, 513 × 513. Values 0–65535 map linearly to the elevation range.
- Satoyama: elevation 98.484–125.387 m; Terrain size 100 × 26.903 × 100 m; position y = 98.484.
- Meadow: elevation 96.702–106.589 m; Terrain size 100 × 9.887 × 100 m. Its north edge matches the south edge of the satoyama.

## License
- **Code:** MIT.
- **Textures:** free to use in games and apps, including commercial projects. You may **not** redistribute or sell the texture files on their own. Credit is appreciated.

## AI-generated content
The textures were generated with Nano Banana (Google Gemini image generation) and then processed by us (seamless tiling, normal/height/mask generation, cut-outs). A list is in [AI-GENERATED.md](AI-GENERATED.md). The copyright status of AI-generated material differs between countries; please check what applies to your use before relying on it.

## Not included
Buildings, road packs, signs, characters, and any game content outside this kit.
