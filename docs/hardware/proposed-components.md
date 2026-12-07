# Proposed Components — EX-01

> **Status:** Proposed design — not implemented. No component has been ordered, assembled, or measured.

This document records the candidate component set for the EX-01 Pocket Interface and, for each block, why a candidate was chosen and what would have to be verified before the choice could be defended.

Every number below is a datasheet target or an engineering estimate. **Nothing in this document is a measurement of a built device.** Where two options are close, both are listed; the choice is deliberately left open until bench work in the [prototype plan](prototype-plan.md) resolves it.

## Design constraints that drive the selection

| Constraint | Target | Consequence for component choice |
| --- | --- | --- |
| Envelope | 62 × 38 × 14 mm | Module-based radio, no discrete RF front end, high-density PCB |
| Mass | 38–45 g | Magnesium frame is affordable here; a steel frame is not |
| Standby | Weeks between charges | Deep-sleep current under 30 µA total including leakage |
| Active streaming | 6–8 hours of push-to-talk use | Radio duty cycle and audio codec efficiency dominate |
| No inference on device | None | No NPU, no application processor, no heatsink |
| Thermal | Surface below 40 °C while charging | Switching charger rather than linear, current derating |
| Cost | Unspecified | Prototype uses modules; production would use a single SoC layout |

## Compute and radio

| Candidate | Key specifications (datasheet) | Rationale | Limitations |
| --- | --- | --- | --- |
| **ESP32-S3-WROOM-1-N8R8** | Dual-core Xtensa LX7 to 240 MHz; 8 MB flash; 8 MB PSRAM; Wi-Fi 4 (2.4 GHz); BLE 5.0; 18.0 × 25.5 × 3.1 mm module | Both radios in one certified module; native USB-OTG for firmware updates; I2S peripheral; mature ESP-IDF support; PSRAM headroom for audio buffering | Module footprint consumes a large fraction of a 62 × 38 mm board; 3.1 mm height plus keep-out; Wi-Fi peak current in the 350 mA class during transmit bursts |
| ESP32-C6-WROOM-1 | RISC-V single core, Wi-Fi 6, BLE 5.3, Thread/Zigbee | Lower Wi-Fi power, newer radio | Less mature audio tooling; single core leaves less headroom for audio and BLE simultaneously |
| nRF52840 module | Cortex-M4F, BLE 5, USB, very low sleep current | Best-in-class BLE power; excellent for a BLE-only device | No Wi-Fi, so the phone becomes mandatory for every network path; audio pipeline entirely custom |
| STM32U5 + external radio | Ultra-low-power Cortex-M33, separate BLE/Wi-Fi companion | Maximum control over power states | Two chips, more board area, more bring-up risk for a first prototype |

**Proposed:** ESP32-S3 module for the prototype, because it makes the first working audio path the shortest path. The nRF52840 option remains the most interesting alternative if the phone-mandatory architecture turns out to be acceptable, since it would cut standby current substantially.

## Audio capture

| Candidate | Key specifications (datasheet) | Rationale | Limitations |
| --- | --- | --- | --- |
| **ICS-43434** | I2S digital MEMS microphone; 24-bit; 65 dB SNR; 120 dB SPL AOP; −26 dBFS sensitivity; 1.8–3.3 V | Digital output avoids analog routing in a noisy enclosure; I2S is native to the SoC; good SNR for speech at 30–50 cm | Bottom-port package requires a sealed acoustic path; fixed sensitivity means gain must be handled digitally |
| SPH0645LM4H | I2S MEMS; 65 dB SNR; 1.6–3.6 V | Similar performance, widely available | Older part; slightly higher current |
| INMP441 | I2S MEMS; 61 dB SNR | Cheap, extremely common in hobby designs | Lower SNR and higher current; not preferred for a product concept |
| Analog MEMS + codec | Analog MEMS into an I2S ADC | Flexible gain and filtering | Adds a part and analog noise coupling; rejected for v1 |

**Open question:** a single microphone cannot do meaningful beamforming. A two-microphone array would improve far-field capture at the cost of board area, an extra acoustic port, and a more complex clocking arrangement. The proposal starts with one microphone and treats a second as a stage 1 experiment if measurements demand it.

## Haptics

| Candidate | Key specifications (datasheet) | Rationale | Limitations |
| --- | --- | --- | --- |
| **DRV2605L + LRA** | I2C haptic driver with closed-loop auto-resonance; effects library in ROM; 2.0–5.2 V | Closed-loop drive gives consistent feel as the battery discharges; effects library removes the need to author waveforms for v1 | Extra IC and passives; LRA needs a firm mechanical coupling to the frame or it feels weak |
| DRV2604L + ERM | Open-loop ERM support | Cheaper motor | ERM feels coarse and slow; poor for distinct patterns |
| GPIO-driven LRA | Direct PWM through a FET | No driver IC | No resonance tracking; amplitude varies with battery voltage; poor repeatability |

**Proposed:** DRV2605L with a 10 mm LRA. Haptic vocabulary for v1: short confirmation tick, double tick for approval required, long pulse for error, and a distinct pattern for pairing.

## Indication

