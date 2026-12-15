# HomeHalo
## A Privacy-First Smart Living Co-Pilot

**Make your home smarter. Keep your data yours.**

HomeHalo is an offline-first, mobile-centric home awareness concept that combines an Android smartphone, affordable ESP32 sensors, and optional on-device intelligence to help households notice potential problems earlier.

> **Project status:** Concept and static UI prototype. The Android application, production firmware, sensor communication, and AI inference are not yet implemented. This repository does not represent a validated safety system.

---

## The vision

What if your home could help you notice the small things that matter without requiring expensive smart appliances, constant internet access, or sending private household data to the cloud?

HomeHalo explores that possibility by turning an everyday Android smartphone into a simple home-awareness hub.

Instead of building another smart-home application filled with disconnected sensor readings, HomeHalo focuses on three questions:

- What might have happened?
- Why should I check it?
- What should I do next?

The goal is not to make a home completely autonomous. It is to make useful home awareness more accessible, understandable, and privacy-conscious.

## The problem

Smart-home technology can be expensive, fragmented, and dependent on reliable connectivity. Budget-conscious households may not have a unified way to monitor basic household events, while always-on cameras and cloud-based services can introduce privacy concerns.

A water leak, a forgotten household task, or an unexpected sensor reading may go unnoticed.

HomeHalo proposes a different approach: start with a smartphone and useful reminders, add affordable sensors when needed, and introduce AI only when it provides measurable value.

## Core features

### 1. Phone-first experience

Use an Android smartphone as the central dashboard for home status, reminders, event history, sensor setup, and notifications. The initial experience is designed to remain useful even without additional hardware.

### 2. Affordable sensor integration

Optional ESP32-based sensor nodes can report household events such as:

- Water leakage near a sink or washing machine.
- A door or window being opened, using an appropriate sensor.
- Unusual temperature readings.
- Other measurable events supported by compatible sensors.

The first hardware milestone focuses on a single water-leak sensor rather than attempting to support every possible device immediately.

### 3. Optional on-device intelligence

A future version could use lightweight models to classify selected sounds or images locally, subject to device capability and explicit user permission.

AI outputs are treated as **possible events, not established facts**. The application should request confirmation whenever uncertainty matters.

### 4. Explainable alerts

Instead of overwhelming users with raw sensor values, HomeHalo aims to provide concise, actionable messages.

> Example: “Possible water leak detected near the kitchen sink. Check the sensor and surrounding floor.”

Every alert should communicate uncertainty honestly and avoid claiming that a household is safe merely because no event was detected.

### 5. Offline-first operation

Core local functions should remain available without internet access, including reminders, event history, and supported local sensor communication. Remote access and remote notifications require connectivity and must be clearly identified as unavailable when offline.

### 6. Privacy by design

- Local processing and storage by default.
- Camera and microphone disabled until explicitly enabled.
- No default upload of raw household audio or video.
- Visible indication of active sensing.
- User-controlled event retention and deletion.
- Clear permission explanations.

Privacy is a design constraint, not a premium feature.

## System architecture

```mermaid
flowchart TD
    A[Android Smartphone] --> B[HomeHalo App]
    C[Optional ESP32 Sensors] -->|Local Events| B
    D[Household Reminders] --> B
    B --> E[Event Validation]
    E --> F[Local Event History]
    E --> G[Rules and Confidence Checks]
    H[Optional On-Device AI] -->|Candidate Event| G
    G --> I[Explainable Alert]
    I --> J[User Confirmation]
    J --> F
```

### How it works

1. **Collect:** Receive a supported local sensor event or a user-created reminder.
2. **Validate:** Check the event format, source, freshness, and duplicates.
3. **Interpret:** Apply deterministic rules first; optional AI may provide a candidate event later.
4. **Explain:** Present the event with its source and relevant uncertainty.
5. **Confirm:** Let the user confirm, dismiss, or mark the event as uncertain.
6. **Record:** Save the resulting event and confirmation locally.

A disconnected sensor must be shown as **offline or unknown**, never automatically classified as safe.

## Technology direction

| Component | Proposed technology | Purpose |
|---|---|---|
| Mobile application | Android | Main user interface and local hub |
| Sensor hardware | ESP32 | Low-cost sensor communication |
| First sensor | Water-leak detection module | Initial hardware proof of concept |
| Local communication | Wi-Fi or Bluetooth, depending on implementation | Sensor-to-phone communication |
| Storage | Local database | Event history and user confirmations |
| Event processing | Rule-based validation | Reliable initial interpretation |
| Optional AI | Lightweight on-device models | Future candidate-event classification |
| Interface prototype | HTML, CSS, JavaScript | Early interaction and layout validation |

