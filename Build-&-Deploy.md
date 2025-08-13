# Build & Deploy

Prereqs
- Jetson Nano (JetPack 4.6+), CMake 3.16+, Zenoh C/C++, OpenCV, optional CUDA/TensorRT.

Build (on device)
- mkdir -p build && cd build
- cmake ..
- make -j

Run
- ./build/VehicleSystem
- ./build/MiddleWare
- ./build/CombinedController
- ./build/Detection

Services
- config/Systemd/*.service for deployment.