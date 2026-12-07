# Ellsworth Area Map

Interactive map of Ellsworth AFB and everything within 400 miles: base services, medical, neighborhoods, food, nightlife, parks, hiking, fishing, hunting land, skiing, casinos, sports and history. Each point has a fact-only description, a website link and the drive time from the main gate.

**Open the map:** https://carsten17.github.io/ellsworth-map/

No login is needed to view it.

## Editing

- Places live in `data/points.json`. Each place has: `c` (category number), `i` (number within the category), `n` (name), `ll` ([latitude, longitude]), `note` (short note in the list), `desc` (pop-up description), `url` and `ul` (website link and its label), `a` (address), `ph` (phone), `d` ([drive minutes, drive miles] from the main gate).
- Neighborhood areas (category 3) are in `index.html`, in the `NB` list.
- Map shapes (roads, water, public land) are in `data/geom.json` and `data/wide.json`. Leave these alone unless you know GeoJSON.
- To edit on GitHub: open the file, tap the pencil icon, make the change, then **Commit changes**. The live map updates within a few minutes.

`Ellsworth_Area_Map_offline.html` is a single-file copy that works with no internet. It is a snapshot and does not update with edits.
