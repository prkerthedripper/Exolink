# EXOMIND Mobile Bridge

> **Status:** Proposed design — not implemented.

The Mobile Bridge is the smartphone companion application. It exists because a key-fob-sized device cannot hold a cellular modem, a battery large enough for continuous streaming, or a display large enough to ask a human a serious question. The phone supplies all three, and in doing so becomes the trust anchor of the entire system.

That last point is a design commitment rather than a description. The Pocket Interface is deliberately a peripheral. It holds no long-lived account credentials, no API keys, and no memory store. It holds one thing worth stealing — a per-device key that proves it is *this* device — and that key is useless without a paired phone that the user unlocks.

![Proposed Mobile Bridge interface: approval prompt and device state](../../assets/interface/mobile-bridge.svg)

*Proposed interface illustration. Not a screenshot of an existing application.*

## Responsibilities

| Responsibility | Why the phone and not the device |
| --- | --- |
| Cellular or Wi-Fi backhaul | A fob has neither the antenna volume nor the battery budget |
| Identity and session establishment | The phone has a secure enclave, biometrics, and an OS account model |
| Notification delivery | Push infrastructure is already there and already trusted by the user |
| Approval prompts | The decision needs context: a diff, an amount, a recipient, a draft |
| Audio routing | The phone already owns the earbud and speaker relationships |
| Offline queueing | The phone can hold a queue across connectivity gaps and app suspension |

## Pairing and bonding

Pairing is proposed as a physical-presence ceremony, because it is the only moment when a wrong pairing is cheap to prevent and expensive to undo.

1. The user holds the push-to-talk button for five seconds. The device enters pairing mode for 120 seconds and pulses its status ring slowly.
2. The phone scans, and the app displays a six-digit code derived from the device's public key.
3. The code is confirmed by a second press on the device, which also confirms what the phone displayed.
4. The phone issues a device certificate, bound to the phone's own hardware-backed key, and writes it to the device over an encrypted BLE link.
5. Both sides store the pairing record. The device stores only its own key material and the phone's public key fingerprint.

BLE bonding uses LE Secure Connections with bonding enabled and a man-in-the-middle-protected association model, which the numeric comparison in steps 2 and 3 satisfies. The device would reject pairing while it is charging from an unknown source, and while the privacy switch is engaged, so that a device left on a desk cannot be silently paired.

Unpairing — from the app or by holding the button for fifteen seconds — destroys the device key, the phone's pairing record, and any queued audio. A factory reset of either side has the same effect.

## Audio paths

Two paths are proposed, and the choice matters more than it first appears.

| Path | Mechanism | Bandwidth | When |
| --- | --- | --- | --- |
| Phone-captured | Phone microphone, device button is a remote trigger only | n/a | Device is in a pocket or bag, phone is on the desk |
| Device-captured, HFP | Device presents itself as a hands-free audio device; phone routes call audio | ~8–16 kHz narrowband or wideband | Fallback for compatibility with existing OS audio stacks |
| Device-captured, custom | IMA-ADPCM or Opus over a BLE GATT characteristic with a small jitter buffer | 16 kHz mono, 16 kbps target | Preferred path; better quality per milliwatt |

The preferred path is the custom one, because hands-free profile audio is optimized for telephony and imposes codec and latency behavior that is a poor fit for a push-to-talk assistant. It is also more work: it requires a custom audio pipeline in the app rather than relying on the OS telephony stack, which is why HFP remains as a fallback. Both paths buffer 300 ms of audio before transmission begins so that the first syllable is not clipped when the user presses and speaks immediately.

Audio is never stored on the device. It is held in a ring buffer in RAM, transmitted as it is captured, and discarded on disconnect. If the link drops mid-utterance, the partial capture is discarded rather than queued, because a truncated instruction executed is worse than one repeated.

## Approval UX

Approvals are the Bridge's most important screen, and the design proposal treats them as a first-class interface rather than a notification with an OK button. An approval request carries:

- What the system intends to do, in one sentence of ordinary language.
- The concrete effect: paths that will change, amounts, recipients, external visibility.
- A diff or preview where one can be produced.
- The permission level, and why it was classified there.
- How long the request stays valid, and what happens if it is ignored.
- A single-use, action-bound token that authorizes exactly this action and nothing else.

```json
{
  "approval_id": "apr_01J8Z3K4",
  "task_id": "tsk_01J8Z2QW",
  "summary": "Commit 4 modified files to branch exomind/patch-142 and run the unit test suite",
  "permission_level": 2,
  "effects": [
    { "kind": "git.commit", "repo": "granted-root-3", "branch": "exomind/patch-142", "files_changed": 4 },
    { "kind": "process.exec", "command": "dev.test_runner", "suite": "unit", "timeout_s": 600 }
  ],
  "expires_at": "2026-12-07T04:12:00Z",
  "token": "opaque-one-time-token-bound-to-action-digest",
  "on_ignore": "cancel"
}
```

The token is bound to a digest of the action as presented. If the underlying action changes between display and execution — a file is modified, an amount changes — the token no longer validates and the request must be shown again. This is the specific defense against the class of failure where a user approves something that is not what ends up running.

Level 3 operations do not use this path at all. They require re-authentication with the platform biometric or device passcode in addition to the approval, and the system may be configured to prohibit particular Level 3 operations outright.

If the phone is unreachable, Level 0 and Level 1 work continues; anything requiring approval waits. Requests expire (default fifteen minutes for Level 2) rather than accumulating, and an expired request is reported to the user as cancelled, not silently dropped.

## Notifications

Notifications are the outward face of background execution, and the most likely source of user fatigue. The proposal is a strict candidate-notification model: the system may notify for task completion, task failure requiring input, expiring approvals, and a small number of proactive alerts the user has enabled by category. Everything else is queued into a daily digest. Each category has its own quiet-hours policy, and the default is quiet between 22:00 and 07:00 local time except for approvals the user explicitly asked to be woken for.

Notifications are content-minimized by default: "Task finished" rather than file names, with detail available after unlocking. This is because notification content is rendered on lock screens that other people can see.

## Offline behavior

The phone is the queue of record when the network is unavailable. A task submitted while offline is accepted, marked `queued_offline`, and transmitted when connectivity returns. Audio captured while offline is *not* queued by default, because stale voice instructions are hazardous; the device instead reports a distinct error state (three short haptic pulses, amber ring) and discards the capture.

Connection state is visible on both sides. The device's status ring shows a slow amber pulse when it is paired but cannot reach Core through the phone, so a user learns quickly that pressing the button will not produce a result.

## Trust anchor implications

Making the phone the anchor has consequences worth stating plainly:

- **Losing the phone is losing the system.** The device alone cannot do anything. Recovery is a re-pairing flow requiring account authentication, and it revokes all prior device keys.
- **A compromised phone is a compromised system.** This is the largest single-point-of-failure in the architecture, mitigated only by platform security, app sandboxing, and the fact that approvals still require a human gesture for consequential actions.
- **The device is replaceable; the pairing is not.** A stolen device without the phone is a plastic object with a battery.

## Related documents

- [System overview](../architecture/system-overview.md)
- [Permission model](../security/permission-model.md)
- [Threat model](../security/threat-model.md)
- [Mobile component status](../../mobile/README.md)
- [EX-01 concept](../hardware/ex-01-concept.md)
- [Desktop agent](desktop-agent.md)
