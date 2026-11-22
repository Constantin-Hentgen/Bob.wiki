Coaching
========

How the coach plans your training, remembers you and reports on your runs. Everything here happens in conversation or on a schedule; [Commands](Commands) are shortcuts.

### Talking to the coach

Write or speak in the [bot's language](Configuration#bot-language) (French by default). Messages sent within a few seconds of each other are answered together.

```text
Planifie ma semaine prochaine, 4 séances
Je suis crevé, allège demain
Comment s'est passé mon fractionné d'hier ?
```

Replies come as a few short messages, one idea each, with a short typing pause between them [Since v3.0.0].

### Voice notes

[Since v3.0.0]

Send a voice note instead of text. It is transcribed on your server with faster-whisper, echoed back as `🎙️ « … »` so you can check it, then handled like text. Notes over 5 minutes are refused. See [`WHISPER_MODEL`](Configuration#voice-model).

### Calendar planning

The coach creates, moves, edits and deletes sessions in the calendar from [`CALDAV_URL`](Configuration#training-calendar-url). Every write is read back from the server; a write that fails or doesn't read back correctly is reported in one plain sentence under the reply.

**Note:** Past events are never edited or deleted, and events are identified by UID, never by title. See [Privacy and Safeguards](Privacy-and-Safeguards#safeguards).

### Proposals

[Since v3.0.0]

When the coach suggests a change instead of making it (debriefs, reviews, weather), each proposal arrives in its own message:

```text
💡 On décale le fractionné de mardi à mercredi soir ?
[✅ Oui, vas-y] [✏️ Modifier] [❌ Non]
```

« Oui, vas-y » applies it, « Modifier » lets you say what to change, « Non » keeps the plan. Each button works once. The coach only proposes changes for today, tomorrow and the day after.

### Goals

[Since v3.0.0]

Races and health targets are stored as structured goals with a date, a target and a priority (A = main goal). The plan is built backward from the main goal, and the countdown is in every reply and in `/goals`.

```text
Semi de Paris le 7 mars, je vise 1h45
```

### Memory

Lasting facts (preferences, habits, constraints, health, gear) [Changed in v7.0.0: the `nutrition` category is removed; existing food memories stay readable] are remembered without asking, one memory per topic, ordered by priority: rules, strong preferences, hints [Since v3.0.0]. They are applied to every plan. `/memory` lists them; « oublie le #3 » removes one. Limits: 80 memories of 300 characters.

### Morning briefing

[Changed in v7.0.0] On demand only: [`/briefing`](Commands#briefing) runs it now. It is no longer sent on a schedule, because Bob never writes first except for [debriefs and check-ins](#debriefs-and-check-ins).

The coach reviews load, check-ins, weather and goals, replans the next [`PLANNING_HORIZON_DAYS`](Configuration#planning-horizon) days, and sends a one- or two-line note about today only [Changed in v3.0.0].

### Debriefs and check-ins

This is the only thing Bob sends on its own. A few minutes after a new run appears in Dreeve (checked every [`ACTIVITY_POLL_MINUTES`](Configuration#new-run-check-interval)), the coach reacts in one or two short messages: the run vs the plan and your history, and what matters next. Changes are only proposed. If the model fails or takes more than 5 minutes, you still get the run's raw figures.

Then a check-in [Since v3.0.0]: how the run felt with one tap from **0 (dead) to 10 (easy as walking)** [Changed in v3.3.0, was effort 1 to 10 with 10 = all out; older check-ins are converted], then your legs (🟢 Fraîches, 🟡 Normales, 🟠 Lourdes, 🔴 Douleur). Pain triggers a follow-up question. The last 14 days of check-ins are in every reply.

The legs answer turns the check-in message into a recap (« Ressenti 7/10 · jambes : fraîches ✅ ») instead of sending a thank-you [Changed in v7.0.0].

To correct a past feeling, just say so (« en fait mardi c'était un 6 », « jambes lourdes plutôt »). The coach sees each check-in's id in its context and calls the `set_run_feeling` tool, which replaces the stored feeling and/or legs for that run; the change is saved in the state file like the original answer [Since v7.0.0]. A value outside 0 to 10 or an unknown run is refused, and nothing changes.

**Note:** The first check after a fresh install only records your latest run as a reference; it is not debriefed. See [Known Limitations](Known-Limitations#first-run-not-debriefed).

### Weekly review

[Since v3.0.0]

[Changed in v7.0.0] On demand only: [`/review`](Commands#review) runs it now; it is no longer sent every week.

The code counts planned vs done for the week (a planned session counts as done if a run exists that day), then the [planning model](Configuration#planning-model) reviews the week and the next one. Changes come as [proposals](#proposals).

### GIFs

[Since v3.0.0]

With [`GIPHY_API_KEY`](Configuration#giphy-api-key), Bob may send a GIF to open or close a conversation, at most one per session (a session ends after 90 minutes of silence), and never on a serious topic. `/meme` asks for one on purpose.

[Since v3.3.0] GIFs are **iconic reaction memes**, the ones people actually send each other on Reddit, Twitter or Discord, not random clips. They come from a [curated catalogue](https://github.com/Constantin-Hentgen/Bob/blob/main/bob/memes.py). Each meme lists the situations it fits:

| Meme | Sent when |
|---|---|
| *This is fine* | Everything goes wrong but you carry on: downpour on long-run day, overloaded week |
| DiCaprio raising his glass | Personal record, goal reached, key session nailed |
| Homer backing into the bushes | A session quietly skipped, a discreet comeback |
| Forrest Gump running | A long streak, huge volume, a very long run |
| SpongeBob exhausted | Dead legs after a hard session or a race |
| Gandalf, *You shall not pass* | Rest day enforced |
| Joey doesn't share food | A big, well-earned meal |
| …and about 20 more | Surprised Pikachu, Michael Scott's « No », Rocky, Baby Yoda sipping, Mr Bean waiting… |

Each meme points to hand-picked GIPHY GIFs (its canonical version), so the GIF is always the meme itself. If no meme fits, Bob sends none. French-only memes (Kaamelott's « C'est pas faux ») are offered only with `BOT_LANGUAGE=fr`.
