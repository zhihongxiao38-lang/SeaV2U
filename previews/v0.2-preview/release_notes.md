# SeaV2U Multimodal Preview · v0.2-preview

This release expands the seven sequences in the original LiDAR preview with synchronized RGB views, instance masks and 2D annotations. Each sequence has 100 paired time steps from a USV and a UAV.

- Choose `<sequence>_data.zip` for the complete multimodal sequence.
- Choose `<sequence>_qa.zip` for frame-by-frame annotation views, point clouds rendered from above and a motion summary.
- Extract both archives to the same parent directory to inspect observations and annotations together.

The attached `manifest.json` lists file sizes, SHA-256 digests and SeaV2U benchmark splits. Compare downloaded archives with `SHA256SUMS.txt`. The data total 3.91 GiB and the optional QA assets total 5.57 GiB.

The earlier LiDAR preview and this release contain the same observations. The benchmark assigns three sequences to training, two to validation and two to testing. Keep the held-out sequences out of training when evaluating on that benchmark.
