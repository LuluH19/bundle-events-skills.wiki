# bundle-security

> Exemple : « Relis cette PR côté sécurité : fuite de clé, routes, Supabase. » ou « Lance un exercice red team contre l'app en local. »

**Déclencheur** : avant d'ouvrir ou de relire une PR Bundle Events, quand un secret ou une clé d'API a pu fuiter, quand on ajoute ou modifie une route API, ou pour un exercice red team contre notre propre app.

## À quoi il sert

Deux missions, toujours sur nos propres actifs :

- une **porte blue team** sur chaque changement ;
- des **exercices red team** contre notre app lancée en local ou un preview à nous.

Il complète le `/security-review` intégré à Claude Code en y ajoutant la connaissance du projet et les playbooks red team.

À lire d'abord : docs/getting-started/environment.md, src/lib/supabase/server.ts, src/lib/api-cache.ts et src/__tests__/hotfix-security.test.ts. Les routes sont les 16 fichiers src/app/api/*/route.ts.

## Comment l'utiliser

Ouvrez votre agent dans la copie locale de l'application Bundle Events (voir [Utiliser les skills](Utiliser-les-skills)).

**Lancer** : décrivez simplement le problème, l'agent choisit ce skill d'après sa description. Pour le forcer : `/bundle-security` dans Claude Code ou Cursor, `$bundle-security` dans Codex.

**Prérequis**

- Pour le scan de secrets : gitleaks installé (`brew install gitleaks`). Pas `npx gitleaks`.
- Pour le red team : l'app lancée avec `npm run dev`, ou un preview Vercel à nous, avec des données de test.

**À fournir dans la demande**

- La branche ou la PR à vérifier.
- Pour une fuite : quel secret et où vous pensez l'avoir exposé.
- Pour le red team : la cible exacte (localhost ou URL de notre preview) et le playbook si vous le connaissez.

**Exemples de demandes**

- « Passe bundle-security sur ma branche avant que j'ouvre la PR. »
- « J'ai peut-être commité la clé Brevo, vérifie tout l'historique. »
- « Ajoute une route /api/trains/price : vérifie la sécurité de la route. »
- « Lance le playbook hunt-idor contre localhost:3000. »

**Ce que vous obtenez** : En blue team : la liste des points vérifiés (secrets, frontière serveur/client, routes, XSS, accès, dépendances) avec les problèmes trouvés. En red team : les failles confirmées, chacune corrigée sur une branche avec un test de régression. Il refuse toute cible qui n'est pas à nous.

## Blue team : sur chaque branche et chaque PR

### 1. Fuite de secrets (notre raté le plus fréquent)

- Aucun vrai secret dans le diff ni dans le dépôt. `.env*` est ignoré par Git, sauf `.env.example` qui ne contient que des valeurs factices.
- Scanner tout l'historique avec gitleaks (`brew install gitleaks`, ou un binaire de github.com/gitleaks/gitleaks) :
  - `gitleaks git --no-banner --redact .` pour tous les commits ;
  - `gitleaks git --no-banner --redact --pre-commit .` pour les changements non indexés (ajouter `--staged` pour les changements indexés).
  - Jamais `npx gitleaks` : le paquet npm de ce nom n'a rien à voir avec gitleaks.
- `NEXT_PUBLIC_*` part dans le navigateur, donc uniquement pour des valeurs publiques par nature : `NEXT_PUBLIC_MAPBOX_TOKEN` (restreint par URL dans Mapbox), `NEXT_PUBLIC_SITE_URL`, `NEXT_PUBLIC_SUPABASE_URL`. Un secret ne prend jamais le préfixe `NEXT_PUBLIC_`.
- Secrets serveur uniquement : `SUPABASE_SERVICE_ROLE_KEY`, `BREVO_API_KEY`, `SNCF_API_KEY`, `LITEAPI_KEY`, `TICKETMASTER_API_KEY`, `TRAVEL_PAYOUTS_API_KEY`, `POSTHOG_PROJECT_TOKEN`.
- Secret déjà commité : le signaler dans la PR et le garder hors du merge. Pas de rotation ni de nettoyage d'historique forcé pour l'instant (priorité à la vitesse), à noter en suivi.

### 2. Frontière serveur / client

Les secrets ne se lisent que côté serveur. src/lib/api-cache.ts et src/lib/posthog-logs.ts importent `server-only`. `getSupabaseAdmin` (clé service role, qui contourne la Row Level Security) vit dans src/lib/supabase/server.ts et ne doit jamais atteindre un Client Component ni un chemin `NEXT_PUBLIC_`. Une route ne renvoie jamais une variable d'environnement ni une erreur brute d'un fournisseur.

