`oxspires_tools` is the Python package bundled with this repository. It provides utilities for working with sensor data, calibration, trajectories, and depth generation.


## Key modules

### `oxspires_tools.sensor.Sensor`

Loads and provides access to sensor calibration parameters.

```python
from oxspires_tools.sensor import Sensor

sensor = Sensor("configs/sensor.yaml")

# Camera intrinsics and distortion for depth projection
K, D, h, w, fov_deg, _ = sensor.get_params_for_depth("cam_front", pose_format, pose_path)

# Extrinsic transform (e.g. base → cam_front as 4×4 SE3 matrix)
T_cam_base = sensor.tf.get_transform("base", "cam_front")
```

### `oxspires_tools.dataset`

Utilities for synchronising images and LiDAR clouds by timestamp.

```python
from oxspires_tools.utils import get_image_pcd_sync_pair

pairs = get_image_pcd_sync_pair(image_dir, lidar_dir, max_time_diff=0.025)
# pairs: list of (image_path, pcd_path, time_diff)
```

### `oxspires_tools.trajectory`

Trajectory I/O in TUM and VILENS SLAM formats.

```python
from oxspires_tools.trajectory.file_interfaces import VilensSlamTrajReader, TumTrajReader

traj = VilensSlamTrajReader("poses.csv").read()   # → evo PoseTrajectory3D
traj = TumTrajReader("trajectory.txt").read()
```

### `oxspires_tools.depth`

Generates depth images, surface normal maps, and LiDAR-on-camera overlays.

```bash
python scripts/generate_depth.py
```

Outputs per-camera:
- `depths_euc_accum_0/` — 16-bit PNG depth images (Euclidean distance, encoded as `depth × depth_factor` stored as `uint16`)
- `normals_*/` — surface normal maps
- `*_overlay/` — LiDAR points projected onto camera images (JPEG)

## Contributing

See the [contributing guide](https://github.com/ori-drs/oxford_spires_dataset/blob/main/docs/contributing.md). We use [Ruff](https://github.com/astral-sh/ruff) for formatting and linting, enforced via `pre-commit`.
