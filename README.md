# PSX Generation — Road Generator

A static browser tool for drawing low-poly roads over a locally loaded aerial image and exporting a basic 3D road mesh.

## Start
Open the GitHub Pages site, load an image you own or are licensed to modify, draw the road centerline, calibrate scale with two known points, choose road width/type and polygon profile, then generate and export OBJ/MTL, texture, or JSON.

## Features
- Local image upload; no map-service scraping or API key
- Pan, zoom, road centerline drawing, undo and clear
- Manual pixel-to-meter calibration
- Road width, material type, thickness and PS1 polygon profiles
- Procedural 32–256 px texture export (WebP/PNG)
- OBJ mesh with UVs, MTL material and JSON metadata

## Limitations
No automatic AI road detection, terrain reconstruction, or photogrammetry backend. The preview is schematic. The mesh is a simple road strip; it is not a full terrain/landscape model. Accurate dimensions require calibration.

## Legal
Use only imagery you own or imagery whose license permits modification and reuse. Do not scrape or republish Google Maps/Street View imagery contrary to its terms.
