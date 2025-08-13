# Build and Deploy

Prereqs:
- JetPack 4.6+, CMake 3.16+, Zenoh C/C++, OpenCV (for perception), CUDA/TensorRT (optional but recommended).

Build on Jetson:
- mkdir build && cd build
- cmake ..
- make -j

Deploy:
- Systemd units: config/Systemd/*.service
- Zenoh configuration: config/Zenoh/*.json
- Docker (optional): deploy/dockerfiles, deploy/scripts/deployToJetson.sh

Notes:
- Ensure camera calibration files are generated (tools/cam_calibration) before running lane detection.