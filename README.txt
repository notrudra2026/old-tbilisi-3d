# Old Tbilisi 3D Explorer

A phone-friendly web prototype for exploring a small part of Tbilisi.

## Run it on Android
1. Create a static HTML project in Replit (or another static hosting/editor).
2. Replace the project's `index.html` with this file.
3. Run/preview the project and open the preview in Chrome.

You can also deploy the folder as a static website using a free static-hosting service.

## What it uses
- MapLibre GL JS for interactive map rendering.
- OpenFreeMap's public vector style/tiles for map and OSM-derived building data.
- Public Terrarium elevation tiles for terrain relief.
- Google Maps panorama link for street-level imagery where available.

## Important limitations
- This is a prototype, not a complete photorealistic reconstruction.
- Building geometry depends on OpenStreetMap coverage and may be missing, simplified, or have estimated heights.
- Terrain and map tile services are third-party public endpoints. Availability, terms, rate limits, and attribution requirements can change. Check their current terms before public or commercial use.
- The Street View button opens Google Maps; it does not embed or reproduce Street View inside this app.
- The map needs an internet connection.
