# AI-generated images

All textures in this kit (everything under `Textures/`) were generated with **Nano Banana** (Google Gemini image generation) and then processed by us with Python scripts: cut-out, seamless tiling, upscaling, and normal / height / AO / mask / smoothness maps derived from the pictures.

No photographs of real places and no third-party assets are included. The terrain is fictional.

日本語：`Textures/` 内の絵はすべて Nano Banana（Google Gemini の画像生成）で作り、Python で加工したものです。実在の場所の写真や他人のアセットは含みません。

| Folder | Contents | Generation and processing |
|---|---|---|
| `Textures/Ground/` | Road_OldAsphalt, Verge_GravelGrass, Stream_Pebbles, Stream_MudLeaves, Path_ForestTrail (+ `_alt`) | Albedo generated with Nano Banana, made seamless. Normal, height, AO and mask maps computed from the albedo. |
| `Textures/GroundSummer/` | Grass_Noshiba, Grass_Chigaya, Grass_Weedy, Grass_TallMixed (summer ground of Japanese roadsides and field banks) | Four tiles from one 2×2 sheet; seamless, 2048 px. Normal and smoothness derived from brightness. |
| `Textures/Plants/` | Susuki, Todashiba, Itadori, Nokongiku, Kaya, each in `_Spring` and `_Summer` | Transparent PNG sheets, cut out and placed on a 1024 × 1024 canvas by code. |
| `Textures/StreamPlants/` | Kansuge, Yatsude, Hisakaki, and mosses (Haigoke, Jagoke, Cushion, Mixed) | Cut out from generated images by code. Normal maps computed from the pictures. |
| `Textures/Walls/` | Wall_Big, Wall_Mixed, Wall_TaniZumi, Wall_River (dry stone walls) | Made seamless, upscaled 2× to 2048 px (Lanczos). Normal, height and smoothness derived from brightness. |
| `Textures/Water/` | Ripple_Fine, Ripple_Medium, Ripple_Flow, Ripple_Mixed | Grayscale ripple sheet, made seamless. `_height16.png` (16-bit, 2048 px, upscaled from 1024) and `_normal.png` (OpenGL, derived from the height). |
