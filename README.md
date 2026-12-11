# Moss Garden

A browser-based 3D landscape and ecological simulation. The starting terrain is sampled from the USGS 3D Elevation Program (3DEP) bare-earth elevation service around Lawrence, Kansas. Rainfall drives surface-water flow, sediment transport, erosion, and deposition. Moss colonies spread in response to moisture, light, temperature, and terrain.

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
- Area: approximately 1.1 km × 1.1 km around Lawrence, Kansas.
- The app requests a 221 × 221 elevation raster and samples it onto the simulation grid.
- 3DEP elevation products are public domain. The USGS describes its seamless 1/3 arc-second product as approximately 10 m ground spacing; available source resolution varies by location.

If the elevation service cannot be reached, the page uses a procedural fallback and shows that status in the header.

## Simulation notes

Water is added by rainfall, flows toward lower neighboring cells, and carries suspended sediment. The model erodes the ground when transport capacity exceeds available sediment and deposits sediment when capacity is lower. This is an interactive, simplified landscape-process model, not a calibrated watershed or engineering model. Moss growth is also illustrative, not a prediction for a particular moss species.

## Controls

- Drag to orbit; scroll to zoom.
- Adjust rainfall, sunlight, temperature, and time speed.
- Pause, add a rain event, or reset the moss simulation.
