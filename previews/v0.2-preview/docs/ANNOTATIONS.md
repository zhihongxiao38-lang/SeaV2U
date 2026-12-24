# SeaV2U Multimodal Preview · Vessel annotations

## Identities and classes

Start with `cooperative/labels_3d/<frame>.json`. Each element of `objects` describes one vessel at that instant. The combination of **sequence name, frame ID and `instance_id`** identifies a record. The same vessel retains its `instance_id` across frames and sensors within a sequence. IDs can recur in other sequences.

The five `class` values are `cargo`, `fishing_boat`, `passenger_ship`, `sailboat` and `small_craft`.

| Field | Use |
|---|---|
| `instance_id` | Match a vessel across frames and views in a sequence |
| `name` | Join an object to the keys in `meta.json` → `segmentation_targets` and the lists in `modality_annotations` |
| `segmentation_id` | Index the sequence's instance color table |
| `class` | Identify the vessel category |

## Selecting a sensor's targets

Read `training_eligible` for the specific sensor. A vessel can have a valid camera annotation and no valid LiDAR annotation at the same instant.

| Observation | Record holding the flag |
|---|---|
| Camera, compact 2D file | `cooperative/labels_2d/<frame>.json` → `cameras[<camera key>][]` |
| Camera, full 3D file | `objects[].views[<camera key>]` |
| LiDAR, full 3D file | `objects[].lidar_views[<LiDAR key>]` |

The full 3D file also lists eligible object **names** by sensor under `modality_annotations.camera` and `modality_annotations.lidar`. Match these strings to `objects[].name`. For a joint set of LiDAR targets, take the union of the two lists within the frame and count a shared vessel once. Apply any task-specific spatial limits in the chosen [reference frame](COORDINATES.md#common-platform-frame).

## Boxes

**2D.** The `box2d_visible_pixel` field stores an axis-aligned image rectangle with inclusive integer sides `left`, `top`, `right` and `bottom`. The width is `right − left + 1` pixels and the height is `bottom − top + 1` pixels. The rectangle can include occluders and background. Some ineligible records retain a rectangle, so always consult the sensor flag.

**3D.** The `box3d_world` record contains `center`, `size_lwh_m` (length, width, height) and eight `corners` in the world frame. The box center can differ from the origin in `pose_world`. In zero-based corner order, the edges from corner 0 to corners 4, 2 and 1 correspond to length, width and height, respectively. The camera-specific `box3d_camera` stores the geometry in camera coordinates.

## Instance masks

Read `<platform>/segmentation/<view>/<frame>.png` in RGB order, ignoring alpha. The camera folder names are listed in [Data format](DATA_FORMAT.md#matching-folders-to-sensor-keys).

1. Find the vessel by `name` in `meta.json` → `segmentation_targets`. Its `rendered_rgb` triple matches `segmentation_color` in the full 3D record.
2. The same RGB triple is available at row `segmentation_id` of `calibration/instance_segmentation_color_map.npy`. Use the recorded `segmentation_id` because `configured_segmentation_id` can differ.
3. Select pixels whose three channels match the triple exactly. Use nearest-neighbor interpolation if resizing a mask. Black denotes background. Colors outside the vessel lookup carry no vessel class.

## One vessel across modalities

In `channel_R01_a40_s6_t1000_Sun`, frame `000000`, `Small_Craft_009` has `name` equal to `StaticMeshActor_43`. Both LiDAR lists include that name. In the USV middle view, its box extends from pixel $(263,216)$ through $(375,310)$, giving a 113 × 95 px rectangle. Its segmentation ID is 32 and its RGB triple is $(127,191,95)$. The corresponding mask contains 3,942 pixels.
