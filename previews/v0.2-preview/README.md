# SeaV2U Multimodal Preview

**v0.2-preview** · 7 scenes · 700 paired time steps · 4 cameras · 2 LiDARs

SeaV2U is a simulated maritime perception dataset for unmanned surface vehicles (USVs) and unmanned aerial vehicles (UAVs). This preview pairs three USV camera views with an oblique UAV view and a LiDAR scan from each platform. Vessel IDs link the image observations, instance masks and 3D boxes within a sequence.

## Choose a download

Find the sequence under **v0.2-preview** in [Releases](https://github.com/zhihongxiao38-lang/SeaV2U/releases). Each sequence has two independent ZIP assets. The data archive contains the full multimodal records. The optional QA archive contains annotated images, top-down LiDAR views, a motion plot and a frame index. Either archive can be inspected on its own.

| Scene | Sequence | Benchmark split | Data (MiB) | QA (MiB) |
|---|---|---|---:|---:|
| Canal | `channel_R01_a40_s6_t1000_Sun` | test | 544.44 | 754.21 |
| Lake | `lake_R01_a55_s6_t1200_Sun` | val | 470.33 | 621.81 |
| Port | `port_R01_a25_s6_t800_Sun` | train | 433.29 | 574.43 |
| Container terminal | `port1_R01_a40_s6_t1700_Sun` | test | 704.08 | 1,000.93 |
| Sea bridge | `port2_R33_a25_s6_t2000_Sun` | train | 568.59 | 824.06 |
| Offshore wind farm | `port3_R61_a25_s6_t1000_Sun` | train | 640.17 | 971.76 |
| Island | `seaislandpro_R01_a25_s6_t2000_Sun` | val | 643.09 | 957.37 |

The seven data archives total **3.91 GiB**. The QA archives total **5.57 GiB**. All fourteen archives expand to **13.47 GiB**. Each sequence contains 100 time steps at 5 Hz. Together they provide 2,800 color images, 2,800 instance masks and 1,400 point clouds.

## Inspect one observation

1. Download `channel_R01_a40_s6_t1000_Sun_data.zip` and `channel_R01_a40_s6_t1000_Sun_qa.zip`. Compare their SHA-256 digests with [SHA256SUMS.txt](SHA256SUMS.txt). The [manifest](manifest.json) also lists the compressed and extracted sizes in bytes.
2. Extract both into the same parent directory. Each ZIP already contains the sequence folder. The QA files appear in its `qa/` subdirectory.
3. Open `USV/camera/middle/000000.png` and `qa/box2d_overlays/USV/usv_front_center/000000.png`. Look for **SC009**, the short label for `Small_Craft_009`.
4. Open `qa/sequence/lidar_bev/late_fusion/late_fusion_000000.png` to find the same vessel in the joint LiDAR view. The [annotation example](docs/ANNOTATIONS.md#one-vessel-across-modalities) gives its box and instance color.

## Benchmark scope

These are the same seven sequences as the [LiDAR preview](https://github.com/zhihongxiao38-lang/SeaV2U/releases/tag/v0.1-preview). The split column follows the SeaV2U dataset benchmark, which assigns three of them to training, two to validation and two to testing. The earlier LiDAR release used a different split. Do not count the two releases as separate observations. For benchmark comparisons, keep validation and test sequences out of training.

The subset covers all seven scene types under the Sun weather setting, including evening sequences. It supports format checks, visualization and initial experiments. Reproducing the full benchmark requires the complete training, validation and test sets.

## Documentation

- [File layout and sensor keys](docs/DATA_FORMAT.md)
- [Coordinates and calibration](docs/COORDINATES.md)
- [Vessel annotations and instance masks](docs/ANNOTATIONS.md)
- [Reading the QA files](docs/QUALITY_ASSURANCE.md)
- [Version history](CHANGELOG.md)
