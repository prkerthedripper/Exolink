# Prototype Plan — EX-01

> **Status:** Proposed design — not implemented. No stage has begun.

This is the staged plan for turning the EX-01 concept into something that can be held, measured, and criticized. The ordering is deliberate: each stage produces evidence that the next stage depends on, and each has an exit criterion that is a measurement rather than an opinion.

The plan assumes a bench with a bench supply, a multimeter, an oscilloscope, a USB power analyzer, a decibel meter, an RF spectrum analyzer (borrowed or via a lab), and a 3D printer. It assumes no custom PCB until stage 5, because a custom board designed before the audio path works is a guess with a lead time.

## Stage overview

| Stage | Focus | Duration (estimate) | Exit criterion |
| --- | --- | --- | --- |
| 0 | Bench bring-up of a development board | 1–2 weeks | Firmware boots, serial console stable, deep-sleep current measured |
| 1 | Audio capture validation | 2–3 weeks | Intelligible 16 kHz speech at 50 cm in a quiet room, measured SNR |
| 2 | Button, haptic, LED bring-up | 1–2 weeks | Press-to-first-sample latency under target; haptic patterns distinguishable |
| 3 | BLE link to a phone | 2–4 weeks | Sustained audio stream for 10 minutes without dropout |
| 4 | Enclosure iterations | 3–5 weeks | Device survives pocket carry and a 1 m drop onto concrete |
| 5 | Custom PCB revision A | 6–10 weeks | Board functions, passes basic EMC pre-scan |
| 6 | Integrated prototype | 4–8 weeks | Full end-to-end task from button press to phone notification |

Durations are planning estimates for a single developer working part time. They are not commitments and have no basis in measured velocity, because no work has started.

## Stage 0 — Bench bring-up

**Entry:** an ESP32-S3 development board and a USB-C cable.

**Work:** install ESP-IDF, build and flash a minimal application, establish a serial console, configure GPIO for the button and LEDs, and measure current in active, modem-sleep, light-sleep, and deep-sleep states with the board's regulator bypassed if possible.

**Measurements to record:** boot time to first sample; deep-sleep current with and without the development board's onboard regulator and USB bridge (which typically dominate and mask the real figure); brownout behavior at 3.3 V with a weak supply.

**Exit:** a table of measured currents, and a decision on whether the development board's overhead is small enough to continue with or whether a bare module on a breakout is required.

## Stage 1 — Audio capture validation

**Entry:** stage 0 exit; I2S microphone breakout.

**Work:** capture 16 kHz mono, 16-bit audio over I2S with DMA into a ring buffer. Establish a fixed gain strategy. Record speech at 15, 30, 50, and 100 cm in a quiet room, in a room with a fan, and outdoors with wind. Feed the captures to a speech-recognition service and compare transcript quality against the same sentences recorded on a phone.

**Measurements to record:** SNR at each distance; word error rate per condition; clipping threshold in dB SPL; power draw during continuous capture; the effect of the enclosure's microphone port on high-frequency response (measured with and without a 0.8 mm port and an acoustic membrane).

**Exit:** intelligible capture at 50 cm in a quiet room with word error rate within a stated margin of a phone reference, and a documented port geometry that does not destroy the response above 4 kHz. If this cannot be achieved with one microphone, the two-microphone question is reopened here rather than later.

## Stage 2 — Button, haptic, LED bring-up

**Entry:** stage 1 exit.

**Work:** debounce and gesture logic (short press, 700 ms hold, 5 s pairing, 15 s reset); haptic driver bring-up over I2C with auto-resonance calibration; LED ring patterns for idle, listening, thinking, approval, error, charging, and low battery.

**Measurements to record:** press-to-first-audio-sample latency; haptic rise time and perceived amplitude with the LRA mounted to a rigid plate versus a printed shell; LED current at each pattern and the resulting battery draw; whether the ring is distinguishable in direct sunlight at 20% brightness.

**Exit:** a latency budget that fits the interaction design, and haptic and visual patterns that a person can identify without a legend.

## Stage 3 — BLE link to a phone

**Entry:** stage 2 exit; a phone with a throwaway companion application.

**Work:** pairing and bonding with a numeric comparison; a custom GATT characteristic carrying compressed audio; a jitter buffer on both sides; reconnect behavior after the device goes out of range and returns.

