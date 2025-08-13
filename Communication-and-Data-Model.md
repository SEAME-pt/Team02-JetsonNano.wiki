# Communication and Data Model

Middleware:
- Bridges CAN <-> Zenoh (battery, lights, speed, etc.)
- Converts speed from CAN to Zenoh; consumes control/throttle commands.

Zenoh topics (examples, adjust to your config):
- Vehicle/1/ADAS/Enable
- Control/Steering, Control/Throttle
- Sensing/Speed, Sensing/Battery, Body/Lights/…

VSS:
- Signals use VSS-inspired hierarchy to standardize naming.

QoS/Configs:
- See config/Zenoh/*.json for sessions, key expressions, and router linkage.