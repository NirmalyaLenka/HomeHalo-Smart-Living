# Firmware notes (not production firmware)

This folder defines an example event contract only. It is not deployable ESP32 firmware and contains no network listener.

Suggested first hardware experiment:
- ESP32 development board
- water-leak detection module appropriate for the environment
- safe USB power supply
- Android phone and local Wi-Fi

Before implementation, add authenticated pairing, input validation, reconnection handling, sequence numbers, a sensor self-test and a clear disconnected state. Do not connect this prototype directly to mains voltage or an automatic shutoff actuator.
