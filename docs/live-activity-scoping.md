# Scoping: iOS Live Activity for step progress (Lumi + firefly jar)

**Status:** Investigation only — no code written, no build run.
**Prepared for:** Dan, to decide go / no-go.
**Date:** 2026-07-22

---

## TL;DR / Recommendation

**The plumbing is feasible on our setup. The feature's core promise is not.**

- ✅ **expo-widgets fits us cleanly** — we're on Expo SDK 57, which is *newer* than the ~56 that first bundled `expo-widgets`. No SDK bump needed. It's a first-party Expo package, EAS builds the config plugin in the cloud (no local Xcode), and the widget-extension target + app-group signing are handled non-interactively by EAS-managed credentials.
- ❌ **The blocker is real and, I believe, fatal to the value.** With the phone pocketed and the app suspended, iOS gives us **no reliable way to keep step progress live.** The best on-device path (HealthKit background delivery) is **hard-capped by iOS at once per hour** for step count. Per-step or even every-few-minutes freshness is *not achievable* while suspended — unless we keep the app awake with a background audio/location session (torches battery, and **directly undoes the build-35 work** that made the app suspend cleanly), or stand up a server that pushes updates (**breaks our on-device / zero-server privacy promise** and is still throttled by Apple).
- A Live Activity that only refreshes ~hourly, or only when the user next opens the app, is *exactly* the "stale steps" case the task calls out as **worse than none.**

**My recommendation: this is a POST-launch experiment at best, and honestly a "probably never in this form" feature.** The one shape that could work — updating on the app's own natural wake moments rather than continuously — is a much smaller, lower-value thing than "watch the jar fill as you walk." Don't build it pre-launch. The core loop is the launch gate; this doesn't move it.

---

## 1) Feasibility on our setup

### Expo SDK version — ✅ we're good, no upgrade
- `package.json`: `"expo": "~57.0.4"`, `react-native: 0.86.0`, `react: 19.2.3`, New Architecture on (`newArchEnabled: true` in `expo-build-properties`).
- `expo-widgets` first shipped bundled around **SDK 56**. **We're on 57, so it's available with no SDK bump.** This removes the risk you (rightly) wanted scoped separately — there's no SDK upgrade to absorb here.
- Bonus: `expo-widgets` layouts use `@expo/ui/swift-ui` primitives, and we're already New-Arch / bridgeless (that's why the healthkit migration to Kingstinct/Nitro happened), so we're on the runtime it expects.

### Can EAS cloud-build the config plugin from Windows, no local Xcode? — ✅ yes
- `expo-widgets` is a **config-plugin (CNG) package**, same category as every other native dep we already ship (`@kingstinct/react-native-healthkit`, `expo-build-properties`, our own `modules/other-audio`). Those all build today on EAS from your Windows box. `expo-widgets` is no different: the plugin generates the widget-extension target + Swift at prebuild time inside EAS's macOS builders.
- Caveat that always applies to us: **you cannot see the widget in a simulator locally** (Windows). Every visual iteration is an EAS build → TestFlight. More on that pain in §4.

### Signing / provisioning / bundle IDs / app group — ✅ EAS handles it, one new concept
- A Live Activity requires a **widget-extension target**, which is a **second bundle ID** (e.g. `com.herodantv.glowstep.LumiWidget`) nested under our app's `com.herodantv.glowstep`.
- App ↔ widget data sharing requires an **App Group** (`groupIdentifier`, e.g. `group.com.herodantv.glowstep`). Both the app target and the widget target must be members. The expo-widgets config plugin declares this; **you set `groupIdentifier` once in the plugin config.**
- **EAS does this non-interactively.** EAS-managed credentials will register the extra bundle ID, create/attach the App Group capability, and generate both provisioning profiles on the build server. No Apple-Developer-portal clicking, no Xcode. This is the standard EAS flow for extensions.
- Our submit config is already wired (`eas.json` has appleId / appleTeamId / ascAppId), so the extra target rides the same pipeline.
- **Net:** minor new config surface (one plugin block, one app-group string), zero manual signing work. Low risk.

---

## 2) THE REAL BLOCKER — keeping steps fresh while backgrounded

This is where the feature lives or dies, so I'm being blunt.

### How our step pipeline behaves today (from the actual code)
`src/health.js` + `App.js` (the big step effect, ~lines 119–219):
- **HealthKit** (`@kingstinct/react-native-healthkit`) is source of truth but **batches writes minutes late.**
- **CoreMotion** (`expo-sensors` Pedometer) is the live feed, via a 2s poll of `getLiveTodaySteps()` + a `watchLiveSteps()` push feed.
- **On background, we deliberately shut the live feed down.** `App.js:204–208`: on `AppState` leaving `active` we set `ready = false`, which gates off every live emit; JS timers suspend anyway. The comments spell out *why*: a suspended-then-resumed callback would otherwise emit a stale, pre-midnight total. **The app is designed to go quiet and suspend when backgrounded.** That's the exact behavior a Live Activity would need to fight.

