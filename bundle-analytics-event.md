# bundle-analytics-event

> Exemple : « Suis les clics sur le nouveau bouton de réservation d'hôtel. »

**Déclencheur** : ajouter, modifier ou déboguer un événement PostHog.

## À quoi il sert

Ajouter des événements cohérents avec ceux qui existent, sans casser les funnels des dashboards ni envoyer de données personnelles, et comprendre pourquoi un événement n'apparaît pas.

## Comment l'utiliser

Ouvrez votre agent dans la copie locale de l'application Bundle Events (voir [Utiliser les skills](Utiliser-les-skills)).

**Lancer** : décrivez simplement le problème, l'agent choisit ce skill d'après sa description. Pour le forcer : `/bundle-analytics-event` dans Claude Code ou Cursor, `$bundle-analytics-event` dans Codex.

**Prérequis**

- Pour voir un événement : `POSTHOG_PROJECT_TOKEN` et `POSTHOG_HOST` dans `.env.local`, puis relancer `npm run dev`.

**À fournir dans la demande**

- L'action à suivre et l'écran où elle a lieu.
- Pour un débogage : le nom de l'événement et l'environnement (en local, il n'apparaît jamais dans les insights, c'est normal).

**Exemples de demandes**

- « Suis les clics sur le nouveau bouton de réservation d'hôtel. »
- « L'événement hotel_selected n'apparaît pas dans PostHog. »
- « Ajoute le mode de transport à l'événement de recherche. »

**Ce que vous obtenez** : Un événement cohérent avec les autres (ou une propriété ajoutée à un événement existant), sans donnée personnelle, documenté dans docs/features/analytics.md. Pour un débogage : la cause et comment voir l'événement (`?__posthog_debug=true`).

## Comment il fonctionne

À lire d'abord : docs/features/analytics.md. Elle liste chaque événement par écran, avec le fichier qui l'envoie, ses propriétés et les dashboards qui le lisent.

### Ajouter ou modifier un événement

1. **Réutiliser avant de créer.** Si un événement existant couvre déjà l'action, lui ajouter une propriété plutôt que créer un nouveau nom. Les funnels écoutent des noms exacts comme `transport_booking_opened`, et un événement parallèle coupe les données en deux.
2. **Nommer** comme les autres : snake_case en `<objet>_<verbe au passé>`, par exemple `hotel_selected`.
3. **Propriétés.** Reprendre les noms et valeurs des tableaux de la doc (`direction`, `transport_mode`, `provider`, `source`). Garder le vocabulaire propre à chaque événement :
   - `transport_booking_opened` utilise `booking_type` (`round_trip` ou `one_way`) ;
   - `hotel_booking_opened` n'envoie que `provider` ;
   - les événements de recherche utilisent le booléen `round_trip`.
4. **Où l'envoyer.** Appeler `posthog.capture` une seule fois, dans le handler où l'action a lieu. La plupart des événements sont dans src/components/BundleBuilder.tsx, ceux de réservation dans src/components/views/BookView.tsx. Pas depuis un effet qui se relance à l'hydratation, sinon le funnel compte l'action deux fois.
5. **Vie privée.** Jamais d'e-mail, d'adresse postale, de coordonnées ni de texte libre saisi. Envoyer des booléens, des enums et des montants arrondis, comme `estimated_total_eur`. Les valeurs dérivées vont dans src/utils/analytics.ts avec un test dans src/utils/analytics.test.ts, comme `venueProvider`. Pas de `posthog.identify`, il n'y a pas encore de comptes.
6. **Documenter.** Ajouter la ligne dans le bon tableau de docs/features/analytics.md. Pour un renommage ou une suppression, indiquer dans la PR quel insight de dashboard l'utilise, car ces funnels cassent sans bruit.

### Déboguer un événement manquant

- Le navigateur envoie à `/ingest`, que next.config.ts réécrit vers `POSTHOG_HOST`.
- Sans `POSTHOG_PROJECT_TOKEN` ou `POSTHOG_HOST`, PostHog n'est pas initialisé et chaque capture est ignorée. Ces variables sont injectées au build : relancer `npm run dev` après les avoir changées dans `.env.local`.
- Le body de `/ingest` est compressé : l'onglet réseau montre seulement si la requête a renvoyé 200. Pour lire l'événement, ouvrir la page avec `?__posthog_debug=true` et regarder la console en faisant l'action une fois, ou consulter les événements live du projet dans PostHog.
- Chaque insight exclut `localhost` et les IP locales avec un filtre `$host` : un événement envoyé depuis `npm run dev` n'apparaît jamais dans les insights. C'est normal.
- Les logs serveur de src/lib/posthog-logs.ts sont des logs OpenTelemetry, pas des événements, et n'apparaissent jamais dans les insights non plus.

## Skills liés

[bundle-env-check](bundle-env-check) pour les variables PostHog sur Vercel.

---
Source : [skills/bundle-analytics-event/SKILL.md](https://github.com/LuluH19/bundle-events-skills/blob/main/skills/bundle-analytics-event/SKILL.md)
