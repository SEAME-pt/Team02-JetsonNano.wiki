# JetsonNano Module

The JetsonNano module hosts the ECU software running on an **NVIDIA Jetson Nano** for an autonomous driving lab platform.  
It integrates **perception, control, CAN↔Zenoh middleware**, and **tooling** used to operate the vehicle in both **manual and autonomous modes**.  

> This repository is a **submodule** of the [Team02-Course](https://github.com/SEAME-pt/Team02-Course) monorepo.

---

> acho que ate prefiro a lista de pontos...
## Documentation Pages

- [Architecture](https://github.com/SEAME-pt/Team02-JetsonNano/wiki/Architecture) – System design and executables overview  
- [Modules](https://github.com/SEAME-pt/Team02-JetsonNano/wiki/Modules) – Core programs and their components  
- [Modes and Automation](https://github.com/SEAME-pt/Team02-JetsonNano/wiki/Modes-and-Automation) – SAE automation levels and behaviors  
- [Perception](https://github.com/SEAME-pt/Team02-JetsonNano/wiki/Perception) – Lane detection, object detection, and traffic classification  
- [Tools](https://github.com/SEAME-pt/Team02-JetsonNano/wiki/Tools) – Utilities for calibration, monitoring and telemetry  
- [Data Flow](https://github.com/SEAME-pt/Team02-JetsonNano/wiki/Data-Flow) – Signal routing between components  

---

## Documentation Pages

| Page | Description |
|------|-------------|
| [**Architecture**](https://github.com/SEAME-pt/Team02-JetsonNano/wiki/Architecture) | System design and executables overview |
| [**Modules**](https://github.com/SEAME-pt/Team02-JetsonNano/wiki/Modules) | Core programs and their components |
| [**Modes and Automation**](https://github.com/SEAME-pt/Team02-JetsonNano/wiki/Modes-and-Automation) | SAE automation levels and behaviors |
| [**Perception**](https://github.com/SEAME-pt/Team02-JetsonNano/wiki/Perception) | Lane detection, object detection, and traffic classification |
| [**Tools**](https://github.com/SEAME-pt/Team02-JetsonNano/wiki/Tools) | Utilities for calibration, monitoring, and telemetry |
| [**Data Flow**](https://github.com/SEAME-pt/Team02-JetsonNano/wiki/Data-Flow) | Signal routing between components |

---

> o que dizes de organizar em tabelas ? remover muitos dos icons claro...

## Technical Highlights

| Category           | Key Points |
|--------------------|------------|
| **Language / Middleware** | C++17, Zenoh pub/sub (no ROS) |
| **Multi-threading** | Controllers: ManualControl (Xbox), Steering (PID/MPC), SpeedPID<br>Detection: Lane, Object, Trajectory, Sign/Light |
| **Hardware Interfaces** | CAN middleware (telemetry/actuation)<br>Camera (lane/object/sign)<br>I²C: INA219 (battery), PCA9685 (servo/motor) |
| **ADAS Functions** | ACC (Adaptive Cruise Control), LKAS (Lane Keeping Assist) |
| **Safety Features** | 🆘 Emergency braking<br>🚶 Crosswalk & yield slowdown<br>📏 Speed limits adaptation<br>🛑 Stop sign & red light stop<br>🚦 Traffic light handling |
| **Trajectory by Mode** | SAE_4: obstacle re-routing<br>SAE_3: nominal trajectory<br>SAE_2: planned (≥2 lanes) |

---

## Repo Structure (summary)

```bash
JetsonNano/
├── src/                 # Core code (ADAS, Controllers, Communication, Detection, Vehicle, …)
│   ├── Controllers/     # MPController, PidController, SpeedPidController, XboxController
│   ├── Detection/       # LaneDetector, ObjectDetector, TrajectoryDefinition, ACC, …
│   ├── MiddleWare/      # BatterySensor, Signals (CAN↔Zenoh)
│   ├── Vehicle/         # Vehicle system internals
│   ├── combinedControl.cpp
│   ├── detection.cpp
│   ├── middleware.cpp
│   └── vehicle.cpp
├── include/             # Headers (mirrors src/ structure)
├── config/
│   ├── Zenoh/           # *.json session/config for each executable
│   └── Systemd/         # Optional systemd service units
├── tools/               # cam_calibration, pid_calibrator, system_monitor, vss, zenoh-router
├── docs/                # Diagrams (architecture.png) and wiki pages
├── deploy/              # Dockerfiles and scripts for Jetson deployment
└── tests/               # Unit/integration tests
