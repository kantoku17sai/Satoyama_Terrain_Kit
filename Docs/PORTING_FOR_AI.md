# Reproducing the demo terrain in another engine (guide for AI assistants and humans)

This kit was authored in Unity 6 (URP). The demo terrain is also exported as plain data so it can be rebuilt in Unreal Engine, Godot, Blender, or anything else. This page tells you what is exact, what is a recommendation, and how to proceed.
**Start with `Data/Terrain/kit_spec.json`** (machine-readable) and look at `Docs/images/terrain_topdown_en.jpg` (the same terrain seen from above, with labels).

Status: the data is exact (exported from the Unity scene). The engine-specific hints below are **untested outside Unity**; verify each step against the top-down map.

## 1. Files

| File | What it is |
|---|---|
| `Data/Terrain/kit_spec.json` | Everything in this page in machine-readable form: coordinates, formulas, layer tables, plant list, rules. |
| `Data/Terrain/Satoyama_height_513_16bit.png` | Heightmap of the north terrain (100 m x 100 m), 513x513, 16-bit grayscale. |
| `Data/Terrain/Meadow_height_513_16bit.png` | Heightmap of the south meadow terrain (100 m x 100 m), same format. |
| `Data/Terrain/Satoyama_splat_layers0-3.png`, `...4-7.png` | Ground-layer weights (RGBA, 512x512). Layers 0-7. |
| `Data/Terrain/Meadow_splat_layers0-3.png`, `...4-5.png` | Same for the meadow (6 layers). |
| `Data/Terrain/placements.csv` | 449 rows: `name, group, x_m, z_m, ground_y_m_absolute` (trees, fallen logs, props, bridge parts). |
| `Textures/...` | Ground, plant, wall and water textures (see `AI-GENERATED.md`). |

## 2. Coordinates and image orientation (exact)

- Units: meters. Unity convention: x = east, y = up, z = north (left-handed).
- Satoyama terrain covers x 0..100, z 0..100. The meadow covers x 0..100, z -100..0; its north edge touches the satoyama south edge, and both edges have the same elevation (no gap).
- **All PNG maps: row 0 = north edge, column 0 = west edge** (top of the picture = north). Flip vertically if your engine wants row 0 = south.
- Heightmap pixel (i, j) (512 intervals, 513 samples) is at x = j/512*100, z = 100 - i/512*100 (satoyama; subtract 100 from z for the meadow).
- Splatmaps are 512x512 (cell centres); sample bilinearly.

## 3. Height (exact)

```
satoyama:  elevation_m = 98.484 + value/65535 * 26.903
meadow  :  elevation_m = 96.702 + value/65535 *  9.887
```
`ground_y_m_absolute` in `placements.csv` uses the same absolute elevation, so you can check your import against it.

## 4. Ground layers (exact)

Weights per pixel sum to about 255 across the layers. The roads, gravel shoulders and walking trails are already painted into the weights; do not add them again. Tile size is the real-world length of one texture repeat.

Satoyama (north): 0 `Road_OldAsphalt` 10 m / 1 `Verge_GravelGrass` 4 m / 2 `Stream_Pebbles` 2.5 m / 3 `Stream_MudLeaves` 4 m / 4 `Path_ForestTrail` 3 m / 5 `Grass_Noshiba` 5 m / 6 cedar litter 3 m / 7 oak litter 3 m (6 and 7 textures arrive in a later release; until then substitute any needle-litter / leaf-litter ground).
Meadow (south): 0 `Grass_Noshiba` / 1 `Verge_GravelGrass` / 2 `Stream_MudLeaves` / 3 `Stream_Pebbles` / 4 mossy soil (approx. 45 % mud + 55 % grass, 2 m) / 5 `Path_ForestTrail`.
Channel order in the PNGs: R,G,B,A = layers 0,1,2,3 of the first file and 4,5,6,7 of the second.

## 5. Things that are described, not exported

- **Stream and water**: a small stream flows north to south along about x = 57 m (toward smaller z). Draw a water surface where the `Stream_Pebbles` weight is high (about >= 0.75 of the layer). 1.3 m waterfall at about z = 23 m, just north of the bridge. Ripple normal maps: `Textures/Water/`.
- **Bridge**: centre (56.5, 17.7), deck 15 m (x) by 6 m (z), over a channel; road runs along x.
- **Retaining wall**: low (about 1 m) stone wall along the road (see the map and `kit_spec.json`); textures `Textures/Walls/` (with height maps for parallax).
- **Pylons**: two transmission pylons with wires at about (13, 82) and (28.8, -81.2).
- **Trees**: positions in `placements.csv` (`name` is a Unity prefab name containing the species, e.g. Sugi = Japanese cedar plantation in the north-east, 20-28 m; Konara/Shide/Kashi = coppice woodland in the north-west, 11-20 m; willows along the stream in the meadow). Use any equivalent model of the same species at a natural height; only species and position matter.
- **Undergrowth** (11 sprite plants, list with base sizes in `kit_spec.json`): camera-facing/crossed-quad cutouts (alpha clip 0.45), random width 0.9x-3.0x of base (meadow 0.55x-3.4x), height varied separately, slight colour variation. Rules: none on road, shoulder, trails (trail weight > 0.12) or stream bed; shade plants (Benishida, Aoki, Yatsude, Hisakaki) under trees; Kansuge and Benishida near the stream; open meadow gets Susuki, Kaya, Todashiba, Nokongiku; Itadori in small patches; blend the mix smoothly over the 22 m zone at the north/south border. Soft dark round blobs on the ground under the plants fake grass shadows.

## 6. Engine hints (recommendations, untested)

**Unreal Engine 5 (Landscape)**
- Import the 16-bit PNG as a heightmap. Valid Landscape sizes are e.g. 505x505 or 1009x1009, so resample 513 -> 505 (or 1009) first.
- Scale: XY (cm per vertex) = 10000 / (vertices - 1) (505 -> 19.84). Z Scale = range_cm / 512: satoyama 2690.3 / 512 = about 5.254, meadow 988.7 / 512 = about 1.931. Set the actor Z location so that value 0 sits at base elevation (98.484 m / 96.702 m) if you want absolute heights.
- Weight maps: split each splat channel into its own grayscale file and import them as per-layer weight maps in a Landscape Layer Info setup. UE allows more than 8 layers but each costs a sampler; merge layers if you need to.
- Undergrowth: Landscape Grass Output (one grass type per plant, driven by the same layers) or PCG; trees: Foliage tool or PCG from `placements.csv`.
- Mirror one horizontal axis (UE is also left-handed but uses x = forward, y = right); check against the top-down map.

**Godot 4**: Terrain3D or HTerrain addons accept 16-bit heightmaps and splat/control maps; use `height_scale` 26.903 / 9.887 and the tile sizes above. Godot is right-handed (-z forward): flip as needed.

**Blender**: displace a 512x512 grid with the 16-bit PNG (strength 26.903 / 9.887 m, midlevel 0), set the Z offset to the base elevation, then mix the ground textures with the splat channels in a shader.

## 7. Recommended procedure for an AI porting this

1. Read `kit_spec.json`, view `terrain_topdown_en.jpg`.
2. Import the heightmaps; compare a few `placements.csv` `ground_y_m_absolute` values with your terrain at those x, z. Fix orientation/scale until they match within a few centimetres.
3. Build the ground material from the splatmaps and the Ground textures; compare with the top-down map (road, stream, trails, woodland, meadow).
4. Scatter trees from `placements.csv`, then undergrowth by the rules in section 5.
5. Add water, bridge, wall, pylons last.

If something here is unclear or wrong, please open an issue.
