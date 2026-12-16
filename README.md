# Sawyer Golf

2026 golf year in review dashboard. Open index.html or the GitHub Pages site.

Course shapes: (c) OpenStreetMap contributors, ODbL. Weather: Open-Meteo.

## Pro hole maps

`pro_hole_maps.csv` has hole paths and course features (fairway, green, bunker, tee, water) for the courses in Carolina-scoreboard's `raw/hole_map_requests.csv`. It uses the same format as the dashboard's holeMaps: `course, hole, kind, near, pts`, with points in yards from the course centre (x east, y north). A `source` column names the OpenStreetMap boundary and way. `pro_hole_maps_report.csv` lists every requested course with its status (ok, partial, none, skipped), what it matched, and notes. Built by `scripts/pro_hole_maps.py`. Map data © OpenStreetMap contributors, ODbL.
