
# Welcome to the *JetsonNano* Wiki! 🚗

The **JetsonNano module** contains the main vehicle control software, integrating sensors, decision-making, and actuation for autonomous driving.
This repository is responsible for **real-time control**, **data fusion**, and **vehicle autonomy logic**.

---

## Documentation Pages

* [**[Architecture](https://chatgpt.com/c/689f0881-c0ac-8325-a5c9-20bb8c9a48b2#)**](#) – Overview of software layers, ROS/Zenoh integration, and communication with other modules.
* [**[Control System](https://chatgpt.com/c/689f0881-c0ac-8325-a5c9-20bb8c9a48b2#)**](#) – Longitudinal (ACC) and lateral (LKAS) controllers, PID tuning, and trajectory handling.
* [**[Sensor Integration](https://chatgpt.com/c/689f0881-c0ac-8325-a5c9-20bb8c9a48b2#)**](#) – Details on CAN bus, camera, LiDAR/ultrasound, and IMU integration.
* [**[Perception & Decision Making](https://chatgpt.com/c/689f0881-c0ac-8325-a5c9-20bb8c9a48b2#)**](#) – Interfaces with Machine Learning outputs (lane detection, object recognition).
* [**[Safety & Fail-Safes](https://chatgpt.com/c/689f0881-c0ac-8325-a5c9-20bb8c9a48b2#)**](#) – Emergency braking, watchdogs, and safety conditions.

---

## Technical Highlights

* **Language / Frameworks**: C++17, Zenoh middleware, ROS-like architecture.
* **Real-Time Performance**: Optimized with multi-threading and lightweight message passing.
* **Hardware Interfaces**: I²C (PCA9685, INA219), SPI, UART, and GPIO.
* **Control Algorithms**:

  * Longitudinal: ACC with speed control, stop-sign handling, and emergency braking.
  * Lateral: Lane-keeping assist using perception data.

---

## Repo Structure

```
JetsonNano/
├── src/                # Core control logic
├── include/            # Header files
├── sensors/            # Sensor drivers and wrappers
├── control/            # Controllers (ACC, LKAS, etc.)
├── safety/             # Fail-safes and watchdogs
└── tests/              # Unit and integration tests
```
