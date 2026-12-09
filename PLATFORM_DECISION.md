# Platform Decision: Web · PWA · App Store

> **Status: Open for team decision**  
> **Needs input from:** Product · Engineering · Marketing  
> **Decision required before:** Development kickoff

---

## What we are deciding

Should DocNow be built as:

- **A) PWA only** — web app installable from the browser, no App Store
- **B) Native iOS + Android** — separate apps built specifically per platform
- **C) PWA + Capacitor wrapper** — one web codebase, published to App Store

This decision affects development cost, time to market, user experience, and ongoing maintenance. It needs to be made before we start building.

---

## Context: What the market leaders do

| Company | Approach | Why |
|---|---|---|
| **Kry** (Sweden/EU) | Native iOS + Android (primary) + web (secondary) | Raised ~$500M, dedicated mobile teams, started before web platform was capable enough |
| **Min Doktor** (Sweden) | Native iOS + Android (primary) + web (secondary) | Same reasoning as Kry |
| **Babylon Health** (UK/global) | Native iOS + Android | Large engineering org, global ambitions |
| **Ada Health** (Germany) | Native iOS + Android | AI-first, invested heavily in mobile UX |

**Key observation:** All of them built native because they had the budget and started 5–8 years ago when the web platform could not reliably handle video calls, push notifications, or camera access on mobile. That constraint no longer applies in 2025.

None of them started as a small team. All of them burned significant capital maintaining multiple codebases in parallel.

---

## Option A — PWA Only

One Next.js web app. Installable from the browser via "Add to Home Screen". No App Store listing.

### What it covers well
- Desktop browser users (patients consulting from a work computer)
- Android mobile users (Web Push notifications work reliably)
- Instant updates — no App Store review cycle
- Single codebase, lowest cost and fastest to market
- Marketing pages (SEO-indexed, shareable links)

### Where it falls short — specifically for UAE

| Problem | Impact |
|---|---|
| iOS push notifications only work if the user has installed the PWA to their home screen | ~60% of UAE smartphones are iPhones. Many users won't go through the "Add to Home Screen" step. The critical "your doctor is ready" alert may never reach them. |
| No App Store listing | In the UAE healthcare market, being on the App Store signals legitimacy and trust. Patients booking medical services expect an app they can find and review. |
| iOS Safari WebRTC has historically been behind Chrome | Video call quality on iPhone may be inconsistent. Daily.co mitigates this but cannot fully eliminate it. |
| No background processing on iOS | Appointment reminders cannot fire if the browser tab is closed. |

### Verdict on Option A
Acceptable for a first internal beta or MVP with a tech-savvy audience. Not sufficient for a consumer-facing launch in the UAE where the majority of mobile users are on iPhone.

---

## Option B — Native iOS + Android

Two separate apps built specifically for each platform (Swift/SwiftUI for iOS, Kotlin/Jetpack Compose for Android), plus the Next.js web app for desktop.

### What it covers well
- Full native push notification reliability (APNs + FCM)
- Best possible camera and video call performance
- App Store presence and discoverability
- Background processing for reminders
- Biometric auth (Face ID / Touch ID) via native SDK
- Maximum control over the mobile experience

### Where it falls short

| Problem | Impact |
|---|---|
| Three separate codebases to maintain (iOS + Android + Web) | Every feature must be built three times. Every bug may exist in three places. |
| Requires dedicated iOS and Android engineers | Significant hiring cost on top of the web team. |
| App Store review for every release | Bug fixes can take 1–3 days to reach users. |
| Slowest to market of all three options | Building native apps from scratch takes significantly longer than the web-first alternatives. |
| Highest ongoing cost | Native apps require platform-specific expertise that is expensive to retain. |

### Verdict on Option B
The right long-term answer if DocNow becomes a large company with the budget to support it. The wrong starting point for a team trying to move fast and validate the product in market.

---

## Option C — PWA + Capacitor (Recommended)

One Next.js web app — identical to Option A. Capacitor then wraps that web app in a thin native shell and publishes it to the App Store. No rewrite, no duplicate code.

```
┌─────────────────────────────────────────────────────────────┐
│              Next.js Web App  (one codebase)                │
└─────────────────────────────────────────────────────────────┘
                           │
          ┌────────────────┼─────────────────┐
          │                │                 │
          ▼                ▼                 ▼
  ┌──────────────┐  ┌──────────────┐  ┌───────────────┐
  │  Desktop     │  │  iOS App     │  │  Android App  │
  │  Browser     │  │  (App Store) │  │  (Play Store) │
  │              │  │              │  │               │
  │  Full web    │  │ WKWebView    │  │  WebView      │
  │  experience  │  │ wraps the    │  │  wraps the    │
  │              │  │ web app      │  │  web app      │
  │              │  │              │  │               │
  │              │  │ + APNs push  │  │ + FCM push    │
  │              │  │ + Face ID    │  │ + Biometric   │
  │              │  │ + Camera     │  │ + Camera      │
  └──────────────┘  └──────────────┘  └───────────────┘
```

