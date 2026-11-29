# bundle-api-cache

> Exemple : « Fais passer le nouvel appel SNCF par le cache partagé. »

**Déclencheur** : faire passer un appel fournisseur par le cache d'API partagé, ou quand `X-Cache` semble faux.

## À quoi il sert

La plupart des fournisseurs sont payants ou limités en nombre d'appels, et les règles du cache sont faciles à mal appliquer. Ce skill donne la bonne façon de brancher un appel et de diagnostiquer un cache qui se comporte mal.

## Comment l'utiliser

Ouvrez votre agent dans la copie locale de l'application Bundle Events (voir [Utiliser les skills](Utiliser-les-skills)).

**Lancer** : décrivez simplement le problème, l'agent choisit ce skill d'après sa description. Pour le forcer : `/bundle-api-cache` dans Claude Code ou Cursor, `$bundle-api-cache` dans Codex.

**Prérequis**

- `npm run dev` pour vérifier `X-Cache`.
- Supabase configuré pour le niveau partagé, sinon le cache reste en mémoire.

**À fournir dans la demande**

- Le fournisseur et la route concernés.
- Pour un problème : la valeur de `X-Cache` observée et ce que vous attendiez.

**Exemples de demandes**

- « Fais passer le nouvel appel SNCF par le cache partagé. »
- « La recherche d'hôtels fait toujours `miss`, même pour deux requêtes identiques. »
- « Les événements restent vides depuis la panne d'hier. »

**Ce que vous obtenez** : L'appel branché sur `cached()` avec ses durées et sa doc, ou la cause du problème (clés différentes, fetcher qui avale l'erreur, disjoncteur, quota, tables absentes). Vérifié par un `miss` puis un `hit`.

## Comment il fonctionne

À lire d'abord : docs/architecture/api-cache.md, src/lib/api-cache.ts et src/config/api-cache.ts.

### Architecture en trois niveaux

1. Mémoire par instance
2. Table Supabase `api_cache`
3. Le `fetcher` du fournisseur

Des requêtes identiques simultanées partagent un seul appel.

### Brancher un appel

- Envelopper l'appel amont avec `cached({ provider, key, ttlMs, staleMs, fetcher, shouldStore })` **dans le route handler**, pas dans le service client.
- `cached()` préfixe déjà la clé avec `<provider>:` : passer seulement la requête normalisée comme `key`. Arrondir les coordonnées et normaliser les dates de la même façon pour tous les appelants. Jamais de clé, token ou e-mail dans la clé.
- Le `fetcher` doit **lever une erreur** en cas d'échec. Renvoyer `[]` désactive sans bruit le repli sur la valeur périmée.
- Laisser `shouldStore` par défaut (les résultats vides ne sont pas stockés), sauf si une liste vide est une vraie réponse, comme pour les événements et les lieux.
- Ajouter le TTL et la fenêtre de péremption dans src/config/api-cache.ts et dans le tableau des durées de la doc.
- Pour un nouveau fournisseur, ajouter une ligne `API_DAILY_LIMIT_<PROVIDER>` à .env.example et à docs/getting-started/environment.md.
- Renvoyer l'en-tête `X-Cache: hit | miss | stale` comme les autres routes.

### Diagnostiquer

| Symptôme | Cause probable |
| --- | --- |
| Des `miss` répétés | Deux appelants construisent des clés différentes pour la même requête : loguer les deux clés |
| Une réponse périmée ou vide qui ne se rafraîchit jamais | Le fetcher a avalé une erreur, le disjoncteur est ouvert (3 échecs, pendant 60 secondes), ou le quota journalier dans `api_usage` est épuisé |
| Un avertissement `[api-cache]` mémoire seule | Supabase manque, ou les tables `api_cache` et `api_usage` n'ont jamais été créées |

Le fichier de migration nommé par docs/database/schema.md n'est pas commité : vérifier les tables directement dans Supabase.

## Vérification

```sh
npm test -- src/__tests__/api-cache.test.ts
```

Pour une route : deux requêtes identiques sur `npm run dev` qui montrent `miss` puis `hit`.

## Skills liés

[bundle-new-provider](bundle-new-provider) et [bundle-route-guard](bundle-route-guard) s'appuient sur ce skill.

---
Source : [skills/bundle-api-cache/SKILL.md](https://github.com/LuluH19/bundle-events-skills/blob/main/skills/bundle-api-cache/SKILL.md)
