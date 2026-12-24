# SeaV2U Multimodal Preview · Coordinates and calibration

## Coordinate systems

| Frame | Axis order | Origin | Units |
|---|---|---|---|
| World (NED) | North, east, down | Scene reference | m |
| USV or UAV (FRD) | Forward, right, down | Vehicle reference point | m |
| Camera or LiDAR (FRD) | Forward, right, down | Sensor origin | m |
| Image | Horizontal $u$ to the right, vertical $v$ down | Top-left pixel | px |

The world frame is local to the simulation scene. Sensor locations relative to each platform are in `vehicle_local_pose` in `calibration/cameras.json` and `calibration/lidars.json`. Position components are in metres. Angles with the `_deg` suffix are in degrees.

## Frame-specific poses

Use the [sensor key](DATA_FORMAT.md#matching-folders-to-sensor-keys) for the observation at the selected frame. The following poses give the origin and orientation of the local frame in world coordinates.

| Local frame | File relative to the sequence | JSON field |
|---|---|---|
| USV or UAV | `<platform>/pose/<frame>.json` | `actual_vehicle_pose` |
| LiDAR | `<platform>/ouster/<frame>.json` | `pose_world` |
| Camera | `cooperative/labels_3d/<frame>.json` | `cameras[<sensor key>].pose` |

For a local frame $S$, let $\mathbf{t}_{WS}$ be the `position` vector in $(x,y,z)$ order. Normalize the `orientation` quaternion, reading its named components in scalar-first order $(w,x,y,z)$. Its rotation matrix $\mathbf{R}_{WS}$ maps local directions into the world frame. The equations below use column vectors.

## Aligning LiDAR and camera observations

For a LiDAR point $\mathbf{p}_L$, transform it into the world frame and then into the selected camera frame.

$$
\mathbf{p}_W=\mathbf{R}_{WL}\mathbf{p}_L+\mathbf{t}_{WL},
\qquad
\mathbf{p}_C=\mathbf{R}_{WC}^{\mathsf{T}}(\mathbf{p}_W-\mathbf{t}_{WC}).
$$

The world poses already include each sensor's mounting offset. Applying `vehicle_local_pose` again would count the offset twice. For a world-space box corner, start directly from $\mathbf{p}_W$.

Read `intrinsics` from the same camera entry in `labels_3d`. The preview uses a pinhole camera with $f_x=f_y=640$ px and $(c_x,c_y)=(640,360)$ px. **The forward component $X_C$ is the depth.** For $\mathbf{p}_C=(X_C,Y_C,Z_C)^{\mathsf{T}}$ with $X_C>0$,

$$
u=f_x\frac{Y_C}{X_C}+c_x,
\qquad
v=f_y\frac{Z_C}{X_C}+c_y.
$$

Check image bounds before indexing the raster. A projected point inside the image can still be occluded.

## Common platform frame

For joint point clouds, map each sensor's points through its own world pose. Then replace the camera pose in the inverse transform above with the USV `actual_vehicle_pose`. The result is in USV forward–right–down coordinates. A detector using forward–left–up coordinates takes $(x,-y,-z)$ instead. Transform box corners and points into the same frame before comparing them.

## Numerical check

In `channel_R01_a40_s6_t1000_Sun`, frame `000000`, the USV middle camera records the center of `Small_Craft_009` at approximately $(39.293,-19.261,-5.877)$ m in camera coordinates. The projected center is near $(326.28,264.28)$ px, inside the [stored 2D box](ANNOTATIONS.md#one-vessel-across-modalities).
