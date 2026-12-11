# Moss Garden

A browser-based, real-time 3D landscape experiment. Watch moss colonize procedural terrain as you adjust rainfall, sunlight, temperature, and time speed.

## Run locally

Open `index.html` through a local static web server. The page uses Three.js modules from jsDelivr, so an internet connection is required.

For example:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Deploy with Cloudflare Pages

1. In Cloudflare, open **Workers & Pages → Create → Pages → Connect to Git**.
2. Select the GitHub repository `ancientpagoda-rgb/moss-garden`.
3. Set the production branch to `main`.
4. Choose **None** for the framework preset.
5. Leave the build command empty.
6. Set the build output directory to `/` (repository root).
7. Save and deploy.

Every commit to `main` will trigger a new deployment. No build step is needed.

## Simulation notes

The landscape uses a procedural height field. Moss colonization responds to moisture, temperature, sunlight, and terrain suitability. Growth is an illustrative ecological model, not a calibrated prediction for a particular moss species or site.

## Controls

- Drag to orbit; scroll to zoom.
- Adjust rainfall, sunlight, and temperature.
- Increase time speed to accelerate growth.
- Pause, add a shower, or reset the garden.
