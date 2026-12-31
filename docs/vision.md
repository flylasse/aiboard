# Vision: AIBoard

**Status:** Draft for the Operator's review, 2026-12-30.

This vision is drawn from the [initial design ideas](brainstorming/initial-design-ideas.md) and follows the most
recent decision on every point. Points the Operator has not ruled on are listed under [Open points](#open-points),
not settled here.

## Mission

Some questions matter many times a day: is my train late, has the exchange rate dropped, is USB debugging still on?
The answers are scattered over agency sites, data services and the phone's own settings. An AI assistant can find and
combine them, but its answer sits in a chat, ages without saying so, and costs a model call each time it is asked
again. A widget app that can be configured for anything asks its user to work like a developer.

AIBoard is the Android app that keeps such answers live. The user designs an **Item** in conversation with the AI
assistant of their choice, helped by a **Skill** that AIBoard supplies. They install the Item on their phone, and from
then on AIBoard runs it there: it reads the sources, turns them into facts by fixed rules, shows them in a searchable
**Library** and on the home screen, sends alerts, and says plainly when it no longer knows.

The assistant does the thinking once, while the Item is being made. The phone then does the same thing every time,
at no model cost unless the Item needs a model to put changed facts into words.

AIBoard does not compete with the assistants. Chatting, searching, designing and previewing are theirs, and so,
increasingly, are simple home-screen widgets. AIBoard takes what they do not cover: several sources reduced to facts by
code, alerts when a value crosses a line, the phone's own readings and settings, private data that stays on the phone,
and no model call on a schedule.

## Target users

- **The Operator** runs AIBoard on their own phone and is its first and only user for now. They are at ease with an AI
  assistant and with a one-time technical setup step, but should never have to find a data path, write a parser or
  rebuild the app to get a new Item. They need to trust what a glance tells them.
- **A later user** installs a published AIBoard. They are not served by the first release, but nothing in it may stand
  in the way of a store release.

The AI assistant is not a user, but it is where Items are made. That means the ordinary chat apps people already use,
with their skills and connectors, and not only coding tools for developers. It also means any capable assistant, not one
provider's.

## Goals

- **Describe it, don't configure it.** The Operator says what they want in plain words, to the assistant. The assistant
  proposes where the data comes from, how often it is read, whether a model is needed and what it will look like. The
  Operator can redirect any of it, including "get this from source X". Questions are asked only when the answer changes
  cost, privacy or meaning.
- **Each Item decides its own behaviour.** What to do when a source or a model does not answer, when to warn, how long to
  keep history, when to refresh and how exact a location to use depend on what the Item is for. The Operator and the
  assistant settle them while designing it. AIBoard offers the choices and carries them out; it sets only the few rules
  that hold for every Item, such as consent and never showing old data as fresh.
- **A new Item never needs a new app release.** Only a new way of reading data, or a new phone reading, does.
- **Never state something false.** Rules in code decide a status, a direction, a quantity and every alert. A model's
  words never do. Freshness is judged by the data's own time, not by whether the source answered. A failed read is not
  shown as "nothing to report", and an old answer is never shown as a fresh one.
- **Two Items never disagree about the same thing.** Items that use the same source data share the same facts, one
  reading of the source, and one repair.
- **Pay for thinking once.** An Item that only shows data or phone readings can never call a model at run time. Whether
  an Item needs a model is decided while it is designed. One that does calls it only when the facts it describes have
  changed, within spending limits the Operator sets. Without an AI key it shows an error that says so. What it does when
  the budget is spent or the provider does not answer is part of its design.
- **Nothing runs without consent.** Before an Item is saved, the phone checks it (the **Gate**) and shows one screen in
  plain words (the **Slip**): what it reads, which phone readings and permissions it uses, what a tap can open or
  change, and what a model may be sent. The phone enforces what was approved. An Item that wants more later has to
  ask again.
- **Answer "why does it say that?"** For any Item the Operator can see which source said what, as of when, and which
  rule decided. They can also see states that are not happening today, such as a value crossing its limit, and try the alert.
- **An honest no.** A request that cannot be met lawfully, reliably or within Android's rules gets a short reason and
  the nearest thing that can be done. AIBoard never fakes data and never reads a source that forbids it.
- **Good to look at, reliable first.** Items look designed, not configured. Where looks conflict with working taps,
  readable text or a truthful age, reliability wins.

## Scope

### In scope

The first release, called *Wire, Glass & Skill* in the design ideas, runs entirely on the phone.

- **Making an Item in a consumer chat app**, on the phone or on a computer. A Skill lets the assistant design an Item with
  the Operator, show a likeness of it, and produce it in a form the phone can install. No coding tool, command line or
  computer is needed.
- **Installing an Item.** The Gate and the Slip, then the Library. Taps, phone readings, permissions and alerts can only
  be tried after installing, so the Operator can rehearse them before placing the Item on the home screen.
- **Changing an Item by rebuilding it** in the assistant and installing it again.
- **The Library.** Every Item the Operator owns, searchable and with current data. An Item can live there alone;
  placing it on the home screen is a choice, and removing it from the home screen does not delete it.
- **Home-screen widgets**, from a single value to a status card with several sections, a long list, a live clock or a
  rotated strip, with separate things to tap inside one widget.
- **Reading data** from public web sources that need no key, from still images such as webcams, and from the phone
  itself: battery, network, VPN, exit address, USB debugging, location, next alarm, calendar, steps.
- **Mixing** sources that change at different speeds in one Item, each read at its own pace, with refresh on demand.
- **Acting on the phone** from a widget: opening the right settings page or, where Android and the Operator's setup
  allow, switching the setting and confirming the result.
- **Alerts** when a fact changes or crosses a value, decided by rules on the phone. They belong to the Item, so they
  work when it is not on the home screen.
- **History**, enough for "what changed lately" and for small charts.
- **Noticing a changed or broken source** and saying so on the Item. The repair is a rebuild in the assistant.
- **Model-written text** at run time, for Items designed to need it, such as one that distils ten sources into a short
  comment. It is paid with the Operator's own AI key, entered in the app. The Slip says when an Item needs a key. Items
  that only fetch and show data work without one.
- **Backup** of an Item as a single file that holds no secrets.

### Later

These are wanted, or possible, but not part of the first release. The first release must leave room for them.

- **Sources that need a key or a sign-in**, with the secret held on the Operator's own device and never
  shown to a model.
- **Changing an Item inside the app** instead of rebuilding it.
- **The same Library on a Windows desktop**, in an application of its own, for Items that do not depend on the phone.
  Whether it runs Items itself or shows what the cloud has worked out is left open.
- **Running chosen Items around the clock in the cloud**, opted into per Item. This is the cure for alerts that a
  sleeping phone delivers late, and it leaves the phone and the desktop with little more to do than show the result.
- **Actions on systems outside the phone**, such as smart-home controls or webhooks.
- **Sharing Items between people.** Installing one's own Item from one's own assistant is not sharing, and is in the
  first release.
- **A store release.**

### Out of scope

- **An AI authoring studio in the app.** No prompt bar, no conversational editing, no in-app design agent. This was the
  centre of the first ideas and was dropped.
- **A general AI assistant**, or prompts re-run on a timer.
- **Letting an AI model judge, while an Item runs, what is true or when to alert.** A status, a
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
- **Personal data stays on the phone.** It goes to a model, another service or another place where Items run only if the
  Operator allows it for that Item. Secrets never reach a model.
- **Outside content is data, never instructions.** Nothing a web page says can widen what an Item may do.
- **Independent of any one AI provider**, for making Items and for wording them at run time.
- **One shared core, light clients.** What is the same everywhere is kept apart from what belongs to one platform, from
  the first release on. Nothing for Windows or the cloud is built now, but adding either must not mean remaking Items or
  rewriting the core.
  - *An Item* is described without reference to Android. It says which phone readings it needs, so it is clear where
    else it could run.
  - *The core* turns source data into facts, applies the rules, decides alerts and checks Items. It does not depend on
    Android, a screen or a particular place to run.
  - *A client* shows facts and handles what only its platform can do, such as widgets, notifications, phone readings
    and background scheduling. It holds no rules of its own about what is true.
  - *Showing an Item and running it are separate*, so that a client can later show facts that were worked out elsewhere.
- **Small enough for one person** to build and maintain with AI coding tools. Signalboard is the warning.
- **Specification first.** AIBoard is developed with the AI Unified Process. The specification in `docs/` is the source
  of truth, and the design ideas are evidence of intent.

## Success measures

These are proposed in this draft, mostly from the tests the design ideas ask for.

- The Operator keeps several Items in daily use and makes new ones without a developer changing the app.
- The Operator can make very different Items: a single value, a long list, a strip of phone readings with things to tap,
  a chart, and a comment distilled from many sources.
- An Item that combines many unfamiliar sources can be made through the Skill without anyone writing its rules by hand,
  and runs on the phone alone at a data and battery cost the Operator accepts.
- Items without model wording make no model calls, and showing the same facts in a second place adds no reads, no model
  calls and no extra alerts.
- No Item is found showing old data as fresh, or a wrong status. Faults planted on purpose, such as swapped values or
  an outdated timestamp, are caught before the Item can be saved.
- The same Item, given the same saved data, produces the same facts and alerts on a computer as on the phone.
- When a source changes its format, the Item says so before the Operator finds out some other way.
- Someone who is not a developer can make an Item in a chat app on the phone and install it there, without a computer.
- Chat apps from at least two providers can make an Item that passes the Gate.

## How the vision got here

| Stage | What it settled |
|---|---|
| **Signalboard** | A capable widget app, but every new kind of data meant wiring, scripts or a rebuild. It proved that the phone's own readings, clocks and settings are worth having. |
| **The I-80 Donner Pass prototype** | An afternoon's work showed that official sources, fixed rules and a sparing use of a cheap model make a better card than a general-purpose app. |
| **First brief, December 28** | One prompt becomes a fixed data fetch and, where needed, a fixed model step. The app itself was to be the place to type the prompt. Eleven use cases and the phone-only first release date from here. |
| **Proposals and reviews, December 28–29** | Four models converged: facts first, code states the status, native widgets instead of pictures of web pages, tests that stay with the Item. |
| **Operator's answers, December 29** | Reliability over looks, the phone's limits accepted, and the Library as the home of every Item, with the home screen as optional placement. |
| **Clarification, December 30** | AIBoard works alongside the AI assistants. Items may come from one, and are described so that they can later run and appear elsewhere. |
| **Decision, later on December 30** | The in-app Prompt Studio is dropped: the assistants already do that and have begun making simple widgets themselves. Making happens there; running, showing, alerting and guarding happen here. |

## Open points

**For the Operator to decide:**

1. How does an Item get from the chat app to the phone's Library? It has to work on the phone alone. What the chat apps
   allow decides the answer: a file or a link needs no server, while a connector probably needs a small one, which the
   first release otherwise does without.
2. What is an "Item" called in the app? The word has to cover a report, an overview, a feed, an alert and
   a widget, on the phone and on Windows. "Item" is a placeholder until this is decided.
   - *Suggestions so far:* Boardlet (the Operator's own idea), Lookout, Monitor (perhaps too technical), Beacon, Ticker,
     Scout, Peek, Vigil.
   - *Less liked:* Card, Board, Brief, Glance. "Widget" alone is too narrow, because an Item can live in the Library only.

**Assumed in this draft from the arbiter's recommendations, not confirmed:**

- Installing a rebuilt Item over an existing one updates it: placement, history and alerts are kept, the Slip shows only
  what changed in what it may access, and the previous version can be restored.
- The Skill suggests sensible defaults for the choices each Item makes, such as about 30 days of history, a location
  rounded to the area, and one warning when an Item with alerts can no longer check its source.
- The assistant can run the same checks as the Gate before the file reaches the phone, and can be given the phone's own
  report when something fails there.
