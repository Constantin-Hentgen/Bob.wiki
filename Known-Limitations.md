Known Limitations
=================

What Running Coach does not do, or does only approximately. Most of these are design choices for a single-user, self-hosted bot.

### Languages

The coach speaks French or English ([`BOT_LANGUAGE`](Configuration#bot-language)) [Changed in v3.2.0]. In English:

* Dates are written day/month (`Sun 15/11`) and prices in euros.
* Food lookups go through the French Ciqual table: the coach translates food names, so an unusual dish may match a less precise entry.
* Log lines, memory categories and Telegram command aliases (`/nutri`, `/parcours`) stay in French.

Adding a language means translating `running_coach/locales/en.py` into a new module; see [Contributing](Contributing#add-a-language).

### Single user

One instance serves one Telegram chat ([`TELEGRAM_CHAT_ID`](Configuration#telegram-chat-id)), with one memory, one calendar and one food log. Messages from other chats are ignored.

### First run not debriefed

The first new-run check after a fresh install (no state file yet) records your latest Dreeve run as a reference and does not debrief it. Later runs are debriefed. See [Coaching](Coaching#debriefs-and-check-ins).

### Recurring calendar events

Recurring events (RRULE) are not expanded: only the master event is read, at its original date. The coach itself creates single events.

### Missed schedules

Scheduled jobs that are missed while the bot is down run late only within a grace period (one hour for the daily and weekly jobs, 30 minutes for meal questions, 15 minutes for meal suggestions); older ones are skipped. A meal question postponed after you picked a dish is lost if the bot restarts in the meantime.

### Model behaviour

The coach is a language model. The code checks what it can (calendar writes are read back, failures are reported by the code, a claimed calendar change without a write gets a warning, replies that dodge, are empty or too long are retried), but its advice is not verified.

**Note:** It is not medical advice. Pain and injuries are taken into account in planning, but see a professional.

### Nutrition estimates

Nutrients are computed from the Ciqual table, but portions are the model's estimates, and foods not found in Ciqual are left out of the totals. Energy needs (Mifflin-St Jeor × 1.4 plus run calories) are an estimate. See [Meals and Nutrition](Meals-and-Nutrition#nutrition).

### Recipes

Wikibooks matches are approximate: the coach only uses a recipe when it fits, otherwise writes its own. After a rate-limit response, lookups pause for 10 minutes.

### Routes

Loops depend on the public brouter.de service and are built from a simple shape (place → two points → place), so some areas give few good options. Crossings are counted from what OpenStreetMap maps (pedestrian crossings, traffic lights), and "community-validated" means waymarked hiking routes in OpenStreetMap: no popularity data (such as heatmaps) is used, because none is open. "Never run" is judged on a grid of about 30 m from your Dreeve tracks. See [Running Routes](Running-Routes).

### Timeouts

A message that takes more than 240 seconds (model and tools together) stops with « ⚠️ J'ai eu un bug en route 🥲 Réessaie ? ». See [Error Messages](Error-Messages#telegram).
