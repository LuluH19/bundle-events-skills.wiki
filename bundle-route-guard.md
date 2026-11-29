# bundle-route-guard

> Exemple : « Ajoute un timeout et des contrôles d'entrée à /api/trains/search. »

**Déclencheur** : ajouter ou modifier une route API, ou après qu'un fournisseur a bloqué ou qu'une route a été abusée.

## À quoi il sert

Les timeouts et les contrôles d'entrée arrivent une PR à la fois (#169, #198, #199, #201), et plusieurs appels aux fournisseurs n'ont toujours pas de timeout. Ce skill applique toute la liste d'un coup à la route touchée.

## Comment l'utiliser

Ouvrez votre agent dans la copie locale de l'application Bundle Events (voir [Utiliser les skills](Utiliser-les-skills)).

**Lancer** : décrivez simplement le problème, l'agent choisit ce skill d'après sa description. Pour le forcer : `/bundle-route-guard` dans Claude Code ou Cursor, `$bundle-route-guard` dans Codex.

**Prérequis**

- Aucun en particulier.

**À fournir dans la demande**

- La route concernée.
- Ce qui s'est passé si c'est un incident (fournisseur bloqué, route abusée).

**Exemples de demandes**

- « Ajoute un timeout et des contrôles d'entrée à /api/trains/search. »
- « Je crée /api/trains/price, applique bundle-route-guard. »
- « SNCF a bloqué hier et la recherche de trains est restée pendue. »

**Ce que vous obtenez** : La route avec timeout, validation des entrées (400 / 404), statut clair en cas de panne et erreurs génériques, plus un test qui échoue sans le correctif et une requête valide qui passe toujours.

## Comment il fonctionne

À lire : la route, sa config dans src/config/ et docs/api/internal-routes.md.

### 1. Timeout sur chaque appel fournisseur

Chaque `fetch` serveur vers un fournisseur prend `signal: AbortSignal.timeout(<config>.timeoutMs)`, avec la valeur dans le fichier de config du fournisseur, comme le font déjà les adaptateurs. Plusieurs appels n'en ont pas encore, par exemple dans :

- src/lib/trainline.ts
- src/lib/flixbus.ts
- src/lib/sncf-stations.ts
- src/app/api/flights/search/route.ts
- src/app/api/trains/search/route.ts
- src/app/api/trains/route-geometry/route.ts

Corriger celui qu'on touche.

### 2. Échec propre

Un timeout ou une erreur HTTP doit lever une erreur **dans le fetcher de `cached()`**, pour que le repli périmé tourne et que rien de vide ne soit stocké. Une route qui ne peut pas répondre renvoie un statut clair, comme la recherche de trains avec `503 { degraded: true }`, et le service client doit le traiter comme une panne, pas comme zéro résultat.

### 3. Validation des entrées

- Valider chaque champ de requête et de body selon les formats que la route accepte déjà, et renvoyer 400 avant tout appel fournisseur.
- Les dates diffèrent selon la route : les routes de prix acceptent `YYYY-MM-DD` et `YYYY-MM-DDTHH:mm`, et le client envoie une date-heure locale à la recherche de trains. Lire l'appelant dans src/services/ avant de restreindre un format.
- Les UUID dynamiques passent par `isUuid` (src/utils/uuid.ts) et renvoient 404 s'ils sont malformés.
- Plafonner les valeurs de rayon et de limite, comme la recherche d'hôtels plafonne son rayon.

### 4. Routes d'écriture

Limiter la taille du body et le débit de requêtes. Si les helpers de la PR #199 sont mergés (`rate-limit.ts`, la limite de body et `bundle-validation.ts`), les réutiliser. Sinon, ne pas en écrire une deuxième version et le signaler dans la PR.

### 5. Erreurs

Renvoyer une erreur générique comme `{ error: "Database error" }` et loguer les détails côté serveur. Ne jamais renvoyer le body d'erreur d'un fournisseur, une clé ou l'e-mail d'un bundle.

## Vérification

Ajouter un test ciblé qui échoue sans le correctif : un fetch bloqué qui doit expirer et ne pas être mis en cache, ou une entrée invalide qui doit renvoyer 400 sans appeler le fournisseur. Inclure une requête valide au format que l'app envoie réellement, pour que la garde ne rejette pas le vrai trafic. Mettre à jour docs/api/internal-routes.md avec les nouveaux statuts et limites.

## Skills liés

[bundle-api-cache](bundle-api-cache), [bundle-security](bundle-security) (section routes).

---
Source : [skills/bundle-route-guard/SKILL.md](https://github.com/LuluH19/bundle-events-skills/blob/main/skills/bundle-route-guard/SKILL.md)
