# bundle-transport-routing

> Exemple : « Pourquoi n'y a-t-il pas de train entre Lyon et Grenoble ? »

**Déclencheur** : un mode de transport manque, une durée semble fausse, ou un vol devrait être interdit.

## À quoi il sert

Transformer « pourquoi cette option manque-t-elle ? » en une courte recherche. Le calcul d'itinéraire est le cœur du produit et cache le plus de cas particuliers.

## Comment l'utiliser

Ouvrez votre agent dans la copie locale de l'application Bundle Events (voir [Utiliser les skills](Utiliser-les-skills)).

**Lancer** : décrivez simplement le problème, l'agent choisit ce skill d'après sa description. Pour le forcer : `/bundle-transport-routing` dans Claude Code ou Cursor, `$bundle-transport-routing` dans Codex.

**Prérequis**

- Optionnel : `npm run dev` pour appeler les routes.

**À fournir dans la demande**

- Le départ et le lieu de l'événement (ville ou adresse).
- La date et les heures « arriver avant » / « partir après » si vous les avez mises.
- Le mode qui manque ou la durée qui semble fausse.

**Exemples de demandes**

- « Pourquoi n'y a-t-il pas de train entre Lyon et Grenoble ? »
- « Le bus Rennes - Saint-Malo affiche une durée bizarre. »
- « Un vol Paris-Bordeaux est proposé alors qu'il devrait être interdit. »

**Ce que vous obtenez** : L'étape qui produit le résultat : un seuil de distance, l'interdiction des vols courts, un repli qui a tourné, ou la sélection d'option. Avec un test Vitest si c'est un bug.

## Comment il fonctionne

1. **Lire** docs/features/transport-routing.md, src/utils/algorithms/routing.ts et `computeOptions` dans src/services/travel.ts.
2. **Figer le cas** : coordonnées de départ et du lieu, contraintes de date et d'heure (`arriveBy`, `leaveAfter`), option manquante ou fausse.
3. **Calculer d'abord la distance à vol d'oiseau**, car beaucoup de « mode manquant » sont juste sous un seuil :

| Mode | Condition |
| --- | --- |
| Marche | moins de 8 km |
| Voiture | toujours proposée |
| Bus | plus de 10 km |
| Train | plus de 20 km |
| Avion | plus de 200 km, si non interdit |

   `isShortHaulFlightBanned` s'applique quand les deux points sont en France métropolitaine et que le meilleur vrai trajet ferroviaire principal fait moins de `SHORT_HAUL_RAIL_THRESHOLD_MIN` (150 minutes). Les modes locaux (RER, Transilien, métro, tram) sont exclus de ce trajet.

4. **Une durée suspecte signifie souvent qu'un repli a tourné.** Trouver lequel :

| Type | Chaîne de repli |
| --- | --- |
| Route | Mapbox, puis OSRM |
| Rail | Géométrie SNCF, puis OpenRailRouting, puis la route à 200 km/h |
| Bus | Horaires GTFS, puis estimation à 55 km/h |

### Cas du bus

La recherche d'horaires bus ne tourne qu'à partir de 15 km. En dessous, le trajet bus est un simple segment routier. Au-dessus, une estimation à 55 km/h signifie que `fetchBusConnection` (routing.ts) n'a rien obtenu :

- vérifier d'abord la réponse de `/api/buses/search` : un statut non OK, une erreur réseau ou un JSON invalide font tous basculer sur le repli ;
- si elle renvoie `connection: null`, vérifier les arrêts et liaisons que `findBusConnection` (src/utils/algorithms/bus-connection.ts) a trouvés dans src/utils/constants/bus-network.json ;
- le client n'envoie pas de date : aucun filtre de jour de semaine, et rien ne compare les dates à la fenêtre GTFS ;
- rafraîchir avec `npm run gtfs:sync` seulement quand son `validTo` est dépassé, car les horaires deviennent obsolètes sans prévenir.

### Cas de la sélection

Les setters d'options de BundleBuilder gardent l'id sélectionné s'il existe encore dans les nouvelles options. Sinon `pickOption(options, preference)` reclasse tout. Les bugs de sélection se tracent dans ces setters.

## Vérification

Reproduire avec un cas Vitest ciblé près de src/__tests__/segments.test.ts, timed-segments.test.ts, empty-segments.test.ts ou bus-connection.test.ts, en stubbant le réseau à la frontière de la route. src/__tests__/travel.integration.test.ts couvre tout le service. Indiquer l'étape qui a produit le mauvais résultat, et mettre à jour les tableaux de la doc si un seuil change.

---
Source : [skills/bundle-transport-routing/SKILL.md](https://github.com/LuluH19/bundle-events-skills/blob/main/skills/bundle-transport-routing/SKILL.md)
