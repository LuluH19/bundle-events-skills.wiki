# bundle-trip-dates

> Exemple : « Un retour le même jour cherche des trains avant mon arrivée. »

**Déclencheur** : tout bug de date ou d'heure : le calendrier, les voyages dans la journée, « arriver avant » et « partir après », ou les heures de recherche de train.

## À quoi il sert

Comprendre comment une date choisie devient une heure de recherche, et garder les règles du calendrier intactes. Plusieurs PR ont touché cette zone (#124, #164, #183) : vérifier le comportement actuel avant de le changer.

## Comment l'utiliser

Ouvrez votre agent dans la copie locale de l'application Bundle Events (voir [Utiliser les skills](Utiliser-les-skills)).

**Lancer** : décrivez simplement le problème, l'agent choisit ce skill d'après sa description. Pour le forcer : `/bundle-trip-dates` dans Claude Code ou Cursor, `$bundle-trip-dates` dans Codex.

**Prérequis**

- Aucun. Les tests utilisent un `now` fixe.

**À fournir dans la demande**

- La date de départ, la date de retour, aller simple ou aller-retour.
- Les heures « arriver avant » / « partir après » si vous les avez mises.
- Quand vous avez fait le test (aujourd'hui ? quelle heure ?). La plupart des bugs en dépendent.

**Exemples de demandes**

- « Un retour le même jour cherche des trains avant mon arrivée. »
- « Je pars aujourd'hui sans heure et la recherche commence à 8 h. »
- « Le calendrier m'empêche de mettre "partir après 18 h" ce soir. »

**Ce que vous obtenez** : La règle en jeu (`outboundSearch`, `returnSearch`, sélecteur), si le comportement est voulu, et sinon un correctif testé avec un `now` fixe.

## Comment il fonctionne

1. **Lire** les règles du calendrier dans docs/features/user-flow.md, src/components/DateRangePicker.tsx et src/utils/date.ts.
2. **Figer le cas** : date de départ, date de retour, aller simple ou aller-retour, heures optionnelles « arriver avant » et « partir après », et l'heure actuelle. La plupart des bugs dépendent de « aujourd'hui ».

### Le flux des dates

DateRangePicker transmet `checkin`, `checkout`, `arriveBy` et `leaveAfter` à BundleBuilder.

**`outboundSearch`** transforme le jour aller en heure de recherche :
- une heure « arriver avant » cherche par arrivée ;
- aujourd'hui sans heure cherche à partir de maintenant ;
- un autre jour commence à 08:00 pour une valeur date seule, alors qu'une ancienne valeur avec heure garde son heure.

**`returnSearch`** part de `leaveAfter`, sinon d'une heure minimum passée par l'appelant (un `arriveBy` le même jour), sinon de 10:00. Il remonte l'heure à ce minimum si elle est plus basse, et ramène une heure passée à maintenant.

**Autres fonctions :**
- `isSameDayTrip` décide de l'hôtel ;
- `stayNights` (src/utils/trip.ts) donne le nombre de nuits, testé dans src/__tests__/trip.test.ts ;
- `getDaysDiff` sert seulement à découper un total LiteAPI en prix par nuit.

### Règles à préserver

- Le sélecteur bloque un « arriver avant » passé aujourd'hui. Un « partir après » passé est autorisé et ramené à maintenant par `returnSearch`.
- Le même jour, quand les deux heures sont définies, « partir après » doit être plus tard que « arriver avant ». Le sélecteur compare les deux champs, pas l'heure d'arrivée réelle du train.
- Un aller-retour dans la journée n'a pas d'hôtel sauf si `hotelOptIn` est activé. Changer les dates rechoisit l'hôtel et remet à zéro les états « Réservé ».
- Les dates sont en `YYYY-MM-DD`, mais une ancienne valeur avec heure reste acceptée.

## Vérification

Tester avec un `now` fixe dans src/__tests__/date.test.ts, qui passe déjà `NOW` à ces fonctions. Couvrir aujourd'hui, demain, un retour le même jour et une ancienne valeur datetime. Puis vérifier les heures affichées sur « Ton voyage » et « Réserver » dans le navigateur, et mettre à jour la section calendrier de docs/features/user-flow.md si une règle change.

---
Source : [skills/bundle-trip-dates/SKILL.md](https://github.com/LuluH19/bundle-events-skills/blob/main/skills/bundle-trip-dates/SKILL.md)
