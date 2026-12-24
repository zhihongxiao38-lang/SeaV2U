# SeaV2U Multimodal Preview · Data format

The seven sequence archives share one layout. Extract `<sequence>_data.zip` into a common parent directory. The matching `<sequence>_qa.zip` adds a `qa/` folder under the same sequence. Data readers can use the data archive alone.

## Finding a frame

Each sequence contains 100 observations at 5 Hz. Pair files by **sequence name and six-digit frame ID** (`000000` through `000099`). The same ID in another sequence refers to a different observation.

In the table, `F` denotes the six-digit frame ID and `P` denotes either `USV` or `UAV`. All paths start at the extracted sequence directory.

| Path | Files per sequence | Content |
|---|---:|---|
| `P/camera/<view>/F.png` | 400 | Four color views per frame |
| `P/segmentation/<view>/F.png` | 400 | Instance colors on the corresponding image grid |
| `P/ouster/F.npy` | 200 | Two sensor-local point clouds per frame |
| `P/ouster/F.json` | 200 | LiDAR pose, point count and sensor timestamp |
| `P/pose/F.json` | 200 | Platform and sensor poses |
| `cooperative/poses/F.json` | 100 | Joint pose record for both platforms |
| `cooperative/labels_2d/F.json` | 100 | Per-camera 2D annotations |
| `cooperative/labels_3d/F.json` | 100 | Vessel identities, 3D boxes and per-sensor validity |
| `cooperative/labels/F.json` | 100 | Legacy pose-only records with `label_status` set to `pose_only_no_3d_box` |
| `meta.json`, `processing.json`, `calibration/`, `timing/` and `cooperative/visibility_reference.json` | 10 | Sequence metadata, calibration and timing |
| **Data archive total** | **1,810** | **Excludes QA files** |

## Matching folders to sensor keys

Use the full key in the annotation and calibration files. The middle USV camera uses `middle` on disk and `usv_front_center` in JSON.

| Platform | Camera or LiDAR folder | Sensor key |
|---|---|---|
| USV | `camera/left` | `USVSensorRig/usv_front_left` |
| USV | `camera/middle` | `USVSensorRig/usv_front_center` |
| USV | `camera/right` | `USVSensorRig/usv_front_right` |
| UAV | `camera/front_oblique` | `UAV1/uav_front_oblique` |
| USV | `ouster` | `USVSensorRig/USV_Lidar` |
| UAV | `ouster` | `UAV1/UAV_Lidar` |

**Images.** Both PNG streams contain 1280 × 720 pixels with four 8-bit channels (RGBA). Read the first three channels in RGB order. Replace `camera` with `segmentation` to locate the paired instance image. Preserve exact RGB values when decoding [instance colors](ANNOTATIONS.md#instance-masks).

**Point clouds.** Each NumPy array has shape `(65536, 3)` and type `float32`. Each row stores sensor-local `(x, y, z)` in metres. The array length counts measurement slots. Exclude all-zero rows and any non-finite coordinates before applying a [spatial transform](COORDINATES.md).

**Time.** Each line of `timing/frame_times.jsonl` describes one frame. Use `logical_time_s` for elapsed sequence time, from 0.0 to 19.8 s in 0.2 s steps. Preserve sensor timestamps as 64-bit integers in nanoseconds. The camera and LiDAR timestamps agree within each of the 700 preview frames.

**File references.** The `images` entries under `cameras` in `labels_3d` and the `points` entry in each LiDAR JSON use sequence-relative paths. Historical source references such as `source_raw_points` describe provenance and may refer to files outside the preview.
