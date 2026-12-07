# EX-01 Concept — Industrial Design Intent

> **Status:** Proposed design — not implemented. No enclosure has been modeled, printed, or manufactured.

The EX-01 is the physical form of the EXOMIND Pocket Interface: a voice gateway small enough to be forgotten in a pocket and distinctive enough to be recognized by touch alone. This document describes the design intent behind the illustrations in this repository and the engineering tensions that shaped it.

Every dimension, mass, and tolerance stated here is a **design target**, not a measurement. Nothing has been built.

![EX-01 front elevation: button, status ring, microphone port](../../assets/hardware/ex-01-front.svg)

*Proposed front view. Orthographic projection, not a physical prototype.*

## Form

The target envelope is **62 × 38 × 14 mm** with a mass target of **38–45 g**, which places it between a car key fob and a small wireless earbud case. The plan form is a rounded rectangle with a 17 mm corner radius in plan and a 7 mm radius through the thickness, giving a pebble-like profile with no sharp edge in the hand.

![EX-01 side profile: wedge, button proud of the shell, USB-C recess](../../assets/hardware/ex-01-side.svg)

*Proposed side profile. The 3° wedge is a grip feature, not a styling flourish.*

The side profile is a shallow wedge: 14 mm at the button end tapering to 11.5 mm at the opposite end. This serves three purposes — it biases the device's orientation in a pocket so the button is found without looking, it thickens the end that carries the battery, and it gives the thumb a natural resting surface.

The design deliberately avoids a display. A display would consume the battery budget, add a glass surface to a pocket object, and invite the user to look at the device rather than speak to it.

## Materials

| Surface | Proposed material | Finish | Rationale |
| --- | --- | --- | --- |
| Outer shell | Polycarbonate/ABS blend, or soft-touch TPU overmold | Matte, 85–90 GU gloss | Impact resistance, RF transparency, warm feel |
| Internal frame | Magnesium alloy or 6061 aluminum | Bead-blasted | Stiffness at 0.8 mm wall, antenna reference plane, heat spreading |
| Button | Glass-filled nylon or anodized aluminum cap | Micro-textured | Tactile differentiation from the shell |
| Light guide | PMMA or polycarbonate, laser-etched | Diffuse | Even illumination of the status ring |
| USB-C surround | Stainless steel insert | Brushed | Wear resistance at the most-touched port |

The matte black finish is specified as a texture rather than a color alone: 85–90 gloss units, with a fine grain that resists fingerprints. A high-gloss black device looks excellent in a photograph and unpleasant after a week in a pocket.

## Controls and interfaces

**The button.** One 12 mm circular push-to-talk button on the top face, proud of the shell by 0.4 mm with a 0.15 mm chamfer, actuating a tactile switch rated for at least 300,000 cycles. Press force target is 2.2 N with 0.35 mm travel and a distinct detent. The button is the primary interface and is designed to be operated with a thumb without looking, which is why it is the only control on the face and why it is distinguished by a raised ring rather than by color.

![EX-01 exploded internal arrangement](../../assets/hardware/ex-01-exploded.svg)

*Proposed internal arrangement. Component positions are conceptual.*

**Status ring.** A 1.2 mm light guide surrounds the button, driven by addressable RGB LEDs beneath. It is the only visual output. Its states — idle, listening, thinking, awaiting approval, error, low battery — are specified in the status states illustration, and each is distinguishable by rhythm as well as color, so that it remains legible to users with color vision deficiency.

![EX-01 indicator states](../../assets/hardware/ex-01-status-states.svg)

*Proposed indicator states. Behavior, not a rendering of a working device.*

**Microphone porting.** A single 0.8 mm port on the front face, aligned with the MEMS microphone inlet through a gasketed acoustic channel of about 1.5 mm. The port is placed on the face opposite the button so that a thumb resting on the button does not occlude it, and it is oriented toward the mouth when the device is held with the button under the thumb.

**Privacy switch.** A two-position slide switch on the left edge, mechanically coupled to a load switch that removes power from the microphone's supply rail. This is a hardware disconnect, not a software mute: when the switch is in the privacy position, the microphone has no power and the firmware reports the fact rather than pretending to listen. The switch requires a deliberate 1.2 mm travel and has a visible red dot in the private position.

