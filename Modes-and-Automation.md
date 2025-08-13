# Modes and Automation

Summary
- SAE_0: Full manual (steering and speed from Xbox).
- SAE_1_LKAS: Lateral assist (PID/MPC steering), speed manual.
- SAE_1_ACC: Longitudinal assist (Speed PID), steering manual.
- SAE_2: Planned combined LKAS + ACC; will require ≥2 lanes to enable (for safe lane changes).
- SAE_3: Autonomous without obstacle-based trajectory re-routing (keeps trajectory; braking may still occur on detected hazards).
- SAE_4: Autonomous with obstacle avoidance via trajectory re-planning (TrajectoryDefinition adjusts path).

Controllers
- Steering: PID or MPC (currently same runtime behavior; choice of controller backend).
- Speed: SpeedPidController using desiredSpeed/currentSpeed.

Placeholders
- partialControl, conditionalAutomation, autonomousControl exist but share behavior between PID/MPC for now; differentiation primarily occurs in Detection’s TrajectoryDefinition for SAE_3 vs SAE_4, and future SAE_2 logic.