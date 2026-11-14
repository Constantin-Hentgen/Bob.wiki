Weather Alerts
==============

Running Coach warns you when the forecast threatens a planned session, and tells you when it clears. Alerts are built by the code in [`weather_alerts.py`](https://github.com/Constantin-Hentgen/Running-Coach/blob/main/running_coach/weather_alerts.py), without a model call.

### Which sessions are watched

Every [`RAIN_ALERT_CHECK_MINUTES`](Configuration#alert-check-interval), sessions starting within [`RAIN_ALERT_HOURS_AHEAD`](Configuration#alert-window) hours are checked, except:

* all-day events and events longer than 5 hours;
* events whose title contains a word from [`RAIN_ALERT_SKIP_KEYWORDS`](Configuration#skipped-keywords).

**Note:** Alerts need [`WEATHER_LOCATIONS`](Configuration#training-places), `RADICALE_URL` and `TELEGRAM_CHAT_ID`.

### Session place

The forecast used is the one of the session's place: the event's location field (filled by the coach when it plans), else a place name found in the title or description, else the first place in `WEATHER_LOCATIONS`.

### Hazards

The hourly forecast is read over the exact session slot.

| Hazard | Condition | Setting |
|---|---|---|
| ☔ Rain | peak probability and total amount over the slot | [`RAIN_ALERT_PROBABILITY`](Configuration#rain-probability-threshold), [`RAIN_ALERT_MIN_MM`](Configuration#rain-amount-threshold) |
| 🥵 Heat | peak "feels like" temperature [Since v3.0.0] | [`WEATHER_ALERT_HEAT_C`](Configuration#heat-threshold) |
| 💨 Wind | peak gusts [Since v3.0.0] | [`WEATHER_ALERT_GUST_KMH`](Configuration#wind-threshold) |
| 🧊 Ice | low temperature with snow, freezing rain or wet ground [Since v3.0.0] | [`WEATHER_ALERT_FREEZE_C`](Configuration#ice-threshold) |

### Hour-by-hour forecast

[Since v3.1.0]

The coach and [`/weather`](Commands#weather) see the forecast hour by hour, not only daily totals. Each day lists the hours it rains, and each planned session gets its weather computed by the code on its exact slot and place:

```text
dim 15/11 : 🌧️ pluie, 6.0–13.8°C, pluie 3.33 mm (78 %) : 12h–14h (1.3 mm), 16h–18h (0.7 mm), vent 21.9 km/h
🏃 Footing 8 km (dim 15/11 18:00–19:00, Travail) : sec (risque 35 %), ressenti 10°C, rafales 27 km/h
```

A session marked « sec » gets no rain during its slot, even on a rainy day, and the coach is told not to move it for the day's total. An hour counts as rainy from 0.1 mm.

### Alert message

An alert shows the session, the hazards at its place and the conditions at your other places:

```text
⚠️ Météo à surveiller sur ta séance « Fractionné 8×400 m »
- 📅 mar 10/11 18:30–19:30 (dans 31 h)
- 📍 Maison : ☔ pluie 80 %, 2.4 mm · 💨 vent rafales 62 km/h
- 📍 Travail : ✅ RAS, bonne alternative
```

« 🔁 Adapter » asks the coach to move or adapt the session; « 👍 Je garde » keeps it. You can also just reply, e.g. « décale-la à demain ».

### Repeats and all-clear

Each hazard is signalled once per session; a new hazard triggers a new alert, and a moved session is checked again. If every signalled hazard disappears, a « ✅ Bonne nouvelle » message follows once, at least one hour before the session.
