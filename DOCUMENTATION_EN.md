# Developer guide (English)

## 1. Architecture

Keep these layers separate:

| Layer | Responsibility |
|---|---|
| Track | World geometry, centerline, distance, tangent, curvature and projection |
| Simulation engine | Fixed-step vehicle state, powertrain, traction, collisions, weather and race-relevant telemetry |
| AI controller | Explicit steering/throttle/brake for non-player vehicles |
| Rendering | Drawing the world and cars, quality selection, interpolation and cameras |
| Input controller | Translate available physical controls into normalized driving commands |
| Application | Your HTML/UI, race rules, scoring, progression, player accounts, multiplayer and content |

The rendering system does not decide the player's physics; the simulation accepts input from the application. In particular automatic track-following should be reserved for an AI driver or an explicitly enabled driving aid. A player giving zero steering should not be automatically rotated into a bend.

## 2. First standalone simulation

Create `my-game.js` in the SDK root:

```js
import { RacingEngine, Track, VehicleSpec } from './src/index.js';

const track = new Track({
  points: [
    [0,0,0], [0,0,-120], [100,4,-260],
    [240,0,-220], [300,0,-60], [175,0,80]
  ],
  width: 12,
  closed: true
});
const engine = new RacingEngine({ track, stepHz: 90 });
const id = engine.addVehicle(new VehicleSpec(), { s: 0, d: 0 });
const controls = { [id]: { throttle: 1, brake: 0, steer: 0 } };

for (let frame = 0; frame < 60; frame++) {
  engine.update(1 / 60, controls);
}
console.log(engine.snapshot());
```

A headless simulation can run in a current Node.js runtime with ES-module support, independently of WebGL. It does not need a canvas or access to your device sensors. The built-in defaults are illustrative car parameters; for a production game supply and tune your own vehicle specification.

## 3. From simulation to a visible game

A typical browser loop follows this order:
1. Read the player's controls.
2. Let the engine advance simulation time.
3. Read the resulting snapshot.
4. Render the scene and camera using that snapshot.
5. Update HTML telemetry (speed, gear, laps or your own score).

Run on `requestAnimationFrame`; pass elapsed time in **seconds**, not milliseconds. Clamp unusually long frames (for example after a background tab is resumed) rather than trying to simulate minutes of racing in a single frame.

```js
import {Renderer} from './src/render.js';
import {InputController} from './src/input.js';
import {ChaseCamera} from './src/camera.js';

const canvas = document.querySelector('canvas');
const input = new InputController(canvas);
const renderer = new Renderer(canvas, {quality:'auto',camera:new ChaseCamera()});
let last = performance.now();

function frame(now) {
  const dt = Math.min(0.1, Math.max(0, (now - last) / 1000));
  last = now;
  engine.update(dt, { [id]: input.read() });
  renderer.render(engine.snapshot(), track, { playerId: id, dt });
  requestAnimationFrame(frame);
}

requestAnimationFrame(frame);
```

Initialize `input` and `renderer` with the constructors documented in [the API reference](api.en.md). Use the provided examples as complete runnable starting points.

When navigating away from a game scene, stop the animation loop and call the input controller's and renderer's `dispose()` methods. Do not retain old WebGL buffers or active global listeners unnecessarily.

## 4. Build and import a circuit

Define the centerline as ordered meter-scale `[x,y,z]` samples; `y` is elevation. Choose a road width in meters. Use enough points to describe bends and transitions without sudden reversals. Set `closed: true` for a loop; the engine closes the final segment. A closed track should not contain a repeated final point identical to the first.

```js
const layout = {
  points: [[0,0,0], [0,0,-200], [180,8,-280],
           [350,12,-100], [270,4,110], [80,0,130]],
  width: 13,
  closed: true
};

const json = JSON.stringify(new Track(layout).toJSON(), null, 2);
// Save json to your own project storage and parse it when loading.
const loaded = Track.fromJSON(json);

const position = loaded.sample(25);
const projection = loaded.project(position.x, position.z);
console.log(position, projection);
```

