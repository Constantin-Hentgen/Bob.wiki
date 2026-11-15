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
| Road | `route`, `bitume`, `road` | The most deserted loop on paved ways |
| Trail | `nature`, `trail`, `chemins`, `terrain` | Unpaved paths, tracks and parks |
| Mixed | `mixte`, `mixed` | The most deserted loop, whatever the surface (the `/routes` default) |

What you don't give comes from your **next running session** in the calendar, within 7 days [Changed in v3.3.0, was today or tomorrow]:

* **Place**: the session's location field. A location that isn't one of your places is looked up on the map [Since v3.1.0].
* **Distance**: a distance like « 6,5 km » in its title, otherwise in its description. If there is none but the title gives a duration (« Footing 45 min »), the distance is the duration at the pace in the description (« 7:00-7:15/km »), or at 6:30/km.
* The distance is kept between 2 and 30 km.

The first message names the session the loop is for (« Pour ta séance de mardi 12:00 (🏃 Footing facile 5 km) : »).

A running session is an event with 🏃 or a distance in its title. [Since v3.3.0] Weekly summaries (📊), bib pickups (🎽) and races (🏁) are skipped, even with « km » in their title.

[Since v3.1.0] `/newroute` asks for what is still missing with buttons: the surface (🛣️ Route / 🌲 Nature / 🔀 Mixte), then the distance (5 to 15 km). `/routes` doesn't ask: without a session, it uses the first place, 6 km and mixed.

**Note:** A free-text place is geocoded with [Nominatim](https://nominatim.openstreetmap.org), preferring results near your first place. If nothing matches, the coach says so; add the city to the name.

### How loops are built

Each loop goes from the place to two points at a radius fitted to the distance, then back, routed by [BRouter](https://brouter.de) with its hiking profile, which prefers footpaths, parks and quiet streets. Several orientations are tried in parallel within a 45 s budget; the radius is refitted (up to 3 BRouter calls per orientation) until the loop is within 5 % of the distance [Changed in v3.3.0, was 12 %].

Loops are scored on the distance error, then on **safety and calm: where you meet no one** [Changed in v3.3.0]. Whatever the surface, a loop gains for its share of deserted ways (paths, tracks, bridleways, footways) and loses for:

* streets with cars, and even more for busy roads;
* crowds and bikes: pedestrian streets, living streets, cycleways, and paths tagged `bicycle=designated` (shared with bikes);
* street crossings per km (pedestrian crossings and traffic lights mapped in OpenStreetMap).

Then the chosen surface adds its own share:

* **road**: paved ways [Since v3.1.0];
* **trail**: unpaved ways (by OSM `surface`, or paths, tracks and bridleways when it is missing) [Since v3.1.0];
* **mixed**: nothing more.

Only the loops BRouter proposes are re-ranked: in a dense city, even the best loop can cross many streets, and the caption says how many.

### The GPX is the map

[Since v3.3.0] When a turning point lands in a dead end (a motorway slip road, a cul-de-sac, a private yard), BRouter goes there and comes back on the same way. On a map that spur is drawn over itself and can't be seen, but a watch following the GPX would send you down it. The coach detects these out-and-back spurs (the track comes back within 30 m of where it was, on the same way, after 60 m to 2 km) and cuts them out, so the loop passes the dead end's entrance without going in. The distance and every caption are recomputed on the remaining track. A loop that still has a spur is never sent.

The map and the GPX file are drawn from exactly the same points.

### Scoring

[Since v3.1.0] Loops that double back on themselves (out-and-back sections, U-turns) are dropped whenever another loop is available. Loops on waymarked hiking routes mapped by the OpenStreetMap community get a bonus. `/routes` keeps the best 2–3 with clearly different orientations.

### What you receive

An album of maps (OpenStreetMap tiles) with captions such as `7,7 km · 82 % sans voitures ni foule · 47 traversées · D+ 21 m`, then an album of GPX files to open in Telegram or any GPS app. Road loops show the paved share and the number of crossings (`5,9 km · 100 % bitume · 64 % sans voitures ni foule · 53 traversées`), trail loops the unpaved share, and any loop with at least 15 % on waymarked routes says so (`31 % sur sentiers balisés`).

### Never-run loops

`/newroute` compares candidate loops with all your past Dreeve tracks on a grid of about 30 m, and keeps a loop with at least 80 % of new ground. If none qualifies, it sends the newest one and says so.

**Note:** Route search sends your start point (home or work coordinates) to brouter.de, and a free-text place to nominatim.openstreetmap.org. See [Privacy and Safeguards](Privacy-and-Safeguards#what-is-sent-and-where).
