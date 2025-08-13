# Architecture

Overview:
- Zenoh for IPC; CAN bridged by Middleware.
- Four main executables: Vehicle System, Middleware, Combined Controller, Detection.
- Controllers operate by mode:
  - Manual (SAE_0 / SAE_1): use Xbox inputs.
  - Autonomous: use perception outputs.

Data flow:
- Middleware publishes CAN signals (e.g., speed), lights, battery; subscribes to control commands.
- Detection publishes:
  - Lane midpoint error (PID steering input)
  - Trajectory line (MPC input)
  - Obstacle/road mask and object tracks (emergency brake, ACC)
  - Classified signs/lights (behavioral adjustments)
- Combined Controller:
  - ManualControl thread provides manual steering/speed.
  - PIDController or MPCController steer based on mode.
  - SpeedPidController closes the loop on throttle using desiredSpeed/currentSpeed.

Refer to docs/architecture.png for a high-level diagram.