A track JSON document is not a full scene archive. Decorative meshes, buildings and landscape can be managed separately. The physics centerline must match the intended track surface. Do not infer the physical centerline merely from the bounds of an arbitrary GLB scene.

For a new circuit:
- Check the start and the end join and confirm the coordinate order.
- Avoid duplicate or zero-length points and unintended intersections.
- Inspect tight radii and changes of elevation.
- Test forward acceleration without steering, braking, off-track behavior, and keeping AI inside the permitted lane.
- Add decorative resources only after reviewing their rights and performance budget.

## 5. Customize vehicles

The vehicle specification and the visual model are independent. Treat the physics mass, wheelbase, tire radius, power, gearing, brakes and aerodynamic coefficients as actual parameters, not a consequence of visual size alone. Read the [API reference](api.en.md) for accepted fields and units.

Import a local supported GLB for appearance where the visual importer supports its mesh format:

```js
import {parseGLB} from './src/models.js';
const response = await fetch('./assets/my-car.glb');
if (!response.ok) throw new Error('Vehicle model could not be loaded');
const file = await response.arrayBuffer();
renderer.setVehicleModel(id, parseGLB(file));
```

This is an asset import route, not an automatic conversion of arbitrary animations, wheel suspension rigs, engine settings, collision shapes or materials. For unsupported glTF extensions, re-export in a supported form or implement your own adapter. Keep strongly detailed source models separate from lightweight assets for racing. Establish orientation, pivot, dimensions and wheel alignment before loading a model into a game.

## 6. Weather and AI

Choose a weather instance when starting the simulation.

```js
import { RacingEngine, Weather, AIController, createVehicle } from './src/index.js';
const weather = new Weather({
  condition:'clear', timeOfDay: 18, dayRate: 6,
  schedule:[{at:30,condition:'heavy_rain'},{at:90,condition:'cloudy'}]
});
const wetRace = new RacingEngine({track,weather,mode:'simulation'});
const player = wetRace.addVehicle(createVehicle({name:'Player'}),{id:'p'});
const opponent = wetRace.addVehicle(createVehicle({name:'AI'}),{
  s:15,d:1.5,ai:new AIController({difficulty:.8})
});
```

The rain schedule uses elapsed simulation seconds, not the wall clock. Keep weather visualization and driving behavior linked to the same snapshot. Otherwise a wet road might look wet without altering grip. The supplied weather-race example illustrates the API for configuring a changing scenario and adding AI-controlled opponents.

Use deterministic time steps and explicit weather changes when reproducing a bug. Do not depend on frame count or wall-clock time for the same simulation trajectory.

AI controllers should produce explicit inputs for each AI car. They can look ahead using the track's sample and project methods, select a target speed, estimate curvature, brake before tight bends and steer toward a reasonable line. They are not a substitute for a player's input.

## 7. Controls and accessibility

The command fields are normalized:
- `throttle` between 0 and 1.
- `brake` between 0 and 1.
- `steer` between -1 and +1.

Give the user a choice of controls. Ask for gyroscope permission only after a click or tap: iOS may refuse permission without a user gesture and a secure context. Do not promise gyroscope access on unsupported devices. Provide touch or keyboard fallback, neutral steering calibration and adjustable control sensitivity where possible. Gamepads are connected and exposed differently by different browsers, and cannot be assumed present.

## 8. Build your own game modes

For example, implement a sprint by recording a start timestamp and finish condition; emit results into your game's menus. Make progression and reward logic your own module consuming simulation snapshots. For deterministic challenges, save the track definition, vehicle parameters, initial state, controls and reproducible weather schedule; verify the result independently.

For multiplayer, the SDK is not a complete authoritative server. Your project must provide matchmaking, validation, networking, state synchronization, moderation and access controls.

## 9. Performance and shipping

