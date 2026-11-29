# bundle-snapshot-field

> Exemple : « Enregistre le nombre de voyageurs dans le voyage sans casser les anciens liens. » ou « Mon hôtel reste sélectionné jusqu'à ce que je partage le bundle. »

**Déclencheur** : tout changement de ce qu'un voyage stocke dans son `BundleSnapshot`, quand un rechargement ou un lien UUID partagé perd une sélection ou ouvre la mauvaise étape, quand un lien partagé renvoie une 404, ou quand on ajoute ou renomme une étape comme `voyage` ou `reserver`.

## À quoi il sert

`BundleSnapshot` est le seul objet persisté, stocké en JSONB dans la colonne `bundles.data`. Chaque lien partagé pointe vers un snapshot, et **les anciennes lignes ne sont jamais migrées**. Une erreur ici casse des liens déjà partagés : c'est le bug le plus coûteux à livrer.

À lire d'abord : docs/architecture/state-and-persistence.md et docs/database/schema.md.

## Comment l'utiliser

Ouvrez votre agent dans la copie locale de l'application Bundle Events (voir [Utiliser les skills](Utiliser-les-skills)).

**Lancer** : décrivez simplement le problème, l'agent choisit ce skill d'après sa description. Pour le forcer : `/bundle-snapshot-field` dans Claude Code ou Cursor, `$bundle-snapshot-field` dans Codex.

**Prérequis**

- Pour les tests de rechargement et de partage : Playwright (`npm run test:e2e`).

**À fournir dans la demande**

- Pour un nouveau champ : ce qu'il stocke et ce que doit valoir son absence dans les anciens voyages.
- Pour une sélection perdue : l'UUID ou l'URL, l'étape, l'action faite et ce qui a disparu.
- Pour une étape : l'ancien et le nouveau nom de l'URL.

**Exemples de demandes**

- « Enregistre le nombre de voyageurs dans le voyage sans casser les anciens liens. »
- « Mon hôtel reste sélectionné jusqu'à ce que je partage le bundle. »
- « Renomme l'étape /reserver en /reservation. »
- « Un ancien lien partagé renvoie une 404. »

**Ce que vous obtenez** : Un changement qui garde les anciens liens fonctionnels (champ optionnel, valeur par défaut, redirection 307), testé avec un ancien et un nouveau snapshot. Pour une sélection perdue : le premier snapshot qui diverge.

## Comment il fonctionne

### 1. Ajouter un champ

- Rendre le champ **optionnel** dans le type et définir ce que son absence signifie, comme `preference` (absent = `"fast"`) et `hotelOptIn`.
- Ne jamais renommer ni changer le type d'une clé stockée sur place. Ajouter la nouvelle clé et continuer à lire l'ancienne.
- Si le serveur valide les champs du snapshot (comme la PR #199 avec `validateBundleData` dans src/utils/bundle-validation.ts), y autoriser la nouvelle clé, sinon POST et PATCH la rejettent en 400.
- Écrire le champ dans `buildSnapshot()` (src/components/BundleBuilder.tsx) et le lire pendant l'hydratation, avec la valeur par défaut pour les anciennes lignes.
- Une action qui sélectionne quelque chose et appelle `router.push` dans le même clic doit d'abord enregistrer la valeur explicitement, car chaque changement d'étape remonte BundleBuilder.
- Vérifier que le cache de voyage (src/utils/trip-cache.ts) transporte le champ de l'accueil à `voyage`.
- Ne rien stocker qui puisse être recalculé en direct ou qui soit sensible. Les codes IATA, les ids SNCF et les horaires ne sont volontairement pas persistés.

**Tests** : un snapshot sans le champ (comme `SAVED_BUNDLE` dans e2e/home-flow.spec.ts) et un avec, en couvrant un rechargement et l'ouverture du lien dans un contexte neuf. Mettre à jour le tableau du snapshot dans docs/architecture/state-and-persistence.md et la forme de `data` dans docs/database/schema.md.

### 2. Un rechargement ou un partage perd une sélection

1. Figer la route UUID, l'étape de départ, l'action utilisateur et le premier champ qui change de façon inattendue.
2. Comparer trois snapshots : l'état juste avant l'enregistrement, les données renvoyées au chargement de l'UUID, et la sélection affichée après hydratation. Le chemin lecture / écriture est dans src/app/[uuid]/[[...step]] et src/services/bundles.ts.
3. Réutiliser les stubs de e2e/home-flow.spec.ts avec un UUID synthétique. Le stub de sauvegarde garde les données soumises et le stub de chargement les renvoie : une réponse constante cache une sauvegarde cassée.
4. Ouvrir le lien partagé dans un contexte de navigateur neuf, et reproduire un rechargement dans le même contexte. Après un passage en aller simple, vérifier qu'un ancien trajet retour ne réapparaît pas.
5. Vérifier l'étape visible et la sélection concernée après l'aller-retour, lancer `npm run test:e2e -- <spec>`, et indiquer le premier snapshot qui diverge.

### 3. Étapes et URL partagées

À lire : docs/architecture/routing-and-urls.md, src/types/step.ts, src/app/[uuid]/[[...step]]/page.tsx et src/utils/uuid.ts.

Un seul composant client, BundleBuilder, rend toutes les pages avec une prop `step` :

| URL | Étape |
| --- | --- |
| `/` | Accueil |
| `/{uuid}` | Accueil d'un voyage existant |
| `/{uuid}/voyage` | Le voyage |
| `/{uuid}/reserver` | La réservation |

- Les liens partagés vivent pour toujours. Un segment renommé ou supprimé reçoit une redirection 307 vers son remplaçant, comme celles listées dans la doc. Jamais de 404 sur un ancien segment.
- Un UUID malformé renvoie `notFound()`. Un UUID valide mais inconnu doit proposer une nouvelle recherche plutôt que planter.
- `params` est attendu (`await`) en Next 16. Consulter node_modules/next/dist/docs/ avant d'utiliser une API de routage, comme l'exige AGENTS.md.
- `go(step)` écrit le cache de voyage et enregistre en arrière-plan avant `router.push` : une nouvelle étape doit suivre le même chemin.
- Vérifier chaque ancien et nouveau segment sur `npm run dev` avec un vrai UUID : code de statut, URL finale, étape affichée. Mettre à jour le tableau des étapes et la liste des redirections dans la doc.

## Skills liés

Pour une vraie colonne ou table, utiliser [bundle-supabase-migration](bundle-supabase-migration). Pour le test Playwright, [bundle-e2e-flow](bundle-e2e-flow).

---
Source : [skills/bundle-snapshot-field/SKILL.md](https://github.com/LuluH19/bundle-events-skills/blob/main/skills/bundle-snapshot-field/SKILL.md)
