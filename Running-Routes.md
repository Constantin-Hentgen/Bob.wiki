Running Routes
==============

[Since v3.0.0]

`/routes` and `/newroute` find running loops that start and end at one of your training places, and send them as maps and GPX files to look at before running. The logic is in [`routes.py`](https://github.com/Constantin-Hentgen/Running-Coach/blob/main/running_coach/routes.py).

### Place and distance

Both commands take an optional place name (from [`WEATHER_LOCATIONS`](Configuration#training-places), case-insensitive) and an optional distance in km:

```text
/routes
/routes travail 8
/newroute maison 10km
```

Without arguments, the place and distance come from today's session in the calendar (its location field, and a distance like « 6,5 km » in its title). Otherwise the first place and 6 km are used. The distance is kept between 2 and 30 km.

### How loops are built

Each loop goes from the place to two points at a radius fitted to the distance, then back, routed by [BRouter](https://brouter.de) with its hiking profile, which prefers footpaths, parks and quiet streets. Several orientations are tried in parallel within a 45 s budget; a loop is refitted once if it is more than 12 % off the distance.

Loops are scored on the share of quiet ways (paths, footways, cycleways, pedestrian streets) and small streets vs busy roads, the distance error, and how much of the route doubles back. `/routes` keeps the best 2–3 with clearly different orientations.

### What you receive

An album of maps (OpenStreetMap tiles) with captions such as `6,2 km · 100 % chemins et rues calmes · D+ 21 m`, then an album of GPX files to open in Telegram or any GPS app.

### Never-run loops

`/newroute` compares candidate loops with all your past Dreeve tracks on a grid of about 30 m, and keeps a loop with at least 80 % of new ground. If none qualifies, it sends the newest one and says so.

**Note:** Route search sends your start point (home or work coordinates) to brouter.de. See [Privacy and Safeguards](Privacy-and-Safeguards#what-is-sent-and-where).