Start with low or automatic quality. Use high-detail models only when they are important to the camera. Do not load an entire vehicle collection into every race. Reuse geometries/materials, compress textures and budget your environment. Check frame timing and memory on actual devices. A fast desktop simulation does not establish a 60 FPS iPhone result.

The SDK's zero-cost source distribution does not cover hosting or third-party assets you choose for your own release. See [licensing](licensing.md).
# Public API reference — English

Use standard ES modules. This document describes the SDK's public API rather than internal game implementation details. Use the public entry-point `src/index.js` or the explicit module containing the class.

## Units and conventions

| Field | Convention |
|---|---|
| World position | Metres, +Y up, +X right, -Z forward at heading zero |
| Distance `s` | Metres along the circuit centerline |
| Offset `d` | Metres laterally; positive to the right of the tangent |
| Speed in snapshots | m/s; multiply by 3.6 for km/h |
| `VehicleSpec.maxSpeed` | km/h |
| Heading/pitch/curvature | rad, rad, rad/m |
| Time and `dt` | seconds |
| `throttle`, `brake`, `steer` | [0,1], [0,1], [-1,1] |
| Camera FOV | vertical degrees |
| Power | kW |
| Mass | kg |
| Temperature | °C |

## Track — `src/track.js`

`new Track({points, width=12, closed=true, name='Custom Circuit', surfaceGrip=1, wallOffset=1.5, sampleSpacing=2})`

- `points`: array of ordered `[x,y,z]` arrays or `{x,y,z}` objects (metres). Minimum 4 distinct for closed and 2 for open tracks, up to 2048 input points. Invalid/duplicate consecutive points throw.
- `width`: 3–90 m total road width.
- `surfaceGrip`: dry surface grip multiplier, clamped to 0.15–1.5.
- `wallOffset`: offset from the road edge, clamped to 0.1–25 m.
- `sampleSpacing`: approximate arc-length sampling interval, clamped to 0.5–12 m. Excessively long/dense tracks throw.
- `closed`: loop or open segment.

Read-only use: `track.length` (m), `track.width`, `track.name`, `track.points`, `track.closed`, `track.samples`, `track.wall`, `track.surfaceGrip`. Do not mutate samples or points after creation; make a new Track instead.

### Methods

- `sample(s, d=0)`: returns `{s,x,y,z,heading,curvature,pitch,width}`; wraps closed track distances, clamps open track distances.
- `project(x,z,near=null)`: returns `{s,d,heading,y,distance}`; reports closest projected planar point. Optional previous distance `near` helps retain the nearest lap at the seam.
- `toJSON()`: returns a plain versioned circuit definition.
- `Track.fromJSON(json)`: accepts an object or JSON string, reconstructs the track and validates schema version.
- `Track.import(data)`: alias for `fromJSON`.

```js
const serialized = JSON.stringify(track.toJSON());
const restored = Track.import(serialized);
const p = restored.sample(100, 2);
const q = restored.project(p.x, p.z, 100);
```

Sampling generates a smooth Catmull–Rom centerline; it is not an arbitrary triangular mesh collider, map editor or terrain scan.

## VehicleSpec and createVehicle — `src/vehicle.js`

`const spec = new VehicleSpec(options={})` creates an immutable vehicle definition with validated settings. `createVehicle(options)` is a convenience constructor accepting either a specification instance or an options object.