### What it covers well
- Everything Option A covers (desktop, Android web push, instant web updates)
- Reliable iOS push notifications via APNs — solves the main weakness of Option A
- App Store listing on both iOS and Android
- One codebase maintained by one team
- Native plugins available for camera, biometric, and push (Capacitor plugin ecosystem)
- Features built once, available everywhere

### Trade-offs to be aware of

| Trade-off | Reality |
|---|---|
| App performance vs fully native | Capacitor apps run in a WebView. For a consultation app (forms, video, text) the difference is imperceptible. It would matter for a game or a camera-heavy social app — not for us. |
| App Store review still applies to Capacitor apps | Yes. But the web version updates instantly. Only App Store users need to wait for a review when native plugins are changed. |
| Some native features require Capacitor plugins | Camera, biometrics, push — all have well-maintained official plugins. Daily.co has a Capacitor-compatible web SDK. |
| "Is this a real app?" | Yes. Instagram, Burger King, and a large number of fintech apps use this approach. The WebView wrapper is not detectable by users. |

### Verdict on Option C
Best fit for DocNow at this stage. Solves every weakness of Option A without the cost and complexity of Option B. It is the approach a well-resourced team would choose today if starting fresh.

---

## Full comparison

| | PWA Only | Native iOS + Android | PWA + Capacitor |
|---|:---:|:---:|:---:|
| Desktop browser support | ✅ | ❌ | ✅ |
| iOS push notifications (reliable) | ❌ | ✅ | ✅ |
| Android push notifications | ✅ | ✅ | ✅ |
| App Store listing (iOS + Android) | ❌ | ✅ | ✅ |
| Trust signal in UAE market | Low | High | High |
| Single codebase | ✅ | ❌ | ✅ |
| Time to market | Fastest | Slowest | Fast |
| Ongoing maintenance cost | Lowest | Highest | Low |
| Biometric login (Face ID) | ⚠️ WebAuthn | ✅ Native | ✅ Plugin |
| Video call quality (mobile) | Good | Best | Good |
| Background reminders (iOS) | ❌ | ✅ | ✅ |
| Instant web updates (no review) | ✅ | ❌ | ✅ (web) |
| Requires native engineers | No | Yes (2+) | No |
| Recommended for DocNow now | — | — | ✅ |

---

## Recommended rollout plan

### Phase 1 — Launch with PWA  (months 1–3)
Deploy the Next.js web app. Works on desktop and all mobile browsers. iOS push falls back to SMS (Unifonic). Validate the product and onboard first doctors and patients.

**Goal:** Prove the product works. Get real users through the booking and consultation flow.

### Phase 2 — Add Capacitor App Store wrapper  (months 3–5)
Wrap the same Next.js app with Capacitor. Submit to Apple App Store and Google Play Store. Switch iOS push to APNs. Add biometric login plugin.

**No rewrite.** The web team does this in parallel with feature development. No dedicated mobile engineers needed.

**Goal:** App Store presence, reliable iOS push, trust signal for the UAE market.

### Phase 3 — Evaluate fully native (months 12+)
Only if data shows that the Capacitor WebView is causing real, measurable drop-off in the consultation experience. At that stage, the product is validated and the team can make a justified investment in native development.

**Goal:** Optimise if and only if there is evidence it is needed.

---

## Open questions for the team

These need answers before we lock in the decision:

1. **App Store accounts** — Do we have an Apple Developer account ($99/year) and Google Play account ($25 one-time) registered under the company? These can take days to approve.

2. **UAE app store requirements** — Apple has specific review requirements for medical/health apps. Apps that enable telemedicine must display a valid DHA/MOH license number in the App Store listing. Is the license in place before we submit?

3. **Marketing preference** — Does the marketing team want to run App Store ads (Apple Search Ads, Google UAC)? If yes, the App Store app needs to be live first.

4. **Target launch device** — What percentage of beta users are expected to be on iPhone vs Android vs desktop? This affects how urgently we need the Capacitor wrapper vs. the SMS fallback being good enough for Phase 1.

5. **Brand name on App Store** — The app store listing name, screenshots, and description need to be agreed before submission. Apple review rejects apps with placeholder content.

---

## Decision

> Record the team decision here once agreed.

| Decision | |
|---|---|
| Chosen option | ___ |
| Decided by | ___ |
| Date | ___ |
| Notes | ___ |
