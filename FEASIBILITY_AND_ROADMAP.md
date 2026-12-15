# Feasibility and roadmap

## Build order

### Phase 0 — clickable concept
- Static dashboard and event examples.
- Validate whether users understand the alert language.
- No sensor connection or AI.

### Phase 1 — phone-only MVP
- Household checklist and recurring reminders.
- Local event history.
- User-entered events and confirmation states.
- Permission and privacy settings.
- Offline-first behavior.

### Phase 2 — one sensor
- ESP32 + water-leak sensor.
- Local Wi-Fi event message.
- Pairing, sensor health indicator and test mode.
- Reject malformed/duplicate messages.
- No automatic water shutoff.

### Phase 3 — reliability
- Test network loss, sensor disconnect, stale timestamps and power cycling.
- Measure false alarms and missed events.
- Add configurable quiet hours and retention.
- Document supported phone versions and battery behavior.

### Phase 4 — optional on-device AI
- Select one narrow task, such as candidate classification of a specific sound.
- Compare against a simple baseline.
- Test with consented, diverse recordings and realistic background noise.
- Run locally and expose only a candidate event, not an authoritative safety judgment.
- Do not proceed if false alarms or missed events make the feature misleading.

## Feasibility risks

| Risk | Mitigation |
|---|---|
| False alarms | user confirmation, conservative thresholds, visible uncertainty |
| Sensor disconnect | explicit “sensor offline” status; never show stale “safe” status |
| Network security | authenticated pairing, local-only access by default, no open unauthenticated receiver |
| Privacy concerns | opt-in sensing, local processing, visible sensing indicator, short retention |
| Phone battery / old hardware | avoid continuous camera use; event-driven sensors; benchmark low-end Android devices |
| Over-scoped AI | ship the rule-based sensor MVP first |

## Evaluation plan

Run a small supervised pilot with consenting users. Record test events, detection latency, false alerts, missed alerts, setup time, offline success and user comprehension. Do not publish fabricated metrics. Report sample size and test conditions.