**USB-C.** A 16-pin receptacle on the bottom end face, recessed 1.0 mm into a chamfered opening so that the cable cannot act as a lever on the port. The port is positioned at the thick end of the wedge, where there is room for the connector body and its retention features.

**Haptics.** A linear resonant actuator (LRA) mounted to the internal frame near the button end, coupled through a 0.3 mm elastomer pad. The frame acts as the sounding board, which is why a magnesium or aluminum frame is preferred over an all-plastic structure: plastic deadens the impulse and produces a mushy, low-amplitude click.

## Thermal and RF considerations

A device this small has two coupled constraints.

**Thermal.** Charging at 500 mA into a 500 mAh cell in a 33 cm³ sealed enclosure will produce a measurable surface temperature rise. The proposal limits charge current to 300 mA by default, with a 500 mA fast-charge mode that is thermally governed and disabled while the device is in use. The aluminum frame doubles as a heat spreader. Target: the outer surface stays below 40 °C in a 25 °C ambient during charging, which is a comfort criterion, not a safety one.

**Antenna.** A metal internal frame and a 2.4 GHz radio in the same 62 mm object are in direct conflict. The proposal reserves the top 14 mm of the device — the button end, above the frame — as an antenna keep-out, with the frame ending below it and the shell there being RF-transparent plastic with no conductive paint. The button's metal cap, if used, sits above the antenna and must be grounded or replaced with a non-conductive cap; this is unresolved and is one reason the button cap material is listed as an open question.

![EX-01 with the antenna keep-out and internal frame shown](../../assets/hardware/ex-01-annotated.svg)

*Proposed hardware annotation. Conceptual layout, not a released design.*

## Pocketability and everyday handling

The device is intended to live in a front pocket beside keys, which imposes requirements that a desk-bound object does not have: no glass, no exposed lens, no sharp chamfer that wears through fabric, and no button that can be actuated by the pressure of a leg. The button's 2.2 N force and 0.4 mm proudness are chosen against accidental actuation, and a 700 ms hold requirement means a brief accidental press produces haptic feedback but no transmission.

Water resistance target is **IP54**: dust-protected and splash-resistant. This is achieved with a gasketed shell parting line, a sealed acoustic membrane over the microphone port, and a USB-C connector with an internal seal. IPX7 is not proposed, because a sealed port door would compromise the charging experience and because the device is not intended for swimming or shower use.

The proposed scale illustration compares the envelope against objects a user already carries, which is a more honest way to communicate size than a dimension callout.

![EX-01 scale comparison with everyday carried objects](../../assets/hardware/ex-01-scale.svg)

*Proposed scale comparison. Outline study, not a photograph.*

## Design tensions left unresolved

Honest industrial design documents record what has not been settled. Four tensions remain open:

1. **Battery volume versus thickness.** A 500 mAh pouch cell requires roughly 30 × 25 × 6 mm. At 14 mm overall thickness that leaves 8 mm for the frame, PCB, button mechanism, and both shell walls. A 350 mAh cell would allow a 12 mm device but cut streaming time by about 30%. The current proposal favors capability over thinness, which may be the wrong call for a pocket object.
2. **Antenna keep-out versus metal frame.** Every millimeter given to the antenna is a millimeter not available to structure or battery. The alternative — a plastic frame with a metal insert only around the button — is lighter and simpler but loses the heat-spreading benefit.
3. **Button feel versus water resistance.** A gasketed button with a crisp detent is harder to seal than a membrane switch, and a membrane switch feels worse. Current target is a sealed tactile switch with an elastomer boot, which adds 0.6 mm of stack height.
4. **Serviceability versus sealing.** A glued shell is thinner and better sealed; a screwed shell with a gasket can be opened for battery replacement. Proposed direction is a screwed shell with concealed fasteners under the button-side trim, because a sealed device with a two-year battery is a disposable object.

![EX-01 charging configuration](../../assets/hardware/ex-01-charging.svg)

*Proposed charging configuration. USB-C is the only wired interface.*

## Related documents

- [Proposed components](proposed-components.md)
- [Prototype plan](prototype-plan.md)
- [Hardware component status](../../hardware/README.md)
- [System overview](../architecture/system-overview.md)
- [Threat model](../security/threat-model.md)
