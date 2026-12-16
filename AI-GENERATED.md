# AI-generated images

All textures in this kit were generated with Google Gemini (Nano Banana) and processed with Python scripts (cut-out, seamless tiling, upscaling, normal/height maps derived from the pictures). No photographs of real places or third-party assets are included.


## ground_tiles/ (2026-12-16 作成)
Road_OldAsphalt, Verge_GravelGrass, Stream_Pebbles, Stream_MudLeaves, Path_ForestTrail(+_alt) の albedo は Google Gemini（Nano Banana）で生成した画像を元に、Python で継ぎ目なし化・加工したもの。実在の写真や他人のアセットは使っていない。normal/height/ao/mask は albedo から計算。

## stream_plants/ (2026-12-16 作成)
Plant_Kansuge_A-C, Plant_Yatsude_A-B, Plant_Hisakaki_A-B, Plant_Moss_* の絵は Google Gemini（Nano Banana）で生成した画像を、Python で切り出し・加工したもの。実在の写真や他人のアセットは使っていない。normal は絵から計算。

## stream_plants/moss_v3/ (Nano Banana, 2026-12-16)
Moss_Rock_sheet / Moss_Soil_sheet: 2x2 photographic moss sheets generated with Nano Banana; Moss_Rock_1-4 / Moss_Soil_1-4 are the cropped panels (about 1000 px, not upscaled, not yet seamless).

## season_plants/ (Nano Banana, 2026-12-16)
Plant_Sunny_Susuki/Todashiba/Itadori/Nokongiku and Plant_Kaya_A, each _Spring and _Summer: transparent PNG sheets generated with Nano Banana, cut out and placed on a 1024x1024 canvas by code. src/ holds the original sheets.

## walls/ (Nano Banana, 2026-12-16)
Wall_Big, Wall_Mixed, Wall_TaniZumi, Wall_River: stone-wall (ishizumi) photos generated with Nano Banana, made seamless in code, 2x upscaled to 2048 (LANCZOS). Normal and smoothness are derived from the picture brightness.

## ground_tiles_summer/ (Nano Banana, 2026-12-16)
Grass_Dense, Grass_Meadow, Grass_Clover, Grass_Fresh: summer green lawn/meadow tiles generated with Nano Banana (one 2x2 sheet), made seamless in code, 2x upscaled to 2048. Normal and smoothness derived from brightness.

## ground_tiles_summer/ v2 (Nano Banana, 2026-12-16)
Replaced the Western-lawn look. Grass_Noshiba, Grass_Chigaya, Grass_Weedy, Grass_TallMixed: Japanese (Kanto) roadside / field-bank ground generated with Nano Banana (one 2x2 sheet), seamless in code, 2048. Earlier lawn set kept in old_western/ (not for use).

## water/ (Nanobanana, 2026-12-16)
Ripple_Fine, Ripple_Medium, Ripple_Flow, Ripple_Mixed: stream-surface ripple height maps generated with Nanobanana (one 2x2 grayscale sheet), made seamless in code. _height16.png (16bit, 2048, upscaled from 1024) and _normal.png (OpenGL, derived from the height).
