# Privacy, safety, and trust

## Defaults
- No camera or microphone capture until the user explicitly enables a specific feature.
- Local processing and local storage by default.
- No upload of raw household audio/video by default.
- Clear indicator when a sensor or optional sensing feature is active.
- User-accessible deletion and export controls.
- Configurable event retention.

## Alert language
Prefer: “Possible water leak detected near the kitchen. Please check the sensor and floor.”

Avoid: “Your house is flooding” or “AI guarantees your home is safe.”

## Safety boundaries
- Never replace certified smoke, carbon-monoxide or security alarms.
- Never automatically unlock doors, switch high-power circuits, or operate water valves based only on AI output.
- Treat sensor data as potentially faulty or stale.
- A disconnected sensor must be shown as offline/unknown, not safe.
- Do not promise emergency dispatch or remote alerts unless actually built and tested.

## Data minimization
Store event type, sensor identifier, time and user confirmation. Do not store raw audio/video unless a future feature has a specific need, explicit consent, retention controls and a clear deletion path.