So the question is: **while the phone is in a pocket and Glowstep is suspended, what can actually call `instance.update()` with a fresh step count?** Here are the only options iOS offers, and why each fails for us:

### Option A — Programmatic `instance.update()` from app code
- **Requires our JS to be running.** iOS suspends a backgrounded app (and its JS engine) within seconds. Timers don't fire. This is the same wall the live counter already hits — it's *why* the counter "helps almost nobody" today.
- **Verdict: can't drive updates while suspended.** Non-starter on its own.

### Option B — HealthKit background delivery (`HKObserverQuery` + `enableBackgroundDelivery`)
- iOS *can* wake the app briefly when new step samples land in Health. This is the most promising on-device path.
- **But for step count, iOS caps background delivery at `HKUpdateFrequencyHourly` — once per hour — and enforces it transparently.** You cannot get `.immediate` for step count. (Reported real-world cadence ranges from ~hourly to occasionally every 8–16 min on some devices — never reliable, never per-step.)
- Also: it's a short native wake, and reliably resuming React-Native JS inside that window to run `instance.update()` is fragile.
- **Verdict: at best hourly, unreliable. That's "stale steps" — the case the task itself calls worse than none.**

### Option C — CoreMotion background updates (`CMPedometer.startUpdates`)
- CMPedometer **does not deliver updates while suspended.** iOS coalesces and hands you a burst *on resume*. You can query history after the fact, but nothing pushes while pocketed.
- **Verdict: this is precisely why our current live feed is foreground-only. No change here.**

### Option D — BGTaskScheduler / expo-background-task
- `BGAppRefreshTask` runs **at iOS's discretion — typically tens of minutes to hours apart, opportunistic, not guaranteed**, and gets throttled the more you use it. It's for occasional maintenance, not a live counter.
- **Verdict: too infrequent and too unreliable for "watch it fill."**

### Option E — Push updates to the activity via APNs (`enablePushNotifications` + push token)
- This is the **only** iOS-sanctioned way to update a *suspended* Live Activity without the app running. expo-widgets supports it (`enablePushNotifications`, `addPushToStartTokenListener`, `instance.getPushToken()`).
- **But it requires a SERVER to send the pushes — and the server has to know the step count.** Our steps live **only on device** by design. Our public privacy policy literally says: *"your step data stays on your phone. Glowstep never sends it anywhere… no server, no user accounts."* To push step updates we'd have to ship the count off-device to a backend that pushes it right back — which:
  1. **Breaks the privacy promise** that's a real part of Glowstep's identity,
  2. Still needs the **device awake to report the new count** in the first place (same suspension problem — the phone can't report steps it hasn't been woken to read), and
  3. Is **throttled by Apple's ActivityKit push budget** (frequent updates require `NSSupportsLiveActivitiesFrequentUpdates`, and even then get rate-limited; the user can disable it).
- **Verdict: architecturally and philosophically wrong for us, and doesn't even solve the wake problem.**

### The one thing that *would* keep it live — and why it's a trap
An app with an **active background audio session or "Always" location** does **not** get suspended — it keeps running JS, so it *could* keep CMPedometer live and call `instance.update()` in real time.

- **We already have `UIBackgroundModes: ["audio"]`** and background music. So *during a walk with music playing and bgAudio on and no other audio*, the app is alive and could genuinely drive a live widget.
- **But this directly undoes build 35.** That work made audio foreground-only-ish and stops playback on background specifically so the app **suspends cleanly** for battery. Keeping audio (or worse, "Always" location) alive *purely to feed a widget* would:
  - Reintroduce continuous background CPU/sensor/audio load — **meaningful battery drain** (continuous CoreMotion + a live audio session is one of the heavier things a phone can do on a walk),
  - Only work **conditionally** (sound on, bg-audio on, nothing else playing) — so the feature would silently not work for anyone walking in silence, which is a lot of walkers,
  - Drag us toward an "Always location" permission ask that **damages the clean privacy story.**
- **Verdict: technically the only real-time path, but it's a battery-and-privacy own-goal that reverses a recent deliberate win. Not worth it.**

### Honest cadence answer
| Scenario | Realistic update cadence |
|---|---|
| App foregrounded | Real-time (already works today) |
| Pocketed, suspended, no keepalive | **~1×/hour at best (HealthKit), unreliable; often only on next app open** |
| Pocketed, background audio running | Real-time — but conditional on music, and torches battery / undoes build 35 |
| Push-based (APNs) | Needs a server + breaks privacy model; still throttled; still needs device awake to read steps |

**Battery estimate:** the compliant options (hourly HealthKit wakes) are cheap — negligible. But those are the *useless* ones. The *useful* option (keepalive) is **expensive** — continuous sensors + audio on a 30–60 min walk is a real drain and exactly what build 35 fixed.

### Bottom line for §2
**Reliable near-real-time background step updates are NOT achievable on iOS for our on-device, server-less, battery-conscious app.** Per the task's own framing, that likely kills the feature's value. We should treat this as the decisive finding.

---

## 3) If (hypothetically) 1 & 2 were viable — what the activity would be

Documenting this so the design is on record, but it's downstream of the blocker above.

