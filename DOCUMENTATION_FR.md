# Guide développeur (français)

## 1. Architecture

Le moteur s'intègre à votre jeu sans imposer les menus, les courses, la progression ni les ressources graphiques de Véloce GP.

| Couche | Responsabilité |
|---|---|
| Circuit | Géométrie, ligne centrale, distance curviligne, tangente, courbure et projection |
| Simulation | État des véhicules à pas fixe, transmission, adhérence, collisions, météo et télémétrie |
| Pilotes IA | Commandes explicites de direction, d'accélération et de freinage des concurrents |
| Rendu | Dessin du décor et des voitures, qualité graphique et caméras |
| Entrées | Transformation des commandes physiques en commandes normalisées |
| Application | Interface, règles de course, classement, progression, comptes et contenu propres au jeu |

La simulation ne doit pas suivre automatiquement un virage lorsque le joueur ne tourne pas. Une trajectoire assistée appartient aux pilotes IA ou à une aide de conduite activée volontairement.

## 2. Première simulation autonome

Créez `mon-jeu.js` à la racine du SDK :

```js
import { RacingEngine, Track, VehicleSpec } from './src/index.js';

const track = new Track({
  points: [
    [0,0,0], [0,0,-120], [100,4,-260],
    [240,0,-220], [300,0,-60], [175,0,80]
  ],
  width: 12, closed: true
});
const engine = new RacingEngine({ track, stepHz: 90 });
const id = engine.addVehicle(new VehicleSpec(), { s: 0, d: 0 });
const commandes = { [id]: { throttle: 1, brake: 0, steer: 0 } };

for (let frame = 0; frame < 60; frame++) {
  engine.update(1 / 60, commandes);
}
console.log(engine.snapshot());
```

Le cœur peut être exécuté sans navigateur ni carte graphique dans une version récente de Node.js acceptant les modules ES. Les paramètres de véhicule par défaut sont illustratifs : ce ne sont pas des mesures d'un constructeur automobile.

## 3. Créer un jeu visible

À chaque image, lisez les commandes du joueur, faites avancer la simulation, récupérez son état et utilisez-le pour calculer le rendu. L'interface HTML (vitesse, rapport, score) est votre responsabilité.

