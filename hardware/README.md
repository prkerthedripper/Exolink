# hardware — mechanical, electrical and prototype fabrication of the EX-01 Pocket Interface

> **Status:** Planned. No implementation exists in this directory.

This directory holds the physical side of EXOMIND: everything required to design, document, build and revise the EX-01 Pocket Interface. It is the counterpart to `firmware/`, which holds the code that runs on the resulting board. Nothing here has been designed, ordered or built. The concept design work to date is prose and vector illustration and is recorded in [`docs/hardware/`](../docs/hardware/ex-01-concept.md).

## What belongs here

- Mechanical CAD for the enclosure, internal frame, button, light pipe and microphone porting.
- Electronics: schematic, PCB layout, stackup, design rules and fabrication outputs, one folder per board revision.
- Bill of materials with a datasheet reference for every line item.
- Assembly notes: soldering procedure, connector discipline, torque and adhesive choices.
- Prototype and validation records: what was built, what was measured, with the instrument and setup named.
- Regulatory and compliance notes as they become relevant (battery transport, RF exposure, USB-IF, recycling).

## What must not go here

- Firmware source. That is `firmware/`.
- Any specification that is not traceable to a datasheet or a measurement. A number without a source is a rumor, not a requirement.
- Binary CAD or fabrication archives that cannot be reviewed in a diff. If a binary is unavoidable it gets a companion text description of what changed and why.
- Concept art presented as evidence of a built device.

## Proposed layout

```
hardware/
├── mechanical/          enclosure revisions, drawing exports, tolerance notes
├── electronics/         schematic and board revisions, one folder per revision
├── bom/                 bill of materials, one file per revision
├── fabrication/         fabrication and assembly outputs, release notes
├── bringup/             bench validation procedures and measurement logs
└── compliance/          battery, RF and connector compliance notes
```

Each revision folder is dated and immutable. Corrections are made in the next revision with a written reason, so the record of what was attempted survives.

## Interfaces this component owes

The EX-01 exposes exactly one interface to the rest of the system: a BLE link carrying an authenticated audio and event channel, plus USB-C for power and, during development, a serial console. It has no general-purpose network identity of its own in the current design. The electrical interfaces the firmware depends on are treated as contracts and are listed in `firmware/README.md`: I2S audio in, a debounced button event, an LED data line, a haptic driver control line, a privacy-switch state line, and battery voltage and charge status.

## Permission levels

Hardware itself does not hold a permission level; it captures intent. The device is the origin of Level 0 and Level 1 requests and never the approver of Level 2 or Level 3 actions. Approval is collected on the Mobile Bridge or Control Center, under step-up authentication, explicitly so that possession of the fob is never sufficient authorization.

## Roadmap phase

Work begins in **Phase 5 — EX-01 hardware prototype**. Phase 1 through Phase 4 do not require custom hardware; they run on a development board and a phone. Procurement, tooling and enclosure iteration all land in Phase 5.

## Definition of done for the first milestone

A bench assembly that meets all of the following, with the measurements written down in `bringup/`:

1. Captures 16 kHz mono audio over I2S with an acceptable noise floor, measured against a known reference tone.
2. Emits button, privacy-switch, LED and haptic events that firmware can consume without polling artifacts.
3. Holds an authenticated BLE link to a phone for thirty minutes of continuous idle-plus-burst traffic without a reconnect.
4. Runs from a single-cell lithium-polymer pack through a full charge cycle with the protection circuit verified to cut off correctly.
5. Fits inside a printed enclosure that can be carried in a pocket without accidental actuation.

Contribution questions are covered in [`CONTRIBUTING.md`](../CONTRIBUTING.md). No open-source license has been selected for this repository.
