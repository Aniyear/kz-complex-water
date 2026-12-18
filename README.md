# KZ Complex Water v1.0: hand-labeled Sentinel-2 patches of complex water bodies in Kazakhstan

Author: Aniyar Baibossyn (Astana IT University), ORCID 0009-0000-7061-0881.

## Content
- 39 patches of 16 water bodies (saline and pink lakes, salt flats, reed belts, rice paddies, a canal, narrow rivers, mountain lakes), 297 polygons.
- `subset` in `patches.csv`: `main_test` (11 objects, 23 patches, 2024), `independent_test` (5 objects, 5 patches, 2024), `extra_2023` (the 11 main objects, 2023).
- `<patch_id>.tif`: 128 × 128 pixels, 10 m, float32 surface reflectance, bands B02, B03, B04, B08, B11, B12 (B11 and B12 bilinearly resampled from 20 m); nodata −9999.
  Source: Sentinel-2 Level-2A from the Earth Search catalog (item id in `patches.csv`). The catalog metadata applied an offset of −0.1 to reflectance
  that was already corrected for the processing baseline; this was restored, so the values are standard surface reflectance.
- `<patch_id>.geojson`: manual polygons in the UTM zone of the patch, property `class_id` (see `classes.json`).

All files are in one folder of the archive; `SHA256SUMS.txt` lists their checksums. Patches with 0 polygons contain no open water.

## Labeling rules
One annotator drew the polygons in QGIS on the Sentinel-2 image of the same date (true color, NIR and SWIR composites); Esri imagery only refined shapes.
Index maps and model predictions were not shown. Labels were frozen before any method was evaluated.
Unlabeled area inside a patch is land. Priority where polygons overlap: uncertain (255) > land excluded from water (0) > other classes.
For a binary water mask, rasterize on a fine grid and call a 10 m cell water if classes 1–4 cover at least half of it; exclude cells touched by class 255.
Reeds, salt crust and ice are not open water under this definition.

## Limitations
One annotator, no field survey, no measured annotator agreement. The objects were chosen as difficult and are not a random sample.

## License
Labels: CC BY 4.0. Contains modified Copernicus Sentinel data (2023–2024).
