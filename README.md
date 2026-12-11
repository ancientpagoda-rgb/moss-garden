# Moss Garden

A browser-based 3D landscape and ecological simulation. Moss Garden is one continuous, explorable world with procedural continents, ocean basins, mountain chains, plateaus, river valleys, and climate-driven biome regions. A local patch of terrain around Lawrence, Kansas, uses elevation detail from the USGS 3D Elevation Program (3DEP). Rainfall drives simplified surface-water flow, sediment transport, erosion, and deposition. Moss colonies spread according to moisture, light, temperature, terrain, and biome suitability.

## Run locally

Open `index.html` through a local static web server. The page uses Three.js and GeoTIFF modules from jsDelivr and loads elevation data from the USGS 3DEP service, so an internet connection is required.

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Deploy with Cloudflare Pages

The repository is configured for static hosting. Every commit to `main` triggers a Cloudflare Pages deployment. No build step is needed.

## Terrain data

- Source: [USGS 3D Elevation Program (3DEP)](https://www.usgs.gov/3d-elevation-program)
- Service: [USGS 3DEP Bare Earth DEM](https://elevation.nationalmap.gov/arcgis/rest/services/3DEPElevation/ImageServer)
- Area: approximately 1.1 km × 1.1 km around Lawrence, Kansas. This forms a detailed local terrain patch inside the larger procedural world.
- The app requests a 301 × 301 elevation raster and samples it into the central region.
- The rest of the world uses procedural elevation and heuristic climate zones. Biome colors and moss suitability are illustrative, not a global ecological dataset.
- 3DEP elevation products are public domain. The USGS describes its seamless 1/3 arc-second product as approximately 10 m ground spacing; available source resolution varies by location.

If the elevation service cannot be reached, the world remains explorable with procedural terrain and shows that status in the header.

## Simulation notes

Water is added by rainfall, flows toward lower neighboring cells, and carries suspended sediment. The model erodes the ground when transport capacity exceeds available sediment and deposits sediment when capacity is lower. This is an interactive, simplified landscape-process model, not a calibrated watershed or engineering model. Moss growth is also illustrative, not a prediction for a particular moss species.

## Controls

- Drag to orbit; scroll to zoom.
- Adjust rainfall, sunlight, temperature, and time speed.
- Pause, add a rain event, or reset the moss simulation.