```js
import {Renderer} from './src/render.js';
import {InputController} from './src/input.js';
import {ChaseCamera} from './src/camera.js';

const canvas = document.querySelector('canvas');
const input = new InputController(canvas);
const renderer = new Renderer(canvas,{quality:'auto',camera:new ChaseCamera()});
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

Initialisez `input` et `renderer` selon les constructeurs indiqués dans la [référence API](api.fr.md). Les trois projets fournis montrent une intégration complète.

Le temps transmis à `update` est en **secondes**. Limitez les délais anormalement longs après la réactivation d'un onglet ; ne simulez pas plusieurs minutes d'un coup. Quitter une course doit arrêter la boucle et libérer les ressources ainsi que les écouteurs d'événements via `dispose()`.

## 4. Définir, créer et importer un circuit

Les points ordonnés `[x,y,z]` sont exprimés en mètres ; `y` représente l'altitude. La largeur est également en mètres. Utilisez `closed: true` pour un circuit fermé, sans répéter exactement le dernier et le premier point.

```js
const plan = {
  points: [[0,0,0], [0,0,-200], [180,8,-280],
           [350,12,-100], [270,4,110], [80,0,130]],
  width: 13,
  closed: true
};
const texte = JSON.stringify(new Track(plan).toJSON(), null, 2);
const circuitCharge = Track.fromJSON(texte);
const pos = circuitCharge.sample(25);
console.log(circuitCharge.project(pos.x, pos.z));
```

Conservez le document JSON de définition dans votre projet. Ce fichier n'est pas une archive de tous les éléments d'une scène. Gérez les décors 3D séparément et vérifiez que la géométrie de la route visuelle correspond à la ligne physique.

Avant de lancer une course, testez la continuité départ/arrivée, la courbure, les intersections, l'altitude, le freinage et la conduite de l'IA. Évitez les points consécutifs dupliqués, les segments de longueur nulle et les virages irréalisables.

## 5. Véhicules personnalisés

La géométrie visuelle et les caractéristiques physiques sont indépendantes. Renseignez la masse, l'empattement, le rayon de roue, la puissance, les rapports de transmission, le freinage et les coefficients aérodynamiques selon les unités documentées dans l'[API](api.fr.md).

Pour un modèle GLB local compatible :

```js
import {parseGLB} from './src/models.js';
const reponse = await fetch('./assets/ma-voiture.glb');
if (!reponse.ok) throw new Error('Modèle indisponible');
const fichier = await reponse.arrayBuffer();
renderer.setVehicleModel(id, parseGLB(fichier));
```

L'importateur visuel ne crée pas automatiquement les axes de roues, la suspension, le moteur, le système de collision ou les animations. Réexportez les modèles incompatibles ou implémentez un adaptateur. Vérifiez la taille, l'orientation et le pivot. Gardez un modèle détaillé comme source et des variantes légères destinées à la course.

## 6. Météo et adversaires

Initialisez la météo avec le simulateur :

```js
import { RacingEngine, Weather, AIController, createVehicle } from './src/index.js';
const meteo = new Weather({
  condition:'clear',timeOfDay:18,dayRate:6,
  schedule:[{at:30,condition:'heavy_rain'},{at:90,condition:'cloudy'}]
});
const course = new RacingEngine({track,weather:meteo,mode:'simulation'});
const joueur = course.addVehicle(createVehicle({name:'Vous'}),{id:'p'});
const rival = course.addVehicle(createVehicle({name:'IA'}),{
  s:15,d:1.5,ai:new AIController({difficulty:.8})
});
```

Le calendrier de pluie utilise les secondes simulées, non l'heure réelle. Utilisez le même état météo pour l'affichage et l'adhérence afin que le changement visuel n'entre pas en contradiction avec la conduite. Le projet météo/IA sert d'exemple complet pour les changements dynamiques et les adversaires.

Pour reproduire un bug, fixez les conditions de départ, le pas de simulation et le calendrier météo. Les IA produisent explicitement les commandes d'accélération, freinage et direction. Elles peuvent anticiper une courbe et rejoindre une trajectoire ; elles ne doivent pas diriger le véhicule du joueur sans son choix.

## 7. Commandes sur ordinateur et mobile

Les commandes sont normalisées :
- `throttle` entre 0 et 1.
- `brake` entre 0 et 1.
- `steer` entre -1 et +1.

Demandez l'autorisation des capteurs via une interaction utilisateur. Safari sur iOS peut exiger une permission et un contexte sécurisé. Prévoyez toujours une alternative tactile ou clavier, une calibration du point neutre, et testez réellement les manettes et capteurs sur les appareils visés.

## 8. Créer des modes personnalisés

Une course sprint, par exemple, repose sur un départ, une durée et une condition d'arrivée. Utilisez les données du moteur pour créer votre propre interface de résultats, vos règles et votre sauvegarde. Séparez ces fonctions du simulateur.

Pour des défis reproductibles, enregistrez le circuit, les paramètres, l'état initial, les commandes et les changements météo. Le moteur ne constitue pas un serveur multijoueur complet : la synchronisation, les salons, la validation des résultats, la sécurité et la modération doivent être développés séparément.

## 9. Performances et mise en production

Commencez en qualité faible ou automatique, et activez un niveau plus élevé seulement si l'appareil le supporte. Limitez les objets visibles, les chargements et le poids des textures. Testez le nombre d'images par seconde et la mémoire sur les appareils cibles. Les tests de simulation sur ordinateur ne prouvent pas la fluidité sur iPhone.

Le code peut être redistribué selon sa licence ; les ressources externes suivent leurs propres licences. Le coût éventuel de l'hébergement de votre jeu n'est pas compris. Voir [Licences et provenance](licensing.md).
# Référence API publique — Français

Le SDK utilise des modules ES. Importez le module d'entrée `src/index.js` ou celui qui contient directement la classe choisie.

## Unités et repères

| Champ | Convention |
|---|---|
| Position | Mètres, +Y vers le haut, +X vers la droite, -Z vers l'avant à cap nul |
| `s` | Distance en mètres le long du circuit |
| `d` | Décalage transversal en mètres, positif à droite |
| Vitesse instantanée | m/s ; multiplier par 3,6 pour obtenir des km/h |
| `VehicleSpec.maxSpeed` | km/h |
| Cap, tangage, courbure | rad, rad, rad/m |
| Temps et `dt` | secondes |
| `throttle`, `brake`, `steer` | [0,1], [0,1], [-1,1] |
| Champ de vision caméra | Degrés verticaux |
| Puissance | kW |
| Masse | kg |
| Température | °C |

## Circuit Track — `src/track.js`

`new Track({points,width=12,closed=true,name='Custom Circuit',surfaceGrip=1,wallOffset=1.5,sampleSpacing=2})`

- `points` : tableau de points ordonnés `[x,y,z]` ou objets `{x,y,z}` en mètres. Au moins 4 points distincts en boucle fermée, 2 en parcours ouvert, 2048 au maximum.
- `width` : largeur totale de 3 à 90 m.
- `surfaceGrip` : coefficient multiplicateur d'adhérence de 0,15 à 1,5.
- `wallOffset` : retrait de la limite depuis le bord, de 0,1 à 25 m.
- `sampleSpacing` : intervalle approximatif des échantillons, de 0,5 à 12 m.
- `closed` : boucle fermée ou parcours ouvert.

Champs consultables : `length`, `width`, `name`, `points`, `closed`, `samples`, `wall`, `surfaceGrip`. Pour modifier un circuit, construisez une nouvelle instance plutôt que d'altérer ses points et échantillons internes.

Méthodes :
- `sample(s,d=0)` : renvoie `{s,x,y,z,heading,curvature,pitch,width}`. Les distances bouclent sur circuit fermé ou sont bornées en parcours ouvert.
- `project(x,z,near=null)` : renvoie `{s,d,heading,y,distance}`, la projection horizontale la plus proche ; la distance précédente facultative aide à conserver le bon numéro de tour.
- `toJSON()` : renvoie un objet JSON avec version de schéma.
- `Track.fromJSON(json)` : accepte un objet ou une chaîne et reconstruit le circuit.
- `Track.import(data)` : alias de `fromJSON`.

```js
const texte = JSON.stringify(track.toJSON());
const circuit = Track.import(texte);
const p = circuit.sample(100, 2);
const q = circuit.project(p.x, p.z, 100);
```

La ligne centrale est construite par interpolation Catmull–Rom. L'importeur n'est pas un système général de collisions avec des maillages triangulaires ni un éditeur de terrain photogrammétrique.

## VehicleSpec et createVehicle — `src/vehicle.js`

`new VehicleSpec(options={})` crée une fiche physique immuable. `createVehicle(options)` accepte une fiche ou un objet de paramètres et construit la fiche correspondante.

| Paramètre | Défaut | Signification |
|---|---:|---|
| name | Roadster | Nom |
| model | null | Référence visuelle facultative |
| color | 0xe33445 | Teinte hexadécimale |
| style | gt | Catégorie visuelle |
| mass | 1250 | kg |
| power | 275 | kW |
| maxSpeed | 275 | km/h |
| length | 4,5 | m |
| width | 1,85 | m |
| height | 1,3 | m |
| wheelbase | 2,65 | m |
| trackWidth | min(width×0,85, 1,6) | m |
| tireRadius | 0,33 | m |
| centerOfGravity | 0,48 | m |
| tireMu | 1,3 | Coefficient d'adhérence |
| dragCoefficient | 0,31 | Coefficient de traînée sans unité |
| frontalArea | width×height×0,8 | m² |
| downforce | 1,7 | Coefficient simplifié d'appui aérodynamique |
| rollingResistance | 0,016 | Sans unité |
| brakePower | 1,15 | Coefficient de freinage |
| maxSteer | 0,43 | rad |
| springRate | 35000 | N/m |
| damper | 4200 | N·s/m |
| capacity | 65 | L |
| redline | 7600 | tr/min |
| ratios | [3.2,2.18,1.63,1.28,1.05,.86] | Rapports positifs décroissants |
| finalDrive | Calculé d'après régime, rapport, rayon de roue et vitesse | Sans unité |
| drivetrain | RWD | FWD traction ; RWD propulsion ; AWD intégrale |

Le constructeur valide les nombres et les rapports ; la liste comprend 2 à 10 rapports strictement décroissants. Les paramètres n'ont pas vocation à reproduire exactement une voiture homologuée.

Méthodes `spec.toJSON()` et `VehicleSpec.fromJSON(value)` pour sérialiser et revalider. Une nouvelle fiche permet de changer les réglages :

```js
const config = createVehicle({name:'Club racer',power:220,mass:1180,drivetrain:'RWD'});
const reglee = createVehicle({...config.toJSON(),maxSpeed:265,finalDrive:3.6});
```

## Météo Weather — `src/weather.js`

`new Weather({condition='clear',timeOfDay=13,dayRate=0,temperature,wetness,schedule=[]})`

- Identifiants : `clear` (sec), `cloudy` (nuageux), `light_rain`, `heavy_rain`, `storm`, `fog`, `snow`, `sandstorm`.
- `timeOfDay` : heure de l'horloge du ciel, bouclant sur 24 h.
- `dayRate` : heures simulées par heure réelle, de 0 (heure figée) à 24.
- `temperature` : température facultative en °C.
- `wetness` : humidité de la piste initiale entre 0 et 1.
- `schedule` : tableau d'événements `{at,condition}`, `at` étant le temps écoulé de simulation en secondes.

Méthodes :
- `setCondition(id)` : définit la condition cible ; pluie, brouillard et dépôts évoluent sur les pas suivants.
- `setTimeOfDay(hour)` : positionne l'heure du ciel.
- `step(dt)` : avance la météo. Si elle est pilotée par le moteur, ne l'avancez pas une seconde fois vous-même.
- `snapshot()` : condition, timeOfDay, rain, wetness, grip, temperature, visibility, fog, snow, sand, cover, dust, lightning, sunElevation, daylight.

```js
const meteo = new Weather({
  condition:'clear',timeOfDay:18,dayRate:6,
  schedule:[{at:20,condition:'heavy_rain'},{at:100,condition:'cloudy'}]
});
meteo.setTimeOfDay(19);
```

L'évolution météorologique est une approximation à faible coût, pas une simulation de dynamique des fluides ou d'astronomie.

## Pilote AIController — `src/ai.js`

`new AIController({difficulty=.85,lane=0,lookahead=1,avoidance=true})`

- `difficulty` : multiplicateur de vitesse/difficulté de 0,25 à 1,15.
- `lane` : décalage transversal cible en mètres.
- `lookahead` : facteur d'anticipation entre 0,5 et 2.
- `avoidance` : active l'évitement simplifié des véhicules proches.

`input(car,{track,weather,vehicles})` calcule `{steer,throttle,brake}` pour une voiture IA. Passez un aperçu météo et des véhicules avec fiche physique et coordonnées de circuit. Le pilote reste un contrôleur explicite : pas d'assistance secrète imposée au joueur. Les décisions utilisent l'adhérence, la vitesse, le freinage et la courbure estimés, non une stratégie apprise.

## Simulateur RacingEngine — `src/core.js`

`new RacingEngine({track,weather=new Weather(),stepHz=90,maxSubSteps=18,mode='sport',collisions=true})`

- `track` : Track ou définition de circuit valide. Chaque moteur possède son propre état.
- `weather` : instance Weather ou paramètres correspondants.
- `stepHz` : fréquence physique fixe de 30 à 240 Hz, 90 Hz par défaut, indépendante de la fréquence du rendu.
- `maxSubSteps` : limite des pas par appel (1 à 120, 18 par défaut).
- `mode` : `arcade`, `sport`, `simulation`. Modifie les approximations de dynamique, pneus et freins.
- `collisions` : active les contacts simples avec murs et autres voitures.

| Méthode | Résultat |
|---|---|
| `addVehicle(spec={},options={})` | Ajoute une voiture et renvoie un identifiant unique. |
| `removeVehicle(id)` | Vrai si une voiture a été retirée. |
| `setInput(id,input)` | Mémorise les commandes normalisées jusqu'au prochain changement ; ID inconnu refusé. |
| `setAI(id,ai=true)` | Attache l'IA par défaut, un contrôleur personnalisé avec `input`, ou détache l'IA avec false/null. |
| `resetVehicle(id,{s=0,d=0,heading,speed=0})` | Recrée le véhicule en conservant ID, fiche physique et IA. |
| `update(realDt,inputs={})` | Simule les pas fixes, renvoie le nombre de pas exécutés. |
| `snapshot()` | État de simulation, piste, météo, véhicules et statistiques. |
| `on(event,listener)` | Enregistre un écouteur et renvoie une fonction de désabonnement. |
| `off(event,listener)` | Retire l'écouteur. |

Options d'ajout : `{id,s=0,d=0,heading,speed=0,ai}`. Utilisez des chaînes de caractères uniques comme identifiants pour les clés du dictionnaire `inputs`. En l'absence de `heading`, le véhicule commence sur la tangente de la piste. La vitesse initiale est en m/s. Limite de 64 véhicules par simulation, sans garantie de fréquence d'images.

Les commandes `{throttle,brake,steer}` sont mémorisées ; `gas` est un alias historique de throttle. Les ID absents d'un appel conservent leurs commandes précédentes. Envoyez explicitement des zéros quand le joueur lâche les pédales. L'IA prend la priorité uniquement pour les véhicules auxquels elle est attachée. Un appel accepte au maximum 0,5 s de simulation, puis applique la limite des pas. Le temps abandonné figure dans `droppedTime`.

```js
const moteur = new RacingEngine({track,weather:new Weather(),mode:'sport'});
const joueur = moteur.addVehicle({name:'Vous',color:0xff3344},{id:'player'});
const rival = moteur.addVehicle({name:'Rival',power:290},{
 id:'rival',s:12,d:2,ai:new AIController({difficulty:.8})
});
const retirer = moteur.on('lap',({id,lap,time})=>console.log(id,lap,time));
moteur.update(1/60,{[joueur]:{throttle:1,brake:0,steer:0}});
moteur.setInput(joueur,{throttle:0,brake:1,steer:0});
moteur.update(1/60);
retirer();
```

Événements : `vehicleAdded` / `vehicleRemoved` ({id}), `lap` ({id,lap}), `finish` ({id}, fin d'un parcours ouvert), `wallContact` ({id,side,speed,impact}), `carContact` ({a,b}). Tous comportent également `time`. Les conditions de classement et d'arrivée d'une course en boucle fermée restent gérées par votre application.

### Champs de l'état

`time` : secondes simulées ; `track` : instance réelle Track ; `weather` : aperçu météo ; `vehicles` : tableau de véhicules ; `stats` : `steps`, `droppedTime`, `wallContacts`, `carContacts`.

Chaque véhicule : id, name, spec, x, y, z, heading, pitch, roll, speed, velocityX, velocityZ, steer, throttle, brake, s, d, lap, rank, gear, rpm, fuel, frontTemp, rearTemp, frontWear, rearWear, brakeTemp, tyreGrip, damage, suspension, wheelTurn, offTrack et finished.

La suspension contient quatre états `{compression,velocity,load}` en m, m/s et N : avant-gauche, avant-droite, arrière-gauche, arrière-droite. Usure et dégâts normalisés ; températures °C ; carburant L. Il s'agit de télémétrie simulée, pas de mesures. Considérez état et fiche comme des données en lecture seule. Utilisez `track.toJSON()` pour l'export du circuit, non la sérialisation intégrale de Track.

Physique approximative : résistances longitudinales, appui aérodynamique, limites de traction/freinage, modèle bicyclette avec cercle d'adhérence, boîte automatique, carburant et télémétrie pneus/freins, transfert de charge et ressort-amortisseur. Les contacts simples ne déforment pas les carrosseries. Marche arrière, simulation de pièces mécaniques détaillées et collisions de maillages arbitraires ne sont pas incluses dans cet aperçu.

## Rendu Renderer — `src/render.js`

`new Renderer(canvas,{quality:'auto',camera:new ChaseCamera()})`

Niveaux `auto`, `low`, `medium`, `high`. Le moteur choisit WebGL 2 lorsqu'il est disponible et sinon un rendu projeté Canvas. Ce dernier dispose d'une fidélité et d'effets différents.

- `render(snapshot,track,{playerId,dt})` : dessine piste et véhicules. La caméra suit le véhicule choisi ; renvoie les statistiques fps, triangles, backend.
- `setCamera(camera)` : choisit une caméra respectant le contrat update.
- `resize()` : ajuste le tampon du canvas et renvoie largeur et hauteur en pixels.
- `setQuality(mode)` : modifie la qualité visuelle sans altérer la physique.
- `setVehicleModel(id,model)` : fournit un maillage statique personnalisé validé.
- `dispose()` : libère les ressources. Cessez de dessiner ensuite.

Le rendu ne définit pas automatiquement les collisions à partir des modèles importés.

## Caméras — `src/camera.js`

Contrat d'une caméra personnalisée : un objet avec `update(vehicle,dt)` renvoyant `{position:[x,y,z],target:[x,y,z],fov}`. Les coordonnées sont métriques, le champ de vision est en degrés.

| Classe | Options (défauts) |
|---|---|
| ChaseCamera | distance=8, height=3.1, fov=62, smoothing=9, lookAhead=8, targetHeight=.8, side=0 |
| FixedCamera | position=[0,5,10], target=[0,0,0], fov=55 |
| CockpitCamera | height=1.1, forward=.15, fov=82 |

`ChaseCamera.reset()` réinitialise son lissage, notamment après un redémarrage ou une téléportation. Les caméras calculent une pose visuelle sans agir sur la direction du véhicule.

```js
const camera = new ChaseCamera({distance:10,height:4,fov:65});
const renderer = new Renderer(canvas,{quality:'auto',camera});
```

## Commandes InputController — `src/input.js`

`new InputController(element,{keyboard=true,gamepad=true,touch=true,sensitivity=28,deadZone=.08,mode:'auto'})`.

- `read()` renvoie les trois commandes normalisées.
- `setMode('auto'|'touch'|'tilt'|'keyboard')` sélectionne le mode.
- `enableGyroscope()` renvoie une promesse : vrai si l'autorisation est acceptée et le mode inclinaison choisi, faux en cas de refus/non-disponibilité. Vérifiez la réception d'événements réels ; la seule permission ne suffit pas.
- `calibrate()` capture le point neutre lorsqu'un capteur a fourni des données.
- `setButtons({throttle=0,brake=0,steer=0})` transmet les commandes de votre interface.
- `dispose()` retire écouteurs et données d'interactions.

Clavier : flèches ou W/A/S/D, espace pour le frein. Tactile : glisser côté gauche pour diriger, extrême droite pour accélérer, zone droite intermédiaire pour freiner. En mode inclinaison, le capteur dirige et les pédales tactiles restent actives. Manette standard : axe gauche, boutons 7 et 6 pour accélérateur et frein ; les dispositions différentes nécessitent un adaptateur.

```js
const input = new InputController(canvas);
gyroButton.addEventListener('click',async ()=>{
  if (!(await input.enableGyroscope())) input.setMode('touch');
});
```

## Maillages statiques personnalisés — `src/models.js`

`createModel(meshes)` accepte un tableau d'objets :
- `positions` : tableau plat xyz (m).
- `indices` : indices des triangles (facultatifs pour une liste triangulaire non indexée).
- `normals` : normales xyz par sommet, calculées si absentes.
- `color` : RGBA normalisé, alpha=1 par défaut.

Le résultat contient `{meshes,triangles}` ; données converties en tableaux typés Float32Array et Uint32Array.

```js
const model = createModel([{
 positions:[-1,0,0,1,0,0,0,1,0], indices:[0,1,2], color:[.9,.12,.14,1]
}]);
renderer.setVehicleModel(id,model);
```

`parseGLB(buffer,{scale=1,rotateY=0})` valide et importe la géométrie statique **glTF 2.0 binaire**, non compressée, sous forme de triangles et facteurs de couleur des matériaux. Elle applique les transformations de nœuds. `rotateY` est en radians. Les extensions Draco, les accès épars et les primitives non triangulaires sont refusées. **Images de textures, animations, squelettes et extensions avancées de matériaux ne sont pas rendus**. Consultez `model.warnings` pour identifier les ressources omises.

`loadGLB(source,options)` est une variante asynchrone acceptant URL, Blob ou ArrayBuffer. Elle ne constitue pas un importeur/exporteur glTF universel. Utilisez exclusivement les ressources autorisées.

## Fonctions et constantes utilitaires

- `defaultCarModel(color=[.88,.12,.17,1])` : crée le modèle statique procédural de démonstration ; résultat compatible avec `setVehicleModel`.
- `buildTrackMeshes(track,quality='medium')` : génère des morceaux de piste contenant `center`, `radius` et `meshes`. Choisissez low/medium/high pour régler la densité. Le moteur s'en sert pour dessiner route, bordures et barrières et écarter les morceaux éloignés.
- `carOverlap(a,b)` : détecte le contact des empreintes rectangulaires orientées par le théorème des axes séparateurs. Passez des états comprenant x, z, heading et spec length/width. Renvoie `null` en l'absence de contact, sinon `{depth,nx,nz}` (pénétration en mètres, normale de A vers B). Ce n'est pas une collision complète de carrosseries.
- `WEATHER_CONDITIONS` : définitions des conditions météorologiques par identifiant.
- `PHYSICS_NAMES` : noms d'affichage `['Arcade','Sport','Simulation']` (le paramètre mode du simulateur attend les formes minuscules).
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