### What it shows
- **Lumi (simplified)** — ⚠️ **ART ASK.** Our Lumi is **fully procedural `react-native-svg`** (`src/scene.js`: dozens of dynamic `<Path>`/`<Circle>` driven by thaw/mood). **None of that renders in a widget** — expo-widgets uses `@expo/ui/swift-ui` primitives (VStack/Text/Image/SF Symbols). We'd need **static PNG assets of Lumi** (probably 2–4 thaw/fill states, @2x/@3x, on transparent bg) or an SF-Symbol stand-in. This is net-new art, not a reuse of the SVG.
- **Firefly jar fill %** — a simple progress bar/ring in SwiftUI primitives. Easy *if* we have a value to show.
- **Today's steps vs goal** — text, e.g. `4,120 / 8,000`. Easy.
- **Current world name** — text, optional.

### Lock Screen + Dynamic Island layout
- **Lock Screen banner:** small Lumi image + jar-fill bar + `steps / goal`.
- **Dynamic Island:**
  - *compactLeading:* tiny Lumi or jar glyph
  - *compactTrailing:* `52%` or step count
  - *minimal:* single jar-fill dot
  - *expanded:* Lumi + fill bar + steps/goal + world name

### Lifecycle (simplest cozy behavior)
- **Start:** user taps **"start a walk"** (explicit, predictable, and gives us a legit foreground moment to fire `.start()`). Auto-start-on-movement isn't reliably possible for the same suspension reasons.
- **End:** **goal reached**, or **manual "end walk"**, or **auto-expire at end of day.** ActivityKit also auto-stales after 8h / removes after +4h, which is a sane backstop.
- Recommended: **manual start + auto-end on goal or midnight.** Cozy, legible, no surprises.

---

## 4) Effort + risk

### Effort per piece
| Piece | Size | Notes |
|---|---|---|
| expo-widgets setup (plugin, app group, EAS credentials) | **S–M** | Well-trodden EAS path; the app-group/extension bundle is the only new concept. |
| Activity layout (Lock Screen + Dynamic Island) | **M** | Straightforward in `@expo/ui/swift-ui`, but blind-iterated on Windows (see below). |
| **Background updates** | **L / effectively blocked** | This is the whole ballgame and §2 says it doesn't work well. |
| Lifecycle wiring (start/update/end from app) | **S–M** | Easy for the foreground path; the update path is the blocked part. |
| Art (simplified Lumi PNG states) | **M** | Net-new asset work; not derivable from the SVG. Design dependency. |

### The ONE blocking unknown
**Not really "unknown" anymore — it's a known blocker:** *there is no iOS-blessed way to keep a step Live Activity fresh while the phone is pocketed and the app is suspended, without either killing battery (undoing build 35) or standing up a server (breaking the privacy model).* If Dan wants a single thing to challenge, it's this — but I'm fairly confident it's a wall, not a question.

### Iteration cost on Windows — painful
- No local simulator ⇒ **every visual tweak = full EAS build + TestFlight round-trip** (order of ~15–30 min per cycle, plus TestFlight processing). For a pixel-tuned Lock Screen / Dynamic Island UI with custom Lumi art, that's **many cycles** and genuinely slow.
- A **dev build helps** (you can iterate JS over an installed dev client), **but widget/Live-Activity UI specifically still requires a native rebuild** to change the extension — the dev-client hot path doesn't cover the SwiftUI widget layer. So the widget itself stays in the slow lane regardless.

### Recommendation — **post-launch, and only if the background story changes**
- We're mid-beta; the **core loop is the launch gate.** A Live Activity is a peripheral delight, not part of that loop.
- The honest version of this feature we *could* ship — "update on natural app-wake moments" (open the app, hourly HealthKit wake) — is a **much weaker thing** than the pitch ("watch the jar fill as you walk"), and pitching the weak version to users invites the "why is it stale?" complaint.
- **Don't build pre-launch.** Revisit only if (a) Apple loosens step background-delivery, or (b) we decide a foreground-only "walk mode" (Live Activity that's honestly only live while the app is open/audio is playing) is worth it as a smaller, clearly-scoped feature.

---

## Sources
- Expo — Widgets / expo-widgets SDK docs: https://docs.expo.dev/versions/latest/sdk/widgets/
- Expo blog — Home screen widgets and Live Activities in Expo: https://expo.dev/blog/home-screen-widgets-and-live-activities-in-expo
- software-mansion-labs/expo-live-activity (prior-art RN Live Activities lib): https://github.com/software-mansion-labs/expo-live-activity
- Apple WWDC23 — Update Live Activities with push notifications: https://developer.apple.com/videos/play/wwdc2023/10185/
- Apple Developer Forums — Live Activity update frequency / budget / BGTask limits: https://developer.apple.com/forums/thread/748165 , https://developer.apple.com/forums/thread/797554
- HealthKit background-delivery hourly cap for step count (enforced transparently): Apple docs / developer forums per `HKUpdateFrequencyHourly`.

*Investigation only. No implementation or build performed, per the task.*