### 3. Routes

Pour chaque route nouvelle ou modifiée sous src/app/api :

- entrées validées et bornées avant usage : `request.json()` dans un try/catch et 400 sur une forme invalide (comme src/app/api/bundles/route.ts), ids validés avec `isUuid`, coordonnées et dates en nombres / ISO ;
- un timeout sur chaque `fetch` sortant (voir [bundle-route-guard](bundle-route-guard)) ;
- erreurs loguées côté serveur, message générique côté client.

Les routes de réservation (src/app/api/booking/{train,bus}/route.ts) construisent une URL externe à partir de l'entrée utilisateur et font un `redirect()`. L'hôte reste fixe (Trainline, FlixBus, Google Maps) : jamais de redirection vers une URL fournie par un attaquant (open redirect). Tout fetch serveur d'une URL contrôlée par l'utilisateur est traité comme du SSRF : pas d'hôtes internes, pas de `169.254.169.254`.

### 4. XSS et sortie

Les noms affichés dans les popups MapLibre passent par `escapeHtml` (src/utils/format.ts). Pas de `dangerouslySetInnerHTML`. Images via `next/image` avec un `alt` réel ou vide.

### 5. Accès et données

Un bundle est lisible par UUID par conception (le lien de partage) : c'est le seul modèle d'autorisation aujourd'hui. Une route n'expose donc rien de plus que le snapshot partagé, et les UUID restent des v4 imprévisibles (`isUuid`). Quand les comptes arriveront (US135), revérifier qu'un utilisateur ne lit que ses bundles et que la RLS de Supabase, pas seulement le code de route, l'impose.

### 6. Dépendances

La CI lance `npm audit --audit-level=high`. Garder le lockfile et les PR Dependabot à jour. Ajouter une dépendance est une décision de sécurité à justifier dans la PR.

**Trou à combler** : proposer une étape `gitleaks` dans .github/workflows/ci.yml est le correctif le plus rentable contre les clés en clair.

## Red team : éprouver notre défense

Les playbooks viennent de [Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) (MIT + CC BY 4.0). Ils ne sont pas copiés ici : on les lit au commit relu :

```
https://raw.githubusercontent.com/elementalsouls/Claude-BugHunter/6a2153d9932adf41fa4d7f5dee626047c5005a83/skills/<name>/SKILL.md
```

Pour le moteur complet, l'installer à part avec son INSTALL.md. Son installeur copie ses 84 skills dans le dossier de l'agent : à faire uniquement là où on fait de la sécurité.

### Périmètre (à ne jamais sauter)

- Cibles autorisées : l'app sur `npm run dev` en localhost, ou un preview Vercel / projet Supabase qui nous appartient, avec des données de test.
- Jamais un tiers, jamais la production de quelqu'un d'autre.
- Les API appelées (Mapbox, SNCF, LiteAPI, Ticketmaster, Trainline, Brevo...) sont des tiers : on attaque nos endpoints qui les enveloppent, jamais les fournisseurs.
- Aucune donnée d'utilisateur réel dans un test.

### Playbooks adaptés à notre stack

| Playbook | Cible chez nous |
| --- | --- |
| `hunt-source-leak` | Source maps, `.env`, `.git`, `/_next/static` sur un preview déployé |
| `hunt-nextjs` | SSRF via `/_next/image`, contournement de middleware, fuite RSC / `__NEXT_DATA__` |
| `hunt-ssrf` | Routes proxy et de recherche qui fetchent ou redirigent à partir de l'entrée utilisateur |
| `hunt-idor` | Accès et énumération des UUID de bundle |
| `hunt-nodejs`, `hunt-xss`, `hunt-cors`, `hunt-open-redirect` | Redirections de réservation et API JSON |
| `hunt-oauth`, `hunt-session` | Quand les comptes existeront |

Lancer les recettes du playbook contre notre cible, corriger, relancer.

## Corriger, prouver, s'améliorer

Pour chaque constat confirmé : correctif sur une branche, test de régression dans le style de src/__tests__/hotfix-security.test.ts (ou un cas Playwright via [bundle-e2e-flow](bundle-e2e-flow)), mise à jour de docs/, et revérification par [bundle-review](bundle-review) ou [bundle-council](bundle-council). Une nouvelle classe de faiblesse ajoute une ligne à la liste blue team dans la même PR : la porte grandit avec chaque attaque encaissée.

---
Source : [skills/bundle-security/SKILL.md](https://github.com/LuluH19/bundle-events-skills/blob/main/skills/bundle-security/SKILL.md)
