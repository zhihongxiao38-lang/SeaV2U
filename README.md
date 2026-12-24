# SeaV2U: A Multimodal Simulation Dataset and Benchmark for Cooperative UAV–USV Perception

SeaV2U is a simulated dataset and benchmark for cooperative maritime perception using unmanned aerial vehicles (UAVs) and unmanned surface vehicles (USVs).

## Preview releases

[Multimodal Preview (v0.2-preview)](https://github.com/zhihongxiao38-lang/SeaV2U/releases/tag/v0.2-preview) — LiDAR with synchronized RGB views, instance masks, and 2D annotations. [Documentation](previews/v0.2-preview/README.md).

[LiDAR Preview (v0.1-preview)](https://github.com/zhihongxiao38-lang/SeaV2U/releases/tag/v0.1-preview) — the original LiDAR preview.

The two previews contain the same observations and use different splits; do not count them as independent data.

## SeaV2U LiDAR Preview

SeaV2U is a simulated dataset for cooperative maritime perception using unmanned aerial vehicles (UAVs) and unmanned surface vehicles (USVs). This preview contains **seven training sequences, one per scene, with 100 synchronized UAV–USV frame pairs per sequence** (700 pairs in total).

## Download

Download the seven sequence ZIP files and `SHA256SUMS.txt` from the **Assets** section of the [v0.1-preview release](https://github.com/zhihongxiao38-lang/SeaV2U/releases/tag/v0.1-preview). The ZIP files total **742.81 MiB**.

| Scene | Sequence | ZIP size (MiB) |
| --- | --- | ---: |
| channel | `channel_R01_a40_s6_t1000_Sun` | 107.88 |
| lake | `lake_R01_a55_s6_t1200_Sun` | 106.77 |
| port | `port_R01_a25_s6_t800_Sun` | 96.38 |
| port1 | `port1_R01_a40_s6_t1700_Sun` | 142.65 |
| port2 | `port2_R33_a25_s6_t2000_Sun` | 97.70 |
| port3 | `port3_R61_a25_s6_t1000_Sun` | 93.65 |
| seaislandpro | `seaislandpro_R01_a25_s6_t2000_Sun` | 97.79 |

Exact sizes, frame counts, and SHA-256 checksums are listed in [manifest.json](manifest.json).

## Contents and use

Each ZIP extracts into its named sequence folder. It contains paired LiDAR point clouds, annotations, calibration, poses, and timestamps. Camera images are not included.

- `UAV/` and `USV/`: observations and pose records for each platform.
- `cooperative/`: cooperative annotations and pose records.
- `calibration/` and `timing/`: sensor calibration and timing information.

Keep the internal folder structure unchanged. Machine-specific source paths in metadata have been normalized; scientific data values are preserved.

For checksum verification, place the downloaded ZIP files in a local `releases/` folder beside `SHA256SUMS.txt`, then run:

```text
sha256sum -c SHA256SUMS.txt
```

## Availability and contact

The dataset paper is being submitted for publication. We plan to publicly release the complete SeaV2U dataset after formal acceptance of the dataset paper.

The SeaV2U data and HullCoop code used in the study are available on request from Zhihong Xiao: `m202410534@xs.ustb.edu.cn`.
