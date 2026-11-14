Running Routes
==============

[Since v3.0.0]

`/routes` and `/newroute` find running loops that start and end at one of your training places, and send them as maps and GPX files to look at before running. The logic is in [`routes.py`](https://github.com/Constantin-Hentgen/Running-Coach/blob/main/running_coach/routes.py).

### Place, distance and surface

Both commands take, in any order, a distance in km, a surface and a place. The place is a name from [`WEATHER_LOCATIONS`](Configuration#training-places) (case-insensitive) or, [Since v3.1.0], any place in free text:

```text
/routes
/routes travail 8 nature
/newroute 10 route bois de vincennes
```

| Surface | Words | What is favoured |
|---|---|---|
| Road | `route`, `bitume`, `road` | Paved, quiet ways with the fewest street crossings |
| Trail | `nature`, `trail`, `chemins`, `terrain` | Unpaved paths, tracks and parks |
| Mixed | `mixte`, `mixed` | The quietest loop, whatever the surface (the `/routes` default) |

What you don't give comes from your next session in the calendar, today or tomorrow: its location field, and a distance like « 6,5 km » in its title. A location that isn't one of your places is looked up on the map [Since v3.1.0]. The distance is kept between 2 and 30 km.

[Since v3.1.0] `/newroute` asks for what is still missing with buttons: the surface (🛣️ Route / 🌲 Nature / 🔀 Mixte), then the distance (5 to 15 km). `/routes` doesn't ask: it uses the first place, 6 km and mixed.

**Note:** A free-text place is geocoded with [Nominatim](https://nominatim.openstreetmap.org), preferring results near your first place. If nothing matches, the coach says so; add the city to the name.

### How loops are built

Each loop goes from the place to two points at a radius fitted to the distance, then back, routed by [BRouter](https://brouter.de) with its hiking profile, which prefers footpaths, parks and quiet streets. Several orientations are tried in parallel within a 45 s budget; a loop is refitted once if it is more than 12 % off the distance.

Loops are scored on the distance error and on the chosen surface:

* **road**: share of paved ways, quiet ways and small streets, minus busy roads and the number of street crossings per km (pedestrian crossings and traffic lights mapped in OpenStreetMap) [Since v3.1.0];
* **trail**: share of unpaved ways (by OSM `surface`, or paths, tracks and bridleways when it is missing) [Since v3.1.0];
* **mixed**: share of quiet ways (paths, footways, cycleways, pedestrian streets) and small streets vs busy roads.

[Since v3.1.0] Loops that double back on themselves (out-and-back sections, U-turns) are dropped whenever another loop is available. Loops on waymarked hiking routes mapped by the OpenStreetMap community get a bonus. `/routes` keeps the best 2–3 with clearly different orientations.

### What you receive

An album of maps (OpenStreetMap tiles) with captions such as `6,2 km · 100 % chemins et rues calmes · D+ 21 m`, then an album of GPX files to open in Telegram or any GPS app. Road loops show the paved share and the number of crossings (`5,9 km · 100 % bitume · 100 % voies calmes · 53 traversées`), trail loops the unpaved share, and any loop with at least 15 % on waymarked routes says so (`31 % sur sentiers balisés`).

### Never-run loops

`/newroute` compares candidate loops with all your past Dreeve tracks on a grid of about 30 m, and keeps a loop with at least 80 % of new ground. If none qualifies, it sends the newest one and says so.

**Note:** Route search sends your start point (home or work coordinates) to brouter.de, and a free-text place to nominatim.openstreetmap.org. See [Privacy and Safeguards](Privacy-and-Safeguards#what-is-sent-and-where).
