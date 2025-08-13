# Architecture

- IPC: Zenoh pub/sub; Middleware bridges CAN ↔ Zenoh.
- Executables:
  - Vehicle System (vehicle state + actuation)
  - Middleware (CAN bridge)
  - Combined Controller (manual + PID/MPC + Speed PID)
  - Detection (lanes, objects, signs/lights)
- Controllers switch inputs based on mode (manual vs autonomous).
- Diagram: see docs/architecture.png