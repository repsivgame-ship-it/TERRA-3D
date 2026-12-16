# TERRA / 3D – World Explorer

Browser-based, streamed OpenStreetMap 3D world. Version 0.2 is a development build, not a photogrammetry reconstruction.

## Controls
- WASD or mobile joystick: move / accelerate and steer
- Drag the view: look around
- Q/E: altitude in aerial modes
- Shift: sprint / boost
- P: pause
- Mode buttons: flight, walk, drive, drone, free camera
- View button: switch perspective
- World menu: search, coordinates, GPS, radius, quality, relief, time of day, PNG and GLB export

The radius is a user-selected exploration boundary; nearby tiles are streamed and only currently loaded geometry is exported. Device memory, network and source coverage limit usable area. Export can be opened in Blender. Requires WebGL and Internet; GPS requires a secure context and explicit permission.

## Data and assets
- OpenStreetMap contributors: https://www.openstreetmap.org/copyright (ODbL).
- OpenFreeMap/OpenMapTiles: https://openfreemap.org/ (vector tiles).
- AWS Terrain Tiles: https://registry.opendata.aws/terrain-tiles/ (elevation).
- Poly Haven CC0 materials: https://polyhaven.com/a/asphalt_02, https://polyhaven.com/a/leafy_grass, https://polyhaven.com/a/dirty_concrete. Workflow attempts to download 1K materials using BrowserBridge; procedural fallbacks are always available. 
- Three.js: MIT. BrowserBridge is checked out read-only during CI.
- Building heights and facades are estimated where OSM data is incomplete. Cars, people, planes and drones are procedural models. Exports retain applicable source-data obligations; keep attribution alongside the file.

## Hosting
GitHub Actions workflow builds the site, attempts public asset downloads, captures browser screenshots and publishes a Pages artifact. To enable deployment, select **GitHub Actions** in repository Settings → Pages → Build and deployment → Source. Check Actions for actual build/deployment status. No existing repositories are modified by this workflow.
