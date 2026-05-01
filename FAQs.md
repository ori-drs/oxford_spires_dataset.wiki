Make sure you check the [Known Issues](Known-Issues) first.
## Download

**Q: The download script hangs or is very slow.**  
HuggingFace can be slow for large archives. You can download individual files directly from the [HuggingFace repository browser](https://huggingface.co/datasets/ori-drs/oxford_spires_dataset) or use the [Google Drive mirror](https://dynamic.robots.ox.ac.uk/datasets/oxford-spires/#googledrive).

**Q: What does `check: true` do in `dataset_download.yaml`?**  
It validates the downloaded archives against their checksums after download. Set to `false` to skip validation and speed up re-downloads.

**Q: How do I download just one sequence?**  
Set `patterns` in `configs/dataset_download.yaml` to the specific sequence:
```yaml
patterns:
  - "sequences/2024-03-12-keble-college-02/*"
```

---

## Installation

**Q: `BUILD_CPP=1 pip install .` fails.**  
Make sure PCL and OctoMap are installed. The easiest path is the provided Docker container:
```bash
DOCKER_UID=$(id -u) DOCKER_GID=$(id -g) \
  docker compose -f .docker/oxspires/docker-compose.yml run --build --rm oxspires_utils bash
```

---

## Data format

**Q: What coordinate frame are the LiDAR clouds in?**  
- Raw LiDAR clouds in `<sequence>/raw/lidar-clouds.zip` are in LiDAR sensor frame.
- Undistorted clouds in `undist-clouds/` are in the **base (body) frame**. Use the extrinsic `T_base_lidar` from `sensor.yaml` to convert to LiDAR frame, or `T_cam_lidar` to project directly into a camera.

