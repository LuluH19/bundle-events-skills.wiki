# bundle-hotels

> Exemple : « Tous les hôtels près de l'Accor Arena affichent "Prix indisponible". »

**Déclencheur** : des hôtels manquent, n'ont pas de prix, sont loin du lieu, ou le mauvais hôtel est choisi.

## À quoi il sert

Identifier quel maillon de la chaîne hôtelière a répondu et pourquoi l'hôtel choisi est celui-là.

## Comment l'utiliser

Ouvrez votre agent dans la copie locale de l'application Bundle Events (voir [Utiliser les skills](Utiliser-les-skills)).

**Lancer** : décrivez simplement le problème, l'agent choisit ce skill d'après sa description. Pour le forcer : `/bundle-hotels` dans Claude Code ou Cursor, `$bundle-hotels` dans Codex.

**Prérequis**

- `npm run dev` pour appeler `/api/hotels/search`.

**À fournir dans la demande**

- Le lieu de l'événement, les dates d'arrivée et de départ, la préférence choisie.
- Si c'est un aller-retour dans la journée.

**Exemples de demandes**

- « Tous les hôtels près de l'Accor Arena affichent "Prix indisponible". »
- « Aucun hôtel n'apparaît pour le Zénith de Nantes du 3 au 4 mai. »
- « L'hôtel choisi est à 12 km alors qu'il y en a un à côté. »

**Ce que vous obtenez** : Le maillon de la chaîne qui a répondu (LiteAPI, repli, Overpass, rien), la cause, et un test de reproduction si c'est un bug.

## Comment il fonctionne

1. **Lire** docs/features/hotels.md, src/app/api/hotels/search/route.ts, src/adapters/hotels/ et `pickHotel` dans src/utils/algorithms/recommend.ts.
2. **Figer le cas** : coordonnées du lieu, dates d'arrivée et de départ, `preference`, et s'il s'agit d'un aller-retour dans la journée (pas d'hôtel sauf si `hotelOptIn` est activé).
3. **Appeler** `/api/hotels/search` sur `npm run dev` avec la même requête et lire :
   - `X-Data-Source` : `liteapi`, `liteapi-venue`, `overpass` ou `none` ;
   - `X-Cache`.

   Cela dit quel maillon de la chaîne a répondu.

4. **Contrôler LiteAPI** : dates en `YYYY-MM-DD`, plafond du rayon, et `pricePerNight` calculé avec le bon nombre de nuits. Les conditions tarifaires (remboursable, annulation gratuite, pension) viennent du tarif le moins cher.

### Chaîne de repli

1. LiteAPI avec prix
2. Hôtels déjà vus autour du lieu, sans prix
3. Overpass, sans prix (« Prix indisponible »)
4. Liste vide

Les deux adaptateurs doivent **lever une erreur** en cas d'échec plutôt que renvoyer `[]`.

### Choix de l'hôtel

`pickHotel` préfère les hôtels avec prix et proches. Changer les dates rechoisit l'hôtel et remet à zéro les états « Réservé ».

## Vérification

Reproduire dans src/__tests__/hotels-fallback.test.ts ou recommend.test.ts avec des payloads anonymisés. Mettre à jour docs/features/hotels.md si la chaîne ou la règle de choix change.

## Skills liés

[bundle-api-cache](bundle-api-cache) pour le cache, [bundle-trip-dates](bundle-trip-dates) pour les nuits et les allers-retours dans la journée, [bundle-booking-links](bundle-booking-links) pour le lien Booking.com.

---
Source : [skills/bundle-hotels/SKILL.md](https://github.com/LuluH19/bundle-events-skills/blob/main/skills/bundle-hotels/SKILL.md)
