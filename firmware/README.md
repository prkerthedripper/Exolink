# firmware — ESP-IDF device firmware for the EX-01 Pocket Interface

> **Status:** Planned. No implementation exists in this directory.

This directory is reserved for the firmware that runs on the EX-01 Pocket Interface. The design intent is deliberately narrow: the device is an input and feedback peripheral, not a computer. It captures audio, reports a button and a privacy switch, drives an LED and a haptic motor, and moves bytes over BLE to the Mobile Bridge. It performs no speech recognition, no language-model inference, and no task planning. Keeping that boundary sharp is what makes the security model tractable and the battery budget plausible.

No firmware has been written. There is no `CMakeLists.txt`, no `sdkconfig`, no component directory. The candidate microcontroller is the ESP32-S3, and the candidate framework is ESP-IDF, both recorded in [`docs/hardware/proposed-components.md`](../docs/hardware/proposed-components.md) as candidates rather than commitments.

## What belongs here

- ESP-IDF project structure: `main/` application, per-peripheral components, partition table, build configuration.
- Audio capture path: I2S configuration, DMA buffering, gain staging, voice-activity gating, and the packet format sent to the phone.
- Input handling: button debounce and long-press discrimination, privacy-switch state, and the press-to-listen state machine.
- Feedback: LED state table, haptic patterns, and the rule that feedback is produced locally so the device stays responsive when the link is down.
- Power management: light sleep between sessions, wake sources, brownout handling, and fuel-gauge reporting.
- BLE transport: pairing and bonding, the GATT service definition, reconnection behavior, and MTU negotiation.
## What must not go here

- Any model weights, prompt text, or provider API key. Credentials on a pocket device are a liability, and the device is designed so it never needs one.
- Task logic or tool execution. If a change makes the firmware aware of what the user asked for, the change is in the wrong repository layer.
- Raw audio retention. Audio is streamed and discarded; the device holds no recording buffer beyond the in-flight packet.

## Proposed layout

```
firmware/
├── main/                application entry, state machine, event loop
├── components/
│   ├── audio/           I2S capture, framing, gain
│   ├── input/           button and privacy switch
│   ├── feedback/        LED and haptic drivers
│   ├── transport/       BLE service, pairing, reconnect
│   └── power/           sleep policy, fuel gauge
├── provisioning/        first-boot key and identity provisioning
└── tools/               host-side flashing and bench test scripts
```

## Interfaces

Toward the hardware, the firmware depends on the electrical contracts listed in `hardware/README.md`. Toward software, it exposes a small, versioned BLE GATT service: a control characteristic for session start and stop, a notify characteristic carrying framed audio, a status characteristic for battery and privacy state, and an authenticated pairing handshake. The framing and handshake are specified in [`docs/software/mobile-bridge.md`](../docs/software/mobile-bridge.md) once written; until then the interface is a proposal and may change.

## Permission levels

Firmware originates requests and never authorizes them. A button press starts a Level 0 or Level 1 session. The firmware cannot approve a Level 2 action, cannot release a Level 3 action, and has no mechanism to bypass the Mobile Bridge. The privacy switch physically removes microphone power, so no firmware state, bug or remote instruction can re-enable capture while it is engaged.

## Roadmap phase

Work begins in **Phase 5 — EX-01 hardware prototype**, after the audio, planning and desktop paths have been proven off-device. Bench work can start on a stock ESP32-S3 board in Phase 1 to validate the framing contract; production firmware is Phase 5.

## Definition of done for the first milestone

A firmware image that, on a development board:

1. Captures 16 kHz audio and streams it to a paired phone with end-to-end latency under a measured target recorded in the bringup log.
2. Produces distinct, documented feedback for listening, thinking, approval-needed, success and error states.
3. Survives link loss, phone reboot and out-of-range conditions without wedging, and recovers its session state cleanly.
4. Runs a measured idle current that supports a stated standby target for the chosen battery, with the measurement method written down.
5. Rejects an unpaired central and reports a tampered or missing device key at boot.

Contribution questions are covered in [`CONTRIBUTING.md`](../CONTRIBUTING.md). No open-source license has been selected for this repository.
