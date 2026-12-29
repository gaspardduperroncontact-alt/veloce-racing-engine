# Distribution audit

- Original engine source, tests, demo code, procedural assets and documentation: MIT.
- `src/legacy-dynamics.js` originated in VÉLOCE GP V22 (original project code, source revision b61356e6e7e57bad1b2047266eddb06b98cfa4b2); it contains independent numeric simulation, no copyrighted third-party implementation or bundled resource. The engine is rebuilt as per-instance simulation, standalone ESM, no dependence on the game's UI, progression, catalogue or localStorage.
- No third-party runtime dependency, CDN connection, account, API key, paid feature, audio or analytics.
- No car brand, original game artwork, photos, Poly Haven maps, textures, fonts, soundtracks, or game-specific catalogues included. Sample track points, geometry and styling are created by the SDK.
- Importer users are responsible for the rights to their own GLB/JSON assets. Parser does not transfer rights to those assets.
- Built-in browser WebGL 2, Canvas 2D and device APIs are runtime platform APIs, not distributed libraries.
- This is an alpha simulation, not validated real-world vehicle dynamics or safety software.
