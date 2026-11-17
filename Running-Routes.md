Running Routes
==============

[Since v3.0.0]

`/routes` and `/newroute` find running loops that start and end at one of your training places, and send them as maps and GPX files to look at before running. [Changed in v6.0.0] The loops are traced by [Dora](Services), which runs in the same stack with its own BRouter: Bob picks the place, distance and surface, and sends Dora's maps, captions and GPX files.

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

**Note:** A free-text place is geocoded by Dora (with [Nominatim](https://nominatim.openstreetmap.org)), preferring results near your first place. If nothing matches, the coach says so; add the city to the name.

### How loops are built

[Changed in v6.0.0] Dora builds the loops: BRouter with a profile that favours deserted footpaths, parks and quiet streets, loops within a few percent of the distance, ranked for safety and calm (few cars, crowds, bikes and crossings), dead-end spurs cut out of the track, out-and-back loops dropped, and waymarked trails favoured. How it works in detail: [Dora's wiki](https://github.com/Constantin-Hentgen/Dora/wiki).

| Bob's surface | Sent to Dora as |
|---|---|
| Road (`route`) | `paved` |
| Trail (`nature`) | `unpaved` |
| Mixed (`mixte`) | `mixed` |

### What you receive

An album of maps with Dora's captions, such as `7,7 km · 82 % sans voitures ni foule · 47 traversées · D+ 21 m`, then an album of GPX files (`boucle-1-7,7km.gpx`…) to open in Telegram or any GPS app. Road loops show the paved share (`100 % bitume`), trail loops the unpaved share, and a loop with at least 15 % on waymarked routes says so. Captions follow [`BOT_LANGUAGE`](Configuration#bot-language). The map and the GPX file are drawn from exactly the same track.

### Never-run loops

`/newroute` sends your past Dreeve tracks to Dora, which keeps a loop with at least 80 % of new ground. If none qualifies, Dora returns the newest one and the coach says so. The tracks are not stored by Dora.

### When it fails

* Unknown place: « Je trouve pas « … » sur la carte ».
* Dora or its BRouter down, or no loop found: « J'ai pas réussi à tracer de boucle là, réessaie dans un moment ».

**Note:** Since v6.0.0, nothing goes to the public brouter.de: routing runs in your stack. A free-text place is still sent to nominatim.openstreetmap.org, and the map tiles come from tile.openstreetmap.org, both by Dora. See [Privacy and Safeguards](Privacy-and-Safeguards#what-is-sent-and-where).
