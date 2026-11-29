# bundle-map-rendering

> Exemple : « Le tracé du retour n'apparaît pas sur la carte. »

**Déclencheur** : une carte est vide, un tracé manque, ou la carte cadre la mauvaise zone.

## À quoi il sert

Déboguer l'affichage des cartes (moteur, ordre des coordonnées, cycle de vie des couches, cadrage) sur la carte que l'utilisateur a réellement vue.

## Comment l'utiliser

Ouvrez votre agent dans la copie locale de l'application Bundle Events (voir [Utiliser les skills](Utiliser-les-skills)).

**Lancer** : décrivez simplement le problème, l'agent choisit ce skill d'après sa description. Pour le forcer : `/bundle-map-rendering` dans Claude Code ou Cursor, `$bundle-map-rendering` dans Codex.

**Prérequis**

- `npm run dev` et un navigateur pour vérifier.

**À fournir dans la demande**

- Quelle carte : celle du voyage, la carte agrandie ou celle du choix d'hôtel.
- Ce que vous avez fait (premier chargement, bascule aller / retour, rechargement).
- Si vous le savez, Mapbox ou MapLibre (classes CSS `mapboxgl-` ou `maplibregl-`).

**Exemples de demandes**

- « Le tracé du retour n'apparaît pas sur la carte. »
- « La carte agrandie cadre sur l'océan Atlantique. »
- « La carte est vide au premier chargement, puis s'affiche après un clic. »

**Ce que vous obtenez** : La cause (moteur, ordre des coordonnées, couche ajoutée avant le chargement du style, cadrage) et un correctif vérifié sur la carte que vous avez vue.

## Comment il fonctionne

1. **Lire** src/components/TravelMap.tsx, src/components/trip/TripMap.tsx et src/lib/map-engine.ts.
2. **Identifier le moteur.** `resolveEngine` utilise Mapbox quand un token existe et que son style répond à temps, sinon MapLibre avec le style OpenFreeMap. Reproduire avec le moteur de l'utilisateur, reconnaissable aux classes CSS `mapboxgl-` ou `maplibregl-`.
3. **Ordre des coordonnées.** Les tuples de segments de route sont en `[lat, lng]`, les deux bibliothèques veulent `[lng, lat]`. Inverser les tuples de route une seule fois à leur entrée dans la carte, comme le fait `bounds.extend([lng, lat])`. Les marqueurs et hôtels construisent déjà `[lng, lat]` à partir de champs nommés `lat` et `lng` : ne pas les inverser une deuxième fois.
4. **Cycle de vie des couches.**
   - Les marqueurs peuvent être ajoutés tout de suite, mais les sources et couches exigent que le style soit chargé.
   - Le dessin passe par `drawRef`, qui tourne sur `map.on("load")` et quand les données changent après que `readyRef` est vrai. Une nouvelle couche doit suivre ce chemin, sinon elle disparaît au premier rendu.
   - Pour remplacer une source : retirer d'abord ses couches, puis la source. Pour une source stable comme `hotels`, appeler `setData`.
   - Le nettoyage appelle `map.remove()` et remet les flags à zéro : y remettre aussi tout nouveau ref, car chaque changement d'étape remonte BundleBuilder.
5. **Cadrage.**
   - Carte du voyage (TripMap passe `showHotels={false}`) : l'effet des marqueurs utilise `flyTo` pour un seul lieu et `fitBounds` sur les marqueurs et tous les points de route à partir de deux. Vérifier la carte intégrée et la carte agrandie.
   - Carte du choix d'hôtel (src/components/trip/HotelPicker.tsx) : active `showHotels`, saute cette branche et cadre le rayon autour du lieu dans un effet séparé.
   - Corriger et vérifier la carte que l'utilisateur a vue.

## Vérification

Dans le navigateur sur `npm run dev` : premier chargement, bascule aller / retour, ouverture de la carte agrandie, rechargement. Pour un test Playwright, réutiliser le stub de style minimal valide de e2e/home-flow.spec.ts : un objet vide fait planter mapbox-gl.

## Skills liés

[bundle-e2e-flow](bundle-e2e-flow) pour le test, [bundle-ui](bundle-ui) pour les couleurs en dur de TravelMap.tsx.

---
Source : [skills/bundle-map-rendering/SKILL.md](https://github.com/LuluH19/bundle-events-skills/blob/main/skills/bundle-map-rendering/SKILL.md)
