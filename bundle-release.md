# bundle-release

> Exemple : « Prépare la release de dev vers main. »

**Déclencheur** : l'utilisateur demande une release, ou de livrer Bundle Events de `dev` vers `main`.

## À quoi il sert

Préparer une release manuelle et soignée : liste des changements, vérification des bloquants avant merge (migrations, variables Vercel), PR de release, back-merge et brouillon de release GitHub. Pour les releases de routine déclenchées automatiquement, voir [bundle-auto-release](bundle-auto-release).

## Comment l'utiliser

Ouvrez votre agent dans la copie locale de l'application Bundle Events (voir [Utiliser les skills](Utiliser-les-skills)).

**Lancer** : décrivez simplement le problème, l'agent choisit ce skill d'après sa description. Pour le forcer : `/bundle-release` dans Claude Code ou Cursor, `$bundle-release` dans Codex.

**Prérequis**

- `gh` connecté avec les droits sur le dépôt de l'app.
- Le dev devops joignable pour confirmer les tables Supabase en production.

**À fournir dans la demande**

- Simplement la demande. La version est calculée depuis `gh release list`.
- Plus tard, votre feu vert pour merger et pour publier.

**Exemples de demandes**

- « Prépare la release de dev vers main. »
- « Y a-t-il quelque chose à livrer en prod ? »
- « La release PR est mergée : ouvre le back-merge et publie la release. »

**Ce que vous obtenez** : La PR de release `dev` vers `main` remplie, une checklist des variables Vercel et du SQL à lancer avant le merge, et un brouillon de release GitHub en français. Rien n'est mergé ni publié sans votre accord (publier notifie Discord).

## Comment il fonctionne

Les releases vont de `dev` vers `main`, puis `main` est remergé dans `dev`. Publier une release GitHub déclenche la notification Discord (.github/workflows/discord-notify.yml).

1. **Y a-t-il quelque chose à livrer ?** `git diff --stat origin/main origin/dev`. Un diff vide signifie pas de release, même si les plages de commits montrent des merges.

2. **Collecter les changements depuis les PR, pas depuis les commits** (les plages de commits ramassent les synchros de branches et ratent les squash merges). Toutes les mises en prod n'ont pas de release GitHub, donc ne pas couper à la date de la dernière release.

   ```sh
   gh pr list --base dev --state merged --limit 100 --json number,title,mergeCommit
   ```

   Garder seulement les PR dont le merge commit n'est pas encore en prod, c'est-à-dire quand `git merge-base --is-ancestor <sha> origin/main` échoue. Retirer les back-merges depuis `main`, grouper le reste par type de Conventional Commit.

3. **Chercher les bloquants.** Comparer entre `origin/main` et `origin/dev` : .env.example, docs/getting-started/environment.md, docs/database/ et supabase/migrations/.
   - Demander au dev devops de confirmer que les tables et fonctions exigées par la doc existent en prod (`api_cache`, `api_usage`, `increment_api_usage`...).
   - Une table manquante dont la migration n'est pas commitée est **bloquante** jusqu'à ce qu'un script relu existe.
   - Afficher une checklist des variables Vercel de prod à définir et du SQL à lancer dans Supabase avant le merge. Jamais de valeur secrète.

4. **Ouvrir la PR de release** de `dev` vers `main`, titre en Conventional Commits nommant la release, template rempli : liste groupée sous Description, issues fermées, et seulement les cases vérifiées (les anciennes PR de release sont parties avec un template vide). Commit Lint est sauté sur les PR vers `main` : vérifier quels jobs ont réellement tourné avant de dire que c'est vert.

5. **Back-merge.** Après le merge, ouvrir la PR de `main` vers `dev` pour que les branches ne divergent pas.

6. **Brouillon de release GitHub.**
   - Version suivante d'après `gh release list`, et vérifier que le tag n'existe pas.
   - Épingler le tag sur le merge commit de release sur `main` avec `--target <SHA complet>`, pas sur `dev` (v1.0.0 pointe sur un ancien commit de `dev`).
   - Titre et notes **en français** pour l'équipe, car postés sur Discord et coupés à 1500 caractères.
   - Publier seulement sur demande, car la publication notifie Discord.

## Règles

Ne merger aucune des deux PR sans le feu vert de l'utilisateur. Le rendu final : liens des PR, checklist et brouillon des notes.

## Skills liés

[bundle-supabase-migration](bundle-supabase-migration) liste le SQL à appliquer pour la release. [bundle-auto-release](bundle-auto-release) coexiste avec ce skill : une release manuelle tague le merge commit, et le run automatique sur ce push voit le tag déjà présent et ne fait rien.

---
Source : [skills/bundle-release/SKILL.md](https://github.com/LuluH19/bundle-events-skills/blob/main/skills/bundle-release/SKILL.md)
