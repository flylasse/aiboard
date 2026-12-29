# AIBoard — Natural-Language Android Widget Platform: Vision, Context & Architecture Brief

> **Document Purpose:** This is a portable, multi-model architecture design brief and handoff note. It synthesizes the lessons from two existing repositories in `c:\work` (`signalboard` and `status-feeds`), defines the product vision for a single, radically simplified Android app (**AIBoard**), and invites multiple frontier AI models (Google, Anthropic, OpenAI, Proton) to first audit the brief for omitted use cases and then independently contribute their highest-conviction, high-level architecture recommendations under `# Architecture Recommendations`.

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

### Core User Experience (Two-Surface App)
1. **Board / Prompt Studio (Primary Surface):**
   - A single prompt bar to describe what you want displayed, how it should look, how fresh it should be, and (optionally) when it should notify you or what tapping an element should do.
   - The app **prototypes it live** (discovering/testing data sources, choosing the runtime strategy, and rendering a live preview).
   - The user gives natural-language feedback (*"make the font bigger"*, *"only alert on R-2 or worse"*, *"let me tap USB Debugging to open Developer Options"*, *"switch to a dark slate background"*) until happy, then taps **Add to Home Screen**.
   - Saved prompts/queries live cleanly alongside their approved, finalized widget artifacts (inspect, tweak, pause, delete, or re-pin—no app rebuild ever required).
2. **Settings (Secondary Surface):**
   - **AI Provider Keys (BYOK):** Enter one or many AI API keys (supporting OpenAI-compatible and Anthropic wire formats, e.g., Proton Lumo, Google Gemini, OpenAI, Anthropic, or routers) with priority order and simple budget/willingness-to-spend guardrails.
   - **Source Credentials Vault:** Encrypted storage (Android Keystore) for non-AI data-source keys/tokens (e.g., OpenWeatherMap or personal API tokens) prompted on demand during widget authoring.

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

- **Use Case 6 — Cross-Cadence Mashup & Change-Driven Notifications (The "Active Personal Radar" Test):**
  *"Combine my phone battery (live), USDSEK (hourly), and I-80 Donner Pass status (every 15 min during storms) in one dashboard strip — let me tap to refresh on demand (with cooldown), and send me an Android notification immediately if I-80 flips to CHAINS/CLOSED or USDSEK drops below 10.50."*
  → Tests independent per-source refresh lifecycles inside a single widget (fast battery updates must never trigger LLM calls or re-poll FX), on-demand refresh with cooldown, and **proactive data-change notifications** fired deterministically at \$0 extra AI cost.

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
2. **Full Use-Case Coverage Without Rebuilds:** Cleanly solves all six canonical use cases (UC1–UC6)—including device-local telemetry, interactive widget controls (e.g., clickable USB Debugging), keyed private sources, bulk 500-item lists, rich AI cards, and data-change notifications—inside one cohesive Android app.
3. **Budget & Battery Discipline:** Strict separation of authoring-time compilation vs. runtime execution; zero runtime LLM calls for Class 0/A and threshold alerts; independent per-source cadences; change-gated cheap rationing for Class B; respects Android Doze and Samsung Freecess.
4. **Truth, Safety & Honesty:** Deterministic ground truth where accuracy matters (never let an LLM hallucinate an open road), prompt-injection isolation (untrusted web notices are data, never instructions), secret hygiene (source tokens never leak to LLMs or public endpoints), and read-time freshness/staleness that never lies.
5. **Visual Taste:** Output quality must rival or beat the I-80 prototype screenshots out of the box—not look like a utilitarian 2014 developer grid.
6. **Pragmatic Buildability:** Lean enough for a small team (or solo builder with AI coding tools) to ship and maintain in 2026 without recreating a 384-file behemoth.

---

## 4. Instructions for Contributing Models (Two-Step Handoff Protocol)

When this document is passed to another model (Anthropic, Google, OpenAI, Proton, etc.):

### Step 1 — Gap & Scope Audit *(Stop Before Designing)*
1. Inspect `c:\work\status-feeds` (branch `draft-specification`, especially `poc/i80-donner/HANDOFF.md`), `c:\work\signalboard`, and Sections 1–3 of this brief.
2. **Before** writing your architecture recommendations, evaluate whether any **important use cases, edge cases, or product capabilities appear to be omitted** given the AIBoard vision and prior art.
3. **If you spot meaningful omissions, STOP and present them concisely to the user first**, explaining why each candidate use case would materially shape the architecture. Wait for the user to approve or reject them (and update the brief if approved) **before** proceeding to Step 2.

### Step 2 — Architecture Recommendations
1. Once the user confirms scope (or immediately if you identify no material omissions), **do not edit or remove** any prior model's recommendations.
2. Append your own **H2 section** at the bottom of `# Architecture Recommendations` titled:
   `## Design Recommendations by Model: <Your Model Name>`
3. Present **only the top high-level architectural contenders** (typically 3–4 genuinely distinct end-to-end options) that meet the Steve Jobs bar, compare their trade-offs honestly across UC1–UC6, and state your top recommendation. Keep the altitude strategic and crisp—no boilerplate or low-level code dumps.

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
