# MapGen assessment evidence

This index covers the experiments and validation reported in Portfolio Part 2. Open the [online MapGen Project Atlas](https://mapgen-project-atlas.elven-bowl-7506.chatgpt.site/) for the interactive project reference, or use the files below to inspect specific results directly on GitHub.

| Study activity | Evidence | What it establishes |
| --- | --- | --- |
| Representing maps | [Map processing documentation](../map_processing_v1.md) and [terrain extraction code](../../src/supmapai/extract/scmap_terrain.py) | Map files can be converted into aligned structural layers. Adaptive resource layouts require an explicit match configuration. |
| Preparing data | [Dataset snapshot](../dataset_v1_adaptive_10km_snapshot.md) and [aggregate strategy data audit](measurements.json) | The automated strategy batch scored 2,764 of 3,108 map versions. Its family-based splits contain 2,236 training, 243 validation and 285 test maps. The 14 October questionnaire check counted eight contributors and 103 distinct participant–map contributions. These counts describe separate collections. |
| Comparing training approaches | [Training and diagnostic measurements](measurements.json) | The all-in model learned to reduce denoising loss, and fresh samples still showed blur and excess density in sparse layers. The staged prototype generated a map that could be played. The experiments used different representations and training setups. |
| Measuring creator control | [Water coverage samples](#water-coverage) and [saved metrics](measurements.json) | Water coverage responded to numeric requests in the four-seed sweep. The multiscale model averaged 2.18 percentage points of absolute error across 12 samples. Both models kept the bases connected in all four tests that requested disconnection. |
| Checking gameplay | [Playable export](#playable-export) and [naval playtest record](tabula-rasa-playtest.json) | One generated export loaded and was judged playable by the project owner. In a separate test on an existing map, a naval factory could produce a battleship, which was pushed onto land and died. The observation helped refine the definition of usable production space. |

## Playable export

**MapGen Heatmap Medium 303** is a generated 10 × 10 km 1v1 map with 32 mass-extractor markers, two hydrocarbon markers, 2,694 trees and 644 natural rocks. Learned stages supplied terrain, water, resource heatmaps and reclaim allocation. Supplied starts, symmetry, deterministic placement and stock materials completed the export. The 25 October 2026 milestone records an in-game load and an informal owner playability judgment. Competitive balance, visual quality and player preference still require evaluation.

![Saved numeric preview of MapGen Heatmap Medium 303](assets/first-playable-preview.png)

## Water coverage

The saved previews show final multiscale terrain for seed 303. The sweep held the two base positions and sampling settings fixed. These three settings are part of the 12-sample evaluation recorded in [the numeric evidence](measurements.json).

| Requested 5% | Requested 20% | Requested 45% |
| :---: | :---: | :---: |
| ![Terrain with 5% requested water](assets/seed303-water05.png) | ![Terrain with 20% requested water](assets/seed303-water20.png) | ![Terrain with 45% requested water](assets/seed303-water45.png) |
| Measured 2.1% | Measured 15.8% | Measured 44.7% |

## Evidence provenance

The numeric file identifies the source records and distinguishes exact saved measurements, aggregate release counts and the recorded all-in diagnostic. The four PNGs are byte-identical copies of saved project previews, identified by SHA-256. The naval record preserves the observed outcome and the fields for unreported trials and region IDs.
