# Controllers

ManualControl:
- Reads Xbox controller; provides manual speed/steering.

PIDController:
- Uses lane midpoint error to compute steering in autonomous modes.

MPCController:
- Uses trajectory line for predictive steering when enabled.

SpeedPidController:
- Uses desiredSpeed and currentSpeed to regulate throttle.

Modes:
- SAE_0 / SAE_1_LKAS: manual steering/speed dominate.
- Higher autonomy modes: controllers consume perception outputs; manual inputs used only when in manual mode.