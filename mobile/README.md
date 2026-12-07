# mobile — EXOMIND Mobile Bridge companion application

> **Status:** Planned. No implementation exists in this directory.

The Mobile Bridge is the phone application that sits between the EX-01 Pocket Interface and the rest of the system. In the current design it is the trust anchor: the phone holds the pairing keys, receives audio from the fob, routes it to speech processing, displays approvals, and delivers notifications. The fob cannot do any of that alone, and that is deliberate: a lost fob is a lost peripheral, not a lost identity.

No application exists. No Xcode project, no cross-platform project, no dependency manifest. The candidate implementations are native Swift on iOS and a cross-platform framework for Android parity; both are candidates in [`docs/architecture/system-overview.md`](../docs/architecture/system-overview.md), not selections already made.

## What belongs here

- BLE pairing and bonding with the EX-01, including key rotation, unpair, and recovery when the fob is lost or replaced.
- Audio routing: capture from the fob, optional pass-through to paired earbuds, and a visible indication whenever the microphone path is open.
- Speech-to-text dispatch: on-device recognition where it is adequate, a cloud recognizer where it is not, disclosed to the user.
- The approval interface: a queued, legible presentation of Level 2 and Level 3 requests showing the exact action, its target and its consequences.
- Notifications for completed tasks, failures and clarification requests, with quiet hours and a per-channel mute.
- Offline behavior: queue a request with no uplink and say so.
- Session and device management: which fobs are paired, when each last connected, and a remote revoke that invalidates a lost device's keys.

## What must not go here

- Reasoning or planning. The phone relays; Core decides.
- Durable storage of provider API keys on the device. Long-lived tokens belong in the platform keychain, and provider calls are made by the trusted side of the system wherever the design allows it.
- Recording that the user cannot see. An open microphone must always be accompanied by a visible indicator, and the physical privacy switch on the fob is authoritative.

## Proposed layout

```
mobile/
├── bridge/              core application, session state
├── ble/                 pairing, transport, reconnect
├── audio/               capture, buffering, earbud routing
├── approvals/           approval queue and scoped token issuance
├── notifications/       delivery, quiet hours, deep links
└── settings/            paired devices, privacy, retention
```

## Interfaces

Toward the fob: a versioned BLE GATT service carrying session control, framed audio, status and pairing, as described in `firmware/README.md`. Toward Core: an authenticated WebSocket and request API carrying transcribed text and session metadata. Toward the user: notifications and the approval surface. The approval token shape is shared with the Control Center and is specified in [`docs/security/permission-model.md`](../docs/security/permission-model.md).

## Permission levels

The phone originates requests at Level 0 and Level 1 and is the primary place where Level 2 approval is collected. It can present a Level 3 request but not approve one on possession alone: Level 3 requires step-up authentication — a passkey, biometric plus device credential, or an equivalent — and the design assumes the phone may be unlocked by someone who is not its owner.

## Roadmap phase

Work begins in **Phase 4 — Mobile connectivity**, after Core, Memory and the Desktop Agent can complete a useful task end to end without a phone in the loop. Phase 5 depends on this application existing, because the fob pairs through it.

## Definition of done for the first milestone

An application that:

1. Pairs with a bench device over BLE, reconnects automatically after a reboot, and refuses a device whose key it does not recognize.
2. Streams captured audio to a transcription endpoint and displays the resulting text before dispatch, so the user can see what the system heard.
3. Shows a pending approval with the action's target and level, and issues a token that Sentinel accepts exactly once.
4. Delivers a completion notification and opens the relevant task when tapped.
5. Revokes a paired device and demonstrates that the revoked device can no longer start a session.

Contribution questions are covered in [`CONTRIBUTING.md`](../CONTRIBUTING.md). No open-source license has been selected for this repository.
