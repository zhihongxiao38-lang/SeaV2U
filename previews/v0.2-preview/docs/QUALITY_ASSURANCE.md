# SeaV2U Multimodal Preview · Visual checks

Each QA archive covers all 100 time steps of one sequence. It contains 1,101 PNGs and one JSON index. Every frame has eleven images. All frame paths in `qa/sequence/qa_summary.json` start at the extracted sequence directory.

## Locate a frame

Replace `F` with the six-digit frame ID. Camera and LiDAR subfolders use [sensor names](DATA_FORMAT.md#matching-folders-to-sensor-keys). For example, the USV center camera uses `USV/usv_front_center` under the QA folders.

| Path within the sequence | PNGs per sequence | Content |
|---|---:|---|
| `qa/box2d_overlays/<platform>/<camera>/F.png` | 400 | 2D rectangles on all four views |
| `qa/box3d_overlays/<platform>/<camera>/F.png` | 400 | Projected 3D wireframes on the same views |
| `qa/sequence/lidar_annotations/USV/USV_Lidar/F.png` | 100 | USV points and eligible boxes |
| `qa/sequence/lidar_annotations/UAV/UAV_Lidar/F.png` | 100 | UAV points and eligible boxes |
| `qa/sequence/lidar_bev/late_fusion/late_fusion_F.png` | 100 | Both point clouds and their joint annotation set |
| `qa/sequence/pose/pose_summary.png` | 1 | Routes, relative height, horizontal separation and USV speed |

## Match a vessel across views

Use the `id_key` dictionary in the index to recover the original `instance_id`. The prefixes C, F, P, S and SC mean cargo ship, fishing boat, passenger ship, sailboat and small craft, respectively. Preserve leading zeros. For example, P036 and P36 refer to distinct IDs. A short label is local to its sequence.

Under `frames`, each record lists the frame ID, elapsed time, IDs by sensor and paths to the eleven images. Empty ID lists indicate that the sensor has no eligible vessel in that frame. The image is still included.

## Interpret the images

**Camera views.** The top 1280 × 720 pixels retain the original image coordinates. The strip below reports the camera, view type, instance count, sequence, frame and elapsed time. Cyan marks USV observations and amber marks UAV observations. Each view shows the boxes valid for that camera.

**LiDAR views.** All three maps at a given frame use the current USV platform position as the origin, with north up and east right. The maps span ±250 m on each axis. The triangle marks a LiDAR origin and its forward direction. Point counts refer to finite, nonzero returns. In the joint map, teal points indicate a display pixel occupied by returns from both sensors. The teal box labels identify vessels with valid annotations from both LiDARs. These two meanings are independent.

**Joint annotations.** Blue and orange box labels identify vessels valid only for the USV and only for the UAV, respectively. The joint map displays the union of the two annotation sets. The legacy folder name `late_fusion` refers to this display. No detector predictions are shown. These QA views retain the full sensor annotations, including targets outside the benchmark's 160 m evaluation region.

**Platform motion.** The route plot uses the initial USV position as its fixed origin. The other panels show UAV height relative to the USV, horizontal separation and USV horizontal speed over elapsed sequence time.

## Coverage and counts

A camera observation counts one vessel in one valid view at one time step. The three LiDAR columns count vessel–time pairs by annotation availability before any task-specific spatial restriction. A vessel observed by both LiDARs appears once in the middle LiDAR column.

| Scene | Camera observations | USV only | Both LiDARs | UAV only |
|---|---:|---:|---:|---:|
| Canal | 1,531 | 290 | 277 | 0 |
| Lake | 3,337 | 299 | 452 | 8 |
| Port | 1,569 | 618 | 163 | 17 |
| Container terminal | 3,683 | 383 | 358 | 5 |
| Sea bridge | 2,557 | 529 | 229 | 2 |
| Offshore wind farm | 1,156 | 294 | 173 | 0 |
| Island | 2,218 | 1,389 | 219 | 0 |
| **Total** | **16,051** | **3,802** | **1,871** | **32** |

The seven QA archives cover all 700 preview time steps. The counts measure display coverage and sensor availability. They do not estimate annotation accuracy or the extent of manual review.