| Parameter | Default | Meaning |
|---|---:|---|
| name | Roadster | Label |
| model | null | Optional project model reference |
| color | 0xe33445 | Vehicle default color (hex) |
| style | gt | Vehicle style label |
| mass | 1250 | kg |
| power | 275 | kW |
| maxSpeed | 275 | km/h |
| length | 4.5 | m |
| width | 1.85 | m |
| height | 1.3 | m |
| wheelbase | 2.65 | m |
| trackWidth | min(width×.85, 1.6) | m |
| tireRadius | .33 | m |
| centerOfGravity | .48 | m |
| tireMu | 1.3 | Tire grip coefficient |
| dragCoefficient | .31 | Unitless drag coefficient |
| frontalArea | width×height×.8 | m² |
| downforce | 1.7 | Simplified aerodynamic load coefficient |
| rollingResistance | .016 | Unitless |
| brakePower | 1.15 | Braking coefficient |
| maxSteer | .43 | rad |
| springRate | 35000 | N/m |
| damper | 4200 | N·s/m |
| capacity | 65 | L |
| redline | 7600 | rpm |
| ratios | [3.2,2.18,1.63,1.28,1.05,.86] | Ascending gears with descending positive ratios |
| finalDrive | calculated from redline, top gear, wheel radius and maxSpeed | Unitless |
| drivetrain | RWD | FWD, RWD or AWD |

Invalid numeric parameters, drivetrain and gear ratios raise an error. For simulated physical fields use reasonable positive values within the constructor's validated bounds. Ratios contain 2–10 strictly decreasing entries. Model visuals, mass, inertia and drivetrain tuning are intentionally independent.

`spec.toJSON()` returns a serializable spec with plain gear ratio array. `VehicleSpec.fromJSON(value)` validates and reconstructs it. To change one parameter, create a new spec:

```js
const spec = createVehicle({ name:'Club racer', power:220, mass:1180, drivetrain:'RWD' });
const tuned = createVehicle({ ...spec.toJSON(), maxSpeed:265, finalDrive:3.6 });
```

## Weather — `src/weather.js`

`new Weather({condition='clear', timeOfDay=13, dayRate=0, temperature, wetness, schedule=[]})`.

- Condition IDs: `clear`, `cloudy`, `light_rain`, `heavy_rain`, `storm`, `fog`, `snow`, `sandstorm`.
- `timeOfDay`: local sky-clock hour, wraps every 24 h.
- `dayRate`: simulated clock hours per real hour, 0 to freeze time, clamped to 24.
- `temperature`: optional °C override; otherwise a preset is used.
- `wetness`: initial road wetness 0–1.
- `schedule`: array of `{at, condition}` where `at` is simulated elapsed seconds, sorted on initialization.

Methods:
- `setCondition(condition)`: selects target condition; rain, fog and deposits evolve over subsequent steps. Unsupported condition throws.
- `setTimeOfDay(hour)`: jumps to the given sky-clock hour.
- `step(dt)`: advances environment; in a game, the engine calls this, so do not advance it twice.
- `snapshot()`: returns condition, timeOfDay, rain, wetness, grip, temperature, visibility, fog, snow, sand, cover, dust, lightning, sunElevation and daylight.

```js
const weather = new Weather({
  condition: 'clear', timeOfDay: 18, dayRate: 6,
  schedule: [{at: 20, condition: 'heavy_rain'}, {at: 100,condition:'cloudy'}]
});
weather.setTimeOfDay(19);
```

The grip and water model uses inexpensive approximations; it is not a hydraulic fluid solver or an astronomical ephemeris.

## AIController — `src/ai.js`

`new AIController({difficulty=.85, lane=0, lookahead=1, avoidance=true})`

- `difficulty`: speed/difficulty factor, clamped to 0.25–1.15.
- `lane`: target lateral offset (m), later constrained by available track width.
- `lookahead`: factor 0.5–2.
- `avoidance`: switch simple proximity/lane avoidance on or off.

`input(car, {track,weather,vehicles})` calculates `{steer,throttle,brake}` for an AI driver. The weather argument is a weather snapshot, and the vehicle data must include the specification and track coordinates. Associate a controller explicitly with an AI vehicle; it must never be attached silently to the player's vehicle. This controller uses a look-ahead target and estimated grip, braking and curvature, not a learned racing strategy.

## RacingEngine — `src/core.js`

`new RacingEngine({track,weather=new Weather(),stepHz=90,maxSubSteps=18,mode='sport',collisions=true})`

