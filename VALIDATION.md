# Veloce Racing Engine v0.1.0 — alpha validation (29 December 2026)

## Automated checks
`npm test`: 13/13 passed on Node 24 (eight core, five rendering/import tests). Covers wrapped track projection and import/export, independent world state, fixed-step determinism, neutral steering with real wall collision, gears, braking, tyre/fuel/temperature and suspension, wet braking distance, weather schedule and day time, AI lap completion, oriented collisions, API validation, triangulated track, static GLB parse, camera pose and Canvas3D projection.

## Browser checks
Actual Chrome cloud preview using Canvas3D software fallback:
- Sprint: held Up for 1.8 s → 61 km/h; telemetry 37 FPS estimate and 4,361 projected triangles.
- Track Workshop: custom six-point JSON applied, “QA oval · 472 m”; 31 FPS estimate.
- Weather Lab: heavy rain + AI ON, 112 km/h, gear 3, 23% wet; night time slider to 0.0h; 52 FPS estimate, 3,128 triangles. No JS errors observed in these trials.
- Corrected hue clamp and day-rate after initial browser tests, added screen-space weather precipitation; updated Node tests pass. No physical iPhone, hardware WebGL2 GPU, sensor or gamepad test. These brief software estimates are not sustained race benchmarks.

## Rights & limitations
Original engine, sample tracks, procedural meshes and docs only; no third-party runtime dependencies. The original V22 numerical drivetrain/tyre model was adapted without importing the game's assets, catalog, progression or renderer. MIT license included; GLB importer supports static compatible geometry/base colors, not every extension, texture, animation, skin or rig. Physics is a reduced-order approximation (not professional vehicle dynamics), rendering is intentionally lightweight, no guaranteed 60/120 FPS, no native build. No purchase, payment, account or remote service required.