| Candidate | Key specifications (datasheet) | Rationale | Limitations |
| --- | --- | --- | --- |
| **6 × SK6812 MINI-E** | Addressable RGB, integrated driver, 2.0 × 2.0 mm, 5 V | Individually addressable segments allow directional and rhythmic patterns; simple two-wire control | 5 V rail needed in a 3.7 V system; each LED draws up to 15 mA at full white, which must be capped |
| Single RGB LED + light guide | One tri-color LED, three channels | Lowest power and cost | Only whole-ring color, no directional animation |
| IS31FL3731 + discrete LEDs | Matrix driver, 3.3 V, fine PWM | Best dimming and power control | More design work; overkill for an indicator |

**Proposed:** six addressable LEDs behind a laser-etched light guide, with firmware capping total brightness at roughly 25% of maximum to keep the indicator under 40 mW typical. A 5 V boost for the LEDs is required and is listed under power.

## Power

| Candidate | Key specifications (datasheet) | Rationale | Limitations |
| --- | --- | --- | --- |
| **1S LiPo pouch, 500 mAh** | 3.7 V nominal, 4.2 V max, 503040 size class, integrated protection circuit | Largest cell that fits the envelope with a 6 mm thickness budget | Protection PCB adds thickness; pouch cells require mechanical support and a vent path |
| 1S LiPo, 350 mAh | 402030 size class | Allows a 12 mm device | Roughly 30% less runtime; probably too short for a day of heavy use |
| **BQ25619** | Switching 1-cell charger with power path, I2C, up to 1.5 A, JEITA support | Switching topology keeps heat out of a sealed 33 cm³ enclosure; power path allows operation while charging | More inductor and capacitor area than a linear charger |
| BQ25185 | Linear 1-cell charger with power path, 1 A | Simplest layout, fewest parts | Linear dissipation at 500 mA is roughly 0.6 W in a sealed device — the specific thermal problem this design cannot afford |
| **MAX17048** | I2C fuel gauge, ModelGauge, about 23 µA | Accurate state of charge without a sense resistor or battery characterization | Adds an IC; needs a battery model for best accuracy |
| **5 V boost for LEDs** | Synchronous boost, TPS61023 class | Required by SK6812 | Additional quiescent current that must be load-switched off in sleep |

**Proposed:** 500 mAh protected cell, BQ25619 switching charger, MAX17048 gauge, boost converter behind a load switch. Estimated active current with BLE streaming and the ring lit is in the 45–70 mA range, which implies roughly 7–10 hours of continuous use or several days of intermittent push-to-talk. This is an estimate that bench measurement must confirm or refute.

## Security

| Candidate | Key specifications (datasheet) | Rationale | Limitations |
| --- | --- | --- | --- |
| **ATECC608B** | Secure element, I2C, ECDSA P-256, per-device certificate, tamper-resistant key storage | Device private key never leaves the element; enables a real device identity rather than a copied firmware secret | Extra cost and board area; provisioning infrastructure required |
| ESP32-S3 secure boot v2 + flash encryption + eFuse HMAC | On-die | No extra part; blocks firmware substitution and flash reads | Key material is on the same die as the application; a physical attacker with the right equipment is a different threat model |

**Proposed:** start with ESP32-S3 secure boot and flash encryption for the prototype, and add the secure element in the custom-PCB revision, when there is a provisioning story to go with it.

## Protection and passives

| Function | Candidate | Note |
| --- | --- | --- |
| USB ESD | USBLC6-2SC6 class | Protects D+/D− and VBUS |
| VBUS over-voltage | TVS plus charger OVP | The charger must survive a bad cable |
| Reverse polarity | Protected cell plus ideal-diode or P-FET | The cell is keyed, but the connector is not |
| Microphone acoustic seal | Gasketed port plus ePTFE membrane | Dust and splash protection without blocking audio |
| Battery thermal | NTC on cell plus JEITA charge profile | Charging must derate when the cell is cold or hot |

## Mechanical

| Part | Proposal | Note |
| --- | --- | --- |
| Internal frame | 0.8 mm magnesium alloy, or 1.0 mm 6061 aluminum | Stiffness and heat spreading; conflicts with antenna keep-out |
| Shell | PC/ABS with soft-touch overmold | RF-transparent at the antenna end |
| Fasteners | 4 × M1.4 torx, concealed under trim | Serviceable battery |
| Button | Glass-filled nylon cap or anodized aluminum | A metal cap affects antenna and feel |
| Gasket | 0.5 mm silicone, 40 Shore A | IP54 target |
| Light guide | 1.2 mm laser-etched PMMA | Even illumination |
| LRA mount | 0.3 mm elastomer pad to frame | Coupling determines perceived strength |

## What this bill of materials does not claim

There is no costed BOM, no verified availability, no thermal simulation, and no power measurement. Every figure above would have to be replaced by a measured value before the design could be called validated. The purpose of this document is to make the reasoning inspectable, not to assert that the design works.

## Related documents

- [EX-01 concept](ex-01-concept.md)
- [Prototype plan](prototype-plan.md)
- [Firmware component status](../../firmware/README.md)
- [Technical challenges](../research/technical-challenges.md)
- [Threat model](../security/threat-model.md)
