Weather Alerts
==============

[Removed in v7.0.0] Bob no longer sends automatic weather alerts. It never writes first, except the [debrief and check-in](Coaching#debriefs-and-check-ins) after a new run. The « 🔁 Adapter » and « 👍 Je garde » buttons and the « ✅ Bonne nouvelle » message are gone, along with `RAIN_ALERT_CHECK_MINUTES` and `RAIN_ALERT_HOURS_AHEAD` (see [Removed alert and schedule settings](Configuration#removed-alert-and-schedule-settings)). The old `weather_alerts` key stays in the state file, unused.

What remains is on demand: [`/weather`](Commands#weather), and the coach's awareness of the thresholds in its context, so it can flag rain, heat, wind or ice on a session when you talk to it. Forecasts are built by the code in [`weather_alerts.py`](https://github.com/Constantin-Hentgen/Bob/blob/main/bob/weather_alerts.py), without a model call.

**Note:** This needs [`WEATHER_LOCATIONS`](Configuration#training-places) and a calendar (`CALDAV_URL`).

### Session place

The forecast used is the one of the session's place: the event's location field (filled by the coach when it plans), else a place name found in the title or description, else the first place in `WEATHER_LOCATIONS`. Events whose title contains a word from [`RAIN_ALERT_SKIP_KEYWORDS`](Configuration#skipped-keywords), all-day events and events longer than 5 hours are not flagged.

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
