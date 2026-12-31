# Vision: AIBoard

**Status:** Draft for the Operator's review, 2026-12-30. Not approved: one open question could decide whether AIBoard
is built at all. See [The big one](#the-big-one-is-aiboard-needed-at-all).

This vision is drawn from the [initial design ideas](brainstorming/initial-design-ideas.md) and follows the most
recent decision on every point. Points the Operator has not ruled on are listed under [Open points](#open-points),
not settled here.

## Mission

Some questions matter many times a day: is my train late, has the exchange rate dropped, is USB debugging still on?
The answers are scattered over agency sites, data services and the phone's own settings. An AI assistant can find and
combine them, but its answer sits in a chat, ages without saying so, and costs a model call each time it is asked
again. A widget app that can be configured for anything asks its user to work like a developer.

AIBoard is the Android app that keeps such answers live. The user designs a **Runner** in conversation with the AI
assistant of their choice, helped by a **Skill** that AIBoard supplies. They install the Runner on their phone, and from
then on AIBoard runs it there: it reads the sources, turns them into facts by fixed rules, shows them in a searchable
**Library** and on the home screen, sends alerts, and says plainly when it no longer knows. A Runner can be a report, an
overview, a feed, an alert or a widget.

The assistant does the thinking once, while the Runner is being made. The phone then does the same thing every time,
at no model cost unless the Runner needs a model to put changed facts into words.

AIBoard does not compete with the assistants. Chatting, searching, designing and previewing are theirs, and so,
increasingly, are simple home-screen widgets. AIBoard takes what they do not cover: several sources reduced to facts by
code, alerts when a value crosses a line, the phone's own readings and settings, private data that stays on the phone,
and no model call on a schedule.

## Target users

- **The Operator** runs AIBoard on their own phone and is its first and only user for now. They are at ease with an AI
  assistant and with a one-time technical setup step, but should never have to find a data path, write a parser or
  rebuild the app to get a new Runner. They need to trust what a glance tells them.
- **A later user** installs a published AIBoard. They are not served by the first release, but nothing in it may stand
  in the way of a store release.

The AI assistant is not a user, but it is where Runners are made. That means the ordinary chat apps people already use,
with their skills and connectors, and not only coding tools for developers. It also means any capable assistant, not one
provider's.

## Goals

- **Describe it, don't configure it.** The Operator says what they want in plain words, to the assistant. The assistant
  proposes where the data comes from, how often it is read, whether a model is needed and what it will look like. The
  Operator can redirect any of it, including "get this from source X". Questions are asked only when the answer changes
  cost, privacy or meaning.
- **Each Runner decides its own behaviour.** What to do when a source or a model does not answer, when to warn, how long
  to keep history, when to refresh and how exact a location to use depend on what the Runner is for. The Operator and
  the assistant settle them while designing it. AIBoard offers the choices and carries them out; it sets only the few
  rules that hold for every Runner, such as consent and never showing old data as fresh.
- **A new Runner never needs a new app release.** Only a new way of reading data, or a new phone reading, does.
- **Never state something false.** Rules in code decide a status, a direction, a quantity and every alert. A model's
  words never do. Freshness is judged by the data's own time, not by whether the source answered. A failed read is not
  shown as "nothing to report", and an old answer is never shown as a fresh one.
- **Two Runners never disagree about the same thing.** Runners that use the same source data share the same facts, one
  reading of the source, and one repair.
- **Pay for thinking once.** A Runner that only shows data or phone readings can never call a model at run time. Whether
  a Runner needs a model is decided while it is designed. One that does calls it only when the facts it describes have
  changed, within spending limits the Operator sets. Without an AI key it shows an error that says so. What it does when
  the budget is spent or the provider does not answer is part of its design.
- **Nothing runs without consent.** Before a Runner is saved, the phone checks it (the **Gate**) and shows one screen in
  plain words (the **Slip**): what it reads, which phone readings and permissions it uses, what a tap can open or
  change, and what a model may be sent. The phone enforces what was approved. A Runner that wants more later has to
  ask again.
- **Answer "why does it say that?"** For any Runner the Operator can see which source said what, as of when, and which
  rule decided. They can also see states that are not happening today, such as a value crossing its limit, and try the
  alert.
- **An honest no.** A request that cannot be met lawfully, reliably or within Android's rules gets a short reason and
  the nearest thing that can be done. AIBoard never fakes data and never reads a source that forbids it.
- **Good to look at, reliable first.** Runners look designed, not configured. Where looks conflict with working taps,
  readable text or a truthful age, reliability wins.

## Scope

### In scope

The first release, called *Wire, Glass & Skill* in the design ideas, runs entirely on the phone.

- **Making a Runner in a consumer chat app**, on the phone or on a computer. A Skill lets the assistant design a Runner
  with the Operator, show a likeness of it, and produce it in a form the phone can install. No coding tool, command line
  or computer is needed.
- **Installing a Runner.** The Gate and the Slip, then the Library. Taps, phone readings, permissions and alerts can
  only be tried after installing, so the Operator can rehearse them before placing the Runner on the home screen.
- **Changing a Runner by rebuilding it** in the assistant and installing it again.
- **The Library.** Every Runner the Operator owns, searchable and with current data. A Runner can live there alone;
  placing it on the home screen is a choice, and removing it from the home screen does not delete it.
- **Home-screen widgets**, from a single value to a status card with several sections, a long list, a live clock or a
  rotated strip, with separate things to tap inside one widget.
- **Reading data** from public web sources that need no key, from still images such as webcams, and from the phone
  itself: battery, network, VPN, exit address, USB debugging, location, next alarm, calendar, steps.
- **Mixing** sources that change at different speeds in one Runner, each read at its own pace, with refresh on demand.
- **Acting on the phone** from a widget: opening the right settings page or, where Android and the Operator's setup
  allow, switching the setting and confirming the result.
- **Alerts** when a fact changes or crosses a value, decided by rules on the phone. They belong to the Runner, so they
  work when it is not on the home screen.
- **History**, enough for "what changed lately" and for small charts.
- **Noticing a changed or broken source** and saying so on the Runner. The repair is a rebuild in the assistant.
- **Model-written text** at run time, for Runners designed to need it, such as one that distils ten sources into a short
  comment. It is paid with the Operator's own AI key, entered in the app. The Slip says when a Runner needs a key.
  Runners that only fetch and show data work without one.
- **Backup** of a Runner as a single file that holds no secrets.

### Later

These are wanted, or possible, but not part of the first release. The first release must leave room for them.

- **Sources that need a key or a sign-in**, with the secret held on the Operator's own device and never
  shown to a model.
- **Changing a Runner inside the app** instead of rebuilding it.
- **The same Library on a Windows desktop**, in an application of its own, for Runners that do not depend on the phone.
  Whether it runs them itself or shows what the cloud has worked out is left open.
- **Chosen Runners working around the clock in the cloud**, opted into per Runner. This is the cure for alerts that a
  sleeping phone delivers late, and it leaves the phone and the desktop with little more to do than show the result.
- **Actions on systems outside the phone**, such as smart-home controls or webhooks.
- **Sharing Runners between people.** Installing one's own Runner from one's own assistant is not sharing, and is in the
  first release.
- **A store release.**

### Out of scope

- **An AI authoring studio in the app.** No prompt bar, no conversational editing, no in-app design agent. This was the
  centre of the first ideas and was dropped.
- **A general AI assistant**, or prompts re-run on a timer.
- **Letting an AI model judge, while a Runner runs, what is true or when to alert.** A status, a
  number or an alert follows from a fixed rule applied to the source's data, so the same data always gives the same
  answer. A model can misread its input, so it may only summarise and explain.
- **A permanent watch mode** that keeps the phone awake for faster alerts.
- **Manual wiring** of data paths, plug-in types and widget slots, as in the earlier Signalboard app.

## Constraints

- **Android phone, no backend, at first.** Everything in the first release works without a server of AIBoard's own.
- **Android sets the limits.** The system delays background work, Samsung's version most of all, and forbids some
  switches such as Wi-Fi. An alert comes as soon as the phone notices the change, which can be late overnight. AIBoard
  shows when it last checked instead of hiding this.
- **Installed directly at first.** The first release is sideloaded for one Operator, and one-time setup through a
  computer is acceptable.
- **Personal data stays on the phone.** It goes to a model, another service or another place where Runners run only if
  the Operator allows it for that Runner. Secrets never reach a model.
- **Outside content is data, never instructions.** Nothing a web page says can widen what a Runner may do.
- **Independent of any one AI provider**, for making Runners and for wording them at run time.
- **One shared core, light clients.** What is the same everywhere is kept apart from what belongs to one platform, from
  the first release on. Nothing for Windows or the cloud is built now, but adding either must not mean remaking Runners
  or rewriting the core.
  - *A Runner* is described without reference to Android. It says which phone readings it needs, so it is clear where
    else it could run.
  - *The core* turns source data into facts, applies the rules, decides alerts and checks Runners. It does not depend on
    Android, a screen or a particular place to run.
  - *A client* shows facts and handles what only its platform can do, such as widgets, notifications, phone readings
    and background scheduling. It holds no rules of its own about what is true.
  - *Showing a Runner and running it are separate*, so that a client can later show facts that were worked out
    elsewhere.
- **Small enough for one person** to build and maintain with AI coding tools. Signalboard is the warning.
- **Specification first.** AIBoard is developed with the AI Unified Process. The specification in `docs/` is the source
  of truth, and the design ideas are evidence of intent.

## Success measures

These are proposed in this draft, mostly from the tests the design ideas ask for.

- The Operator keeps several Runners in daily use and makes new ones without a developer changing the app.
- The Operator can make very different Runners: a single value, a long list, a strip of phone readings with things to
  tap, a chart, and a comment distilled from many sources.
- A Runner that combines many unfamiliar sources can be made through the Skill without anyone writing its rules by hand,
  and runs on the phone alone at a data and battery cost the Operator accepts.
- Runners without model wording make no model calls, and showing the same facts in a second place adds no reads, no
  model calls and no extra alerts.
- No Runner is found showing old data as fresh, or a wrong status. Faults planted on purpose, such as swapped values or
  an outdated timestamp, are caught before the Runner can be saved.
- The same Runner, given the same saved data, produces the same facts and alerts on a computer as on the phone.
- When a source changes its format, the Runner says so before the Operator finds out some other way.
- Someone who is not a developer can make a Runner in a chat app on the phone and install it there, without a computer.
- Chat apps from at least two providers can make a Runner that passes the Gate.

## How the vision got here

| Stage | What it settled |
|---|---|
| **Signalboard** | A capable widget app, but every new kind of data meant wiring, scripts or a rebuild. It proved that the phone's own readings, clocks and settings are worth having. |
| **The I-80 Donner Pass prototype** | An afternoon's work showed that official sources, fixed rules and a sparing use of a cheap model make a better card than a general-purpose app. |
| **First brief, December 28** | One prompt becomes a fixed data fetch and, where needed, a fixed model step. The app itself was to be the place to type the prompt. Eleven use cases and the phone-only first release date from here. |
| **Proposals and reviews, December 28–29** | Four models converged: facts first, code states the status, native widgets instead of pictures of web pages, tests that stay with the Runner. |
| **Operator's answers, December 29** | Reliability over looks, the phone's limits accepted, and the Library as the home of every Runner, with the home screen as optional placement. |
| **Clarification, December 30** | AIBoard works alongside the AI assistants. Runners may come from one, and are described so that they can later run and appear elsewhere. |
| **Decision, later on December 30** | The in-app Prompt Studio is dropped: the assistants already do that and have begun making simple widgets themselves. Making happens there; running, showing, alerting and guarding happen here. |

## Open points

### The big one: is AIBoard needed at all?

*Raised by the Operator on December 30, 2026. Not answered. The Operator will do this evaluation.*

If the I-80 Donner Pass report can already be built and kept running some other way, there is little reason to write a
new app. Before this vision is approved, the alternatives below are to be tried against it, and what their makers are
likely to add in the near term is to be weighed. Until then the rest of this vision is conditional.

**The test.** Build the Donner Pass report with each alternative that could plausibly carry it: many public sources, the
current status in each direction, what changed in the last 48 hours, the risk for the coming days, and an alert when
chains or a closure begin. Then judge the result against this vision's goals:

- *Made by describing it:* no data paths wired and no parser written by hand.
- *Truth:* a fixed rule decides the status and the alert, age is judged by the data's own time, and a failed read is
  not shown as "nothing to report".
- *Alerts:* on a crossing, also overnight and with nothing on the home screen.
- *The phone:* its own readings, and taps that open or switch a setting. The Donner report needs neither, so try the
  strip with USB debugging as well.
- *Cost and pace:* what one refresh costs, how often it may happen, and what stops it, such as a daily limit or a week
  without opening the app.
- *Consent and privacy:* what it may read is shown and enforced, and private data stays on the phone.
- *"Why does it say that?":* the source, its time and the rule can be seen.
- *Independence:* it does not depend on one AI provider or one phone maker.

**The alternatives.** The notes say what was known on December 30, 2026. None of it has been tested, and "believed"
marks what was not checked against a source.

| Alternative | What it is | Known so far, and what to find out |
|---|---|---|
| **AI assistants' own widgets and scheduled work** | | |
| Claude widgets and scheduled tasks (Anthropic) | Claude builds a home-screen widget from a chat request. In beta on paid plans since December 14, 2026. | A widget refreshes every 15 to 60 minutes and may ask Claude 30 times a day. It reads one connected app, or websites the user approves, but not sites that need a key and not the phone's location. A timer or reminder on it does not notify. It stops updating after a week without opening the app. *Find out:* several websites in one widget, any alert on a value, and how it shows old or failed data. |
| Create My Widget and Scheduled Actions (Google Gemini) | A Google app that builds a widget from a description, announced in May 2026. | Reported on recent Pixel and Galaxy phones only, drawing on the web and on Google's apps, with at most five widgets. *Find out:* how often it refreshes, what it can read, and whether it alerts. |
| ChatGPT Tasks and Pulse (OpenAI) | Prompts that run on a schedule, with the result as a notification or a briefing. | No home-screen widget with live data was found for Android. Each run is believed to be a model run. Pulse was not checked. |
| Phone makers' own: Nothing Essential Apps, Samsung Now Brief | Widgets built from a prompt, or a daily briefing, tied to that maker's phones. | Nothing's are in beta on its own phones. Samsung's was not checked. |
| Others: Perplexity Tasks, Microsoft Copilot, Proton Lumo | Scheduled searches and briefings. | Not checked. |
| **Automation and widget apps on the phone** | | |
| Tasker, with its AI Generator and Widget v2 | The long-standing Android automation app. Since 2025 it builds projects and widgets from a prompt, with the user's own Gemini or OpenRouter key. | Believed able to read web sources on a schedule, notify on a condition, read phone state and switch settings. It is the closest existing thing to AIBoard's phone side, and the design ideas never compared it. *Find out:* whether it can carry the Donner report, and whether the result can be trusted without reading the task it wrote. |
| KWGT (Kustom) | A widget maker with formulas that can read web data. | Believed to be display only, with alerts left to another app, and made by hand. |
| MacroDroid, Automate, HTTP Shortcuts | Simpler automation apps with web requests and notifications. | Not checked. |
| Signalboard | The Operator's own earlier app. | It already shows clocks, phone readings with the USB debugging tap, exchange rates and the exit address. *Find out:* what it still lacks if an assistant writes its configuration through a Skill. |
| **Monitors and dashboards that run elsewhere** | | |
| Home Assistant with its Android app | A self-hosted hub with sensors read from web sources, rules, alerts and dashboards. Its phone app adds widgets, notifications and the phone's own sensors. | Believed to need a server that is always on. Its widgets refresh about every 30 minutes by default. Setting it up is technical, though an assistant could write the configuration. |
| Page and feed watchers: changedetection.io, Distill, Visualping | Watch a page or a feed and notify when it changes. | Believed to watch one source at a time, with no combined status. |
| Workflow services: n8n, Zapier, IFTTT, Make | Fetch on a schedule, test a condition, notify. | They run in the cloud and have no home-screen card of their own. Several are believed to build a workflow from a prompt. |
| The status-feeds prototype | The Operator's own cloud service, which already produces the Donner report. | It works today and was built in an afternoon. It has no phone side beyond a web card, and each new report is new code. |
| **A one-off program each time** | | |
| A coding agent writes a small app or service for each report | How the Donner prototype was made. Pages that an assistant publishes or installs belong here too. | The cost of each one has fallen and keeps falling. *Find out:* whether a shared runtime is still worth having when every report can be its own small program. |
| **An app that already answers the one question** | | |
| Road, transit, currency and security apps | For example a road agency's app for chain controls, or a currency app's rate alert. | To be checked for each question the Operator really has. They do not combine, and each has its own idea of an alert. |

**What to watch in the near term.** For the assistants' widgets: notifications, more than one source or connected app,
the phone's own readings, sites that need a key, the end of the beta, and reaching more phones. Claude's widgets were
two weeks old when this was written.

**What the answer can do to this vision:**

- An alternative carries the Donner report and the phone strip well enough: AIBoard is not built.
- An existing app can run what an assistant designs: AIBoard shrinks to a Skill and a checker for that app.
- Gaps remain: those gaps become the Mission's statement of what AIBoard is for, in place of the present list.

**Already in doubt.** The Mission lists "no model call on a schedule" among the things the assistants do not cover.
Anthropic's page gives a refresh every 15 to 60 minutes but only 30 requests to Claude a day, so most refreshes cannot
be model calls. The list stays as it is until the evaluation is done.

**Worth noting in the same pass.** The first release assumes that a consumer chat app, on the phone, can read a raw
source, run a check and hand over a file. Nothing has confirmed it.

**Starting points:**
[Claude widgets on Android](https://support.claude.com/en/articles/18999073),
[Claude widgets announcement](https://claude.com/blog/make-widgets),
[Google: create custom widgets](https://support.google.com/android/answer/18956860),
[Tasker AI Generator (community site)](https://www.taskerpedia.dedyn.io/features/ai-generator),
[Nothing Essential Apps](https://techcrunch.com/2025/09/30/nothing-launches-ai-tool-for-building-mini-apps-using-prompts/),
[Home Assistant Android widgets](https://companion.home-assistant.io/docs/integrations/android-widgets).

### Smaller points

**For the Operator to decide:**

1. How does a Runner get from the chat app to the phone's Library? It has to work on the phone alone. What the chat apps
   allow decides the answer: a file or a link needs no server, while a connector probably needs a small one, which the
   first release otherwise does without.

**Decided for now:**

- **The name "Runner".** The Operator chose it on December 30, 2026 as the working name for what the user makes. It is
  simple, easy to say, and covers a report, an overview, a feed, an alert and a widget, on the phone and on Windows. It
  may still change.
  - *In this specification* a Runner is always the thing the user makes. The part of AIBoard that carries it out is the
    core, never "the runner".
  - *Considered:* Spotter (the closest alternative: better where an alert is the point, odd for a list or a clock),
    Reporter, Boardlet (the Operator's own idea), Lookout, Monitor (perhaps too technical), Beacon, Ticker, Scout, Peek,
    Vigil.
  - *Less liked:* Card, Board, Brief, Glance. "Widget" alone is too narrow, because a Runner can live in the Library
    only.
  - The design ideas were written before this choice. They call a Runner a widget, a feed or a Library item.

**Assumed in this draft from the arbiter's recommendations, not confirmed:**

- Installing a rebuilt Runner over an existing one updates it: placement, history and alerts are kept, the Slip shows
  only what changed in what it may access, and the previous version can be restored.
- The Skill suggests sensible defaults for the choices each Runner makes, such as about 30 days of history, a location
  rounded to the area, and one warning when a Runner with alerts can no longer check its source.
- The assistant can run the same checks as the Gate before the file reaches the phone, and can be given the phone's own
  report when something fails there.