- `track` must be a Track or a valid Track definition. Each engine has independent state.
- `weather` accepts a Weather instance or options.
- `stepHz` is the fixed simulation frequency between 30 and 240 Hz; 90 Hz by default. Rendering is independent.
- `maxSubSteps` limits steps per update (1–120, default 18).
- `mode`: `arcade`, `sport`, `simulation`. These presets adjust simplified driving dynamics and tire/brake behavior.
- `collisions`: enable simple wall/vehicle contacts.

### Simulation lifecycle

| Method | Result |
|---|---|
| `addVehicle(spec={},options={})` | Adds one independent vehicle; returns unique ID. |
| `removeVehicle(id)` | Boolean: true if vehicle removed. |
| `setInput(id,input)` | Stores normalized input until replaced. Unknown ID throws. |
| `setAI(id,ai=true)` | Attach default AI, supply controller implementing `input`, or false/null to detach. |
| `resetVehicle(id,{s=0,d=0,heading,speed=0})` | Recreates the car at new pose, preserving ID, specification and AI. |
| `update(realDt,inputs={})` | Advances fixed simulation steps. Returns the actual completed step count. |
| `snapshot()` | Snapshot of time, track, weather, vehicles and statistics. |
| `on(event,listener)` | Adds a listener and returns an unsubscribe function. |
| `off(event,listener)` | Removes the listener. |

Vehicle options: `{id,s=0,d=0,heading,speed=0,ai}`. Use unique string IDs for `inputs` object keys. When a heading is not given, the vehicle starts tangent to the road. `speed` is m/s. At most 64 vehicles per simulation instance (not a rendering performance guarantee).

Input objects keyed by vehicle ID accept `{throttle,brake,steer}` (legacy `gas` alias for throttle). Omitted vehicle IDs retain their previous commands. Reapply zeros when releasing input. AI inputs take precedence for explicitly attached AI cars. Loop update accepts at most 0.5 seconds per call, then bounds substeps; excess is reported as droppedTime.

```js
const engine = new RacingEngine({track,weather:new Weather(),mode:'sport'});
const player = engine.addVehicle({name:'You',color:0xff3344}, {id:'player'});
const rival = engine.addVehicle({name:'Rival',power:290}, {
  id:'rival',s:12,d:2,ai:new AIController({difficulty:.8})
});
const releaseListener = engine.on('lap', ({id,lap,time}) => {
  console.log(id, lap, time);
});
engine.update(1/60,{[player]:{throttle:1,brake:0,steer:0}});
engine.setInput(player,{throttle:0,brake:1,steer:0});
engine.update(1/60);
releaseListener();
```

Events available: `vehicleAdded` / `vehicleRemoved` ({id}); `lap` ({id,lap}); `finish` ({id}, open circuit end); `wallContact` ({id,side,speed,impact}); `carContact` ({a,b}). Each event also contains `time`. Closed circuit race lengths/finish conditions are application logic.

### Snapshot fields

`time` is simulated elapsed seconds, `track` is the actual Track object, `weather` is the weather snapshot, `vehicles` is an array of independent vehicle snapshots, `stats` contains `steps`, `droppedTime`, `wallContacts`, `carContacts`.

Each vehicle: id, name, spec, x, y, z, heading, pitch, roll, speed, velocityX, velocityZ, steer, throttle, brake, s, d, lap, rank, gear, rpm, fuel, frontTemp, rearTemp, frontWear, rearWear, brakeTemp, tyreGrip, damage, suspension, wheelTurn, offTrack and finished.

Suspension contains four corner states: `{compression,velocity,load}` in metres, m/s and N, ordered front-left, front-right, rear-left, rear-right. Tire wear and damage are normalized; brake/tire temperatures are °C; fuel is liters. These are simulated telemetry, not measured data. Treat snapshots and specs as read-only. Export `track.toJSON()` instead of serializing the complete Track object.

