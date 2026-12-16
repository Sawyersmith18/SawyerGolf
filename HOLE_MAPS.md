# Adding Courses to the Hole Maps

`pro_hole_maps.csv` is built by `scripts/pro_hole_maps.py` from OpenStreetMap. Each run is incremental: courses that are already mapped are kept, and only new rows (plus earlier misses) are fetched.

## 1. Add the course to the request list

Append a row to `raw/hole_map_requests.csv` (in Carolina-scoreboard, or any CSV with the same columns):

| Column | What to put |
|---|---|
| `course` | The name exactly as it should appear in `pro_hole_maps.csv`. Put a sub-course in brackets, e.g. `Omni La Costa (Champions)`. |
| `location` | `City, State` or `City, Country`. Used for the name search. |
| `approx_lat`, `approx_lon` | Rough coordinates. Within a few km is fine. |
| `card_pars`, `card_yards` | Optional but recommended. Pars as one string (`454344534...`) and yards as a comma list. They turn on the scorecard check (below). |
| `osm` | Optional. Leave blank. Use it only to force a boundary (see step 4). |

The other columns (player, priority, and so on) are ignored. A row that names two courses with ` / ` is skipped. Give each course its own row instead.

## 2. Run the script

```
python3 scripts/pro_hole_maps.py <requests.csv> pro_hole_maps.csv pro_hole_maps_report.csv
```

Add `--all` to rebuild every course from scratch.

**Where it can run:** anywhere with Python 3, `curl`, and access to `api.openstreetmap.org` and `nominatim.openstreetmap.org`. A laptop works, and so does Claude's cloud workspace once those two hosts are allowed. It doesn't need Overpass or BlueGolf. Overpass doesn't respond from Claude's workspace, and BlueGolf only loads in a real browser. Calls run one at a time with a pause, so plan on 20–60 seconds per new course. Answers are cached in `$OSM_CACHE` (default `/home/user/osm/pro/`).

**How it finds each course:**
1. It looks for golf course boundaries near the coordinates and picks the best name match.
2. If that fails, it searches the name with Nominatim.
3. It keeps the numbered holes inside the boundary, plus fairways, greens, bunkers, tees, and water near them.
4. It writes points in yards from the boundary's centre (x east, y north).

## 3. Read the report

`pro_hole_maps_report.csv` has one row per requested course:

- **status:** `ok` (18 holes), `partial` (some holes), `none` (no holes), or `skipped` (two courses in one row).
- **osm / osm_name / matched_by / km_from_given:** the boundary used and how it was found. A match more than about 5 km away is worth a glance.
- **card_fit:** with card columns, the share of holes whose mapped length fits the card's pattern (0–1). It's used to choose between routings on resorts with several courses. Below 0.6, the status becomes `mismatch` (probably the wrong course or routing). `nines` says `swapped` when the map numbers the nines the other way round.
- **notes:** flags shared boundaries ("area holds 2 routings…") and holes drawn twice.

## 4. Fix misses

- **Wrong course matched, or no course found:** look the course up on [openstreetmap.org](https://www.openstreetmap.org), click its outline, and copy the id (e.g. `way/123456` or `relation/7891011`) into the row's `osm` column. Then run again.
- **"Course area found, but no holes are drawn":** OpenStreetMap has no hole lines there yet. You can draw them in the OpenStreetMap editor as `golf=hole` ways with `ref=1`…`18`, running tee to green. On the next run the course fills in.
- **Shared boundary (two or more courses in one area):** the script splits the holes into routings by linking each green to the nearest next tee. It picks routing A for the first row that asks and B for the next. If it picked the wrong one, tag the holes with `golf:course:name` in OpenStreetMap so the script can filter by name.
- **No boundary of its own (like Bandon Dunes):** add an entry to `SPECIAL` in the script with the resort's area and a "home" point near the clubhouse.

Map data © OpenStreetMap contributors, ODbL.
