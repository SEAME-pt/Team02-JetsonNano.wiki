# Welcome to the JetsonNano Wiki! 🚗

The JetsonNano module hosts the ECU software running on an NVIDIA Jetson Nano for an autonomous driving lab platform.
It integrates perception, control, a CAN↔Zenoh middleware, and tooling used to operate the vehicle in manual and autonomous modes.
This repo is a submodule of the Team02-Course monorepo.

---

## Documentation Pages

- [Architecture](./Architecture.md) – Overview of executables, Zenoh IPC, and module interactions.
- [Modules](./Modules.md) – Vehicle System, Middleware, Combined Controller (threads), Detection pipeline.
- [Modes and Automation](./Modes.md) – SAE_0, SAE_1_LKAS, SAE_1_ACC, SAE_3, SAE_4 (SAE_2 planned).
- [Data Flow](./DataFlow.md) – Topics and signal flow between Detection, Controller, and Middleware.
- [Build & Deploy](./BuildDeploy.md) – Build steps, configs, and optional systemd services.
- [Configuration](./Configuration.md) – Zenoh configs, calibration, and tuning.
- [Tools](./Tools.md) – Camera calibration, PID tuning, system monitor, zenoh-router.
- [Troubleshooting](./Troubleshooting.md) – Common issues and tips.

---

## Technical Highlights

- Language/Middleware: C++17, Zenoh pub/sub (no ROS).
- Multi-threaded design:
  - Combined Controller threads: ManualControl (Xbox), SteeringController (PID or MPC, one active), SpeedPidController.
  - Detection: lane detection, object detection, trajectory definition, sign/light classification.
- Hardware interfaces:
  - CAN via Middleware (telemetry and actuation mapping).
  - Camera input for perception (lane/object/sign pipelines).
  - I²C for power/battery sensing (where applicable).
- Control algorithms:
  - Lateral: PID or MPC lane keeping (same runtime behavior today; MPC is drop-in alternative).
  - Longitudinal: Speed PID; ACC supported via object tracking and distance estimation.
  - TrajectoryDefinition by mode:
    - SAE_4: adjusts trajectory to avoid obstacles (re-routing).
    - SAE_3: keeps nominal trajectory (no obstacle-based re-routing).
    - SAE_2: planned; would require ≥2 lanes to enable safe maneuvers.

---

## Repo Structure (summary)

```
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
```

For detailed behavior, see the linked wiki pages above.