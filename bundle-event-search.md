# bundle-event-search

> Exemple : « Le Zénith apparaît deux fois dans la recherche d'événements. »

**Déclencheur** : un événement ou un lieu manque, apparaît en double ou est mal classé, y compris dans « Des idées de sortie ».

## À quoi il sert

Trouver quelle source a répondu et quelle règle de filtrage, de classement ou de dédoublonnage produit le résultat observé.

## Comment l'utiliser

Ouvrez votre agent dans la copie locale de l'application Bundle Events (voir [Utiliser les skills](Utiliser-les-skills)).

**Lancer** : décrivez simplement le problème, l'agent choisit ce skill d'après sa description. Pour le forcer : `/bundle-event-search` dans Claude Code ou Cursor, `$bundle-event-search` dans Codex.

**Prérequis**

- `npm run dev` pour appeler `/api/events/search`.

**À fournir dans la demande**

- Le texte recherché ou les villes.
- L'événement ou le lieu attendu, et ce que vous avez vu à la place.

**Exemples de demandes**

- « Le Zénith apparaît deux fois dans la recherche d'événements. »
- « Le concert de samedi à l'Olympia ne sort pas quand je tape "Olympia". »
- « Des idées de sortie à Lille ne montre que des événements parisiens. »

**Ce que vous obtenez** : La source qui a répondu, la règle (filtrage par ville, classement, dédoublonnage, cache vide) qui produit le résultat, et un test si c'est un bug.

## Comment il fonctionne

1. **Lire** la section événements de docs/api/internal-routes.md, src/app/api/events/search/route.ts, src/services/event-search.ts, src/adapters/events/ et src/utils/algorithms/venue-dedupe.ts.
2. **Figer la requête** : le texte `q` ou la liste `cities=`, l'événement ou le lieu attendu, et ce que l'utilisateur a vu.
3. **Appeler** `/api/events/search` sur `npm run dev` avec les mêmes paramètres et lire `eventSource` et `X-Cache`.

### Sources

| Type | Sources, dans l'ordre |
| --- | --- |
| Événements | Ticketmaster, puis OpenAgenda, puis Open Data IDF |
| Lieux | Mapbox POI et Nominatim |

Sans `TICKETMASTER_API_KEY`, la recherche commence à OpenAgenda.

### Règles de classement

- Une requête par ville met en premier les concerts, festivals, spectacles et matchs de cette ville.
- Les idées filtrent sur `eventsConfig.ideaKeywords`, alternent ville par ville, s'arrêtent à `eventsConfig.ideasLimit` et ne contiennent aucun lieu.

### Diagnostic

- **Lieu manquant** : vérifier le filtrage par ville avec `isInCity` et l'ordre des coordonnées.
- **Doublon** : vérifier les règles de dédoublonnage sur le nom et les coordonnées.
- **Liste vide persistante** : les listes d'événements et de lieux sont mises en cache même vides, pendant 6 heures et 7 jours. Une réponse vide mise en cache pendant une panne reste jusqu'à expiration : vérifier que le fetcher a levé une erreur au lieu de renvoyer `[]`.

## Vérification

Reproduire dans src/__tests__/venue-city.test.ts ou providers.test.ts avec des payloads anonymisés. Mettre à jour la doc de la route quand le classement ou les sources changent.

## Skills liés

[bundle-api-cache](bundle-api-cache) pour le cache, [bundle-new-provider](bundle-new-provider) pour ajouter une source.

---
Source : [skills/bundle-event-search/SKILL.md](https://github.com/LuluH19/bundle-events-skills/blob/main/skills/bundle-event-search/SKILL.md)
