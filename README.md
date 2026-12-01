# PSX Generation — World Builder

A static browser-based mapping and low-poly world-layout tool for PSX-style environments.

## Start
Open the GitHub Pages site. Choose the satellite or street-map layer, search for a place, then draw road centerlines and building footprints directly on the map. Set road width and building height, then export OBJ geometry, project JSON, or coordinate CSV.

## Features in v0.4
- Satellite imagery via Esri World Imagery tiles, with visible attribution
- OpenStreetMap street-map layer and place/address search
- Draw roads and building footprints over the map
- Road width/material and building height/color parameters
- Export combined road/building geometry as OBJ
- Export project data as JSON and coordinates as CSV
- Import multiple local reference photos into a session gallery
- Optional HTTPS AI endpoint integration for road/building detection suggestions

## Important limitations
- The satellite layer is an online map service; its availability, zoom level, licensing and terms are controlled by the provider.
- The photo gallery only holds reference images in the current browser session. It does not reconstruct photos into 3D models.
- The AI button is an integration point, not a built-in AI model. A separate HTTPS inference service must be deployed and configured. It should accept a JSON POST with `task`, `map_center`, `map_zoom`, `roads`, `buildings`, and `images` (image data URLs), and return `roads` and/or `buildings` arrays. Each returned feature needs a `points` array of [latitude, longitude] pairs; optional `width`, `height`, `material`, and `color` fields are supported. Review all AI suggestions before use.
- OBJ geometry is a simplified low-poly approximation, not a photogrammetry reconstruction or a fully textured game-ready environment. The export uses local meters around the current map center.
- A single Street View image cannot provide reliable metric depth. Real photogrammetry generally needs multiple overlapping views and a separate reconstruction pipeline.

## Imagery and legal use
Use only imagery you own or imagery whose license and provider terms permit the intended use. The map layer is provided with attribution to Esri and its imagery sources; OpenStreetMap data is attributed to its contributors. Do not scrape, bulk-download, or republish Google Maps/Street View imagery contrary to Google's terms. Manually uploaded reference photos remain in the browser session unless you explicitly send them to a configured AI endpoint.
