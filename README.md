# PSX 1 Assets Generator (by Kristijan.s) — Road Generator V2

A PSX-style browser tool inside the PSX 1 Assets Generator suite. Build roads, preview 3D surfaces, add terrain/forest/building elements, and export game-ready road assets.

## Start
Open Road Generator V2: https://chris-storm-horror-festival.github.io/Psx-Generation-/

Return to the PSX 1 Assets Generator hub: https://chris-storm-horror-festival.github.io/PRE-RENDER-LEVEL-GENERATOR/

The road workspace includes:
- **Straßengenerator:** satellite map centered on Katzenelnbogen, select a rectangular area, load road geometries from OpenStreetMap/Overpass, preview them and export OBJ/JSON. Generate a procedural low-resolution German-road-style texture as PNG.


## Road data and AI
The built-in road import uses OpenStreetMap's Overpass API. This is a practical, immediately usable vector-data fallback; it is **not AI image recognition** and only finds roads mapped in OSM.

An optional HTTPS road-AI endpoint can be configured. It receives JSON:
`{ task: "roads_only_from_satellite", bbox: "west,south,east,north", map_center, zoom, imagery_provider: "Esri World Imagery", return_format: "geojson" }`
It should return `{ "features": [{ "type":"Feature", "properties":{"name":"...","width":5.5}, "geometry":{"type":"LineString","coordinates":[[lon,lat],...]}}] }` or a `roads` array with `points` as [lon,lat] pairs. The service must obtain/process imagery lawfully and return only road centerlines.

## Photogrammetry endpoint
The photo module sends a multipart/form-data POST to the configured HTTPS endpoint:
- `images`: repeated ordered image files
- `walk_distance_m`
- `camera_height_m`
- `sequence=ordered`
- `output=glb`

The endpoint should return a downloadable GLB or OBJ binary/file response. A suitable backend can use COLMAP/OpenMVG for camera pose estimation and dense reconstruction, then mesh cleanup and texture baking. The static GitHub Pages frontend does not itself run photogrammetry or host an AI model. The Road Generator V2 main workflow is OSM vector import and local browser-side 3D generation.

## Exports and textures
- OBJ road mesh in local meter coordinates around the selected area center
- JSON project with selected bounds and road features
- Procedural 32/64/128/256 px asphalt, patched asphalt, concrete or cobblestone-like texture as PNG
- Texture is stylized procedural PSX material, not a photoreal scan or AI-generated texture

## Imagery and legal use
Satellite basemap: Esri World Imagery with attribution. Road vectors: © OpenStreetMap contributors. Respect provider terms, attribution, rate limits and licenses. Do not scrape Google Street View/Maps. Upload only photos you own or are permitted to process. Photos are sent to the configured photogrammetry endpoint only when the user explicitly starts reconstruction.


## Credits
- Concept, design and development: Kristijan.s
- Road data: © OpenStreetMap contributors
- Satellite imagery: Esri World Imagery (with provider attribution)
- Browser libraries: Leaflet, Leaflet.draw, Three.js and JSZip
