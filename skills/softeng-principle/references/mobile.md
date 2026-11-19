# Mobile engineering

Mobile adds constraints the backend never has: a device you don't control, an OS that can kill you at any time, a network that comes and goes, a store between you and your users, and binaries that stay in the field for years. Most laws translate directly; a few become stricter.

## Translating the laws

| Law | On mobile |
|---|---|
| Hyrum | **Old clients live forever.** Every backend change must work for the oldest supported app version |
| Blast radius / reversibility | **A shipped binary can't be rolled back, only rolled forward.** Flags, remote config and kill switches are mandatory, not nice-to-have |
| Fallacies of Distributed Computing | The network is worse: offline, captive portals, high latency, switching Wi-Fi ↔ cellular mid-request |
| Kerckhoffs | The app can be decompiled and modified. Anything in the binary is public; every authorisation decision is on the server |
| Least Astonishment / Jakob | Follow platform conventions (Apple HIG, Material): back behaviour, navigation, permissions, gestures |
| Doherty / Tail at Scale | Frame budget and startup time are the latency budgets users feel |
| Steady state (Nygard) | Caches, databases, logs and downloaded files on the device must be bounded and purged |

## Threads and frames
- Render each frame within the budget: **~16ms at 60Hz, ~8ms at 120Hz**. Android classifies slow frames as 16–700ms, frozen frames as 700ms–5s, and an ANR above 5s of blocked input (Android Developers, *Slow rendering*).
- **Main-thread rule:** no disk I/O, network, JSON parsing of large payloads, image decoding, crypto or database queries on the UI thread. Flutter: heavy work goes to a background isolate (`compute`/`Isolate.run`); iOS: off the main actor; Android: coroutines on `Dispatchers.IO`/`Default`.
- Measure on low-end devices in release/profile mode, not on a flagship in debug mode.

## Lifecycle and process death
- The OS can suspend or kill a backgrounded app at any time. State the user cares about (form input, scroll position, in-progress flows) must survive process death and be restored.
- Don't hold long work in a screen's lifecycle; use the platform's background work APIs (WorkManager, BGTaskScheduler) with their limits in mind.
- Handle being opened cold from a push notification or deep link into any screen, with or without a valid session.

## Architecture
The Android architecture guide's principles generalise to Flutter and iOS:
- **Separation of concerns:** UI layer, (optional) domain layer, data layer.
- **Drive UI from data models**, preferably persistent ones, so the app survives process death and works offline.
- **Single source of truth** per data type, owned by the data layer.
- **Unidirectional data flow:** state flows down, events flow up. Model screen state as one state type (loading / content / error / empty), not several booleans (`states-failures.md`).

## Offline and sync
- Decide per feature: online-only (show it clearly), cached read-only, or offline-first with sync.
- Offline-first: the local database is the source of truth for the UI; a sync engine reconciles with the server.
- Queued writes carry idempotency keys (the app will retry on reconnect, maybe after a kill).
- Decide conflict resolution explicitly: last-write-wins (with server timestamps, not device clocks), server-wins, field-level merge, or ask the user.
- Never trust the device clock for anything that matters (expiry, ordering, fraud).

## Releases and versions
- **Staged rollout:** Google Play staged rollout by percentage (can be halted); Apple phased release over 7 days (1% → 2% → 5% → 10% → 20% → 50% → 100%, pausable for up to 30 days in total). Apple's phased release only affects automatic updates; anyone can update manually.
- **Store review adds days** to any fix. Hotfix path = server-side flag first, binary second.
- **Minimum version gate:** the backend can tell an app version "update recommended" or "update required". It must exist in the earliest release, or you can never force anyone off a broken version.
- **Supported version policy:** e.g. "the last N releases or 12 months"; measure the version distribution before removing backend support.
- **Remote config / feature flags** with safe defaults baked into the binary for when the config can't be fetched.
- Tolerate unknown fields and enum values from the API (`contracts.md`); a strict decoder that crashes on a new enum value turns a backend release into a mobile outage.

## Quality signals
- Android vitals core vitals affect Play Store visibility: user-perceived crash rate (bad behaviour threshold 1.09% overall, 8% per phone model), user-perceived ANR rate (0.47% overall, 8% per phone model), plus excessive partial wake locks and memory metrics. These are platform policies; check the current values in Play Console docs.
- Track crash-free users/sessions, startup time (cold/warm), slow/frozen frames, network error rates per app version, and app size.
- Every crash report carries app version, OS version, device model and a breadcrumb trail, without PII.

## Security and privacy
- Tokens in Keychain/Keystore (Flutter: `flutter_secure_storage` or equivalent), never plain shared preferences or files.
- Deep links, intents, push payloads and clipboard are untrusted input.
- Certificate pinning only with a tested rotation plan (remote kill switch for the pin).
- Ask for permissions in context, when the feature needs them, and handle "denied" and "denied forever".
- See `security.md` for OWASP Mobile Top 10 and MASVS.

## Mobile audit checklist
- What happens when the app is killed mid-flow and reopened? Opened from a notification while logged out?
- What happens offline, on a slow network, when the network drops mid-request (is the request retried with the same idempotency key)?
- Which backend changes in this release break the oldest supported app version?
- Is there a flag to turn the new feature off without a new binary?
- Is any heavy work on the UI thread/isolate?
- Are lists virtualised; are images sized and cached; are on-device caches bounded?
- Does the version gate exist and has it been exercised?