**Measurements to record:** sustained throughput and packet loss at 1, 3, and 10 m with and without a body between devices; end-to-end latency from button press to audio arriving on the phone; reconnect time; current draw during streaming; behavior when the phone's screen is off and the app is backgrounded (which is where BLE implementations usually fail).

**Exit:** ten minutes of continuous streaming with no dropout in a normal indoor environment, and a reconnect that does not require the user to touch the phone.

## Stage 4 — Enclosure iterations

**Entry:** stage 3 exit; a working electronics stack small enough to fit the target envelope.

**Work:** three printed iterations. Rev A is a simple two-part shell around the development board, sized to check grip and button placement. Rev B adds the light guide, the microphone port, and the LRA mount. Rev C adds the privacy switch linkage and the USB-C recess.

**Measurements to record:** mass; center of gravity in the hand; accidental actuation rate during a week of pocket carry; drop test from 1 m onto concrete (three drops, three axes, checking for function loss); surface temperature while charging; whether the antenna still works with the frame and shell installed, measured as RSSI at a fixed distance.

**Exit:** a device that survives a week of real carry and a documented list of the failures that occurred. Printed enclosures are expected to fail; the point is to learn where.

## Stage 5 — Custom PCB revision A

**Entry:** stage 4 exit; a frozen schematic; a decision recorded on every open component question.

**Work:** four-layer board, 0.8 mm FR4 or 0.6 mm with a stiffener, module-based radio in revision A (not a bare SoC), separate analog and digital ground planning around the microphone, boost converter placed away from the microphone, and test points for every rail.

**Measurements to record:** rail ripple on 3.3 V and 5 V; conducted and radiated pre-scan against FCC Part 15 Class B limits; thermal image of the board under charge and under streaming load; assembly yield on the first three boards.

**Exit:** three working boards, a pre-scan with no gross failures, and a documented errata list for revision B. Expect revision A to have at least one wiring error; budget for a bodge.

## Stage 6 — Integrated prototype

**Entry:** stage 5 exit; a working Core and Mobile Bridge path, however minimal.

**Work:** the first honest end-to-end test: hold the button, speak a request that requires reading a granted folder on a laptop, receive a spoken confirmation. This stage belongs to the whole system, not to hardware alone, and it is where the latency budget is finally real.

**Measurements to record:** time from button release to first audible response; task success rate over 50 scripted requests; battery life over a realistic day; thermal behavior across a full charge and discharge cycle.

**Exit:** a demonstrated end-to-end task and a list of what broke. This is a research milestone, not a product milestone.

## Risk register

| Risk | Likelihood | Impact | Mitigation | Early signal |
| --- | --- | --- | --- | --- |
| Antenna performance collapses inside the metal frame | High | High | Reserve keep-out; test RSSI at stage 4 before committing to the frame | RSSI drop greater than 10 dB with shell installed |
| Thermal limit exceeded while charging | Medium | Medium | Switching charger, 300 mA default charge, JEITA profile | Surface above 40 °C in a 25 °C room |
| Audio quality insufficient at conversational distance | Medium | High | Port geometry experiments at stage 1; two-mic option held in reserve | Word error rate materially worse than a phone |
| BLE throughput or latency inadequate for streaming | Medium | High | Custom compressed characteristic; buffer tuning; HFP fallback | Dropouts under 10 minutes of streaming |
| Battery life far below the 7-hour target | Medium | High | Duty-cycle the radio; reduce LED brightness; reconsider 350 mAh cell | Measured active current above 70 mA |
| Printed enclosure cannot hold the button feel | High | Low | Iterate; accept a machined or cast part for the final form | Button wobble or mushy detent |
| Board area insufficient for module plus power path | Medium | Medium | Move to a bare SoC layout in revision B | Placement cannot close at 62 × 38 mm |
| Privacy switch fails to physically cut microphone power | Low | High | Verify with a scope, not with firmware reporting | Any measurable microphone current in the private position |
| Development schedule stretches and stages overlap | High | Medium | Keep stages gated on measurements; do not start PCB before audio works | Pressure to skip stage 1 |

## Related documents

- [EX-01 concept](ex-01-concept.md)
- [Proposed components](proposed-components.md)
- [Hardware component status](../../hardware/README.md)
- [Firmware component status](../../firmware/README.md)
- [Research objectives](../research/research-objectives.md)
