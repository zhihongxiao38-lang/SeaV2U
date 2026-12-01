# SeaV2U LiDAR Preview

SeaV2U is a simulated maritime perception dataset for cooperation between unmanned aerial vehicles (UAVs) and unmanned surface vehicles (USVs). This preview package contains one selected training sequence from each of seven scene identifiers. Each sequence includes 100 synchronized UAV–USV frame pairs, for a total of 700 frame pairs.

The dataset paper is currently being submitted. The complete dataset will be publicly released after the dataset paper is formally accepted.

## Preview contents

The preview provides paired UAV and USV LiDAR point clouds, platform and sensor poses, calibration metadata, timestamps, frame identifiers, and annotations. Cooperative annotations and the accompanying sequence metadata are retained. Camera images are not included; camera calibration metadata may still be present in the sequence folders.

The sequences illustrate the data structure and cooperative sensing format. This package is a representative preview, not the complete HullCoop evaluation dataset. HullCoop training and inference code are not included.

| Scene identifier | Sequence | Partition | Synchronized frame pairs | ZIP size (MiB) |
| --- | --- | --- | ---: | ---: |
| channel | `channel_R01_a40_s6_t1000_Sun` | train | 100 | 107.88 |
| lake | `lake_R01_a55_s6_t1200_Sun` | train | 100 | 106.77 |
| port | `port_R01_a25_s6_t800_Sun` | train | 100 | 96.38 |
| port1 | `port1_R01_a40_s6_t1700_Sun` | train | 100 | 142.65 |
| port2 | `port2_R33_a25_s6_t2000_Sun` | train | 100 | 97.70 |
| port3 | `port3_R61_a25_s6_t1000_Sun` | train | 100 | 93.65 |
| seaislandpro | `seaislandpro_R01_a25_s6_t2000_Sun` | train | 100 | 97.79 |
| **Total** | **7 sequences** | | **700** | **742.81** |

Sizes refer to the seven released ZIP archives; 1 MiB = 1,048,576 bytes. Exact byte sizes and SHA-256 checksums are recorded in [manifest.json](manifest.json) and [manifest.csv](manifest.csv).

## Data archives and repository files

The seven sequence ZIP archives and `SHA256SUMS.txt` are publicly available in the **Assets** section of the [v0.1-preview release](https://github.com/zhihongxiao38-lang/SeaV2U/releases/tag/v0.1-preview). Download the individual ZIP files from that release. The repository's automatically generated source-code ZIP is not the dataset download.

The repository documentation consists of:

- `README.md`: dataset scope, preview contents, and usage notes.
- `manifest.json` and `manifest.csv`: sequence inventory, sizes, and checksums.
- `SHA256SUMS.txt`: SHA-256 checksums for the seven ZIP files.
- `sanitization_report.json`: metadata path-normalization record.

The `zip_file` entries in the manifests, and the paths in `SHA256SUMS.txt`, describe the prepared local layout: `releases/<sequence>.zip`. On GitHub, the ZIP files are release assets rather than files committed to a `releases/` folder. To use these checksum paths directly, place downloaded ZIP files in a local folder named `releases` beside the manifest and checksum file.

## Extract and inspect

Each archive extracts into its named sequence folder. Keep the internal directory structure unchanged. The principal contents are:

| Location within a sequence | Contents |
| --- | --- |
| `UAV/` | UAV observations and associated records |
| `USV/` | USV observations and associated records |
| `cooperative/` | Cooperative annotations and related records |
| `calibration/` | Sensor calibration and configuration metadata |
| `timing/` | Timing and processing records |
| `meta.json`, `processing.json` | Sequence and preparation metadata |

Some sequences also contain `qa/` summary records. Use the provided frame identifiers, timestamps, calibration, and poses when associating observations across platforms.

To check one archive in PowerShell, run the following from the local package folder and compare the result with `manifest.json` or `SHA256SUMS.txt`:

```powershell
Get-FileHash -LiteralPath '.\releases\channel_R01_a40_s6_t1000_Sun.zip' -Algorithm SHA256
```

With a SHA-256 command-line utility, the complete prepared folder can be checked using:

```text
sha256sum -c SHA256SUMS.txt
```

## Metadata preparation

Machine-specific absolute provenance paths were replaced with verified relative paths or neutral placeholders for source resources that are not distributed. Point clouds, calibration values, labels, coordinates, poses, timestamps, and frame identifiers were retained. The changes are documented in [sanitization_report.json](sanitization_report.json); original machine paths are not included in that report.

## Contact

Zhihong Xiao: `m202410534@xs.ustb.edu.cn`
