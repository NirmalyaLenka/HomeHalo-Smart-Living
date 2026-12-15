# System diagram

```mermaid
flowchart TD
    A[Optional ESP32 + sensor] -->|local event| B[Android app]
    C[Phone-only reminders] --> B
    D[Optional on-device classifier] -->|candidate only| E[Event validator]
    B --> E
    E --> F[Local event history]
    E --> G[Rules and confidence checks]
    G --> H[Explainable prompt]
    H --> I[User confirms or dismisses]
    I --> F
```
