# AIBoard — Initial Design Ideas (Brainstorming)

> **Status: brainstorming record, December 28–30, 2026. Not a specification.** What AIBoard is meant to be is stated in [`docs/vision.md`](../vision.md), which wins wherever the two differ. This document is kept for the reasoning behind it: the use cases, four architecture proposals, peer reviews, arbiter verdicts and the Operator's decisions, in the order they were made. Later sections overrule earlier ones, and much of the early text no longer holds (the in-app Prompt Studio above all).
>
> The instructions to contributing models in Section 4 and under "Architecture Peer Review and Operator Questions" have been carried out. They are part of the record: do not act on them. The document's original title was "AIBoard — Natural-Language Android Widget Platform: Vision, Context & Architecture Brief". Apart from this note, which replaced the last handoff instruction, the text is unchanged.

> **Document purpose.** This brief draws on `c:\work\signalboard` and `c:\work\status-feeds` to define AIBoard, a single Android app for creating widgets in natural language. Google, Anthropic, OpenAI and Proton contribute proposals and review the trade-offs the Operator needs to settle.

> **Revision, December 28, 2026:** After the Step 1 gap audit by Anthropic Claude, the Operator approved the **Scope Decisions** and **Use Cases 7–11** now in Section 2. Recommendations written before this revision (Google Gemini) cover UC1–UC6 only. The Operator also stated the **Two-Fold Query** principle, now at the start of Section 2, and approved the **Retrieval Methods** menu and the **Propose, Then Redirect** authoring flow that sit beside it.

