# Round 1 submission — HomeHalo

## Project name
**HomeHalo — Privacy-First Home Safety Co-Pilot**

## Track
Smart Living

## Idea (submission-ready draft)

HomeHalo is an offline-first Android app that helps budget-conscious households notice everyday home risks without buying an expensive smart-home system. The phone provides reminders, a simple home-status dashboard and, with explicit permission, optional on-device sound or image checks. Low-cost ESP32 sensor nodes can add events such as a water leak, an open door or an unusual temperature reading. HomeHalo turns an event into one clear, confidence-aware prompt—what may have happened, why it was flagged, and what the user should check—rather than pretending an AI guess is certain. Local features keep working without internet; private audio and video stay on-device by default. The first MVP focuses on a reliable water-leak sensor, local event history and user-confirmed alerts, then tests false alarms and setup time with real households.

## Scoreboard alignment

- **Innovation — 25:** staged smart-home system combining phone-first access, optional low-cost sensors, privacy-by-default processing and human confirmation.
- **Mobile relevance — 25:** Android is the hub, setup flow, dashboard, permission manager and notification interface; the phone-only mode remains useful.
- **Feasibility — 25:** build in stages, starting with a local event log and one ESP32 water-leak sensor. Advanced AI is optional and not required for the MVP.
- **Real-world impact — 25:** designed for renters and households that cannot afford a full smart-home ecosystem; pilot metrics include false-alert rate, setup time and useful event handling offline.

## Demo link
Add your GitHub repository URL after publishing this project.

## Important
This is a concept proposal, not a validated safety system. Never claim guaranteed detection, prevention, or emergency response.
