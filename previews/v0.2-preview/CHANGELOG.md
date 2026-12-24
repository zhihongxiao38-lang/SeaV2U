# SeaV2U release history

## v0.2-preview · Multimodal preview

- Retains all seven sequence names and frame IDs from v0.1-preview.
- Adds four RGB views, four corresponding instance masks, 2D annotation records and the sequence color tables. The two LiDAR streams, platform poses, 3D annotations and calibration files shared with the earlier data release are byte-identical.
- Separates the data and QA archives. A new full-frame QA index for every sequence supersedes the two partial legacy QA summaries.
- Records the SeaV2U benchmark split in `benchmark_split`. The earlier release documented its own training split.
- Adds [format documentation](docs/DATA_FORMAT.md), [QA coverage](docs/QUALITY_ASSURANCE.md) and checksums for all fourteen archives.

## v0.1-preview · LiDAR preview

The [original release](https://github.com/zhihongxiao38-lang/SeaV2U/releases/tag/v0.1-preview) contains 700 paired LiDAR frames across seven sequences, along with poses, calibration, timing and annotations.
