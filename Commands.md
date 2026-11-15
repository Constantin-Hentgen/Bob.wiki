Commands
========

Every Telegram command, defined in [`commands.py`](https://github.com/Constantin-Hentgen/Running-Coach/blob/main/running_coach/commands.py). All of them appear in Telegram's `/` menu. Commands marked "no model call" answer instantly from your data and cost nothing.

You don't need commands to talk to the coach: any text or voice message is a request (see [Coaching](Coaching)).

| Command | Aliases | Model call |
|---|---|---|
| [`/plan`](#plan) | | no |
| [`/load`](#load) | | no |
| [`/runs`](#runs) | | no |
| [`/weather`](#weather) | | no |
| [`/goals`](#goals) | | no |
| [`/memory`](#memory) | | no |
| [`/debrief`](#debrief) | | yes |
| [`/review`](#review) | | yes (planning model) |
| [`/briefing`](#briefing) | | yes |
| [`/shopping`](#shopping) | | yes |
| [`/list`](#list) | | no |
| [`/recipes`](#recipes) | | yes, once per list |
| [`/eat`](#eat) | | yes |
| [`/stock`](#stock) | | no |
| [`/nutrition`](#nutrition) | `/nutri` | no |
| [`/routes`](#routes) | `/parcours` | no |
| [`/newroute`](#newroute) | | no |
| [`/meme`](#meme) | | yes |
| [`/help`](#help) | `/start` | no |

### /plan

[Since v3.0.0]

Planned sessions for the next 7 days, grouped by day. Takes an optional number of days, capped at 45. E.g., `/plan 14`.

### /load

[Since v3.0.0]

Training load from Dreeve (CTL, ATL, TSB, acute:chronic ratio, rest days over 7 days) and the volume of the last 4 weeks.

### /runs

[Since v3.0.0]

Your last 5 runs from Dreeve.

### /weather

[Since v3.0.0]

The forecast for each place in [`WEATHER_LOCATIONS`](Configuration#training-places), with the hours it rains each day, then the weather of each session in the next 7 days on its exact slot [Since v3.1.0]. See [Weather Alerts](Weather-Alerts#hour-by-hour-forecast).

### /goals

[Since v3.0.0]

Your structured goals with their countdown. Goals are set in conversation; see [Coaching](Coaching#goals).

### /memory

Everything the coach remembers about you, by priority, with each memory's number. To correct one, write « oublie le #3 » or say what changed.

**Note:** The French alias `/memoire` was removed in v3.0.0.

### /debrief

[Since v3.0.0]

A debrief of your latest Dreeve run, like the [automatic one](Coaching#debriefs-and-check-ins), followed by the check-in if you haven't answered it yet. Read-only: the calendar is not changed.

### /review

[Since v3.0.0]

The [weekly review](Coaching#weekly-review) of the current week, on [`LLM_PLANNING_MODEL`](Configuration#planning-model).

### /briefing

[Since v3.0.0]

Runs the [morning briefing](Coaching#morning-briefing) now, including replanning the calendar.

### /shopping

[Since v3.0.0]

A shopping list for 7 days, sent as a checklist. Takes an optional number of days, capped at 14. E.g., `/shopping 3`. See [Meals and Nutrition](Meals-and-Nutrition#shopping-list).

### /list

[Since v3.0.0]

Shows the current shopping checklist again.

### /recipes

[Since v3.0.0]

Meal-prep recipes for the current shopping list. They are generated once per list and then shown again for free; `/recipes new` (or `nouvelles`, `autres`) generates different ones.

### /eat

[Since v3.0.0]

Three dish ideas for the meal you're about to eat, as buttons. See [Meals and Nutrition](Meals-and-Nutrition#eat).

### /stock

[Since v3.0.0]

What is in your kitchen stock, with how long ago each item was bought and, for fresh items, until when it keeps.

### /nutrition

[Since v3.0.0]

Today's meals and nutrients, today's needs vs intake, and the average of the last 7 well-logged days. Computed from the Ciqual table. See [Meals and Nutrition](Meals-and-Nutrition#nutrition).

### /routes

[Since v3.0.0]

Two or three running loops at your next session's distance and place (within 7 days), as maps and GPX files. Takes an optional place, distance in km and surface (`route`, `nature`, `mixte`). E.g., `/routes travail 8 nature`. See [Running Routes](Running-Routes).

### /newroute

[Since v3.0.0]

One loop you've never run. Same arguments as `/routes`; the place can be free text, e.g., `/newroute 10 route bois de vincennes`. [Since v3.1.0] A missing surface or distance is asked with buttons. See [Running Routes](Running-Routes#place-distance-and-surface).

### /meme

[Since v3.0.0]

An [iconic meme](Coaching#gifs) that sums up your training day, with one line. Needs [`GIPHY_API_KEY`](Configuration#giphy-api-key).

### /help

The command list, in the [bot's language](Configuration#bot-language).
