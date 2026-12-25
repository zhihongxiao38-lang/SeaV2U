# SeaV2U: A Multimodal Simulation Dataset and Benchmark for Cooperative UAV–USV Perception

SeaV2U is a simulated maritime perception dataset comprising
84 sequences across seven maritime scenes. It provides synchronized
observations from an unmanned surface vehicle (USV) and an unmanned
aerial vehicle (UAV), including RGB images, instance masks, LiDAR
point clouds, platform poses, sensor calibration and vessel annotations.

The dataset supports 2D object detection, instance segmentation,
monocular and LiDAR-based 3D detection, multimodal fusion and
cooperative 3D detection.

## Public releases

| Release | Contents | Sequences | Paired frames |
|---|---|---:|---:|
| [v0.2-preview](https://github.com/zhihongxiao38-lang/SeaV2U/releases/tag/v0.2-preview) | Multimodal data and annotation visualizations | 7 | 700 |
| [v0.1-preview](https://github.com/zhihongxiao38-lang/SeaV2U/releases/tag/v0.1-preview) | LiDAR data and annotations | 7 | 700 |

Both releases cover the same seven sequences and 700 paired
time steps. The multimodal preview adds RGB images, instance
masks, 2D annotations and visualizations.

## Multimodal preview

The multimodal preview contains one sequence from each scene,
with 100 paired time steps per sequence.

- 2,800 RGB images
- 2,800 instance masks
- 1,400 LiDAR point clouds
- 2D and 3D vessel annotations
- Platform poses, calibration and timestamps

Download the data and optional QA archives from the
[v0.2-preview release](https://github.com/zhihongxiao38-lang/SeaV2U/releases/tag/v0.2-preview).

### Documentation

- [Dataset overview](previews/v0.2-preview/README.md)
- [Data format](previews/v0.2-preview/docs/DATA_FORMAT.md)
- [Coordinates and calibration](previews/v0.2-preview/docs/COORDINATES.md)
- [Annotations](previews/v0.2-preview/docs/ANNOTATIONS.md)
- [Quality assurance](previews/v0.2-preview/docs/QUALITY_ASSURANCE.md)
- [Sequence manifest](previews/v0.2-preview/manifest.json)
- [SHA-256 checksums](previews/v0.2-preview/SHA256SUMS.txt)

## LiDAR preview

The original LiDAR preview remains available for earlier studies.

- [Download v0.1-preview](https://github.com/zhihongxiao38-lang/SeaV2U/releases/tag/v0.1-preview)
- [Sequence manifest](manifest.json)
- [SHA-256 checksums](SHA256SUMS.txt)

## Data availability

The complete SeaV2U dataset will be publicly released upon
acceptance of the dataset paper.

The SeaV2U data and code used in the HullCoop study are
available from the author upon request.

## Contact

Zhihong Xiao
University of Science and Technology Beijing
m202410534@xs.ustb.edu.cn