**Implementation status:** The current repository includes a static web UI concept and design documentation. The Android application, production firmware, sensor communication, database integration, and AI inference are planned work, not completed features.

## Competition scoreboard alignment

The concept is structured around the four judging categories, each worth 25 points in the supplied scoreboard.

| Judging category | HomeHalo's approach |
|---|---|
| Innovation — 25 | Local-first intelligence, explainable alerts, and affordable modular sensing |
| Mobile relevance — 25 | Smartphone-centered dashboard, setup, reminders, permissions, and notifications |
| Feasibility — 25 | A staged MVP beginning with reminders, event history, and one sensor |
| Real-world impact — 25 | Accessible home awareness with privacy-conscious defaults and measurable outcomes |

These are design arguments, not predicted marks. Actual scores depend on the judges and the evidence demonstrated.

## Development roadmap

### Phase 1 — Concept and interface
- [x] Project structure and documentation.
- [x] Responsive static dashboard prototype.
- [x] Sample alerts and interactive demonstration controls.
- [ ] Feedback from prospective users.

### Phase 2 — Phone-only MVP
- [ ] Android application shell.
- [ ] Household reminders and checklist.
- [ ] Local event history.
- [ ] Event confirmation and dismissal.
- [ ] Permission and privacy settings.

### Phase 3 — First hardware integration
- [ ] ESP32 water-leak sensor prototype.
- [ ] Local event communication.
- [ ] Sensor pairing and health status.
- [ ] Malformed-event and duplicate-event handling.
- [ ] Offline and reconnection testing.

### Phase 4 — Reliability and validation
- [ ] Measure detection latency and missed events.
- [ ] Measure false alerts under realistic conditions.
- [ ] Test with low-end Android hardware.
- [ ] Evaluate setup time and usability.
- [ ] Document actual results without inventing performance figures.

### Phase 5 — Optional on-device AI
- [ ] Select one narrowly defined classification task.
- [ ] Establish a non-AI baseline.
- [ ] Test against realistic background noise or image variation.
- [ ] Benchmark model size, latency, battery consumption, and error rates.
- [ ] Release only if testing demonstrates useful performance.

## Measuring success

HomeHalo should be evaluated using evidence rather than feature count.

| Metric | What it tells us |
|---|---|
| Setup time | Whether a household can configure the system easily |
| Detection latency | How quickly a tested event appears |
| False alerts | How often users are interrupted unnecessarily |
| Missed events | How often a tested event is not surfaced |
| Offline success | Whether supported local functions work without internet |
| User comprehension | Whether people understand what an alert does and does not mean |
| Hardware cost | Whether the first sensor setup remains affordable |

Pilot results should include the test conditions, sample size, and limitations.

## Safety and limitations

HomeHalo is intended as a supplementary awareness tool.

It is not a replacement for certified smoke or carbon-monoxide alarms, electrical protection, emergency services, or professional inspection. Sensor failures and AI errors are possible.

The prototype does not currently monitor a real home, dispatch emergency services, or guarantee that household hazards will be detected or prevented.

## Repository structure

```text
HomeHalo-Smart-Living/
├── README.md
├── SUBMISSION.md
├── LICENSE
├── .gitignore
├── assets/
│   └── system-diagram.md
├── docs/
│   ├── ARCHITECTURE.md
│   ├── FEASIBILITY_AND_ROADMAP.md
│   └── PRIVACY_AND_SAFETY.md
├── firmware/
│   ├── README.md
│   └── event-contract.example.json
└── prototype/
    └── index.html
```

## Run the UI prototype

No build tools are required.

1. Clone or download this repository.
2. Open `prototype/index.html` in a modern browser.
3. Try the demo alert buttons, sample-event control, and reset action.

The prototype uses sample data only. It does not connect to a real sensor, invoke AI, store persistent data, or send notifications.

## Long-term direction

The long-term goal is a modular home-awareness platform that people can adopt gradually instead of buying a complete smart-home ecosystem at once.

HomeHalo should become more capable only when additional complexity produces demonstrable value. The phone-only experience, local-first operation, accessible design, and honest handling of uncertainty should remain central.

---

**HomeHalo**  
*Useful awareness. Less complexity. Your home data stays yours.*

Built as a Smart Living concept by [Nirmalya Lenka](https://github.com/NirmalyaLenka).