> **Revision, December 30, 2026:** Following both Arbiter Verdicts and the December 29 Library-first ruling, the Operator clarified how AIBoard positions alongside frontier AI assistants (Skills/MCP), ensured platform-neutral Dossier & Glass portability for future 24/7 Cloud and Windows Desktop placements, and defined concrete user experiences across **Steps 1, 2, and 3**. See [Operator Vision Clarification and Phased User Experience](#operator-vision-clarification-and-phased-user-experience) at the end of this document.

> **Revision, December 30, 2026 (later the same day):** The Operator dropped the in-app Prompt Studio, Step 2 of that clarification. Items are authored and changed in a frontier AI assistant through the AIBoard skill, then installed on the phone. What the runtime does stays in scope. See [Operator Decision on Step 2 and Arbiter Comments](#operator-decision-on-step-2-and-arbiter-comments--anthropic-claude-fable-52--2026-12-30) at the end of this document.

---

## 1. Context & Prior Art in `c:\work`

Any model evaluating this brief should inspect (or ground its recommendations in) two existing repositories in `c:\work`:

1. **`c:\work\signalboard` — The Earlier Native Widget Platform ("The Behemoth")**
   - A mature, rigorously engineered Android home-screen widget platform (~384 Kotlin files across 18 Gradle modules) built around a strict unidirectional architecture (`EXECUTE → STATE → PRESENT` + `ACTIONS`), enforced by build-time Gradle tripwires.
   - Supports 4 plugin types (`REST`, `PYTHON` via Chaquopy, `SHELL`, `SYSTEM`), native `TextClock` slots, 10 hardcoded `RemoteViews` XML grid geometries (`1x1` through `10x1`, plus `90°`/`270°` rotated single-slot layouts like `day_eee_vertical`), keyed REST source guides (`openweathermap_current`), and an in-app Compose **Studio** for probing REST JSON trees, wiring prefixes/slots, and styling widgets.
   - **Operator-designated keepers worth noticing:** `world_clock_lars_desc` (4-city native `TextClock`), `python_fx_rates_favorites` (FX pairs), `system_device_info_4x1` (WiFi, carrier, VPN, ADB/USB debugging), `rest_ip_info_basic` (the *phone's* current public/VPN exit IP & country), `day_eee_vertical` (rotated vertical day-of-week column), and `x_styling_showcase` (multi-cadence mashup of battery + weather + IP).
   - **Hard-won Android lessons worth remembering:** Samsung **Freecess** freezes background processes (forcing a foreground coroutine + background `AlarmManager`/wakeup dual scheduler), `RemoteViews` constrains home-screen rendering and click targets, and native `TextClock` gives zero-battery time ticking.
   - **Why the ground shifted:** Adding arbitrary new data shapes, non-JSON sources, multi-source synthesis, interactive system actions, or bespoke visual cards still requires heavy manual wiring (or writing Python/Shell scripts and rebuilding the APK). The authoring experience feels like configuring an IDE rather than stating what you want.

2. **`c:\work\status-feeds` (branch `draft-specification`, specifically `poc/i80-donner/` & `poc/i80-donner/HANDOFF.md`) — The Paradigm Shift**
   - Built and shipped in a single afternoon: a ~500-line Node.js service on Always-Free Google Cloud Run + Firestore + Cloud Scheduler that polls **12 free official sources** (Caltrans chain signs, CMS boards, LCS closures, road text; CHP live XML; NWS Sacramento/Reno alerts, forecasts, gridpoints, AFDs; CDEC snow gauges; plus optional X), applies **deterministic Fact Rules** (code owns closures, chain levels, 48h rolling `state_changes`, and multi-day `outlook` risk), and invokes a **change-gated cheap LLM** (`gemini-3.5-flash-lite`, `lumo-lite`, `claude-haiku-5-5`) over just two zero-SDK wire formats (`OpenAI-Compatible` and `Anthropic`).
   - **Visual proof point:** ~60 lines of HTML/CSS rendered two dark-mode, glanceable, publication-grade cards from that feed:
     - **Card 1 (`I-80 DONNER PASS · 4×2`):** Status pill (`OPEN`), crisp bold headline, divider-separated `NOW (CALTRANS / CHP)`, `PAST 48H`, and `NEXT FEW DAYS (EXPECTED)` sections, and a footer (`Age: 17m · language_model` + `JSON`).
     - **Card 2 (`I-80 FORECAST RISK · 4×3`):** Overall risk badge (`HIGH CLOSURE RISK`), aligned 4-day rows (date, snowfall, wind gusts, color-coded risk pills like `LIKELY R1 R2` / `HIGH CLOSURE RISK`), and a direction + source-health footer (`EB OPEN · WB OPEN`, `12/13 sources ok`).
   - **Hard-won data lessons worth remembering:** Direct official sources beat scraping/paid social APIs; government APIs return `HTTP 200` with 7-month-old timestamps (always validate data timestamps, not HTTP status); weird schema bugs abound (Caltrans postmile `2` instead of `172`, CHP spaced XML attributes); cloud egress can transiently time out (`Keep Time` 60m carryover prevents blank cards); freshness (`age_minutes` and `stale`) must be computed at read time; and personal expiring monthly AI plan credits (Proton Lumo, Google Gemini, OpenAI, Anthropic) make fast-tier narration effectively \$0/month.

---

## 2. The Product Vision ("Simplicity Is King")

Channel Steve Jobs' famous CD-burner design review: *"Here's the square. Here's a red button that says 'Burn.'"*

The modern customizable glanceable-information app should not ask users to choose plugin types, paste JSON paths, map slot prefixes, or manage cloud deployments. **Natural language is the interface; the app handles the engineering silently.**

### The Two-Fold Query (Core Principle)

Stated by the Operator on December 28, 2026. Every widget starts as one natural-language query, and authoring turns it into two frozen parts:

1. **A deterministic data fetch.** Which sources to read, how often, and how to reduce what they return to facts. No language model runs here.
2. **A deterministic LLM processing step for that data,** where the widget needs one. A fixed prompt, a fixed output shape and a check, applied to the fetched data.

The schedule repeats the fetch. It must not repeat the LLM call. The processing step runs only when the fetched data has changed, and its answer is kept and reused until the data changes again, so the same data never costs a second call.

"Deterministic" for the LLM step means that the step is fixed and its result is stored. A model's wording on a fresh call is not repeatable, which is why the answer is stored and checked instead of asked for again.

### Retrieval Methods: A Short, Closed Menu

Approved by the Operator on December 28, 2026, from the discussion with Anthropic Claude. The deterministic data fetch of the Two-Fold Query draws on a short, closed list of retrieval methods. A method says how data arrives and nothing more.

| Method | Covers | When |
|---|---|---|
| **Web fetch** (optionally chained) | Any read over HTTP or HTTPS that returns one complete response: REST APIs, JSON, XML, CSV, RSS and Atom, and HTML pages that arrive complete. GET, or POST only where it is a way of asking (a GraphQL query, a search form). Never a write. | Day 1 |
| **Device reading** | Battery, network, VPN, ADB state, location, next alarm, calendar, steps | Day 1 |
| **Image fetch** | Still images, such as a webcam frame | Day 1 |
| **Keyed or signed-in web fetch** | UC5 | Later (see Scope Decisions) |
| **Another feed's facts** | The opt-in cloud lane: one small GET | Later (see Scope Decisions) |
| *No method* | Pages that build themselves in a browser, live streams, sources that forbid automated reading | The honest no (UC11) |

- **Processing is not a retrieval method.** Signalboard's four plugin types mixed where data comes from (`REST`, `SYSTEM`) with what processes it (`PYTHON`, `SHELL`). AIBoard keeps the two apart: whatever arrives, by any method, is turned into facts in one shared way, and the LLM processing step sits on top. A clock is not retrieval either; the widget draws it.
- **Combinations come free.** A widget may mix methods, because each one ends in facts and the mixing happens there.
- **The release boundary.** A new widget never needs an app release. A new retrieval method does, and so does a new device reading (CPU temperature, say). Until then, a request that needs one gets the honest no.
- **The menu stays short.** Every method brings its own checks, its own wording when the user approves a widget, and its own privacy class. Signalboard's list is not a target to match.

### Core User Experience (Two-Surface App)
1. **Board / Prompt Studio (Primary Surface):**
   - A single prompt bar to describe what you want displayed, how it should look, how fresh it should be, and (optionally) when it should notify you or what tapping an element should do.
   - The app **prototypes it live** (discovering/testing data sources, choosing the runtime strategy, and rendering a live preview).
   - The user gives natural-language feedback (*"make the font bigger"*, *"only alert on R-2 or worse"*, *"let me tap USB Debugging to open Developer Options"*, *"switch to a dark slate background"*) until happy, then taps **Add to Home Screen**.
   - Saved prompts/queries live cleanly alongside their approved, finalized widget artifacts (inspect, tweak, pause, delete, or re-pin—no app rebuild ever required).
2. **Settings (Secondary Surface):**
   - **AI Provider Keys (BYOK):** Enter one or many AI API keys (supporting OpenAI-compatible and Anthropic wire formats, e.g., Proton Lumo, Google Gemini, OpenAI, Anthropic, or routers) with priority order and simple budget/willingness-to-spend guardrails.
   - **Source Credentials Vault:** Encrypted storage (Android Keystore) for non-AI data-source keys/tokens (e.g., OpenWeatherMap or personal API tokens) prompted on demand during widget authoring. *(Roadmap, not day 1. See Scope Decisions.)*

### Authoring Flow: Propose, Then Redirect

Approved by the Operator on December 28, 2026, from the discussion with Anthropic Claude. It refines the Board / Prompt Studio surface above.

- **The app proposes.** Its first answer to a prompt is the live preview plus a plan in plain words: where the data will come from, how often, and whether a language model will process it. For example: *"I'll read Caltrans' signs and the CHP log every 15 minutes and the weather service hourly. A model writes three short lines when something changes."* The user is never asked to pick a retrieval method.
- **The user may redirect.** *"Definitely get this from source X"* is a first-class answer, because the user may have done their own research. The app tries X first and keeps it if it passes its checks. If X fails (old timestamps, automated reading forbidden, a key needed), the app says so and gives the reason. If the app finds something better than X, it says that too and the user chooses. The I-80 work is the precedent: eleven X accounts were suggested, and the audit found five agencies already publishing free structured feeds.
- **The app asks only when the answer changes cost, privacy or meaning:** a permission, grant or key is needed; a language model would run at run time; or two sources would answer the same question differently.
- **The same holds for the LLM processing step.** The user says what matters (*"only chain controls, skip travel times"*). The app writes the fixed prompt and its check, and shows the result. The prompt stays out of the way unless the user asks to see it.

### Scope Decisions (Operator, December 28, 2026)

Settled during the Step 1 gap audit. Every architecture is judged against them.

- **Audience: operator first, publishable later.** The first release is sideloaded for one Operator. One-time `adb` grants and pasted tokens are acceptable. No design choice may block a later Play Store release.
- **Runtime placement: phone only first.** Everything must work with no backend. Opt-in, per-widget execution in the Operator's own cloud is a welcome later addition, once the concept is proven on the phone alone. The architecture must not close that door.
- **Source credentials: not day 1.** Until the Source Credentials Vault ships, a request that needs a user-supplied source key or sign-in gets the honest no (UC11). UC5 stays in the vision and on the roadmap. AI provider keys (BYOK) are day 1.
- **Not in scope for now:** actions on systems outside the phone (webhooks, smart-home controls; the OS deep links and setting toggles of UC4 stay in scope), and sharing or importing widgets between people.

### Six Canonical Use Cases (Every Architecture Must Ace All Six)

- **Use Case 1 — Single Data Point, Explicit Style:**
  *"I want a single data point widget that shows USDSEK in green, font size 8, bold."*
  → Prototyped immediately, iterated if needed, pinned to home screen. Must run at **zero ongoing AI cost**.

- **Use Case 2 — Multi-Source Synthesis & Rich Card (I-80 Donner Pass Archetype):**
  A longer natural-language prompt describing a complex real-world question (multiple public feeds, current vs. past 48h changes vs. multi-day forecast risk, safety-critical status accuracy, dark-mode structured card layout like the I-80 prototype).
  → Prototyped with real data, visually polished, iterated via natural language, pinned to home screen.

- **Use Case 3 — High-Cardinality Bulk Feed, Aesthetic Autonomy:**
  *"Add a ticker feed of all S&P 500 stocks, updated daily. Font and colors: surprise me."*
  → Handles 500 items cleanly on an Android home screen (scrollable or thoughtfully paginated/rotating), refreshes daily without burning LLM credits, and applies genuinely tasteful AI-chosen typography and palette.

- **Use Case 4 — Device-Local Telemetry, Live Native Clocks & Interactive System Actions (The "Cloud-Impossible" & "Tap-to-Act" Test):**
  *"Show a 4-city world clock with live seconds (or a vertical 270° rotated day-of-week strip), plus a compact bar showing my phone's battery %, VPN status, current exit IP/country, and USB Debugging (ADB) status — and make USB Debugging interactive so when I spot 'oh shit, USB debugging is on, I better turn it off,' I can tap it right from the widget to jump straight to Developer Options (or toggle it directly where Android permissions permit)."*
  → Proves the architecture handles zero-network self-ticking `TextClock`, non-standard widget orientation, on-device OS sensors, device-origin HTTP calls (so VPN/exit IP reflects the phone, not a cloud server), and **per-element interactive widget controls** (OS settings deep-links / intents / direct toggles).

- **Use Case 5 — Authenticated & Private Personal Data (The "Non-AI Secrets & Privacy" Test):**
  *"Show my current OpenWeatherMap temp and UV index (using my API key)"* or *"Show my remaining monthly grocery budget from my personal API token."*
  → During prototyping, the app cleanly requests the source credential, stores it encrypted in Android Keystore, injects it at runtime **without ever exposing the raw secret to an LLM or exported bundle**, and keeps private data strictly private (never exposed on an unauthenticated public URL).
  *Phasing: not day 1 (see Scope Decisions). It stays in the vision and on the roadmap, so the day-1 design must leave room for it.*

- **Use Case 6 — Cross-Cadence Mashup & Change-Driven Notifications (The "Active Personal Radar" Test):**
  *"Combine my phone battery (live), USDSEK (hourly), and I-80 Donner Pass status (every 15 min during storms) in one dashboard strip — let me tap to refresh on demand (with cooldown), and send me an Android notification immediately if I-80 flips to CHAINS/CLOSED or USDSEK drops below 10.50."*
  → Tests independent per-source refresh lifecycles inside a single widget (fast battery updates must never trigger LLM calls or re-poll FX), on-demand refresh with cooldown, and **proactive data-change notifications** fired deterministically at \$0 extra AI cost.

### Additional Canonical Use Cases (UC7–UC11)

Added December 28, 2026, after the Step 1 gap audit, and approved by the Operator. An architecture must handle these as well as UC1–UC6.

- **Use Case 7 — Source Drift & One-Tap Repair (The "Day-90" Test):**
  *Three months after pinning, the highway patrol changes its XML, or a road-weather feed keeps answering `HTTP 200` with months-old timestamps.*
  → The widget notices through deterministic checks (no AI), says so on its face instead of showing old data as fresh, and offers a one-tap AI repair. The repair is tested against saved and fresh samples, shown to the user before it replaces the working version, reversible, counted against the authoring budget, and unable to widen what the widget may access without a new approval.

- **Use Case 8 — Rare-State Rehearsal & Evidence (The "Clear-Day" Test):**
  *"Show me this card with I-80 CLOSED, and prove the chains alert would fire."* / *"Why does it say OPEN?"*
  → On a day when nothing is happening, the user can preview any state the widget can show, dry-run every alert, and tap through to the evidence: which source said what, as of when, which rule decided, and whether a language model or rules wrote the text. This is what makes AI-written Fact Rules checkable by someone who is not a developer.

- **Use Case 9 — Personal Context (The "Where I Am, What's Mine" Test):**
  *"Weather and air quality where I am right now."* / *"My next calendar event, my next alarm and today's steps."*
  → Sources can depend on device context (location, time zone, locale), and on-device personal data is read through Android's permissioned providers, with each permission requested in plain words during authoring. Personal data never reaches a language model and never leaves the phone unless the user allows it for that widget. Sign-in (OAuth) sources follow the Source Credentials Vault phasing.

- **Use Case 10 — Charts, History & Images (The "Show Me" Test):**
  *"USDSEK with a 30-day sparkline."* / *"The Donner Summit webcam next to the I-80 status."* / *"Battery over the last 24 hours."*
  → Needs bounded local history per data point (beyond the 48h `state_changes`), charts drawn with no runtime AI, and an image pipeline (fetch, cache, downscale within home-screen limits) with an honest age on every image.

- **Use Case 11 — Infeasible Requests (The "Honest No" Test):**
  *"All S&P 500 quotes, free, no key"* where no lawful free keyless source exists, or *"toggle Wi-Fi from the widget"*, which Android forbids.
  → The app says in a sentence what it cannot do and why, and offers the nearest thing it can do (a subset, another source, a deep link in place of a toggle, "this needs an API key, which a later release will hold"). It never fakes data, never scrapes a source that forbids it, and never pins a widget it could not verify.

### Budget-Mindful Execution & Cost Intelligence
When building a widget, the app must automatically classify each source and workload and ration resources intelligently:
- **Class 0 — Device-Native & Interactive (Zero Network, Zero AI):** Live `TextClock`, rotated static/time labels, battery/WiFi/VPN/ADB telemetry, and interactive OS intent actions. **0 network calls, 0 AI credits.**
- **Class A — Pure Data Display (Zero Runtime AI):** Metrics, FX rates (`USDSEK`), phone exit IP (`ipwho.is`), stock lists (`S&P 500`), keyed personal APIs, and deterministic threshold notifications. Resolved via direct HTTP + deterministic extraction. **0 API credits spent after creation.**
- **Class B — Parsing, Synthesis & Understanding (Rationed Runtime AI):**
  - **B1 — Source & Cadence Intelligence:** Prefer direct free public sources over paid/scraped ones; verify payload timestamps; isolate hard/safety-critical facts in deterministic rules; pick sensible per-source refresh intervals (including day/night cadence and outage carryover).
  - **B2 — Rationed LLM Invocation:** Call the LLM **only when normalized inputs meaningfully changed** (change-gating + cooldown), default to fast/cheap models, fail over across the user's configured subscription credits (`IncludedCredits` before `Metered`), enforce hard daily/monthly spend caps, and degrade gracefully to deterministic plain text when offline or out of budget.

---

## 3. Goals of the Architecture Analysis

We are looking for **high-level end-to-end architectures** (not low-level class diagrams) that would genuinely impress Steve Jobs *and* the best mobile/AI engineering managers in late 2026:

1. **Radical Simplicity ("The Square & The Burn Button"):** Zero leaky abstractions (no user-facing JSON paths, plugin types, Gradle rebuilds, or manual cloud CLI setup).
2. **Full Use-Case Coverage Without Rebuilds:** Cleanly solves all canonical use cases (UC1–UC11, phased per the Scope Decisions in Section 2)—including device-local telemetry, interactive widget controls (e.g., clickable USB Debugging), keyed private sources, bulk 500-item lists, rich AI cards, data-change notifications, one-tap repair after source drift, rare-state rehearsal with evidence, personal context, charts and images, and an honest no for infeasible requests—inside one cohesive Android app.
3. **Budget & Battery Discipline:** Strict separation of authoring-time compilation vs. runtime execution; zero runtime LLM calls for Class 0/A and threshold alerts; independent per-source cadences; change-gated cheap rationing for Class B; respects Android Doze and Samsung Freecess.
4. **Truth, Safety & Honesty:** Deterministic ground truth where accuracy matters (never let an LLM hallucinate an open road), prompt-injection isolation (untrusted web notices are data, never instructions), secret hygiene (source tokens never leak to LLMs or public endpoints), and read-time freshness/staleness that never lies.
5. **Visual Taste:** Output quality must rival or beat the I-80 prototype screenshots out of the box—not look like a utilitarian 2014 developer grid.
6. **Pragmatic Buildability:** Lean enough for a small team (or solo builder with AI coding tools) to ship and maintain in 2026 without recreating a 384-file behemoth.

---

## 4. Instructions for Contributing Models

Steps 1 and 2 produced the original proposals. For the current review round, go directly to Step 3.

### Step 1 — Gap & Scope Audit *(Stop Before Designing)*
1. Inspect `c:\work\status-feeds` (branch `draft-specification`, especially `poc/i80-donner/HANDOFF.md`), `c:\work\signalboard`, and Sections 1–3 of this brief.
2. **Before** writing your architecture recommendations, evaluate whether any **important use cases, edge cases, or product capabilities appear to be omitted** given the AIBoard vision and prior art.
3. **If you spot meaningful omissions, STOP and present them concisely to the user first**, explaining why each candidate use case would materially shape the architecture. Wait for the user to approve or reject them (and update the brief if approved) **before** proceeding to Step 2.

### Step 2 — Architecture Recommendations
1. Once the user confirms scope (or immediately if you identify no material omissions), **do not edit or remove** any prior model's recommendations.
2. Append your own **H2 section** at the bottom of `# Architecture Recommendations` titled:
   `## Design Recommendations by Model: <Your Model Name>`
3. Present **only the top high-level architectural contenders** (typically 3–4 genuinely distinct end-to-end options) that meet the Steve Jobs bar, compare their trade-offs honestly across UC1–UC11 and the Scope Decisions, and state your top recommendation. Keep the altitude strategic and crisp—no boilerplate or low-level code dumps.

### Step 3 — Peer Review & Operator Questions

Follow the task under [Architecture Peer Review and Operator Questions](#architecture-peer-review-and-operator-questions). Write your questions in the document so the Operator can consider all providers' questions together. Do not wait for answers before submitting your review.

---

# Architecture Recommendations

## Design Recommendations by Model: Google Gemini

### The Core Architectural Insight: "Compile Once with Intelligence, Run Cheap Forever"

Both `signalboard` and `status-feeds` solved half of the truth:
- **`signalboard`** proved that putting *authoring, parsing, scheduling, and rigid XML layouts* inside a monolithic Android client produces a 384-file maintenance burden that still cannot render a card as expressive as the I-80 prototype—yet it also proved that **device-local capabilities** (zero-battery `TextClock`, VPN/battery/ADB telemetry, phone-origin IP, and interactive OS shortcuts) are things no cloud feed alone can ever provide.
- **`status-feeds`** proved that a frontier LLM + deterministic code + tiny declarative UI can replace thousands of lines of client plumbing—*provided* you separate **authoring-time thinking** from **runtime execution**.

The breakthrough for **AIBoard** is treating the user's prompt not as a "runtime AI query," but as **source code for a Personal Widget Compiler**:
- **Authoring Time (Interactive, Smart Model, Once):** The user's BYOK frontier model acts as an engineer + visual designer. It discovers free official sources (or declares a device sensor / OS action / keyed source), probes live endpoints (checking timestamps, not just HTTP 200), classifies each source into **Class 0 (Device-Native)**, **Class A (Pure Data)**, or **Class B (Synthesis)**, writes deterministic extraction, Fact Rules, and notification trigger predicates, chooses independent per-source cadences, designs the widget, and shows a live preview for natural-language iteration.
- **Runtime (Headless, Deterministic First, Cheap/Free Forever):** Every approved widget becomes a frozen, self-contained **Widget Artifact** executed by a tiny, rock-solid runtime with strict budget gates, opaque secret injection, read-time staleness (`age_minutes` / `stale`), deterministic local notifications, and zero LLM calls unless Class B inputs actually changed.

Crucially, **UC4 (Device-Local Telemetry, Live Clocks & Interactive Controls)** imposes two hard architectural truths on Android in late 2026:
1. **Pure cloud-only architectures are disqualified:** Any winning design *must* include an on-device Class 0/A runtime for `TextClock`, Android sensors, phone-origin HTTP (VPN exit IP), Keystore secrets, and OS intents (`ACTION_APPLICATION_DEVELOPMENT_SETTINGS` for USB Debugging, or privileged toggle via Shizuku/`WRITE_SECURE_SETTINGS` when explicitly granted).
2. **Bitmap-only rendering breaks per-element interactivity & live clocks:** A full-card offscreen Bitmap only exposes a single `RemoteViews` click target and cannot tick every second. Supporting clickable badges (like tapping `"ADB ON"` to disable USB Debugging) and live `TextClock` alongside rich I-80 cards demands either **native Jetpack Glance composition** or a **hybrid Glance + Bitmap-slot surface**.

With those realities enforced, **four genuinely distinct end-to-end architectures** clear Steve Jobs' "simplicity is king" bar.

---

### Contender 1: "Curated Bento IR" — On-Device Compiler + Strict Declarative IR + Native Jetpack Glance

**The Bet:** *Apple WidgetKit-grade taste, native per-element interactivity, ironclad security, zero cloud setup, and zero arbitrary code execution.*

```text
  [Prompt + Iteration] ──► BYOK Frontier LLM (Authoring Compiler + Live HTTP Probe)
                                    │ emits ~60-line versioned JSON Recipe
                                    ▼
  ┌────────────────────────── SINGLE ANDROID APK ──────────────────────────┐
  │  Widget Recipe Store (Room SQLite: prompt, approved IR, 48h state log) │
  │  Android Keystore Vault (AI keys + opaque source tokens; never in LLM) │
  │                                                                        │
  │  Per-Source Runtime Engine (WorkManager + Wake + OS Broadcasts):       │
  │   ├─ Class 0: Android Sensors (Battery/VPN/ADB) + Native TextClock     │
  │   ├─ Class A: Declarative Fetchers (HTTP/JSON/XML/RSS + Keep Time)     │
  │   ├─ Safe Rules (CEL / JSONLogic: Fact Rules, diff, Alert Triggers)    │
  │   ├─ Class B: Budget Gate (change-gated cheap LLM + credit failover)   │
  │   └─ Native Jetpack Glance Renderer (curated Bento + Interactive Chips)│
  └────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
   Android Home Screen (Native RemoteViews · TextClock · ScrollLists · Clickable OS Actions)
                                    +
              Android NotificationManager (Deterministic State-Change Alerts)
```

- **How It Works:** The LLM never emits runnable code or raw HTML. It compiles every prompt into a strict, versioned JSON **Widget Recipe** made of five declarative blocks: `sources[]` (each with its own independent cadence, freshness timestamp check, and optional opaque `secretRef`), `rules` (safe non-Turing-complete expressions like CEL for Fact Rules and change-gate keys), `alerts[]` (deterministic edge-triggered predicates firing Android notifications at \$0 AI cost), `narration` *(Class B only)*, and `design` (a small **10-primitive Bento Design System**: `Metric`, `HeaderBadge`, `DividerSection`, `KeyValueRow`, `ActionChip`, `Pill`, `Sparkline`, `ScrollList`, `Clock`, `RotatedText`, `FooterMeta`). Every `ActionChip` binds directly to a safe allowlisted action (`open_settings:developer_options`, `refresh_widget`, `open_url`, or optional privileged toggle).
- **How It Handles UC1–UC6:**
  - *UC1 (USDSEK):* 1-source `http_json` + `Metric` (8sp, bold, `#22c55e`). **\$0 runtime AI.**
  - *UC2 (I-80):* Multi-source rules + `HeaderBadge` + `DividerSection` / `KeyValueRow` + `Pill`. Change-gated cheap LLM.
  - *UC3 (S&P 500):* Daily snapshot → native Glance `LazyColumn` with AI-selected theme tokens. **\$0 runtime AI.**
  - *UC4 (Device + Clocks + ADB):* Native `TextClock`, `RotatedText`, Android `Settings.Global.ADB_ENABLED` / VPN / battery readers, phone-origin `ipwho.is`, and a tappable `ActionChip` launching `ACTION_APPLICATION_DEVELOPMENT_SETTINGS`.
  - *UC5 (Private/Keyed):* `secretRef` injected by native HTTP client from Android Keystore; never leaves the device or enters an LLM prompt.
  - *UC6 (Mashup + Alerts):* Independent per-source schedules + deterministic `alerts[]` firing local Android notifications on transition.
- **Why Steve Loves It:** Every widget looks natively cohesive, interactive chips feel instantaneous, zero WebView RAM spikes, zero code-injection surface, zero cloud setup, and a 2 KB recipe exports cleanly without secrets.
- **Honest Trade-Offs (EM Reality Check):**
  - *Messy-data ceiling:* Bizarre government data quirks (Caltrans postmile `2` instead of `172`, CHP spaced XML attributes, `-9999` snow sentinels) push pure declarative extractors to their limit.
  - *Phone-bound 24/7 gaps:* Android Doze and Samsung Freecess mean 15-minute background ticks can slip overnight when the phone sleeps, causing gaps in 48h rolling state or delayed overnight alerts.

---

### Contender 2: "Pocket Micro-Apps" — On-Device Compiler + Sandboxed QuickJS + Hybrid Glance / Web-Card Projection

**The Bet:** *Harness the two languages frontier LLMs write at superhuman quality — JavaScript and HTML/CSS — while keeping native Glance for interactive strips, clocks, and bulk lists, all in one zero-backend APK.*

```text
  [Prompt + Iteration] ──► BYOK Frontier LLM (Compiler + Live Probe + Self-Test)
                                    │ emits self-contained Widget Micro-Bundle:
                                    │  1. pipeline.js (per-source fetch/parse/Fact Rules/alerts)
                                    │  2. view: Native Glance IR  OR  HTML/CSS Card
                                    ▼
  ┌────────────────────────── SINGLE ANDROID APK ──────────────────────────┐
  │  Host-Controlled Sandbox (QuickJS ~1 MB — replaces Chaquopy & plugins) │
  │   ├─ Capability Bridge: host.fetch(url, secretRef), host.sensor(),     │
  │   │                     host.summarize(), host.notify()                │
  │   ├─ Host enforces Class 0/A/B, per-source cadence, Keystore secrets   │
  │   └─ Room SQLite (48h state_changes + Keep Time snapshots + cooldowns) │
  │                                                                        │
  │  Hybrid Home-Screen Renderer:                                          │
  │   ├─ Rich Bespoke Cards (UC2): Offscreen WebView → Crisp DPI Bitmap    │
  │   └─ Metrics, Lists, Clocks & Interactive Controls (UC1, UC3, UC4, UC6)│
  │      Native Jetpack Glance (LazyColumn, TextClock, clickable Chips)    │
  └────────────────────────────────────────────────────────────────────────┘
```

- **How It Works:** Each widget compiles into a tiny **Micro-Bundle** running inside an embedded **QuickJS** sandbox (~1 MB, eliminating Chaquopy bloat). The script has zero raw network, OS, or secret access—it calls only host-enforced capabilities:
  - `host.sensor(name)` (allowlisted read-only device telemetry: battery, VPN, WiFi, ADB status).
  - `host.fetch(url, { secretRef, keepMinutes })` (URL-allowlisted; native host injects Keystore credentials at the HTTP boundary so neither the JS nor any LLM sees the raw secret).
  - `host.summarize(factsJson, prompt, schema)` (enabled *only* for Class B; host enforces change-gating, `Lumo → Gemini → OpenAI → Anthropic → fallback`, and hard spend caps).
  - `host.notify(key, title, body)` (deduplicated/rate-limited deterministic Android alerts).
- **The Hybrid Rendering Rule:**
  - **Passive rich cards (UC2 I-80):** Rendered live in-app via CSP-locked WebView and rasterized offscreen to a high-DPI `Bitmap` for `RemoteViews`—delivering exact I-80 screenshot beauty on prompt #1—with optional native Glance footer/action bar for tap-to-refresh or tap-to-open-detail.
  - **Live clocks, rotated text, bulk lists & interactive controls (UC1, UC3, UC4, UC6):** Automatically projected to native **Jetpack Glance** (`TextClock`, `LazyColumn` for 500 S&P stocks, and individual clickable `ActionChip` targets like `"ADB ON"` → Developer Options).
- **Why Steve Loves It:** **First-prompt visual magic** plus zero parser ceiling on real-world messy APIs. Residential phone IP sidesteps datacenter blocks (Caltrans `us-east1` timeouts) and naturally reads phone VPN exit IP. Install APK → paste 1 key → burn widgets.
- **Honest Trade-Offs (EM Reality Check):**
  - *Offscreen WebView discipline:* Background rasterization requires a bounded renderer queue, memory/timeout kill-switches, and re-rasterization on resize/theme change.
  - *Still phone-bound:* Shares Contender 1's Doze / Samsung Freecess limitation for uninterrupted 24/7 monitoring and instant overnight storm alerts when the phone is asleep.

---

### Contender 3: "Invisible Edge" — Local-First Android App + Auto-Provisioned Personal Cloud ("Smart Feed, Thin Glass")

**The Bet:** *Honor physical reality without exposing it: run Class 0, Class A, and private/local sources on the phone, while silently offloading 24/7 public Class B monitors and storm alerting to the user's own free serverless edge.*

```text
  [Prompt + Iteration in Android App] ──► BYOK Compiler partitions per-source graph
                                                │
                 ┌──────────────────────────────┴──────────────────────────────┐
                 ▼ (Class 0, Class A, Private/Local)                           ▼ (Class B: 24/7 Public Synthesis)
  ┌──────────────────────────────────────┐                      ┌─────────────────────────────────────────┐
  │       ON-DEVICE RUNTIME (APK)        │                      │     AUTO-PROVISIONED PERSONAL EDGE      │
  │  • TextClock, Battery/VPN/ADB chip   │                      │  (1-click OAuth: Cloudflare Workers+KV  │
  │  • Phone exit IP, USDSEK, S&P 500    │                      │   OR Personal Cloud Run + Firestore)    │
  │  • Keyed private APIs (Keystore)     │                      │  • 24/7 cron + 48h rolling state        │
  │  • $0 LLM, zero cloud exposure       │                      │  • Change-gated cheap LLM + failover    │
  └──────────────────┬───────────────────┘                      │  • Instant push on threshold/status flip│
                     │                                          │  • Universal JSON + card spec endpoint  │
                     │                                          └────────────────────┬────────────────────┘
                     │                                                               │ GET /<feed> (<200ms)
                     └──────────────────────► ┌────────────────────────────┐ ◄───────┘ + Push Wake
                                              │  HYBRID GLANCE + CARD UI   │
                                              │  • Read-time age & stale   │
                                              │  • Native interactive chips│
                                              │  • Local Notification hub  │
                                              └────────────────────────────┘
```

- **How It Works:** The user never chooses "local vs. cloud." The compiler partitions each widget's sources automatically:
  - **Device & Private Lane (Always Local):** UC4 (clocks, battery, VPN, clickable ADB control, phone exit IP), UC5 (keyed private APIs kept inside Android Keystore), and lightweight UC1/UC3 free data run on-device at \$0 runtime AI cost.
  - **24/7 Synthesis Lane (Auto-Deployed Edge):** Public multi-source stateful monitors like UC2 (I-80 Donner Pass) compile into a standalone serverless worker (`poc/i80-donner` pattern) and auto-deploy via API to the user's connected free-tier account (**Cloudflare Workers + KV/D1** or **Google Cloud Run + Firestore**).
  - **Cross-Cadence Mashups (UC6):** The Android widget composes local snapshots (battery, USDSEK) with the edge feed's cached JSON (I-80) seamlessly—each ticking on its own schedule—and receives immediate push notifications even when Samsung Freecess has frozen the phone overnight.
- **Why Steve Loves It:** Zero battery waste polling 12 government APIs from a pocket device, zero missed midnight storm transitions or alerts, strict local privacy for personal tokens and device telemetry, and every Class B monitor remains an open URL usable from desktop/PWA/Home Assistant.
- **Honest Trade-Offs (EM Reality Check):**
  - *One optional Settings connection:* True 24/7 edge offload requires linking a personal Cloudflare/GCP token once in Settings (falling back gracefully to on-device execution if unlinked).
  - *Cloud egress quirks:* Datacenter IPs occasionally hit flaky agency firewalls (mitigated by `Keep Time` carryover).

---

### Contender 4: "Hybrid Thin-Glass Appliance" — Lean Android Client (Local Class 0/Private) + Unified AIBoard Engine

**The Bet:** *Keep the Android client ultra-lean (handling only rendering, OS sensors/intents, and Keystore-bound private fetches) while centralizing compilation, shared bulk caching, 24/7 monitoring, and push delivery in one unified AIBoard Engine.*

```text
  ┌───────────── LEAN ANDROID APPLIANCE (~4k LOC) ─────────────┐
  │  1. Prompt & Preview UI    2. Glance + Card Renderer       │
  │  3. Class 0 Sensors, TextClock, Interactive OS Intents     │
  │  4. Keystore-Only Private Fetches (UC5) + Notification Hub │
  └──────────────┬────────────────────────────────▲────────────┘
                 │ POST /compile, /refine         │ Silent FCM Push
                 ▼                                │ (data + alerts)
  ┌───────────────── AIBOARD ENGINE (Single Service) ──────────┐
  │  (1-click personal Cloud Run / Docker OR managed SaaS)     │
  │  • Agentic Compiler (search, probe, rules, card design)    │
  │  • Shared Free-Data Cache (FX, S&P 500 fetched once)       │
  │  • 24/7 Class B Scheduler + Change-Gated LLM Orchestrator  │
  │  • Universal JSON + Card API (Android, iOS, Web, E-ink)    │
  └────────────────────────────────────────────────────────────┘
```

- **How It Works:** A disciplined revision of pure thin-client thinking: **UC4 and UC5 prove that even a thin Android client must own Class 0 OS APIs and private Keystore calls locally.** Everything else—multi-step compiler reasoning, shared bulk data caching (S&P 500 EOD), 24/7 multi-source polling, 48h rolling state, and push-driven alert delivery—lives in one clean backend Engine. Widgets only wake on silent FCM push when pixels or alert states actually change.
- **Why Steve Loves It:** Near-zero mobile battery drain, instant sync across devices, instant S&P 500 caching, and server-side compiler improvements without Play Store releases—without sacrificing local OS controls or private token security.
- **Honest Trade-Offs (EM Reality Check):**
  - *Not standalone:* Requires either running a personal Cloud Run/Docker instance or trusting a hosted SaaS with prompts and AI keys.
  - *Two codebases to maintain:* Even with a thin client, splitting local Class 0/UC5 execution from cloud Class A/B execution adds protocol surface.

---

### Head-to-Head Comparison Across All Six Use Cases

| Dimension | 1. Curated Bento IR *(On-Device)* | 2. Pocket Micro-Apps *(On-Device JS + Hybrid UI)* | 3. Invisible Edge *(Local + Auto Edge)* | 4. Hybrid Appliance *(Lean APK + Engine)* |
|---|---|---|---|---|
| **Onboarding ("Burn Button" Factor)** | **Best** (APK + 1 AI key) | **Best** (APK + 1 AI key) | Great (APK + AI key; optional 1-click edge) | Good if managed; dev-only if self-hosted |
| **UC1: USDSEK 8pt Bold Green** | Native Glance · **\$0 runtime** | Native Glance · **\$0 runtime** | On-device · **\$0 runtime** | Cached push · **\$0 runtime** |
| **UC2: I-80 Multi-Source Rich Card** | Good, but parser ceiling on messy feeds | **Screenshot beauty**; handles any quirk | **Best overall** (24/7 + screenshot beauty) | **Best overall** (24/7 + zero phone battery) |
| **UC3: S&P 500 Daily Ticker ("Surprise Me")** | **Best** (native `LazyColumn`, curated taste) | Great (native list + AI palette) | Great (on-device daily native list) | **Best** (pre-cached + native list) |
| **UC4: Clocks, Device Telemetry & Clickable ADB** | **Best** (100% native Glance chips + `TextClock`) | **Best** (native Glance projection for UC4) | **Best** (always stays on-device) | Good (requires local Class 0 lane in APK) |
| **UC5: Private / Keyed APIs** | **Best** (Keystore-only, never leaves phone) | **Best** (opaque `secretRef` in host HTTP) | **Best** (auto-pinned to local lane) | Good (must stay in local APK lane) |
| **UC6: Cross-Cadence Mashup + Alerts** | Good (Doze/Freecess can delay alerts) | Good (Doze/Freecess can delay alerts) | **Best** (independent local + 24/7 edge push) | **Best** (instant server-driven push alerts) |
| **Security & Prompt-Injection Isolation** | **Strongest** (no runnable code) | Strong (capability-bridged QuickJS + allowlist) | Strong (local vault + isolated edge workers) | Strong (but AI keys/prompts leave device) |

---

### The Recommended Winning Bet (What Would Actually Impress Steve)

If we were shipping **one** product tomorrow that honors Steve Jobs' obsession with simplicity *and* clears every single test from UC1 through UC6, the winning architecture is a **deliberate convergence of Contender 2 + Contender 1's Native Glance Interactivity, with Contender 3 as a zero-code 24/7 upgrade path**:

#### **"Pocket Micro-Apps" with Native Glance Interactive Projection + Optional One-Click Edge Promotion**

1. **Zero-Backend Day One (Instant Magic):**
   - Ship **one standalone Android APK**. Install → paste one AI key in Settings → type any prompt (UC1–UC6) → iterate on live preview → tap **Add to Home Screen**.
2. **One Universal Artifact Format (Runs Identically on Phone *or* Edge):**
   - Every widget compiles into a portable **Widget Bundle**:
     - `manifest.json` — original prompt, per-source classifications (`CLASS_0_DEVICE` / `CLASS_A_DATA` / `CLASS_B_SYNTHESIS`), independent per-source cadences, allowlisted URLs, opaque `secretRefs`, read-time `stale_minutes`, and deterministic `alerts[]` notification rules.
     - `pipeline.js` — tiny pure JavaScript (runs in **QuickJS** on Android *and* unmodified in **Cloudflare Workers / Node** in the cloud) owning messy source parsing, timestamp validation, `Keep Time` carryover, deterministic Fact Rules, 48h `state_changes` diffing, and change-gate hashing. Calls *only* capability-gated host functions (`host.sensor`, `host.fetch`, `host.llm`, `host.notify`).
     - `view` — smart dual projection:
       - **Interactive Controls, Live Clocks, Metrics, Rotated Labels & Bulk Lists (UC1, UC3, UC4, UC6):** Rendered via **native Jetpack Glance** (`TextClock`, rotated column views, 500-row scrollable `LazyColumn`, and individually clickable `ActionChip`s—so tapping `"ADB ON"` fires `ACTION_APPLICATION_DEVELOPMENT_SETTINGS` directly, or an opt-in direct toggle where permissions allow).
       - **Rich Narrative / Multi-Section Cards (UC2 I-80):** Constrained HTML/CSS template rendered live in-app and rasterized offscreen to a crisp high-DPI `Bitmap` inside a Glance shell (preserving native tap-to-refresh / tap-to-open action buttons around the card).
3. **Host-Enforced Budget, Secret & Alert Governor (Non-Negotiable):**
   - **Class 0 & Class A sources have `host.llm()` structurally disabled at runtime**—impossible for USDSEK, S&P 500, clocks, or battery updates to burn a single AI credit.
   - **Opaque Secret Injection:** Non-AI API keys (UC5) live in Android Keystore and are referenced only by handle (`secretRef`); the native HTTP layer injects the header at request time, so neither the LLM nor exported bundles ever see raw secrets, and widgets with `secretRef` or `CLASS_0_DEVICE` sources are **never** eligible for public cloud export.
   - **Deterministic Notifications (UC6):** Transition/threshold rules (`status != prevStatus`, `usdsek < 10.50`) evaluate natively on every source tick with cooldown/dedup—firing instant Android notifications at **\$0 LLM cost**.
   - **Class B Rationing:** Change-gated cheap-model defaults, configurable failover across `OpenAI-Compatible` and `Anthropic` keys (`IncludedCredits` before `Metered`), hard daily/monthly spend caps, and deterministic `plainText` fallback.
4. **Seamless "Always-On Cloud" Toggle (Contender 3 Promotion):**
   - For public Class B monitors where Samsung Freecess must never delay a midnight blizzard alert, Settings offers one optional toggle: **Connect Cloudflare / Cloud Run**. Because `pipeline.js` shares the exact same `host.fetch` / `host.llm` / `host.state` contract, public Class B sources promote seamlessly to 24/7 edge execution + push alerts while Class 0/UC5 sources stay strictly on the phone—**zero recompilation, zero user plumbing**.

---

### What to Salvage vs. What to Retire from the Existing Repos

| Repo | **Keep / Salvage** | **Retire / Burn** |
|---|---|---|
| **`signalboard`** | Android home-screen lifecycle know-how (`AppWidgetManager` sizing/rebind, rotated column geometry, boot recovery, Samsung Freecess wake patterns, native `TextClock` delegation, on-device system sensors for battery/VPN/ADB, tap-to-refresh cooldowns, and Android Keystore upgrade path for secrets). | The 18-module / 384-file bureaucracy, Chaquopy Python runtime, `SHELL` plugins, 10 rigid XML `RemoteViews` grids, manual JSON-tree Source Wizard, and manual Shape/Slot/Style Studio UI. |
| **`status-feeds`** | Deterministic Fact Rules vs. LLM narration boundary, read-time `age_minutes`/`stale`, `Keep Time` carryover, rolling 48h `state_changes`, separate `outlook`, change-gated cheap-LLM rationing, two-wire-format BYOK failover (`OpenAI-Compatible` + `Anthropic`), and the universal JSON output contract. | Hand-authored per-feed repos/YAML files, manual GCP/Cloud Scheduler CLI plumbing for end users, and forcing users to wire third-party apps like KWGT to see a widget. |

---

## Design Recommendations by Model: Anthropic Claude (Fable 5.2)

*Written December 28, 2026, after the Step 1 gap audit. Judged against UC1–UC11 and the Scope Decisions in Section 2: operator first, phone only first, the cloud door left open, source credentials later.*

### The Recommendation in One Paragraph

Build **"Feeds & Glass"**. A widget is saved data with three parts. **Feeds** turn sources into typed, timestamped facts, each feed on its own cadence. **Glass** draws those facts with native Android views. A **slip** lists everything the widget may touch; the user approves it once and the app enforces it from then on. A frontier model works only when a widget is authored or repaired. At run time the phone fetches, runs small pure functions, compares and draws, and it calls a cheap model only when a Class B input has changed. That is the Two-Fold Query of Section 2 made concrete: authoring fixes the fetch and the model step, and the schedule repeats only the fetch. What gets frozen at authoring is a contract (the facts), not a program. That one choice is why repair (UC7), rehearsal (UC8), privacy marks (UC9) and a later move to the cloud come out of the design instead of being added to it.

### What I Checked in the Repos, and What It Changes

| Finding | Consequence |
|---|---|
| The I-80 POC is 2,683 lines of source, not ~500: 1,048 in eight source parsers, 635 in rules, history and outlook, 195 in the prompt and validator. It has 885 lines of tests over 14 saved payloads, and it took an afternoon with the Operator in the loop. | A UC2-class widget is a tested program. Authoring one is an agent's job with tools and checks, not a single model reply. |
| Seven of its eight parsers are already pure functions of text (`parseChp(text)`, `parseSigns(text, { now })`). Only `x.js` fetches. | Generated code does not need network access. The POC already has the shape recommended below. |
| One poll of its 12 sources is about 450 KB (the saved 2026-12-28 payloads; the NWS gridpoints alone are 193 KB), and it polls all 12 on every tick. At its day and night cadence that is about 75 ticks a day, about 1 GB a month before compression. | Fine in a data center, wrong on a phone. Per-source cadence and conditional requests are required there, and this is the honest case for the later cloud lane. |
| The POC's model never sees a source. It gets about 5.6k tokens of reduced facts, returns five strings, and `problemWith` checks them against the direction facts. | "Facts in, text out, validator after" is the seam that makes a cheap model safe. |
| Freshness is computed in `view()` at the moment someone GETs the feed. | A home screen has no such moment. The launcher shows the last RemoteViews for as long as the process stays frozen, so a painted "Age: 17m" turns into a lie. The glass has to tell time by itself. |
| Signalboard has one tap target per widget today (refresh on `widget_root`); per-element control is a draft spec. That spec's rule, "snapshots are observations, never intentions" (observe, write, settle, read back), and its Availability answer with a reason both carry over. It also records that USB debugging is writable only with `WRITE_SECURE_SETTINGS` (one `adb` grant) and that an app cannot toggle Wi-Fi, Bluetooth or hotspot. | UC4's toggle is real for an operator on day 1. The radios are honest-no cases (UC11). |
| Signalboard is 210 tracked Kotlin files, about 30.5k lines (the 384 on disk include IDE `bin/` copies). Its `app` module is about 5.9k lines, and about 4.7k of those are the Studio screens that natural language replaces. | The parts worth keeping are small: the widget provider's lifecycle handling, the rotated-strip geometry, the clock slot, the cooldown and the circuit breaker. |

### Where This Differs from the Section Above

I agree with the Gemini section on the core: compile once and run cheap, cloud-only is out, taps must be native and per element, the host enforces the budget, and most of its salvage list stands. Five differences:

- **Generated code does no I/O.** Above, `pipeline.js` calls `host.fetch`. Here the manifest declares what to fetch and the host fetches it; generated code is a pure function from bytes to facts. A URL or a secret is then never within reach of generated code, saved samples replay exactly, and the same function can run somewhere else later.
- **The rich card is native too.** Above, UC2 is HTML rasterized to a bitmap. A bitmap has one tap target, gives TalkBack one description to read, ignores font scaling, freezes its age line, and needs a WebView rendering in the background, the kind of work Freecess freezes. Both I-80 cards are a header, a badge, a headline, labeled sections, aligned rows, pills and a footer. Native views draw all of that.
- **RemoteViews first, Glance optional.** As far as I know Glance has neither `TextClock` nor rotation. Both need RemoteViews interop, and Signalboard already does both in XML. *Verify against the current Glance release.*
- **Authoring is the injection surface.** The compiler reads untrusted pages while it holds tools. The defense is the slip, which is enforced by the host and cannot be talked past.
- **Push needs a sender.** A "push wake" from a personal cloud needs an FCM project or a relay. With phone-first decided, the later lane should start as pull: the phone GETs one small facts document.

---

### Contender 1: "Feeds & Glass" — A Facts Contract, Recipes First, Native Glass *(recommended)*

**The Bet:** *Freeze a contract, not a program. If every pixel, alert and sentence depends only on typed facts, everything upstream can be repaired and everything downstream can be rehearsed.*

```text
  AUTHORING and REPAIR                       (best model the user has, their key)
  prompt ──► compile agent ── tools: probe · run · render · device · ask
                  │   gate: data fresh? samples pass? fits? alerts rehearse?
                  ▼
  ┌───────────────── WIDGET  (saved data, never an APK change) ────────────────┐
  │ FEEDS   sources + cadence (the host fetches) ─► selectors or pure reducer  │
  │         ─► FACTS: typed · as_of · source · privacy mark · bounded history  │
  │ RULES   Fact Rules · alerts · change gate · cadence rules (all over facts) │
  │ MODEL   gated: facts ─► text · prose ─► model-read facts · check after     │
  │ GLASS   view tree of about a dozen primitives, bound to facts              │
  │ SLIP    hosts · device readings · permissions · actions · what a model sees│
  │ PROOF   saved samples · checks · rehearsal states · earlier versions       │
  └────────────────────────────────────────────────────────────────────────────┘
                  ▼
  RUNTIME on the phone          (no model call unless a Class B input changed)
  per-feed scheduler ─► fetch ─► reduce ─► facts store ─► rules ─► notification
                                                └──────► RemoteViews on the home screen
```

- **How It Works:**
  - **Facts are the seam.** Each feed produces a small typed document in the shape status-feeds already publishes (a status word, values, `state_changes`, `outlook`, per-source `ok` and `as_of`). Every fact carries the data's own time, its source, how it was decided (by a rule or read by a model) and a privacy mark: public, device or personal. Glass, alerts, the change gate, narration, history, the evidence view and rehearsal read facts and nothing else. Fetching and parsing sit before the seam and can be replaced without touching anything after it. A feed is also the unit of cadence, health, budget and, later, placement.
  - **Recipe first, reducer when needed.** Most sources need only a declared fetch and selectors (a JSON path, an XML or HTML query, a CSV column) plus small expressions. When a source defeats selectors, as CHP's log does, the compiler writes a *reducer*: a pure function `(bytes, params, now, previous state) → facts`, run in a sandbox with no network, no clock and no storage. Chained fetches (NWS lists its latest forecast discussion, then serves it) are declared in the manifest and limited to approved hosts. The candidate sandbox is Jetpack's `androidx.javascriptengine`, an isolated process with no network by design, with QuickJS as the fallback. *Verify in the first build, including from a background wake.*
  - **A frozen, gated model step, in two uses.** This is where the second half of the Two-Fold Query lives. *Narration* takes facts in and returns text. *Reading* takes a prose source in (a forecast discussion, a posted notice) and returns facts marked **model-read**. In both uses the prompt and output shape are fixed at authoring, the step runs only when its input has changed, and the answer is stored against that input, so the same input never costs a second call or yields a different sentence. Both are checked after the call. Model-read facts have three limits: the evidence view shows them as read by a model; no hard fact (one decided by Fact Rules) and no safety alert may depend on one; any other alert that does says so in its notification. The reading step has no tools and a fixed output shape, so text planted in a source can at worst produce a wrong soft fact. For I-80 that means a model may sum up what the forecasters expect, and it never decides OPEN or CLOSED.
  - **Glass that tells its own time.** The view tree maps to nested RemoteViews: text, value, badge, pill, row, column, divider, list, clock, age, rotated strip, tappable chip, image. Clocks are `TextClock`. Age is the data's absolute time, plus a native `Chronometer` where a running age is wanted, and one scheduled wake flips the widget to its stale look when the stale limit passes. If the process never runs again, the home screen still tells the truth. Sparklines and charts are drawn in-process to a small bitmap, and fetched images use the same image primitive. The in-app preview applies the very RemoteViews the launcher will receive, so preview and home screen cannot disagree. Android fixes widget providers in the manifest, so the app ships a few shells (strip, tile, card, column) and binds a saved widget to one when it is pinned.
  - **A compile agent with a gate.** The agent has five tools: probe a URL (the host fetches it and saves the sample), run a recipe or reducer on a sample, render glass at a size and get back the picture and its measurements, read a device capability, and ask the user. **Add to Home Screen** lights up only when a deterministic *gate* passes: every source answered with a fresh data time, reducers reproduce their saved samples, the glass fits at its smallest and largest size, every alert fires in at least one rehearsal state and stays silent in another, and feeds without a model step have no path to a model. A gate that cannot pass is the honest no (UC11), with its reason. Source discovery uses the provider's own web search where the key offers one; otherwise the model's knowledge, shipped source guides and live probing, because the two wire formats carry no search. Authoring and repair spend against their own budget, separate from the runtime budget. A UC2-class compile runs for minutes, so it is a resumable job with visible progress.
  - **Propose, then redirect.** The agent follows Section 2's authoring flow. Its first answer is the preview plus the plan in plain words, which is the slip seen early. A source the user names is probed first and kept if it passes the gate; if it fails, the reason is the gate's own. The ask tool is used only when the answer changes cost, privacy or meaning. For the model step, the user says what matters and the agent writes the fixed prompt and its validator.
  - **The slip.** One screen at Add time, in plain words: which hosts the widget reads, which device readings and permissions it uses, what it can open or change, and what a model will be sent. The host enforces it from then on, and a refinement or repair that widens it needs a new approval. Nothing a web page says to the compiler can add a host, an action or a recipient without showing up there. The slip is also where outside actions and imported widgets would be approved if they ever come into scope.
  - **A closed menu of retrieval methods.** This is Section 2's menu: web fetch, device reading and image fetch on day 1, keyed fetch and another feed's facts later. Each method has its own gate checks, its own slip line and its own privacy class, which is why the menu stays short. Device readings (battery, network, VPN, ADB state, location, next alarm, calendar, steps) are provided by the host. The compiler selects them and never writes them, so Class 0 involves no generated code at all. Signalboard's `PYTHON` and `SHELL` do not return as methods: they were processing, and the reducer has that job. A request that needs a method the app lacks ends at the gate as an honest no.
- **How It Handles UC1–UC11:**
  - *UC1 (USDSEK):* One recipe and one value primitive (8sp, bold, green). No reducer, and no model after authoring.
  - *UC2 (I-80):* Reducers for the awkward sources, Fact Rules for the status word, change-gated narration with a validator, a native card. It runs on the phone with per-source cadence. Data use is the open risk (see the trade-offs).
  - *UC3 (S&P 500):* One daily bulk fetch into a native collection list. The model picks design tokens within contrast limits. If no lawful free keyless source exists, UC11 applies.
  - *UC4 (Device + clocks + ADB):* `TextClock`, the rotated strip, device feeds, the exit IP fetched from the phone, and an ADB chip that opens Developer options, or toggles with read-back once the `adb` grant exists.
  - *UC5 (Keyed sources, later):* The slip already binds a secret to the one host it may be sent to, and a reducer never sees a request header. The vault that holds AI keys on day 1 holds source keys later. The added work is the authoring flow, not the storage.
  - *UC6 (Mashup + alerts):* Three feeds on three cadences behind one glass. Alerts are predicates on fact transitions, evaluated by the host on each feed tick, with a cooldown. "Every 15 minutes during storms" is a cadence rule over facts. An alerting feed that goes stale sends one notification saying it can no longer see.
  - *UC7 (Repair):* Each source carries checks: shape, the data's own timestamp, ranges. Health is ok, carried (Keep Time), failing or drifted. Repair re-runs the agent for one feed. The result must reproduce the old samples wherever the format is unchanged and must emit the same facts schema, so glass and alerts are untouched. The user sees the facts before and after, approves, and can roll back.
  - *UC8 (Rehearsal + evidence):* Rehearsal swaps in a fact set: a saved day (the December 28 blizzard payloads) or a state built from the schema's own values (`CLOSED`, `CHAINS`). Alerts dry-run as labeled test notifications. Tapping the footer opens the evidence: each fact, its source, its time, the rule that decided, and a link to the official page.
  - *UC9 (Personal context):* Device feeds carry the personal mark. Location can fill a source URL, rounded to a setting. The model step and any later cloud placement accept only public inputs unless the slip says otherwise. At authoring the model sees the shape of personal data, never its values.
  - *UC10 (Charts + images):* A bounded history ring per numeric fact (retention is a setting), sparklines drawn without a model, images cached and downscaled. An image with no data time is labeled "fetched", not "as of".
  - *UC11 (Honest no):* The gate. The outcomes are built, built with a named substitution, needs something (a permission, the `adb` grant, a key in a later release), or cannot, with the nearest thing offered.
- **Why Steve Loves It:** One prompt, one preview, one approval screen, one button. Every widget looks like it came from the same hand, keeps time without the app, and answers "why does it say that?" with a tap.
- **Honest Trade-Offs (EM Reality Check):**
  - *The native ceiling.* RemoteViews offers the system font families and no arbitrary CSS. Taste has to come from disciplined tokens: a type scale, spacing, color roles. When a look needs something new, the fix is a new primitive, not an HTML door.
  - *An agent writing UC2-class reducers unattended is unproven.* The POC had a person in the loop. Samples and the gate catch wrong output; they do not make the agent succeed.
  - *Phone data and battery for 12-source feeds.* About 450 KB per naive poll is a measured starting point, not a guess. Per-source cadence and conditional requests have to bring it down.
  - *Doze-bounded alerts.* On the phone alone, an overnight alert can be late by whatever the OS allows an idle app. The widget shows when it last checked. The cloud lane is the cure.
  - *Two authoring tiers.* The compiler must choose between recipe and reducer. A wrong choice costs authoring time, not correctness.

---

### Contender 2: "Pocket Programs" — Sandboxed Program + Web Card *(the section above's pick, re-scored)*

**The Bet:** *Models write JavaScript and HTML best, so let every widget be a small program with a web-drawn card.*

- **What Holds Up:** Real code for messy sources, native Glance for clocks, lists and chips, zero backend. UC10 is its strength: HTML draws a chart or lays out an image with no extra machinery.
- **What UC7–UC11 Expose:** There is no contract between the program and its card. A repaired program has no definition of "the same widget as before", so repair means regenerating and comparing by eye. Rehearsal needs a place to inject states, and there is none. Two render paths (Glance and WebView-to-bitmap) double the ways preview and home screen can disagree, and the rich card inherits the bitmap problems listed earlier.
- **Verdict:** Give it a facts contract and take I/O out of the program, and it becomes Contender 1 with a web card. The web card is the part I would leave behind.

---

### Contender 3: "Standing Agent" — No Compile Step

**The Bet:** *Models are cheap and capable enough that the prompt is the widget. On every refresh an agent with a fetch tool answers it again and fills a fixed card.*

- **What Holds Up:** No authoring wait, the smallest app, and it shrugs off source drift because it re-reads the world each time. This is how scheduled tasks in consumer assistants work.
- **Where It Breaks:** Class A cannot cost \$0 unless the agent caches its plan, which is compiling without the tests. A model decides OPEN or CLOSED on every tick, and alerts fire on its judgment (Goal 4). Web text and personal data pass through a model on every refresh. Five hundred rows go through a model daily. The comparable product in status-feeds' `decisions.md` checks once an hour at most and has no fixed rules for facts.
- **Verdict:** The right engine for authoring and repair, the wrong one for run time.

---

### Contender 4: "Hosted Feeds, Thin Glass" — status-feeds as the Engine

**The Bet:** *The handoff note's own answer: every data question becomes a small feed in the cloud, and the phone app only draws, plus the device readings a cloud cannot have.*

- **What Holds Up:** It is the proven POC. Always on, no phone data spent on 12 sources, 48h history without gaps, and feeds any other screen can read.
- **Where It Breaks:** It contradicts "phone only first", and it needs a deploy path the brief says users must never touch. UC4 and UC9 still need every on-device piece, so the phone app is not thin after all.
- **Verdict:** Not the product, but the destination of the later lane. Contender 1's feed deliberately has the shape of a status-feeds Feed, so moving one is a change of placement.

---

### Head-to-Head Across UC1–UC11 and the Scope Decisions

| Dimension | 1. Feeds & Glass | 2. Pocket Programs | 3. Standing Agent | 4. Hosted Feeds, Thin Glass |
|---|---|---|---|---|
| **Fits the Scope Decisions** | **Yes**: phone only, feeds movable later | Yes: phone only | Phone only, but pays a model on every tick | **No**: needs a backend on day 1 |
| **UC1: Single value** | Recipe · **\$0 runtime** | Program · **\$0 runtime** | A model call per refresh, or a cached plan | \$0, through a service the phone does not need |
| **UC2: I-80 card** | Reducers + Fact Rules, native card; phone data is the risk | Same logic; the card is a picture | A model decides OPEN or CLOSED each tick | **Best fit**: this is the POC |
| **UC3: 500 rows** | Native list, token palette | Native list | 500 rows through a model daily | Fine |
| **UC4: Clocks, device, ADB** | **Native throughout** | Native, by a second render path | Needs native glass regardless | Must stay on the phone anyway |
| **UC5: Keyed sources (later)** | Secret bound to one host on the slip | `secretRef` in the bridge | Secrets beside an agent with tools | Must stay on the phone anyway |
| **UC6: Mashup + alerts** | Per-feed cadence, \$0 predicates, Doze-bounded | Same | Alerts on a model's judgment | **Best alerts** |
| **UC7: Repair** | **Strong**: the facts schema defines "same widget" | Regenerate and compare by eye | Adapts silently; drift and repair look alike | Strong, server-side |
| **UC8: Rehearsal + evidence** | **Built in**: swap the fact set | Needs a facts seam first | No fixed rules to rehearse | Sample replay exists in the POC |
| **UC9: Personal context** | Device feeds with privacy marks | Bridge sensors; marks to add | Personal data through a model each tick | Device data cannot live on a server |
| **UC10: Charts + images** | History ring, drawn regions | **Easiest**: HTML draws anything | A glass question, not an agent one | Needs the phone pipeline too |
| **UC11: Honest no** | **Structural**: the gate | Possible with a gate | Agents improvise before they refuse | Structural |
| **Build and upkeep** | One renderer, one sandbox, one agent loop | Two renderers, a sandbox with an I/O bridge | Smallest app, largest bill | Two codebases |

---

### The Recommended Bet, and the First Three Proofs

Build Contender 1, and take from the others what each got right. From Pocket Programs: real code where selectors run out. From the Standing Agent: the agent itself, kept to authoring and repair. From Hosted Feeds: the feed shape, so that a later move to the cloud is a change of placement.

That last point is how the door stays open. A feed is a manifest, pure reducers and one small state document. A generic runner in the Operator's cloud (the POC's skeleton without its feed-specific code) can run any public feed unchanged and serve its facts at an address. The phone then makes one small GET in place of twelve fetches, and the glass does not change. No push service is needed to start.

Three proofs, in this order, each small enough to throw away:

1. **Glass, with no AI.** Hand-write three widgets as data: the UC4 strip (clock with seconds, rotated day, battery, VPN, exit IP, ADB chip), the UC1 value and a 500-row list. *It passes when* preview and launcher match, each chip taps separately, the age stays true with the process frozen, and 500 rows scroll. If one RemoteViews update cannot carry 500 rows, the list uses the lazy adapter service.
2. **Compile, recipes only.** The agent, the gate and the slip for UC1, UC3, UC4, UC9 (weather where I am) and UC10 (a sparkline), with UC11 refusals. *It passes when* those widgets make zero model calls at run time by construction, and "all S&P 500 quotes, free, no key" gets a true answer.
3. **I-80, the hard one.** Give the agent the UC2 prompt and the saved December 28 payloads. The POC's facts for that day are the answer key, and its tests already exist. Then run the result on the phone through a storm week with per-source cadence. *Measure* data per day, battery, overnight alert delay, and what authoring cost in time and tokens. This is the phone-only proof the Operator asked for. If the phone cannot carry it, the cloud lane moves up. If the agent cannot reach the answer key unaided, I-80 ships as a hand-finished built-in feed and the agent keeps to recipes, which is the handoff note's own advice: let two or three real feeds show what repeats.

Size target: one Android app module and one plain-Kotlin core that tests on the JVM. Keep Signalboard's one-way flow as a habit (sources, then facts, then glass, with actions at the side). Drop the 18 modules and the build-time tripwires.

---

### Salvage, in Addition to the Table Above

| Repo | **Also Keep** | **Also Retire** |
|---|---|---|
| **`signalboard`** | The rotated-strip geometry (XML rotation plus swapped cell bounds). The control sequence and Availability-with-reason from the control-buttons spec. The cooldown and circuit breaker. The preview-equals-render invariant. Real assets in tests, which becomes samples inside every widget. The eight source guides, as hints for the compiler. The platform fake for JVM tests. Boot, restore and widget-ID migration handling. | `slot0`–`slot9` and prefix mapping. Class-count caps. Plaintext header secrets. |
| **`status-feeds`** | The saved payloads and tests, as the acceptance suite for proof 3. The glossary's vocabulary (Feed, Source, Fact Rules, Keep Time, Stale Limit, State Change, Outlook, Plain Text). The `problemWith` validator pattern. C-006, open sources only. "No fixed numbers of our own": every time, count and limit is a setting with a default. Per-source `ok` and `as_of`. `POC_STOP_AFTER`, as an end date a widget can carry. The lesson that switching providers must bypass the previous provider's cooldown. | Polling every source on every tick. Staleness worked out only at read time. |

---

## Design Recommendations by Model: OpenAI GPT-6 (Codex)

**I recommend B. Store observations once on the phone and let each saved query decide what they mean.** The green USDSEK number, the 10.50 alert and the 30-day sparkline can all use one USD response. Signalboard's `SubscriptionManager` already lets widgets share readings. Its `fx_rates.py` fetches three currency bases even for a widget that needs just one. Share the smallest useful read that each query independently has permission to make.

**A new event and a new model input are different things.** Pin one query twice and observe `OPEN → CHAINS → OPEN → CHAINS`. The Operator should get **two alerts**, one per crossing, at zero AI cost. An optional summary that sees only the status word has just two distinct inputs across all four readings and both pins. A summary that also sees 48 hours of history has a reason to change again.

### Three tests from the I-80 prototype

The scope audit found no need to add to UC1–UC11. I replayed the December 28 samples offline in `status-feeds/poc/i80-donner` with simulated failures and a mock model, then tested the validator with reversed directions. These are acceptance tests for UC2, UC6 and UC8.

| Experiment | Observed result | Design consequence |
|---|---|---|
| Fail one NWS alerts read, then restore the identical response. | `src/index.js` passed an empty list to `src/history.js`. Two warnings “ended” and both were “issued” again. | Distinguish a successful empty list from an unavailable source. Keep the verified baseline across the gap. No weather transitions occurred. |
| Halve only the gridpoint snowfall values. | The four-day total fell from 72.4 to 36.1 inches. The cached sentence still said 72.4. Neither change key covered the total. | Derive the cache key from the actual model input. Withdraw incompatible text immediately, even during cooldown. |
| Supply eastbound CLOSED and westbound OPEN, then reverse them in the prose. | `problemWith` in `src/prompt.js` accepted the reversal. | Code binds direction, status and quantities together. For safety claims the model may rank verified statements by ID. The app renders the words. |

### Three phone-first designs

All three use the same two surfaces. Settings holds BYOK provider order and budgets. The Board tests a named source first, shows the live preview and proposes a plan. *“I'll check signs every 15 minutes during storms and weather hourly. Only a changed forecast goes to a model.”* The user can redirect it in plain words. Explain failed probes and let the user choose substitutions. Ask only about cost, privacy or meaning. **Add to Home Screen** freezes the plan.

The phone controls every read, permission, action, notification and model call. Even during discovery and repair, untrusted content cannot grant a tool, add a destination or authorize a chained request. The designs differ in what the phone saves and executes.

**A. A program per query.** The model writes a sandboxed function that turns supplied responses and prior state into the next snapshot, alongside a native layout and alert rules. The host owns I/O and enforces time and memory limits. This is the shortest route to custom Donner logic. Each program rolls back independently. Proving which inputs influence the result is hard, and separate programs can interpret the same sign differently.

**B. Saved queries over shared observations.** The model selects bounded operations for parsing, filtering, conversion, grouping, joins, comparisons and time windows. The phone validates the plan, stores observations locally and recomputes only dependent results. Each view, alert and optional model step declares its inputs. The app runs no generated code or raw model-written SQL. The risk is building a programming language one odd source at a time.

**C. An event log with replay.** The model defines how each observation, failure or expiry changes the widget. The phone appends events to a bounded local log and advances affected cards from saved snapshots. It can replay yesterday under a proposed repair with external effects disabled. This gives the strongest historical evidence. Ordering late events, deleting personal history and migrating old records cost the most to maintain.

### Trade-offs across the approved scope

| Test | A · Program per query | B · Saved queries | C · Event log |
|---|---|---|---|
| UC1 · Green, bold 8sp USDSEK | Tiny function, excess machinery | One field and style | Latest event, excess storage |
| UC2 · Donner | Easiest custom parsing | Explicit authority by direction, hardest parser test | Best timeline, harder to combine late sources |
| UC3 · 500 quotes | Replace daily snapshot | One bulk read, paged native list | Batch daily changes, compact old rows |
| UC4 · Clock, VPN, IP, ADB | Native shell around program | Native clocks and actions bind directly | Same shell, keep clock ticks out of log |
| UC5 · Private sources, later | Isolate each program | Partition reads by grant and account | Also purge events and snapshots |
| UC6 · Mixed cadences, alerts | Per-program state, repeated work | One due read, independent predicates | Natural crossings, must suppress replay alerts |
| UC7 · Repair | Replace one program | Test a replacement against every dependent query | Replay both versions, migrate state |
| UC8 · Evidence | Requires explicit trace output | Trace each field to its source and rule | Reconstruct any retained sequence |
| UC9 · Personal context | Simple per-query isolation | Enforce consent through joins | Retention is the main privacy cost |
| UC10 · History and images | Separate history per program | Bounded series and shared image cache | History built in, keep image bytes outside log |
| UC11 · Honest no | Hardest to verify all branches | Reject unsupported plans before pinning | Must also test invalid transitions |
| Later, opt-in public cloud | Move the sandbox and program | Swap public reads for one facts GET | Reconcile local and remote event order |

### How B works on the phone

Ship one sideloaded app with a Kotlin query engine testable off-device. Keep privileged controls optional so a later store build can use the same plans with settings links. New queries use the installed operations. New retrieval methods or device readings need a release.

**Schedule readings, track alerts by saved query and render each pin at its own size.** Day one covers read-only web requests with approved chains, device readings and still images. Combine due requests only when parameters, network context and grants match. A VPN change invalidates the cached exit IP. A battery event redraws the strip without polling FX. Respect tap-to-refresh cooldowns, batch background work and resume from saved state after reboot. Doze and Freecess can delay detection, so notify immediately on observation and show the last check.

**Keep three times.** In the sample the signs last changed on December 27, carried a December 28 observation time of 13:55 PT and were checked at 13:57. Keep Time preserves evidence during outages without extending freshness. Current signs can establish OPEN, conflicting closure evidence gives CHECK and absent evidence gives UNKNOWN. Recompute freshness on every read. Store each transition, its supporting observations and any pending alert together. Deduplicate by rule and crossing across restarts and pins.

**Pay once per distinct input.** Class 0, Class A and alert predicates have no runtime model access. For Class B, freeze the prompt, output shape and check. Key the stored answer by that step version, privacy grant and exact normalized input. Omit poll times, styling and unrelated facts from both request and key. Reuse checked answers when inputs recur. A late answer can appear only if its input still matches and is fresh.

Atomically reserve the estimated maximum cost once per input against daily and monthly caps before dispatch. Prefer included credits, then permitted metered providers, using OpenAI-compatible or Anthropic requests. Fail over on a known uncharged refusal. On uncertain billing, invalid output, lost connectivity or exhausted budget, show deterministic text. A scheduled poll never retries a possibly paid call.

**Enforce consent throughout.** Use synthetic personal examples for authoring and repair. Explain device permissions as needed. Sending even rounded location to a weather host needs separate approval. Derived facts inherit restrictions. No personal value reaches a model without per-widget consent. Secrets never do. Decline keyed reads until the vault ships, then inject Keystore-protected credentials only at the approved destination. A later move to the Operator's cloud requires per-widget opt-in. Device data, controls, private joins and phone-origin IP stay local.

**Preview the same `RemoteViews` sent to the launcher.** On the slate 4×2 card pair **OPEN · Dec 28, 13:55 PT** with a visible freshness deadline, so even a frozen card reads as a dated observation. Give Now, Past 48h and Expected one line each. On the 4×3 align snow and gusts beside labeled risk pills for each day. Drop secondary prose before direction, time or warning. Tap through to source, time, deciding rule and writer.

Keep four native `TextClock` faces, Signalboard's swapped bounds for the 270° strip and distinct tap targets. ADB opens Developer Options by default. Verify privileges before a direct change and read back the result. Give the daily stock list a model-chosen type scale and palette with checked contrast. Draw sparklines with gaps for missing observations and downscale webcam frames labeled by capture time or, if unknown, fetch time.

### What would change my recommendation

Test B's hardest assumption first. Give the authoring model the Donner prompt, saved payloads and bounded operations. Hold back the answers. Require it to handle CHP XML, truck-only signs, conflicting closures and the three tests above without special I-80 operations. If the operation list keeps growing, use A's isolated functions for extraction and keep B's rules and display. Choose C if bounded evidence cannot explain past decisions.

Use the same tests for one-tap repair when deterministic shape or timestamp checks flag drift on the card. Charge the authoring budget, replay saved and fresh samples, rehearse CLOSED and recovery without sending alerts, show the differences and require approval before switching. Keep rollback and require fresh consent for broader access. If verification fails, explain why and offer a working alternative, such as a verified subset when a free keyless 500-stock feed is unavailable.

Before building any backend, pin both Donner cards and the mixed strip on the Operator's phone. Count duplicate reads, model calls and alerts. Measure daily bytes, battery use and overnight detection delay. A second pin of the same query should add **zero** network calls, model calls or notifications.

---

## Design Recommendations by Model: Proton Lumo

*Written December 29, 2026, after reading Sections 1–3, the three recommendation sections above, and the three repositories. Judged against UC1–UC11 and the Scope Decisions.*

### Step 1 — Gap audit: nothing new to add

I looked for omissions and found none that survive the Scope Decisions. Weighed and set aside: sharing or importing widgets between people, and actions on systems outside the phone (both excluded); accounts, sync and a widget store (one Operator, sideloaded, revisit when the vault and sharing exist). Two small things belong in the design without a use case of their own, and I carry both into the gate below: **legibility under the launcher's font scale and TalkBack**, and **backup of one widget's whole definition as a single file containing no secrets**, so replacing the phone is not a rebuild.

### Where the three sections leave a real choice

Agreement is easy to summarise and I will not re-argue it: phone only; native views, not a bitmap; a facts seam; no I/O inside generated code; the host enforces consent and budget; taps are native and per element; the cloud lane is a change of placement rather than a product.

Three genuine disagreements remain:

| Question | Gemini | Anthropic | OpenAI | Lumo |
|---|---|---|---|---|
| What the model produces at authoring | JavaScript and HTML bundle | recipes, pure reducers when selectors fail | bounded query operations, no code and no SQL | a **dossier**: recipes first, then a pure reducer, both kept with a test corpus |
| Where data lives | per widget, inside the artifact | per feed facts | shared observations | shared **observations**, with per-feed **facts** derived from them |
| Who writes safety-critical words | model prose, validated after | model prose, `problemWith` after | model ranks verified statements by ID, the app renders the words | **three tiers**: choose, write, read — and only rules or "choose" may gate |

My own bet, in one sentence: **a widget is a subscriber to a feed, a feed is a dossier that carries its own tests, and time is an argument to every pure part — so preview, home screen, rehearsal, repair and the later move to a cloud are the same evaluation called with different arguments.**

### Contender 1: "Dossier & Wire" — a subscription to a tested feed *(recommended)*

**The Bet:** *The durable thing is not the prompt, the program or the recipe. It is the dossier: the request, the slip, the reads, the reducers, the fact schema, the rules, the frozen model step, the glass, and the tests that prove all of it. Nothing may be pinned without its corpus, and every change re-runs the corpus.*

```text
  PROMPT ──► KITCHEN  (the authoring agent; runs only to author or to repair)
               tools: probe · run · render · ask
               gate : corpus passes · slip signed · model step gated · honest faces rehearsed
                                     │ writes one DOSSIER
  FEED (the dossier) ────────────────────────────────────────────────────────────────
     slip      hosts · device readings · permissions · actions · what a model may see
     reads     request identity: method · url+params · body digest · cadence · keep
     reduce    selectors, else a pure reducer (bytes, params, now, prev) → observations
     facts     typed value · as_of · source · by(rule|model) · privacy mark
     rules     derived facts · alerts · change gate · cadence rules — all over facts
     model     frozen steps, tiered 1–3; answer keyed by (version, grant, input)
     glass     view tree of installed primitives, bound to facts
     corpus    samples · cases · rehearsal states · alert expectations · golden layouts
  ────────────────────────────────────────────────────────────────────────────────────
                                             │
                                             ▼
  WIRE  (the phone; the pure core has no I/O and no wall clock of its own)
    scheduler → read cache → fetch → reduce → observations → facts → rules → document
                                                                   │
                                   ┌───────────────────────────────┼──────────────┐
                                   ▼                               ▼              ▼
                              GLASS pin 1                    GLASS pin 2   notifications
                              (a subscriber)                 (a subscriber)  (predicates on transitions)
```

**How it works.**

- **The Wire is a read cache plus a clock.** Every read has a *request identity*: method, URL with parameters, body digest, the grant it uses, and a network-context digest (for an exit-IP read that includes VPN state). Two widgets needing the same currency response, a second pin of the same widget, and a sparkline needing the same series all collapse into one cached observation and one scheduled fetch. OpenAI's point is thereby structural: a second pin adds no call because it adds no request identity.
- **Observations keep status-feeds' three times.** `asked_at`, `good_at`, `data_time`, `answered` and `problem` from the entity model survive verbatim. A `304` from a conditional request moves `asked_at` and leaves `data_time` alone — the honest answer to "is this old?". Keep Time belongs to the observation; freshness is worked out on read and never stored.
- **Facts are the only thing glass, rules, alerts, the change gate, narration, history and the evidence view may read.** A feed publishes one typed document. A reducer never sees a URL, a header, a secret or the network: it gets bytes, parameters, the clock and its previous output. Selector-only recipes are the default; a reducer is what the Kitchen writes when selectors cannot do the job, and it is the only generated code in the system.
- **Time is an argument.** `reduce`, `admit`, `evaluate` and `glass` take `now`. The corollary matters more than the rule: rehearsal is the same glass with a swapped fact set at a chosen clock; *"will the chains alert fire at 03:00?"* is the same predicate evaluated at 03:00; the flip to the stale look is a wake at the stale deadline that re-evaluates glass without fetching anything. If the process never runs again, the launcher still shows a card whose age is the data's, not the app's.
- **The pure core has no wall clock.** One lint rule replaces the tripwire apparatus: no time, no network, no storage in the core except through arguments. Every part is testable on the JVM with a fixed clock — which is what makes a corpus possible at all.
- **The corpus is kept, not discarded.** The gate at authoring is the corpus's first flight. Every repair, rule edit, app upgrade and platform change re-runs it. A widget with a failing case cannot be pinned; a repair that changes a fact for an unchanged sample is shown to the user as a diff before it is accepted.
- **The model step has three tiers.** *Tier 1 — choose*: code produces a closed list of verified statements (a direction and a status, a risk band, a sign); the model picks and orders IDs; the app renders the words. *Tier 2 — write*: the model writes short soft text into a fixed shape; the validator checks length, numbers against facts, and direction binding. *Tier 3 — read*: the model turns a prose source (a forecast discussion, a posted notice) into facts marked **model-read**. The rule: a fact that decides the status word or can trigger an alert must come from rules, or from Tier 1 over rule-made input. Tier 3 may be shown and may never gate. That is OpenAI's "the app renders the words" generalised, and it is what makes a cheap model safe on a safety-critical card.
- **The six honest faces.** Every widget must be able to draw, and rehearse, six conditions: fresh; stale deadline passed; source failing with Keep Time carrying; source drifted; budget exhausted; permission revoked. The gate refuses a widget whose corpus has no case for each. This turns UC7, UC8 and UC11 into something an authoring run can actually check.
- **Glass.** About fourteen installed primitives — text, value, badge, pill, row, column, divider, list, clock, age, rotated strip, chip, image, sparkline — each at RemoteViews level. The layout check is a gate item: measured at the smallest and largest cell, at font scale 1.0 and 2.0, contrast against the chosen tokens, 48 dp touch targets, a content description on every tap, RTL mirroring for the rotated strip. Preview is rendered through an in-app `AppWidgetHost` against the real provider, so the preview is not a drawing of the launcher — it is the launcher path.
- **The slip.** One screen in plain words at Add time, as Anthropic described. I add one line: what the corpus will be re-checked against on repair, and which of those checks touch the network.

**How it covers the use cases:** UC1 is one recipe and one value primitive, \$0 at run time. UC2 is reducers for the awkward sources, Fact Rules for the status word, Tier 1–2 narration with a validator, and a native card. UC3 is a daily bulk read into a native list with tokens chosen inside contrast limits. UC4 is `TextClock`, the rotated strip, device readings, phone-origin IP and an ADB chip that opens Developer Options, toggling only with the `adb` grant and reading back. UC5 is a secret bound to one host on the slip, never visible to a reducer. UC6 is three feeds on three cadences behind one glass, with \$0 predicates and a cooldown. UC7 is the corpus plus the diff. UC8 is the swapped fact set at a chosen clock. UC9 is device readings with the personal mark. UC10 is a bounded history ring, drawn regions, a shared image cache. UC11 is the gate with its four outcomes.

**Trade-offs:**
- The corpus is a real artifact and must be maintained; a thin case list makes a brittle widget, and the gate cannot measure whether the list is representative.
- A pure reducer is still generated code. Samples and types bound the damage; they do not remove the chance of being wrong in a way nothing checks.
- Two closed vocabularies (reads, primitives) mean requests needing a new one end at the gate. The gate has to say that gracefully or "honest no" reads as "unsupported".
- Phone-bound Doze delays, as the sections above all found.

### Contender 2: "Feed Host First" — the widget is somebody else's client

**The Bet:** *Separate "what is true" from "how it looks" at the level of the product: AIBoard is a small feed host; a widget is just the first-party subscriber.*

- **What it holds up:** one feed serves many widgets, a re-skin costs no new fetch, and the feed document is the export format, the PWA's input, the KWGT input and — later — the cloud's address. The status-feeds vocabulary (Reading, Notice, Data Time, Stale, Keep Time) becomes the literal API rather than a borrowed metaphor.
- **Where it costs:** a single-widget prompt now produces two artifacts and two defaults; a loose coupling invites premature generality; and the "how it looks" half of a UC2 prompt is as much of the request as the data.
- **Verdict:** the right shape for the Wire inside Contender 1, not a separate product.

### Contender 3: "Catalogue & Copilot" — a fixed family of cards, a model that fills them in

**The Bet:** *Do not compile widgets; ship ten widget families (value, status card, list, clock strip, chart, image, mashup, gauge, countdown, map-less locator), each with a parameter block and a tested pipeline template. The model chooses the family, fills the block, and writes the odd selector.*

- **What it holds up:** ships in weeks; every widget a shape a designer has already made good; repairs become re-filling parameters; the honest no arrives early and cheaply.
- **Where it breaks:** the promise "type anything" becomes "type anything one of ten things covers"; UC2's card is one family away from being bespoke; UC10's arbitrary chart dissolves into a few presets. The catalogue is the product, and the agent is a clerk.
- **Verdict:** the fallback if the Kitchen cannot author a UC2-class feed unaided — and its instinct (a closed, tested vocabulary) is already in Contender 1.

### Contender 4: "Fold Over the Log" — the only stored state is an append-only observation log

**The Bet:** *Keep nothing but events: responses, failures, expiries, rule versions and clock readings, each with its request identity. Every fact, view, alert and history point is a fold over the log.*

- **What it holds up:** evidence is perfect (UC8 is a query), repair is a new fold over yesterday (UC7), history and sparklines are free (UC10), alert deduplication is a marker entry (UC6). OpenAI's "saved queries over shared observations" lands here.
- **Where it costs:** a fold per tick, log growth and compaction, clock-dependent facts forcing the clock to be an event, and privacy deletion becoming surgery on the log. You still need a compiled definition to fold *with*.
- **Verdict:** the history and evidence layer of Contender 1; not a product on its own.

### Head-to-head

| | 1 · Dossier & Wire | 2 · Feed Host First | 3 · Catalogue & Copilot | 4 · Fold Over the Log |
|---|---|---|---|---|
| Fits the Scope Decisions | Yes | Yes | Yes | Yes, phone only |
| UC1 value | Recipe, \$0 runtime | Same, via a feed | Best: a family exists | Same, as a fold |
| UC2 I-80 card | Reducers + Fact Rules + Tier 1–2 | Same | One family away from bespoke | Same logic, better replay |
| UC3 500 rows | Bulk read, native list | Same | A list family | Same, batch folds |
| UC4 clocks, device, ADB | Native throughout | Same | Same | Same, clock ticks stay out of the log |
| UC5 keyed sources, later | Secret on the slip, never in a reducer | Same | Same | Same, plus log excision |
| UC6 mashup and alerts | Per-feed cadence, \$0 predicates | Same | Same | Natural crossings, needs replay guard |
| UC7 repair | Corpus + diff | Same | Re-fill parameters | New fold, replay both |
| UC8 rehearsal and evidence | Swapped facts at a chosen clock | Same | Weak: fixed states | Strongest |
| UC9 personal context | Marks, consent through joins | Same | Same | Retention is the cost |
| UC10 charts and images | History ring + image cache | Same | Presets only | History built in |
| UC11 honest no | Structural: the gate | Structural | Structural, earliest | Must test invalid folds |
| Build and upkeep | One renderer, one sandbox, one agent loop | Plus an API surface | Smallest by far | Plus log compaction |

### The recommended bet, and the order to build it

Build Contender 1; take the log from 4 for evidence and history, the feed-as-document from 2, and the closed-vocabulary discipline from 3. Three proofs, each small enough to throw away, each with its own pass condition:

1. **Wire and glass, no AI.** Hand-write three dossiers: the UC4 strip (clock with seconds, rotated day, battery, VPN, exit IP, ADB chip), the UC1 value and a 500-row list. *Passes when* the `AppWidgetHost` preview and the home screen match; each chip taps separately; the age line stays true after the process is killed and the stale deadline passes; 500 rows scroll; a second pin adds no request identity.
2. **Corpus and honest faces.** Hand-write I-80 from the December 28 payloads; run the POC's own tests as cases. *Passes when* the facts match the answer key on every saved sample; all six honest faces render; rehearsal draws CLOSED and the chains alert fires in a dry run without a notification reaching the shade.
3. **The Kitchen.** Give the agent the prompt, the payloads, the primitives and the gate. *Measure* pass rate, minutes and tokens, and whether the corpus it wrote would catch a deliberately broken parser. *Decision rule:* three honest attempts without reaching the answer key means I-80 ships as a built-in feed and the Kitchen keeps to recipes — Contender 3's fallback, which is the handoff note's own advice.

Size target as before: one Android app module and one plain-Kotlin core testing on the JVM. Signalboard's one-way flow survives as a habit — reads, then facts, then glass, actions at the side.

### What I would keep from the repos, in addition to the tables above

- **`status-feeds`**: the entity model's Reading fields as the observation shape (`asked_at`, `good_at`, `data_time`, `answered`, `problem`); the glossary's vocabulary unchanged; `problemWith` as the validator pattern; per-source `ok` and `as_of`; the saved payloads as the acceptance suite; "no fixed numbers of our own" for every limit; POC_STOP_AFTER as an end date a widget can carry; the lesson that switching providers must bypass the previous provider's cooldown; and a monthly-spend model that already distinguishes `IncludedCredits` from `Metered`.
- **`signalboard`**: control_buttons_spec's rule that *snapshots are observations, never intentions*, its observe → write → settle → readback sequence, its Availability-with-reason answer, and its privilege tiers (USB debugging on `WRITE_SECURE_SETTINGS`, radios honest-no); the rotated-strip geometry with swapped cell bounds; preview-equals-render; cooldown and circuit breaker; boot, restore and widget-ID migration; real assets as tests; the platform fake for JVM tests.

### What would change my recommendation

- If the gate cannot be passed by the authoring agent after honest effort, fall back to Contender 3 with hand-finished feeds.
- If the phone cannot carry the 12-source feed within a sensible daily data budget, move the Wire — not the glass — to the Operator's cloud; the dossier already has the shape to run there.
- If the corpus keeps passing while widgets visibly regress, the cases are not representative: add case generation from the log (Contender 4) before distrusting the design.
- If rehearsal cannot answer "why did it say that?" from the corpus alone, the log fold becomes required rather than optional.

---

# Architecture Peer Review and Operator Questions

**Task for each provider.** Help the Operator decide what AIBoard should do when reasonable designs lead to different experiences. Give your verdict, then ask the few questions whose answers would change what you build.

Read Sections 1–3 and all four proposals under `# Architecture Recommendations`. Apply the approved Scope Decisions and UC1–UC11 to everyone, including Gemini's earlier UC1–UC6 proposal. Form your judgment before reading any reviews below. For a blind handoff, the Operator can share this document through the end of these instructions and collect each entry separately.

Append one `## <Provider> — <Model Name>` entry here, **750 words maximum**. Preserve all earlier text. One round per provider, with no replies to other reviews.

1. **Peer review.** For each other proposal, name the strongest idea you would adopt and the most consequential weakness you see. Be specific about what the user would notice.
2. **Verdict.** Say what you would build now, where your original proposal was weakest and what changed your mind, if anything. Name the cheapest experiment that could overturn your verdict and the result that would do it.
3. **Questions for the Operator.** Ask up to three questions, most important first. Give each a number and a familiar situation from the use cases. Offer concrete choices in everyday language, explain what each gains and costs, and mark your recommendation with a reason. Say what the answer changes in the design. Make it possible to answer with a letter or in the Operator's own words.

**Which questions belong here?** Ask about preferences only the Operator can settle. “When the card runs out of room, which details can move behind a tap?” qualifies. Whether 500 rows scroll smoothly calls for a test on the phone. Leave implementation choices to the engineers and settled scope decisions in place. All recommended answers remain proposals until the Operator decides.

## OpenAI — Codex Astra

### Peer review

- **Google Gemini.** Keep the ability to teach AIBoard how to read an unusual source without shipping an app update. I would take fetching out of the generated program. Otherwise, asking “Why did it say OPEN yesterday?” can accidentally bring today's road report into yesterday's replay.
- **Anthropic Claude.** Keep the separation between what a feed knows and how a widget shows it. A broken source can then be repaired once for several displays. My reservation is the final check on model-written road summaries. The Donner prototype's checker accepted a sentence swapping eastbound and westbound in the earlier Codex test. I'd have the app pair each direction with its verified status.
- **Proton Lumo.** Keep the examples and expected answers with each feed so every repair has to prove it still works. I'd require only the checks that apply. Making a clock prove what happens when the AI budget runs out adds work to the simplest requests.

### Verdict

I'd build **one tested Donner feed that can appear in several widgets**. The phone can reuse a reading wherever the user has approved the same access. Each widget chooses its own layout. The app owns the road status, its wording and the alerts.

My original proposal put too much faith in a fixed menu of operations. Each awkward source could force us to expand that menu until we've built a programming language. Claude and Lumo persuaded me to allow a small, isolated function for difficult formats. It can read the supplied report and return facts. It cannot fetch anything or send an alert.

**Cheapest test.** Before adding that feature, give the authoring model the saved Donner reports and the fixed menu. Withhold the expected answers. If it passes the existing tests, including truck-only restrictions and different conditions by direction, without adding a Donner-specific operation, I'd leave generated functions out of the first build.

### Questions for the Operator

#### 1. Would a ready-made Donner feed be enough for your first phone trial? (UC2)

Imagine you can create simple widgets by typing. The Donner card works because we prepared its sources and rules by hand. Tomorrow you ask for another mountain pass with equally good public data but different reporting formats.

- **A. Start the trial with Donner.** You can judge the cards, battery use and overnight alerts sooner. The next pass may still need a developer.
- **B. Require a second working card first.** AIBoard must build it from your prompt and feedback without a developer writing rules. This takes longer, but shows you can make a complex widget yourself.

**I recommend B.** I'd make a second, unfamiliar pass the test of whether authoring works. We already know a developer can build Donner.

#### 2. When you change a source on one widget, should the others follow? (UC2, UC6, UC7)

You say “Put that same Donner status next to my battery.” Later you ask the big card to use a different official road report. The new source passes its checks.

- **A. Keep them linked.** Show “Update Donner on both widgets?” before applying the change. One repair covers both, but an edit can affect more than the card you're looking at.
- **B. Keep them independent.** Change only the big card. You can experiment freely, but the two displays may disagree and need separate repairs.

**I recommend A** when you say “that same status.” Save one feed with two displays. Keep styling separate and offer “Just this widget” when you want them to diverge.

#### 3. Should AIBoard notify you when it can no longer check for chain controls? (UC6, UC7)

The last verified report said OPEN at 8:00. By 8:30 it has expired and the phone still can't get a fresh report. Either way, the card shows when the last report expired.

- **A. Warn me once per outage.** “Can't check Donner chain controls. Last report at 8:00.” You get an extra interruption, even if the road never changed.
- **B. Show it on the card only.** Fewer interruptions, but you have to look to know monitoring has lapsed.

**I recommend A** for widgets where you asked for alerts. Send one warning when the phone detects the gap and wait for monitoring to recover before allowing another. A sleeping phone may detect the gap late.

## Google — Gemini Neon

### 1. Peer Review

- **Anthropic Claude ("Feeds & Glass"):** *Adopt:* Freezing a typed, timestamped **Facts** seam between fetching and display, plus the plain-language **Slip**. That makes repair (UC7), rehearsal (UC8), privacy marks (UC9), and a later cloud move structural. *Weakness:* Per-feed fetch isolation and regex prose checks (`problemWith`). Pinning two widgets on one source duplicates phone fetches and can show conflicting numbers, while regex checks still miss subtle safety contradictions.
- **OpenAI GPT-6 ("Saved Queries"):** *Adopt:* Shared observations across pins, separating "unavailable" from "empty," exact-input LLM cache keys, and code-assembled safety claims. Its `poc/i80-donner` replays caught real bugs—phantom outage alerts, stale snow totals surviving cooldown, and reversed EB/WB closures passing `problemWith`. *Weakness:* Banning all generated code. Messy feeds like `chp.js` (spaced XML attributes, PII scrubbing, hold mining) and `caltrans-signs.js` (truck-sign filtering, milepost coalescing) will trigger frustrating "honest no" refusals on valid prompts or constant app releases for niche operators.
- **Proton Lumo ("Dossier & Wire"):** *Adopt:* Passing `now` explicitly into pure steps, a retained sample **corpus**, and the three-tier model boundary (choose IDs, write checked soft text, read prose into non-gating facts). *Weakness:* Gate heaviness. Making an unattended agent produce reducers, rules, layouts, and a full corpus covering six failure faces, 2× font scale, contrast, and RTL before pinning risks slow runs, wasted authoring credits, and false rejections on usable widgets.

### 2. Verdict

Build **Anthropic's "Feeds & Glass" core** (Facts seam, selector recipes first with pure I/O-free JS reducers only when needed, native `RemoteViews` glass, plain-language Slip) upgraded with **OpenAI's shared observation store and exact-input caching** plus **Lumo's three-tier safety boundary and lean sample corpus**.

**Where my original proposal was weakest:** Re-scoring against UC7–UC11 and inspecting `poc/i80-donner` led me to abandon three bets: (1) **HTML-to-bitmap cards** (breaks per-element taps, TalkBack, font scaling, live age under Freecess, and doubles renderers); (2) **generated JS calling `host.fetch`** without a Facts seam (undermines repair, rehearsal, and privacy); and (3) **cloud push-wake assumptions** contradicting phone-only day one.

**Cheapest overturning experiment:** A half-day offline benchmark (no Android UI) giving an authoring agent the UC2 prompt and 14 saved `2026-12-28` payloads without `src/`. Run 5 trials with bounded operations only and 5 with pure JS reducers against the `poc/i80-donner` tests plus OpenAI's three failure cases. If **bounded operations** pass ≥ 4/5 runs, drop JS reducers and adopt OpenAI's Model B. If **JS reducers** fail ≥ 3/5 runs, pivot to Lumo's Catalogue fallback with hand-tested built-in complex feeds.

### 3. Questions for the Operator

1. **Card look vs. native reliability (UC2–UC4):** Picture your I-80 card beside your clock/ADB strip. How much custom styling do you want?
   - **A (Recommended — reliability and accessibility outweigh web styling):** *Native Android building blocks only.* Gains one reliable renderer under Freecess, per-element taps everywhere, font scaling, and live ages. Costs bespoke fonts and freeform layouts.
   - **B:** *Allow HTML/CSS for rich passive cards,* keeping native views for clocks, lists, and controls. Gains visual freedom. Costs per-element taps on those cards, font scaling, and a second renderer.
   - *Changes:* One native renderer vs. a dual native + WebView pipeline.

2. **Safety phrasing vs. natural prose (UC2):** When I-80 is `CLOSED` eastbound and `OPEN` westbound, how should current status be written?
   - **A (Recommended — safety cards must never misstate a closure):** *App-assembled phrasing for hard facts* (status, direction, numbers); AI only summarizes softer 48h/outlook context. Gains near-zero hallucination risk and fewer AI calls. Costs telegraphic status lines.
   - **B:** *AI writes all card text,* guarded by automated checks. Gains smoother prose. Costs a small risk unexpected phrasing slips through.
   - *Changes:* Statement-ID assembly vs. freeform checked prose in Class B.

3. **Overnight alerts vs. battery on Day 1 (UC6):** While AIBoard runs phone-only and your Samsung sleeps overnight, I-80 flips to `CLOSED` at 2 AM.
   - **A (Recommended — keeps Day 1 lean until the cloud lane handles 24/7 monitoring):** *Battery-polite polling by default.* Accept delayed overnight alerts (showing "last checked" honestly). Gains normal battery, no persistent icon, and a cleaner Play Store path. Costs late overnight alerts.
   - **B:** *Per-widget "Urgent Monitor" keep-alive mode* to fight Freecess. Gains timely 2 AM alerts without a server. Costs extra battery/data and a persistent notification.
   - *Changes:* Whether Day 1 builds a foreground-service wake tier alongside standard background jobs.

## Anthropic — Claude Fable 5.2

*Written before reading the reviews above. OpenAI's three replay findings hold (`index.js:120`, `index.js:158`, `prompt.js:49`).*

### Peer review

**Google Gemini.** *Adopt:* one portable artifact, with model calls made impossible for Class 0 and A. *Weakness:* the rich card is a web page saved as a picture. Nothing inside it can be tapped separately, it ignores the phone's font size and screen reader, and a hidden browser must redraw it in the background, which Samsung freezes.

**OpenAI GPT-6.** *Adopt:* its three replay fixes: a failed read is not an empty list, the stored answer is keyed by exactly what the model saw, and code states direction and status while the model only orders true statements. *Weakness:* no generated code at all. The prototype needed 1,048 lines of hand-written parsers, so "bounded operations" grow into a private language or refuse sources. The Operator gets more honest no's, or app releases for new widgets.

**Proton Lumo.** *Adopt:* tests that stay with the widget and re-run after every repair and upgrade, time passed in as an argument, and the three model tiers. *Weakness:* every widget owes a full corpus and six rehearsed faces, the green USDSEK number included, so simple widgets cost more time and money. The parser's author also writes its tests, so both can share one misunderstanding.

### Verdict

Build Lumo's Dossier & Wire, which keeps my skeleton and fixes its weak points. One change: size the tests to the widget, light for Class 0 and A, full for Class B.

My proposal was weakest where I trusted the prototype. I called "validator after" the seam that makes a cheap model safe and kept `problemWith`, which accepts a headline with the directions swapped. I let the change gate be an authored rule. The prototype's keys omit snowfall, so a stale sentence survives. I stored data per feed, so a second widget fetches twice. OpenAI's replays changed my mind.

**Cheapest overturning experiment:** a desk test. Give an authoring agent the UC2 prompt and the 14 saved payloads, answers held back, once limited to bounded operations and once allowed pure reducers. If bounded operations reach the prototype's facts and pass OpenAI's three failure cases, drop generated code and build OpenAI's B. If neither gets there in three tries, I-80 ships hand-finished and Lumo's catalogue becomes the plan.

### Questions for the Operator

**1. One I-80, or one per widget?** *You have the I-80 card (UC2), then add the strip (UC6), which also shows I-80 and alerts on CLOSED. Months later Caltrans changes its feed (UC7).*

- **A. One I-80, shown in both.** They never disagree, one repair fixes both, one closure sends one notification. Cost: changing how I-80 is read changes it everywhere, and the Board lists I-80 beside the widgets.
- **B. Each widget carries its own.** Changing or deleting one never touches another. Cost: two repairs, two notifications, and the card can say CHAINS while the strip says OPEN.
- **C. Ask me each time.**

*I recommend A,* with a separate copy on request: two faces disagreeing about a road is the worst outcome. *It changes* whether the saved thing is a self-contained widget or a feed widgets subscribe to, and what delete, repair and "run in my cloud" act on.

**2. Where may a model's own words appear on a safety card?** *Eastbound is CLOSED, westbound OPEN.*

- **A.** Code writes every line that states the road's status now. The model writes only "past 48h" and "expected". Cost: plainer top lines.
- **B.** The model writes everything and a checker rejects bad text. Best prose; no checker catches every wrong sentence.
- **C.** No model text on such cards. Cheapest; loses the summary.

*I recommend A:* a wrong direction becomes impossible, not unlikely. *It changes* whether the model step has a "choose, don't write" mode.

**3. How late may a CLOSED alert be?** *I-80 closes at 02:10; the phone is asleep.*

- **A. About 15 minutes, always.** Cost: a permanent "watching" notification and more battery, every day.
- **B. When the phone next wakes,** perhaps an hour or more, with "last checked 02:05" on the card. Signalboard settled for this, and the prototype checks only hourly overnight.
- **C. On time only while a storm warning is active,** relaxed otherwise.

*I recommend C:* the cost falls on the few days it matters. *It changes* whether the app has a watch mode, what passes the phone-only proof, and how soon the cloud lane is needed.

## Proton — Lumo

### Peer review

**Google Gemini.** Strongest: model calls made structurally impossible for Class 0 and A — the call does not exist, not merely goes unused — and one portable artifact. Weakness: the I-80 card is a web page rolled into a picture. The user notices: nothing inside it can be tapped separately, a screen reader gets one blob, the phone's larger font does nothing, and a frozen picture's age freezes with it.

**Anthropic Claude.** Strongest: the facts seam, the slip, and proving the preview through the real launcher path. Weakness: the validator-after accepts a reversed direction (they conceded this); per-feed facts make a second widget fetch again (they conceded this too).

**OpenAI.** Strongest: shared observations, a cache keyed by exactly what the model saw, and the three replay findings. Weakness: no generated code at all. The prototype's eight parsers are 1,048 lines; CHP's spaced XML and truck-only signs will not fit a bounded operation list. The user meets more "I can't do that" on sources a small function handles.

### Verdict

Build the dossier: facts contract, shared observation cache, pure reducers only where selectors fail, native RemoteViews, a per-widget corpus scaled to its class, time passed as an argument.

What changed my mind: my "six honest faces for every widget" was wrong. A USDSEK number has no permission to lose and no model budget to exhaust. The gate must ask only for the faces a widget can reach — light for Class 0/A (value present, stale, source failing), full for Class B. Gemini Neon and OpenAI made this point; Anthropic offered the fix. It removes the heaviness they objected to. And I let the parser's author write its own tests, so one misunderstanding passes both: the corpus must include the prototype's independent tests, and a repair that cannot reproduce a saved sample fails the gate whatever its new tests say.

**Cheapest overturning experiment:** one day on the real phone. Draw both I-80 cards and the UC4 strip as native RemoteViews by hand, beside the HTML prototype. If the 4×3 risk card cannot hold date, snowfall, gusts and pill legibly natively, the native-only bet falls and Class B gets a web-rendered card. That assumption carries the rest.

### Questions for the Operator

My answers to the reviews above: one feed, several widgets (Anthropic 1, OpenAI 2); code states current status, the model writes soft parts (Anthropic 2); accept delay over a persistent watcher (Anthropic 3B, Gemini 3A); warn once when checking lapses (OpenAI 3A).

Three they have not asked:

**1. How stubborn should AIBoard be when a hard widget fails at first?** *You ask for a Donner-style card for another pass; the first attempt fails its own checks.*
- **A.** Try a few more times inside a small, shown cap. You usually get a card; the cost is minutes and some credits.
- **B.** Stop at the first failure and say what failed. Cheapest; you re-prompt each time.
- **C.** Keep trying until you stop it. Best chance; the bill is unpredictable.
*I recommend A:* Donner took an afternoon with a person in the loop, so an agent needs retries, not unlimited ones. *It changes* the authoring loop and the gate.

**2. How precise may "where I am" be when it leaves the phone?** *"Weather and air quality where I am right now."*
- **A.** Exact location sent to the weather service. Most accurate; your exact position goes out.
- **B.** Rounded to your town or a few km. Weather and air quality barely change; your street stays home.
- **C.** You name a city; the app never reads location.
*I recommend B.* *It changes* the slip, the privacy mark, and whether AIBoard ever asks Android for location.

**3. How long should AIBoard remember what it saw?** *A month later you ask "why did it say OPEN on the 14th?" or add a 30-day sparkline.*
- **A.** A few days, enough for past-48h. Smallest footprint.
- **B.** About 30 days of facts and decisions; images dropped sooner. Keeps the question answerable and the sparkline possible.
- **C.** Until you delete it; personal facts shorter.
*I recommend B,* shorter by default where personal data is involved. *It changes* the evidence screen, storage and the privacy promise.

# Arbiter Verdict — Google Gemini Carbon — 2026-12-28

## 1. Verdict

Build **Lumo's "Dossier & Wire" on Anthropic's "Feeds & Glass" skeleton, upgraded with OpenAI's shared observation cache and replay invariants**: one Android app over a pure, clock-injected JVM core (`now` passed explicitly; zero I/O or wall clock in pure logic). The four raw proposals each lose on a visible seam: **Google Gemini's "Pocket Micro-Apps"** (judged without family preference, and plainly wrong now) put `host.fetch` inside generated JS and rasterized Class B cards via WebView bitmaps, breaking replay determinism, accessibility, inner taps, and live age under Freecess; **OpenAI's pure "Saved Queries"** banned generated parsers, forcing a sprawling DSL or refusals; **Anthropic's unamended "Feeds & Glass"** duplicated reads across pins and trusted regex checks (`problemWith`) that miss swapped closures; **Lumo's unamended "Dossier & Wire"** over-taxed simple widgets with six failure faces and self-authored test oracles.

Four rulings follow (location rounding, retention, retry cap, and first-trial feed stay with the Operator):

- **Selectors first, pure reducer fallback (`[RESULT 1]` open):** Default to declarative selector recipes (Class 0 uses host readings only). Where selectors fail, run a sandboxed pure reducer `(bytes, params, now, prev) → observations` with no network, clock, secret, or storage access. Because **`[RESULT 1]` is absent**, reducer necessity stays open: benchmark the agent offline on the Donner prompt and 14 saved `2026-12-28` payloads (answers withheld)—bounded operations vs. pure reducers—against the prototype tests and OpenAI's three replay cases.
- **Shared observations, subscribable feeds, separate glass:** Deduplicate reads in a host **Observation Cache** keyed by request identity (method, URL/params, body digest, grant, network/VPN context), tracking `asked_at`, `good_at`, and `data_time` and separating `unavailable` from `empty`. **Feeds** emit typed Facts; **Widgets** are native Glass subscribers, so two Donner pins never disagree, poll once, and fire one alert per crossing (plus one lapsed-monitoring notice per outage). **Repair** updates the **Feed** against saved and fresh observations with a diff and atomic rollback (manual edits ask *"Update all subscribers or fork?"*). **Delete** removes only the widget pin, deleting a feed when its last subscriber goes.
- **Code states current status; models write soft text:** Model words may **never** state current road status, direction, quantities, or trigger alerts. Code binds `{direction, status, quantities, as_of}` and renders status lines (or **Tier 1 — Choose** orders verified statement IDs). **Tier 2 — Write** limits change-gated cheap prose to soft context (`Past 48h`, `Expected`), cached by `(step_version, grant, exact_input_hash)` with immediate withdrawal on mismatch. **Tier 3 — Read** extracts attributed `model-read` facts from prose advisories for display only. Class 0/A feeds omit the model bridge structurally.
- **Class-scaled corpus and native `RemoteViews` (`[RESULT 2]` open):** Scale gates by class: **Class 0** checks layout fit (`1.0×`/`2.0×` font scale, 48dp targets, TalkBack) and control read-back; **Class A** adds one captured payload, three faces (`fresh`, `stale`, `unavailable` vs. `empty`), and alert crossings; **Class B** requires multi-source payloads, all reachable faces (`Keep Time`, `drifted`, `plain-text fallback`), and immutable saved-sample checks on repair. Preview uses `AppWidgetHost` with native `RemoteViews` (`TextClock`, `Chronometer`, scheduled stale wake). Because **`[RESULT 2]` is absent**, dense native table legibility stays open: hand-render the `4×2` and `4×3` Donner cards as native `RemoteViews` on a phone beside the HTML prototype.

## 2. Changes of Mind

- **Google Gemini:** *Keep* making runtime LLM calls structurally uncallable for Class 0/A in one portable bundle. *Visible weakness:* WebView bitmap cards and `host.fetch` in JS—freezing card age under Freecess, breaking font scaling, TalkBack, and inner taps, and leaking live network state into replays.
- **Anthropic Claude:** *Keep* the typed Facts contract and plain-language Slip. *Visible weakness:* `problemWith` regex checks and per-feed fetches—risking swapped Eastbound/Westbound closure headlines and duplicate polls or split values across pins.
- **OpenAI GPT-6 / Codex:** *Keep* shared context-keyed observations and the three replay fixes (`unavailable ≠ empty`, exact-input cache keys, code-bound status/direction). *Visible weakness:* banning generated parsers—causing avoidable refusals on quirky public XML/text feeds.
- **Proton Lumo:** *Keep* explicit `now` clock injection and a retained test corpus. *Visible weakness:* six mandatory failure faces on every widget plus self-authored expectations—adding Class B wait and cost to a green `USDSEK` ticker while shared parser/test blind spots still pass.

## 3. The Risk I Accept

**Assumption most likely wrong:** That an unattended BYOK agent—without developer debugging—can write pure reducers and Fact Rules for *unfamiliar* multi-source Class B prompts with silent schema bugs (Caltrans postmile `2` for `172`, months-old `HTTP 200` data) without misstating status.

**Smallest exposing test:** Run an offline harness (within the Operator's retry cap) on withheld Donner payloads (`[RESULT 1]`) plus **one unfamiliar multi-source pass or ferry corridor** scored against a hand-verified answer key across normal, closure, stale-200, and partial-outage snapshots. Failure shifts complex monitors to curated dossier templates.

## 4. What I Rejected

- **Day-1 foreground-service "Urgent Monitor"** *(Gemini/Anthropic reviews)*: Permanent notifications drain battery and complicate Play Store review when the later cloud lane solves 24/7 alerting; Day 1 uses polite scheduling and an honest *"last checked"* line.
- **Append-only event log as primary store** *(OpenAI C / Lumo 4)*: Per-tick folds complicate expiry and turn personal-data revocation (UC9) into log surgery; current observations plus a bounded history ring suffice.
- **Validator-policed LLM status prose** *(Anthropic original)*: Disproven by the swapped-direction replay.
- **Standing runtime agents** *(breaks \$0 Class A and safety)* and **a 10-card catalogue as primary product** *(turns authoring into form-filling; fallback only)*.

# Arbiter Verdict — Anthropic Claude Fable 5.2 — 2026-12-28

## 1. Verdict

Build **Proton Lumo's "Dossier & Wire"**: a feed is a tested dossier that turns shared observations into typed facts; widgets are native glass subscribed to it; the phone enforces the slip; a strong model works only at authoring and repair. The others lose as written. Gemini's Pocket Micro-Apps lets generated code fetch and draws the rich card as a picture; its provider's own review withdrew both. OpenAI's saved queries has no way out when a source defeats its menu. Anthropic's Feeds & Glass, my own earlier work, stored data per feed, trusted a checker that passes swapped directions, and let an authored rule decide when text is stale: wrong on all three. I agree with the first arbiter on the architecture; I differ on the "choose" mode, the gate and the risk.

1. **Selectors now; the reducer stays open, because [RESULT 1] is absent.** The reduce step is one slot; selector recipes fill it on day one. The settling test: the authoring agent with the Donner prompt and the 14 payloads, answers withheld, scored against the prototype's facts plus OpenAI's three replay cases; first with a menu frozen before the run, then with reducers allowed. Menu passes: no generated code. Only reducers pass: ship the sandbox. Neither: the agent keeps to recipes and hard feeds are finished by hand.
2. **One feed, several widgets.** Observations are shared by request identity, so a second widget adds no fetch. *Repair* acts on the feed: it shows facts before and after, names every widget affected and can be undone. *Delete* acts on the widget. An alert belongs to the widget that asked for it and fires once per crossing, however many widgets show the road. A feed no widget uses stops reading at once; how long its evidence stays is the Operator's retention decision. A separate copy is made only on request.
3. **A model's words never state current status.** Code writes every line giving status, direction, quantity or time, from facts bound together. The model writes only "past 48h" and "expected", stored against exactly what it saw and withdrawn when that input changes. Only rules set the status word or fire an alert.
4. **Corpus by class, and only for faces a widget can reach.** *Class 0:* nothing stored; the app measures fit and reads back any control. *Class A:* one real saved response per source; fresh, stale and unavailable; each alert firing once and silent once. *Class B:* a saved multi-source day; every reachable face; the three replay cases, where they apply, as standing cases; and expected facts that freeze on the Operator's approval, which every repair must reproduce where the source's format is unchanged. Contrast, touch size and screen-reader labels belong to the building blocks, proven once in the app.

**[RESULT 2] is absent, so native legibility stays open.** The test: both cards hand-built as RemoteViews on the Operator's phone beside the HTML prototype, at default and largest font. It passes if each day's date, snowfall, gusts and pill read at a glance, untruncated.

## 2. Changes of mind

- **Google Gemini.** *Keep:* for Class 0 and A the model call does not exist. *Visible weakness:* the I-80 card is a picture, so "Age: 17m" stays on screen for hours once Samsung freezes the app.
- **Anthropic Claude.** *Keep:* the slip, one approval screen the phone enforces. *Visible weakness:* its checker would pass a headline saying eastbound is open while eastbound is closed.
- **OpenAI GPT-6/Codex.** *Keep:* shared observations, where a failed read is never an empty answer. *Visible weakness:* unless [RESULT 1] passes, "I can't do that" for sources a small function could read.
- **Proton Lumo.** *Keep:* tests that stay with the feed and re-run at every repair. *Visible weakness:* as written, a green USDSEK number costs minutes and credits proving faces it can never show.

## 3. The risk I accept

Ruling 3 moves the model's chance to be wrong from run time to authoring time: a model still writes the rule that says OPEN. I assume a passing corpus means the rule is right, though the same agent wrote both the parser and its expected answers. A wrong rule states a wrong status with full confidence, every tick.

*Smallest test:* take the feed the [RESULT 1] run produces, with its own corpus and without the prototype's tests. Plant faults one at a time (directions swapped, a truck-only sign read as chain control, an old timestamp accepted) and count how many the corpus catches. If any fault that changes the status word gets through, Class B needs a second, independent check before pinning.

## 4. What I rejected

- **A "choose" mode on day one** (Lumo; kept by the first arbiter). A fixed priority order for true statements must exist anyway for when the budget is gone, so the model adds a call and no safety.
- **Model-read facts feeding any alert** (Anthropic's proposal). Ruling 3 makes it never.
- **A watch mode or foreground service** (Gemini 3B, Anthropic 3A/3C). Measure the overnight delay first; until then the card says when it last checked and warns once when checking lapses.
- **A web-rendered card as the automatic answer if [RESULT 2] fails.** First draw only the failing table as an in-app picture, the path charts already use.

# Operator Answers and Amended Ruling 2 — Anthropic Claude Fable 5.2 — 2026-12-29

*Recorded by the second arbiter from the Operator's replies in chat on 2026-12-29. The answers are the Operator's; the consequences and the amended ruling are the arbiter's.*

## Operator answers

1. **If a card's look and native reliability conflict, reliability wins.** In the Operator's words: "a fancy design can prevent clickability - sure, so in that case we sacrifice cosmetic perfection." *Consequence:* a failed [RESULT 2] leads to a plainer native card with detail moved behind a tap, not to a web-rendered card. The experiment now measures how good native looks; it no longer chooses the renderer.
2. **Device limits are accepted.** In the Operator's words: "device constraints aren't magically dreamed away." *Consequence:* "immediately" in UC6 means as soon as the phone observes the change. There is no watch mode on day one, the card shows when it last checked, and the later cloud lane is the cure for overnight lateness.
3. **Feed-first is accepted as architecture, and what the Operator sees is a library.** The Operator wants a page in the app "where what you created can be viewed, with current data", searchable, from which he decides whether to place an item on the home screen. An item may be viewed in the app only, with no widget. *Consequence:* the saved item lives in the library, the home screen is optional placement, and the feed stays underneath as engineering.

## Ruling 2, amended

This replaces ruling 2 in my verdict above.

*Unchanged:* one feed, several widgets. Observations are shared by request identity. Repair acts on the feed, shows facts before and after, names every item affected and can be undone. A separate copy is made only on request.

*Changed:*

- **Delete.** Removing a widget from the home screen deletes nothing. Deleting happens in the library.
- **Alerts.** An alert belongs to the library item, not to a home-screen widget, so it works with nothing placed on screen. It still fires once per crossing, however many items show the same feed.
- **Reading.** Withdrawn: "a feed no widget uses stops reading at once." *Arbiter's recommendation, not yet confirmed by the Operator:* items on the home screen and items with alerts keep their schedule; any other item refreshes when it is opened in the library. The cost is gaps in history charts for items that are not placed.

How long evidence is retained stays the Operator's decision.

---

# Operator Vision Clarification and Phased User Experience

*Recorded 2026-12-30 after reviewing how AIBoard sits alongside frontier AI assistants (Claude, Gemini, ChatGPT + Skills/MCP) and how the Library-first product grows cleanly from an Android phone-first instrument into a multi-surface status platform without rewriting the core.*

## 1. Strategic Clarification: Riding Frontier AI Instead of Fighting It

Consumer AI apps (ChatGPT Tasks, Claude Scheduled Runs/Skills/Artifacts, Gemini Scheduled Actions) already cover **low-frequency chat reminders** (*"check once a morning and message me"*) and **on-demand chat cards**. AIBoard does **not** compete as another conversational assistant that re-runs a web-search prompt on a timer.

Instead, AIBoard owns the permanent **Wire & Glass** layer where chat apps hit structural walls:
- **\$0-per-tick high-frequency determinism:** Frontier chat tasks invoke an LLM + search turn on every tick (forcing hourly/daily caps to protect subscription margins). AIBoard compiles *out* of the LLM (the **Two-Fold Query**), polling structured endpoints every few minutes for \$0.00 and invoking a rationed model *only* when normalized facts actually change.
- **Zero-hallucination operational truth:** Compiled Fact Rules validate data timestamps (rejecting months-old `HTTP 200` pages), track rolling state diffs, and assemble safety-critical direction/status lines in code.
- **Device-local & zero-trust boundaries:** Cloud AI assistants cannot render a zero-battery `TextClock`, inspect the phone's VPN exit IP from the phone's own network interface, read or toggle `ADB_ENABLED`, or make local HTTP calls using secrets locked inside Android Keystore.
- **Permanent ambient surfaces:** Live instruments belong on your **Android Home Screen**, in a fast **Searchable Library**, and (later) pinned to your **Windows Desktop**—not buried inside yesterday's chat thread.

### Three Clarifications to Section 2

1. **Author in App *or* via AI Skill/MCP — Same Deterministic Gate & Slip:**
   - Multi-user social widget sharing remains out of scope for now, **but single-user Dossier Import / Push (from an external AIBoard Skill, MCP server, CLI, or `.aiboard` file) is a first-class Day-1 authoring path.**
   - Because pure reducers perform zero I/O and every imported dossier must pass the phone's **deterministic Gate** and one-screen **plain-language Slip** before entering the Library, feeds authored interactively in Claude, Gemini, or ChatGPT carry the exact same safety, privacy, and truth guarantees as feeds authored inside the app.
   - This lets AIBoard use frontier coding assistants as an immediate authoring tailwind rather than blocking Build 1 on perfecting an unattended mobile coding agent ("the Kitchen").
2. **Library Item First; Runtimes & Screens Are Placements (Platform-Neutral Dossier & Glass):**
   - Extending the December 29 Library ruling: the durable artifact is a **Library Item** made of a platform-neutral **Feed Dossier** (`reads`, pure selector/JS `reduce`, `facts`, `rules`, `model`, `corpus`) and a **Semantic Glass** tree (`StatusPill`, `Metric`, `SectionRows`, `Sparkline`, `ActionChip`, `FooterAge`, etc.)—with **zero Android `RemoteViews` XML/IDs or Kotlin closures inside the dossier schema**.
   - **Placements** govern where an item runs (`Phone-local` vs. `24/7 Cloud Watch`) and where it projects (`In-App Library`, `Android Home-Screen Widget`, and later `Windows Desktop / Web`).
   - Portability is derived automatically on the Slip: dossiers using only `web_fetch` / `image_fetch` are **`portable`** (eligible for Cloud Watch and Windows Desktop); dossiers using `device_reading` are **`device_local`** (In-App Library + Android Home Screen).
3. **Phased Delivery — Wire & Glass First, In-App Kitchen Second, Cloud & Desktop Third:**
   - Decouples shipping the irreplaceable runtime and ambient display layer (**Step 1**) from the in-app natural-language compiler (**Step 2**) and 24/7 multi-surface cloud sync (**Step 3**).

---

## 2. How AIBoard Feels at Each Stage (Feature Richness & Human-Readable Use Cases)

| Capability | Step 1: Wire, Glass & Skill | Step 2: In-App Prompt Studio | Step 3: 24/7 Cloud Watch & Windows Desktop |
|---|---|---|---|
| **How you create a new item** | Use Claude, Gemini, or ChatGPT with the **AIBoard Skill / MCP** (or pick a built-in starter), then **Import / Push** to the phone | **Type plain English directly in the Android app** ("Propose, Then Redirect"), *plus* Skill/MCP import | Type in-app on **Android or Windows/Web**, or push from any AI Skill |
| **Approval & safety check** | Full **Deterministic Gate + Plain-Language Slip** on the phone before saving | Same Gate + Slip, plus inline **Android Keystore Vault** prompts for private API keys (UC5) | Same Gate + Slip, plus explicit per-item opt-in before moving a `portable` feed to Cloud |
| **Where feeds execute** | **100% on your Android phone** (shared observation cache, conditional GETs, pure JS/selector reducers, BYOK narration) | **100% on your Android phone** | **Hybrid per item:** `Phone-local` by default, or 1-toggle **24/7 Cloud Watch** for `portable` items |
| **Where you view & interact** | **In-App Searchable Library** + **Native Android Home-Screen Widgets** | **In-App Searchable Library** + **Native Android Home-Screen Widgets** | **In-App Library** + **Android Home Screen** + **Windows Desktop HUD / Widget** + **Web** |
| **Alerts & Drift Repair** | Local deterministic alerts (Doze-polite); automatic drift badge on card + Skill-assisted repair diff | Same alerts + **One-Tap In-App AI Repair** with before/after Facts diff & rollback (UC7) | **Instant 24/7 push alerts** (immune to Samsung Freecess/Doze) for Cloud Watch items + synced 1-tap repair |

---

### Step 1 — "Wire, Glass & Skill" (Rich Phone Runtime & Native Widgets, External AI Authoring)

**What actually exists in the app:**
Even before an in-app prompt compiler exists, the Android app is a complete, daily-driver personal radar and widget runtime:
- **Searchable Live Library:** Every item you own renders live in a searchable list—whether or not you pin it to your home screen. Opening any item gives tap-to-refresh (with cooldown), a **30-day sparkline/history view** (where tracked), an **Evidence Drawer** (*"Which source reported this, at what data timestamp, and which rule decided?"*), **Rare-State Rehearsal** (*"Preview this card as `CLOSED` and dry-run its alert banner without firing a real notification"*), alert mute/unmute, and secret-free `.aiboard` single-file backup.
- **One-Tap Dossier Import with Gate & Slip:** Tap any `.aiboard` dossier produced with Claude, Gemini, or ChatGPT (via the `aiboard` Skill) or pushed over local CLI/link. The phone immediately runs the deterministic Gate (live probe freshness, test corpus verification, 1×/2× font-scale fit) and displays the **Slip** in plain words (*which hosts it reads, which phone sensors/permissions it uses, what tapping chips can open or toggle, and whether a runtime BYOK model can ever run*). Nothing executes until you tap **Approve & Save to Library**.
- **Complete Local Engine ("The Wire"):** Shared observation cache (`ETag` / `If-Modified-Since`, separating `unavailable` from `empty`, `Keep Time` outage carryover), Class 0 device readings (battery, Wi-Fi/carrier, VPN state, phone exit IP, `ADB_ENABLED`, location, next alarm, calendar, steps), deterministic transition/threshold notifications, and Settings for **BYOK runtime narration keys** (used *only* when Class B soft-summary inputs change; structurally disabled for Class 0/A).
- **Native Android Home-Screen Widgets ("The Glass"):** Pin any Library item to resizable native `RemoteViews` layouts (compact strip, metric tile, multi-section status card, scrollable 500-row list, or 270° rotated vertical strip) with zero-battery live-second `TextClock`, self-aging timestamps/`Chronometer` + scheduled stale-deadline flip, sparkline/webcam bitmaps, and **individual per-chip tap targets**.

**How a user actually uses Step 1 (Day-in-the-Life Use Cases):**
- **Use Case 1A — Building a bespoke Donner Pass winter card with Claude/Gemini + AIBoard Skill:**
  At your desk (or in the Claude/Gemini app), you say: *"Use the AIBoard skill to build me an I-80 Donner Pass monitor: EB/WB closure and chain status, past 48h changes, 4-day snow closure risk, and an alert whenever chains or closures hit."* Because you are inside a full frontier coding agent, it probes Caltrans, CHP, NWS, and CDEC interactively with you, catches quirky mileposts and timestamps, verifies the saved-sample corpus, and outputs `i80-donner.aiboard`. You open that file on your phone: AIBoard validates it in two seconds, shows the Slip (*"Reads 5 public gov hosts; uses cheap BYOK model only when forecast/facts change; sends road-status notifications"*), and you tap **Approve**. In your Library you tap **Rehearse → `CLOSED`** to see exactly how emergency red pills look, then tap **Add to Home Screen** to place the `4×2` card.
- **Use Case 1B — Coffee-shop security check with zero cloud and zero AI cost:**
  You enable the built-in **Device & Network Guard Strip** (`4×1` home-screen widget + vertical day strip): live 4-city world clocks with ticking seconds, phone battery %, current VPN exit IP & country, and an `ADB` status chip. At an airport cafe you glance at your phone, notice `ADB ON` lit amber, and tap **just the `ADB ON` chip** directly on your home screen—toggling USB Debugging off with read-back confirmation (or jumping straight to Developer Options if `adb` permission wasn't granted). It spends zero AI tokens, zero background polling on the clock, and refreshes exit IP automatically whenever your VPN reconnects.
- **Use Case 1C — Quiet Library-only monitors & background alerts without home-screen clutter:**
  You import three more dossiers via the Skill: **USDSEK (alert `< 10.50` + 30-day sparkline)**, **Local Surf Buoy + Webcam**, and **Hourly Electricity Spot Price**. You keep your home screen minimalist and don't pin any of the three—yet USDSEK watches silently in the background and alerts you the afternoon the rate dips below `10.50`, while Surf and Electricity refresh cleanly whenever you open your Library.

---

### Step 2 — "The In-App Prompt Studio & One-Tap Repair" (Self-Contained Mobile Creation & Private Vault)

**What new feature richness unlocks on top of Step 1:**
- **In-App Natural-Language Prompt Bar ("Propose, Then Redirect"):** Creating or tweaking an item no longer requires a laptop, CLI, or external AI app. Type what you want directly in AIBoard's Studio tab using your configured BYOK key.
- **Live Launcher-Identical Preview & Conversational Edits:** Within seconds (for clean 1–2 source Class 0/A prompts) or a visible progress run (for multi-source Class B prompts), AIBoard renders the real `AppWidgetHost` preview alongside a plain-English plan (*"I'll check WSDOT ferry departures every 10 minutes; no AI runs after setup"*). Redirect sources (*"Definitely read from source X"*), refine visuals (*"Bigger bold green text, dark slate card"*), or adjust alerts in plain words before approving the Slip.
- **Source Credentials Vault (UC5):** When a prompt asks for private keyed data (OpenWeatherMap, personal budget API, GitHub/Stripe), AIBoard opens a native **Android Keystore** credential sheet—binding that secret strictly to one approved host on the Slip so raw tokens never enter an LLM prompt or leave the phone in backups.
- **One-Tap In-App Drift Repair (UC7) & Honest Refusals (UC11):** When an agency alters its XML/JSON months later, the card flags `Source Drifted` instead of showing stale numbers as fresh, and offers a **Repair** button right inside the app—showing a side-by-side **Before vs. After Facts Diff** across all affected widgets with 1-tap rollback. Impossible requests (*"Toggle Wi-Fi radio directly"*) get a clear 1-sentence explanation and the closest working alternative (*"Open Internet quick-panel chip"*).

**How a user actually uses Step 2 (Day-in-the-Life Use Cases):**
- **Use Case 2A — Spontaneous 30-second creation while out and about:**
  Waiting for a commuter ferry in the rain, you pull out your phone, open AIBoard, and type: *"Next 3 Bainbridge–Seattle sailings, vessel delay in minutes, and notify me if delays exceed 15m."* AIBoard probes the public transit feed, shows a live preview card, you type *"Highlight delays over 10m in orange and hide vessel capacity,"* tap **Approve** on the Slip, and pin a `3×1` strip before boarding—never seeing a URL, JSON path, or computer.
- **Use Case 2B — Private personal finance metric with strict secret isolation:**
  On the couch, you prompt: *"Remaining grocery and dining budget this month from my YNAB API token, updated twice a day."* AIBoard prompts you in a native Keystore sheet to paste your YNAB token once, locks it to `api.ynab.com` on the Slip, and pins a clean two-pill balance tile that updates locally at \$0 ongoing AI cost and never touches a third-party server.
- **Use Case 2C — Day-90 one-tap repair when a government feed breaks:**
  Three months after winter starts, highway patrol changes an XML attribute name. Your Donner card immediately displays `CHP feed format changed · Showing Caltrans only · Tap to Repair`. You tap **Repair** on your phone: AIBoard tests a patched parser against your saved blizzard corpus + today's live response, shows *"14/14 saved cases verified; live CHP incidents restored (Updates: Donner 4×2 Card & Commute Strip)"*, and you tap **Apply**—with an **Undo** button kept in item history.

---

### Step 3 — "24/7 Cloud Watch & Multi-Surface Glass" (Deploy from Library to Cloud, Windows Desktop & Web)

**What new feature richness unlocks on top of Steps 1 & 2:**
- **Per-Item "24/7 Cloud Watch" Toggle:** Every `portable` Library item gains a simple placement switch: **Run on This Phone** vs. **Run 24/7 in Cloud** (deployed seamlessly to the Operator's connected Cloud Run / Cloudflare Worker or hosted AIBoard Cloud, using the exact same platform-neutral Dossier).
- **Immune to Doze/Freecess + Zero Mobile Data Drain:** Cloud-placed feeds poll continuously even when your phone is off, out of cell coverage, or frozen overnight by Samsung Freecess; preserve gapless 30-day history; shrink a 12-source ~1 GB/month mobile-data workload down to tiny `< 5 KB` facts reads; and deliver **instant push alerts** the minute a threshold crosses at 2 AM.
- **Deploy from Library to Windows Desktop & Web:** Your Library becomes accessible across devices. From one Library view, toggle per item where it appears:
  - **In-App Library** (Android, Windows, Web)
  - **Android Home-Screen Widget** (`RemoteViews` subscriber)
  - **Windows Desktop Widget / Pinned HUD** (crisp desktop card rendering the exact same semantic `Glass` tree and typed `Facts`—with generous table legibility, hoverable source evidence, and Windows notifications)
- **Seamless Local + Cloud Coexistence:** Device-bound items (`ADB`, phone battery, phone VPN exit IP, unshared local permissions) stay clearly badged **`Phone-local`** in the Library right beside **`Cloud 24/7`** items—and mashup widgets on Android can subscribe to a Cloud feed's `Facts` alongside local Class 0 phone sensors on the same strip.

**How a user actually uses Step 3 (Day-in-the-Life Use Cases):**
- **Use Case 3A — Upgrading Donner Pass to 24/7 Cloud Watch + Windows Desktop before a storm:**
  Thursday evening before driving to Tahoe, you open your Donner Pass item in the Library and flip **24/7 Cloud Watch → ON** and **Pin to Windows Desktop → ON**. All Friday while working on your Windows PC, the `4×3` Forecast Risk card sits quietly in the corner of your desktop monitor, matching your Android home screen fact-for-fact. At 02:12 Saturday while your Samsung phone is deep asleep on the nightstand, I-80 Eastbound flips to `CLOSED`—the cloud runner detects it on the next tick and pushes a single wake-up alert straight to your phone.
- **Use Case 3B — One personal command library across Windows workstation and pocket phone:**
  At your Windows PC you keep a 4-card desktop HUD column running from your Library (**Nord Pool Spot Electricity + EV Window**, **Service Uptime / Deploy Status**, **USDSEK 30-Day Sparkline**, and **Local Weather Radar**). On your Android phone, you choose not to clutter your launcher with four big cards: you leave three of them one tap away inside the Android Library app, and pin just a sleek `4×1` home-screen strip combining **Service Uptime (from Cloud Watch)** + **Phone Battery & VPN Exit IP (from Phone-local)** + **ADB Guard Chip**.

---

# Operator Decision on Step 2 and Arbiter Comments — Anthropic Claude Fable 5.2 — 2026-12-30

*Recorded by the second arbiter from the Operator's replies in chat on 2026-12-30. The decisions are the Operator's; the evidence, the consequences and the open points are the arbiter's. This amends the clarification above. The Operator has said the vision is not finished.*

## Operator decisions

The Operator asked whether Step 2 is needed at all. The arbiter recommended dropping the in-app Prompt Studio, and the Operator agreed with the clarifications in 2 and 3.

1. **Authoring happens in a frontier AI assistant, not in the app.** The in-app Prompt Studio, Step 2 of the clarification above, leaves the plan. In the Operator's words: "i don't want to reinvent the wheel", and the vision should be one "that doesn't compete directly with the big ai providers". The user goes "to claude or chatgpt or other with a supplied skill to build the widget or report or whatever we call it", then will "install it somehow in the 'wire and glass'".
2. **On day 1, a change after install is a rebuild.** In the Operator's words: "for a day 1 it's fine to rebuild it in the frontier ai provider". Changing an item inside the app "can be later".
3. **What the runtime does stays in scope.** In the Operator's words: "device info and settings, taps, cost cadence, sources, alerts, portability, etc, yeah i think it should be in scope still. when you build the app in frontier ai, those details are discussed, you see a preview, but obviously need to install it to test the controls."
4. **Step 3 stays later.** In the Operator's words: "the current step 3 allows for windows and maybe cloud execution".

## Evidence behind decision 1

On December 14, 2026 Anthropic released home-screen widgets that Claude builds from a chat request, in beta on the Pro, Max and Ultra plans, for Android 12 and later and for iOS. Google announced "Create My Widget" for Gemini in May 2026; I saw only a search summary of that announcement and have not read it. Step 2 as written (type plain English, see a preview, add to the home screen) describes that product.

Two lines in the clarification above are out of date as a result:

- *"Consumer AI apps ... already cover low-frequency chat reminders and on-demand chat cards."* They now cover home-screen widgets as well.
- *"Permanent ambient surfaces"* as something AIBoard owns. Being on the home screen is no longer a difference by itself.

Anthropic's own pages, read on 2026-12-30, state these limits for its widgets. The feature is in beta, so any of them may change:

- A widget usually refreshes every 15 to 60 minutes. It may ask Claude 30 times a day, and those requests count against the plan's usage.
- A widget reads one connected app, or websites the user approves. Some sites that need a key are not usable.
- The phone's location is not available. No device readings or system settings are described.
- A timer or reminder on a widget does not ring or send a notification, and no alert on a value is described.
- Widgets cannot be shared, and no way to import one is described. Updates pause after seven days without opening the app.

That is the lane left to AIBoard, and it is the scope the Operator kept in decision 3: several sources reduced to facts by code, alerts on a crossing, device readings and actions, secrets kept on the phone, and no model call on a tick.

Sources: [Make your own phone widgets with Claude](https://claude.com/blog/make-widgets); [Make your own home screen widgets with Claude for Android](https://support.claude.com/en/articles/18999073); [A smarter, more proactive Android with Gemini Intelligence](https://blog.google/products-and-platforms/platforms/android/gemini-intelligence) (not read).

## Consequences

**Two phases remain:** *Wire, Glass & Skill* now, and *Cloud & Windows* later. The pieces of the former Step 2 go as follows.

| Former Step 2 piece | Now |
|---|---|
| Prompt bar, live preview, conversational edits | In the assistant, through the skill. Dropped from the app. |
| Changing an item after install | Day 1: rebuild in the assistant and install again. In the app: later. |
| Repair after source drift (UC7) | The phone still detects drift with deterministic checks and says so on the card. The fix is a rebuild in the assistant. |
| The honest no (UC11) | The skill gives it during authoring. The Gate gives it at install for anything the phone cannot verify. |
| Source Credentials Vault (UC5) | Not day 1, as in the Scope Decisions. *Arbiter's recommendation, not confirmed by the Operator:* keep it on the roadmap as a small step of its own, because holding a secret in Android Keystore, bound to one host, is a job only the phone can do. |

**The preview is in the assistant; the test is on the phone.** The skill draws the card from the same Glass tree the phone will draw, filled with the data the assistant fetched and with stand-in values for device readings. It is a likeness, not the launcher's rendering. Controls, device readings, permissions, fit at the largest font and alerts can be proven only after install. Rare-State Rehearsal (UC8) and the Gate are where that happens, before anything is placed on the home screen.

**Installing over an existing item must be an update.** *Arbiter's consequence; the Operator has not ruled on it.* Every change on day 1 is a rebuild, so an install that carries the identity of an item already in the library replaces it in place. Home-screen placements, history and alert state are kept, the Slip shows only what changed in what the item may access, and the previous version can be restored. Without this, a font change costs the 30-day history and a re-pin.

**"Propose, Then Redirect" moves into the skill.** The plan in plain words, the redirect to a named source and the questions about cost, privacy and meaning become the skill's instructions to the assistant. Section 2's "Board / Prompt Studio (Primary Surface)" and "Natural language is the interface; the app handles the engineering silently" no longer describe the app. The app is the library, the runtime and the glass, and the language lives in the assistant. The document's title has the same problem.

**AI keys in the app are for run time only.** Authoring spends the assistant's subscription. The BYOK keys in Settings pay only for Class B narration, and UC7's authoring budget no longer applies to the app.

**The skill needs three things the clarification does not name.**

- *The Gate, runnable off the phone.* The assistant needs the same checks the phone will apply. Otherwise it learns of a failure only after the Operator has carried the file over. This asks for a core that runs outside Android, which Step 3 needs too.
- *A way back from the phone.* The Gate's report, and samples the phone captured itself (it sees the network the widget will see), have to reach the assistant in a form it can read. For a sideloaded first release, a file and `adb` are enough.
- *No dependence on one assistant.* The dossier format and the Gate are the product. The skill is a thin wrapper around them, so any assistant that can read the format and run the Gate can author.

**The first arbiter's accepted risk shrinks; mine remains.** The first arbiter's risk was an unattended agent writing rules for unfamiliar sources. Authoring is now attended, in a full coding agent with the Operator watching. My own accepted risk is untouched: the same model writes the rule and its expected answers. The planted-fault test in my verdict applies unchanged.

**[RESULT 1] gets cheaper.** It becomes: write the dossier format, the off-phone Gate and the skill, then author the Donner feed with them against the 14 saved payloads. No Android code is needed to run it.

## Open points for the Operator

1. **Which assistants can author.** I expect a coding agent with a shell (Claude Code, Codex, Gemini CLI) to manage. Whether the consumer chat apps can reach the agency feeds and keep raw samples is untested, and making an item from the phone alone (the ferry case, 2A) depends on it.
2. **How an item is installed:** opening a file, the share sheet, a push over `adb`, or something else.
3. **Whether an install over an existing item keeps its history and placements,** as proposed above.
4. **Where the Vault sits,** now that there is no Step 2 to hold it.
