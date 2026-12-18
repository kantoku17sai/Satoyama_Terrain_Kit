# Satoyama Terrain Kit (working title)

> **Early release (textures and documentation only).** The Unity code, tree prefabs and demo scene are being prepared and will be added in a later update. The sections below describe the finished kit.

![A stream, a small bridge and a cedar plantation in the satoyama demo](Docs/images/hero_stream_bridge.jpg)

| | |
|---|---|
| ![Meadow with a country trail](Docs/images/meadow_trail.jpg) | ![Trail through mixed woodland](Docs/images/trail_forest.jpg) |

*Screenshots of the demo scene (Unity 6, URP). Everything shown is made from this kit's own textures and original models.*

**▶ [Try the demo in your browser (WebGL)](https://kantoku17sai.github.io/Satoyama_Terrain_Kit_Demo/)** — walk around the demo terrain with WASD + mouse, or by touch on a phone (left half of the screen to walk, right half to look). The first load downloads about 65 MB. [Demo repository](https://github.com/kantoku17sai/Satoyama_Terrain_Kit_Demo)

[日本語版はこちら → README.ja.md](README.ja.md)

A free Unity (URP) kit for building a Japanese **satoyama** landscape: two 100 m × 100 m terrains (a fictional satoyama inspired by the Kanto region of Japan, plus a flat meadow joined to its south edge), terrain-layer textures, undergrowth sprites, tree prefabs, stone-wall textures, small props and a demo scene.

**Satoyama (里山)** is the landscape between mountain foothills and farmland, where woods, fields and streams have long been managed together by villagers ([Wikipedia](https://en.wikipedia.org/wiki/Satoyama)). The kit shows the quiet edge of a small country town: coppice woods, a cedar plantation, a stream, a narrow road and a stone wall. The terrain is fictional and does not depict a real place.

- **No third-party assets.** Code is original; textures were generated with **Nano Banana** (Google Gemini image generation) and post-processed by us. See [AI-generated content](#ai-generated-content).
- **License:** code under MIT; textures free to use in games (commercial use allowed), but not to be redistributed or sold on their own. See [License](#license).

## Map of the demo terrain
![Top-down map of the demo terrain: ground layers, stream, bridge, wall, trees](Docs/images/terrain_topdown_en.jpg)

The map is drawn from the demo scene data: ground-layer paint, heights (contours every 2.5 m), the stream, the small bridge and waterfall, the stone retaining wall, pylons and the placed trees.

**Reproducing it in another engine (Unreal, Godot, Blender…)**: heightmaps, ground-layer weight maps and tree positions are included as plain data in `Data/Terrain/`. See [Docs/PORTING_FOR_AI.md](Docs/PORTING_FOR_AI.md) and `Data/Terrain/kit_spec.json` (written so that another AI assistant can follow it).

## Requirements
- Unity 6 (developed on 6000.3)
- Universal Render Pipeline (URP 17)

## Installation (Unity Package Manager) — not yet available
*The package files (`package.json`, code) are not in the repository yet, so this does not work yet. For now, download the textures and data from this repository.*

In **Window → Package Manager → + → Add package from git URL**, enter the repository URL:

```
https://github.com/kantoku17sai/Satoyama_Terrain_Kit.git
```

## What is included
*This table describes the finished kit. In the early release only the textures under `Textures/` are included; the demo terrain data is in `Data/Terrain/`; the rest (other undergrowth sprites, tree prefabs, code, demo scene) will be added later.*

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
