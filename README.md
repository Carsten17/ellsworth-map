# Ellsworth Area Map

Interactive map of Ellsworth AFB and everything within 400 miles: base services, medical, neighborhoods, restaurants, nightlife, parks, hiking, fishing, hunting land, waterfowl hunting areas, skiing, casinos, sports and history (358 places in 15 categories, last updated 7 December 2026). Each point has a fact-only description, a website link and the drive time from the main gate.

**Open the map:** https://carsten17.github.io/ellsworth-map/

No login is needed to view it.

## Editing

The live map publishes from the **`gh-pages`** branch. Make edits on that branch. Changes can take up to 10 minutes to show.

- Places live in `data/points.json`. Each place has: `c` (category number), `i` (number within the category), `n` (name), `ll` ([latitude, longitude]), `note` (short note in the list), `desc` (pop-up description), `url` and `ul` (website link and its label), `a` (address), `ph` (phone), `d` ([drive minutes, drive miles] from the main gate).
- Neighborhood areas (category 3) are in `index.html`, in the `NB` list.
- Map shapes (roads, water, public land) are in `data/geom.json` and `data/wide.json`. Leave these alone unless you know GeoJSON.
- On the GitHub website: switch to the `gh-pages` branch, open the file, click the pencil icon, make the change, then **Commit changes**.
- In the GitHub phone app: switch to the `gh-pages` branch, tap **Browse code**, open the file, then choose **Edit File** from the menu at the top right.

## Satellite background

The map opens on Esri World Imagery. It uses an ArcGIS Location Platform API key stored in `index.html` on the line that starts `const ESRI_KEY=`. Esri keys last at most one year; this one was created on 7 December 2026. To renew, create a new key at https://location.arcgis.com/ (privileges: Location services > Basemaps; referrer: `https://carsten17.github.io`) and paste it over the old value. If the key lapses, the map falls back to USGS imagery, then to the simple drawing.

`Ellsworth_Area_Map_offline.html` is a single-file copy that works with no internet. It is a snapshot and does not update with edits.