Vehicle simulation uses reduced-order longitudinal resistance, aero load, traction and braking limits, a friction-circle/bicycle heading model, automatic gears, fuel/tire/brake telemetry, and approximate spring-damper load transfer. Simple wall/vehicle contacts do not model detailed body deformation. Reverse gear, mechanical drivetrain part simulation and arbitrary mesh collision are not part of this preview.

## Renderer — `src/render.js`

`new Renderer(canvas, {quality:'auto', camera:new ChaseCamera()})`

Quality names: `'auto'`, `'low'`, `'medium'`, `'high'`. The renderer selects a WebGL 2 implementation if available, otherwise a projected Canvas fallback. Fallback quality and available effects differ substantially from GPU rendering.

Methods:
- `render(snapshot, track, {playerId, dt})`: draw the current world and vehicles. The camera follows the chosen ID; returns statistics (fps, triangles, backend).
- `setCamera(camera)`: choose any camera satisfying the update contract.
- `resize()`: update to the current canvas backing dimensions and return width and height in pixels.
- `setQuality(mode)`: change rendering quality without changing physics.
- `setVehicleModel(id, model)`: set a validated SDK static model as the specified vehicle's visual mesh.
- `dispose()`: release renderer resources. Stop calling render afterwards.

Visual scene and simulation are separate; collision bounds are not automatically extracted from an imported visual mesh.

## Cameras — `src/camera.js`

Custom camera contract: an object with `update(vehicle, dt)` returning `{position:[x,y,z],target:[x,y,z],fov}`. Coordinates are in metres, FOV in vertical degrees.

| Class | Options (default values) |
|---|---|
| ChaseCamera | distance=8, height=3.1, fov=62, smoothing=9, lookAhead=8, targetHeight=.8, side=0 |
| FixedCamera | position=[0,5,10], target=[0,0,0], fov=55 |
| CockpitCamera | height=1.1, forward=.15, fov=82 |

`ChaseCamera.reset()` clears its smoothed pose; use on teleport or restart. `update()` calculates camera pose from a vehicle snapshot and elapsed seconds; it does not modify driving physics. FixedCamera returns the configured pose.

```js
const camera = new ChaseCamera({distance:10, height:4, fov:65});
const renderer = new Renderer(canvas, { quality:'auto', camera });
```

## Controls — `src/input.js`

`new InputController(element, {keyboard=true, gamepad=true, touch=true, sensitivity=28, deadZone=.08, mode='auto'})`

- `read()` returns the three normalized driving commands.
- `setMode('auto'|'touch'|'tilt'|'keyboard')` chooses an input mode.
- `enableGyroscope()` resolves to true when permission is accepted, false if unsupported or denied; it selects tilt mode when accepted. A successful response is not proof of sensor events; check connected state and test the device.
- `calibrate()` returns true when a neutral position is captured.
- `setButtons({throttle=0, brake=0, steer=0})` supplies explicit application input.
- `dispose()` removes listeners and stored pointer/key data.

Keyboard: arrow keys or W/A/S/D, space brakes. Touch: left side drag controls steering, rightmost region accelerates, middle-right brakes. In tilt mode the device angle provides steering; touch pedals remain available. Common gamepad mapping: left horizontal axis, buttons 7 and 6 for accelerator and brake. Other layouts need an adapter.

```js
const input = new InputController(canvas);
gyroButton.addEventListener('click', async () => {
  const ok = await input.enableGyroscope();
  if (!ok) input.setMode('touch');
});
```

## Static custom meshes — `src/models.js`

`createModel(meshes)` accepts one or more objects:
- `positions`: flat numeric xyz array or typed array (m).
- `indices`: triangle indices; optional for a non-indexed triangle list.
- `normals`: optional xyz per vertex; absent normals are calculated.
- `color`: normalized RGBA array (alpha defaults to 1).

Returns `{meshes, triangles}`; positions/normals/color become Float32Array and indices Uint32Array.

