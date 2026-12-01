# Licences — the code is MIT, the data is not

`LICENSE` (MIT) covers the source code in this repository. It does **not** cover the
datasets the app ships, and it cannot: several of them are other people's work under
terms that require attribution or share-alike. This file is the single place that says
which is which, because a dataset with an unclear licence is not data — it is a risk.

## Data assets

| Asset | Path(s) | Source | Terms |
|---|---|---|---|
| Trail and bus geometries | `mobile/assets/trails.geojson`, `web/public/data/trails.geojson`, `web/public/data/bus-parks.geojson` | © OpenStreetMap contributors, extracted by `scripts/build_trails.py` and `scripts/build_bus_stops.py` | **ODbL 1.0.** The `attribution` field in the file must stay. A filtered or clipped extract is a derivative database and keeps these terms. |
| National susceptibility surface (sampled) | `web/public/data/susceptibility.json` | Kincey et al. (2023), Zenodo record 8307964, sampled at our 613 slope points | **CC-BY-4.0.** Attribute the authors and indicate that changes were made (we sample at points, we do not redistribute the raster). |
| Administrative units | `web/public/data/administration.json` | [rgtstha/NEPAL-QUEST-DATA](https://github.com/rgtstha/NEPAL-QUEST-DATA), fetched once and compiled offline | The upstream repository **states no licence**. Treat as attribution-required and confirm the terms before any commercial redistribution. |
| Seasons / rainfall context | `web/public/data/seasons.json` | Open-Meteo (ERA5) | See <https://open-meteo.com/en/license>. |
| Terrain tiles and texture | `web/public/data/terrain.bin`, `terrain.json`, `terrain-texture.jpg` | AWS Terrain Tiles (SRTM/ASTER/NED) | See <https://registry.opendata.aws/terrain-tiles>. |
| Panoramas | `web/public/data/panoramas/*.png` | Rendered from the DEM by `scripts/render_panorama.py` | Derived from the terrain source above; its terms apply. |
| **Our own measurements and outputs** | `advisories.json`, `timeline.json`, `complaint-index.json`, `provenance.json`, `observability-*.json`, `observability-by-month.json`, `slopes-*.geojson`, `frames.json`, `places.geojson`, `demo-script.json`, `benchmark/`, `reports/` | This repository's scripts | **MIT**, same as the code. |
| Captured service evidence | `evidence/` | Output of the public services listed in `docs/DATA.md` | Not relicensed. Each file records what produced it; check the source's terms before redistributing. |
| Model weights | not in this repository | Pinned, licensed and measured in `docs/MODELS.md` | Per model. |

Provenance for every file in `web/public/data/` — what produced it and whether it is
reproducible — is in `web/public/data/README.md`. The pipelines themselves are in
`docs/DATA.md`.

## Rules

1. **Never relicense a data asset under MIT.** The MIT file covers code; copying an
   ODbL or CC-BY file into a "MIT" bundle is a licence violation, not a shortcut.
2. **Keep the attribution strings.** `trails.geojson` carries
   `"attribution": "© OpenStreetMap contributors, ODbL 1.0"`; the licence requires it
   and the app reads it.
3. **Derivatives inherit terms.** A trail extract for one region is still ODbL.
4. **Ship this file with any bundle.** If you redistribute the app or its data, this
   file and the credits it lists travel with it.
5. **If a row says "verify", verify.** `administration.json` is the one upstream that
   does not state a licence; do not assume one.

## Credits

Trail data © OpenStreetMap contributors, ODbL 1.0. Susceptibility surface © Kincey
et al. 2023, CC-BY-4.0. Administrative units from rgtstha/NEPAL-QUEST-DATA. Rainfall
context from Open-Meteo. Terrain from AWS Terrain Tiles. Models per `docs/MODELS.md`.

This file is not legal advice.
