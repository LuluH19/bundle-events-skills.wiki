# bundle-env-check

> Exemple : « Les événements marchent en local, mais Ticketmaster n'est jamais utilisé sur Vercel. »

**Déclencheur** : une fonctionnalité marche en local mais pas sur un preview Vercel ou en production.

## À quoi il sert

Comparer les variables d'environnement lues par le code avec celles documentées et configurées, et trouver celle dont dépend la fonctionnalité en panne.

## Comment il fonctionne

1. **Lire** docs/getting-started/environment.md, .env.example et src/config/.
2. **Inventorier.** Lister les variables lues par le code :

   ```sh
   rg "process.env" src next.config.ts
   ```

   Comparer avec .env.example et le tableau de la doc. Signaler les variables utilisées mais non documentées, et documentées mais inutilisées.

3. **Trouver la variable de la fonctionnalité et son repli :**

| Variable absente | Effet |
| --- | --- |
| `TICKETMASTER_API_KEY` | Les événements passent sur OpenAgenda |
| `BREVO_API_KEY` | L'e-mail est simulé (stub) |
| `LITEAPI_KEY` | Repli sur le sandbox |
| Supabase | Le cache tourne en mémoire seulement |

4. **Vérifier la frontière navigateur.** Le code navigateur ne peut lire que les valeurs `NEXT_PUBLIC_*` et les variables PostHog `POSTHOG_PROJECT_TOKEN` et `POSTHOG_HOST`, que next.config.ts injecte au build. `SUPABASE_SERVICE_ROLE_KEY` reste uniquement côté serveur.

5. **Pièges Vercel :**
   - guillemets conservés littéralement dans les valeurs (src/lib/email.ts les retire de `EMAIL_FROM`, les autres variables sont lues telles quelles) ;
   - valeurs différentes entre preview et production ;
   - variables ajoutées après le dernier déploiement, qui exigent un redéploiement ;
   - un `API_DAILY_LIMIT_*` trop bas fait répondre les routes uniquement depuis le cache ou le repli : comparer avec les compteurs de `api_usage`.

## Règle

Ne jamais afficher la valeur d'un secret. Rapporter chaque variable comme définie, vide ou manquante.

## Skills liés

[bundle-security](bundle-security) pour la liste des secrets serveur, [bundle-share-email](bundle-share-email), [bundle-analytics-event](bundle-analytics-event).

---
Source : [skills/bundle-env-check/SKILL.md](https://github.com/LuluH19/bundle-events-skills/blob/main/skills/bundle-env-check/SKILL.md)