```js
const model = createModel([{
  positions: [-1,0,0, 1,0,0, 0,1,0],
  indices:[0,1,2], color:[0.9,0.12,0.14,1]
}]);
renderer.setVehicleModel(id, model);
```

`parseGLB(buffer, {scale=1,rotateY=0})`: validates and imports static, uncompressed **binary glTF 2.0** triangle geometry and PBR base-color factors; applies node transforms. `rotateY` is radians. Unsupported primitive modes, Draco-compressed geometry and sparse accessors are rejected. Embedded texture images, skeletal animation, skins and specialized material extensions are **not rendered**; inspect `model.warnings` for ignored textures or animation.

`loadGLB(source,options)`: async convenience accepting URL, Blob or ArrayBuffer. Use the developer's own licensed models and local or authorized asset URLs only. This preview is not a full-featured glTF loader/exporter.

## Utility exports

- `defaultCarModel(color=[.88,.12,.17,1])`: procedurally creates a static SDK demonstration model; return value is compatible with `setVehicleModel`.
- `buildTrackMeshes(track, quality='medium')`: returns an array of renderable chunks, each containing `center`, `radius`, and `meshes`. Choose low/medium/high sampling density. The renderer uses this internally to draw the road, surroundings and barriers and cull distant chunks.
- `carOverlap(a,b)`: detects contact between oriented rectangular vehicle footprints using the separating-axis test. Supply car snapshots containing x, z, heading and spec length/width. Returns `null` if separated, otherwise `{depth,nx,nz}` (penetration in metres and normal from A toward B). This is not a full body collider.
- `WEATHER_CONDITIONS`: weather preset definitions keyed by condition.
- `PHYSICS_NAMES`: display labels `['Arcade','Sport','Simulation']` (the simulator's mode argument takes lowercase identifiers).
# Demonstration projects / Projets de démonstration

These are developer examples using the independent SDK. Their tracks, procedural car geometry and interface are not the complete Véloce GP game.

Ces trois petits projets utilisent le SDK indépendant. Ce ne sont pas des copies de Véloce GP : les circuits, modèles procéduraux et interfaces servent à illustrer l'intégration.

## Run locally / Lancer sur ordinateur

From the SDK root / À la racine du SDK :

```bash
python3 -m http.server 8080
```

| Project / Projet | Open / Ouvrir | Concepts |
|---|---|---|
| Sprint | [examples/sprint/index.html](../examples/sprint/index.html) | Player-controlled driving, telemetry, follow camera / Pilotage joueur, télémétrie, caméra de suivi |
| Track builder | [examples/track-builder/index.html](../examples/track-builder/index.html) | Create and import track JSON / Création et import JSON de circuit |
| Weather race | [examples/weather-race/index.html](../examples/weather-race/index.html) | AI, dynamic conditions, day/night and grip / IA, conditions évolutives, jour/nuit et adhérence |

The local web server must be running to load these scripts. See the controls and instructions shown on each project's page. Each project can be adapted by editing its code: add an original layout, tune a specification, change camera, alter the weather schedule or import a compatible static model.

Le serveur HTTP doit être actif. Utilisez les commandes affichées sur chaque page. Adaptez le code des projets : créez un circuit original, configurez le véhicule, modifiez la caméra, changez la météo ou importez un maillage statique compatible.

## Developer exercises / Exercices

1. **Sprint:** add a lap-completion listener, store the best elapsed lap time, display it separately. / Enregistrez le meilleur tour avec un écouteur de tours.
2. **Track builder:** serialize a circuit with `track.toJSON()`, store it in a file, reconstruct it with `Track.fromJSON()`, check length consistency. / Exportez puis réimportez un circuit, vérifiez sa longueur.
3. **Weather race:** compare braking distances on a dry and heavily wet surface using the same car and starting speed; adjust AI difficulty explicitly. / Comparez le freinage sur sol sec et humide avec la même voiture, puis modifiez le niveau d'IA.

See the [English API](api.en.md) or [API française](api.fr.md).
