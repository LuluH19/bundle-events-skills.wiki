# bundle-auto-release

> Exemple : « Mets en place la release automatique quand on push sur main. »

**Déclencheur** : mettre en place, lancer, déboguer ou comprendre la release automatique qui part à chaque push sur `main`. Pour une release majeure ou soignée, avec vérification des bloquants avant merge, utiliser [bundle-release](bundle-release).

## À quoi il sert

Un push sur `main` (donc un merge `dev` vers `main`) crée tout seul une release GitHub, via .github/workflows/release.yml et .github/scripts/plan-release.mjs dans le dépôt de l'app.

## Comment il fonctionne

Le workflow :

1. trouve le dernier tag `vX.Y.Z` ancêtre de `main` et lit les commits depuis ;
2. calcule la version à partir des types Conventional Commits de cette plage :

| Commits présents | Montée de version |
| --- | --- |
| `!` ou `BREAKING CHANGE` | majeure |
| `feat` | mineure |
| `fix`, `perf`, `refactor`, `revert` | patch |
| seulement `docs`, `chore`, `ci`, `test`, `style` | **aucune release** |

3. écrit des notes groupées en anglais (Features, Fixes, Performance, Internal, Reverts), tague le HEAD de `main` et publie la release. Chaque puce reprend le titre du commit tel quel, donc un titre non anglais reste dans sa langue.

### Notification Discord

La publication déclenche .github/workflows/discord-notify.yml (`release: published`). Ce workflow ne tourne que si la release est créée par un **PAT**, pas par le `GITHUB_TOKEN` par défaut. Il faut donc un secret de dépôt `RELEASE_PAT` (token fine-grained avec `contents: write`). Sans lui, la release est créée mais sans notification.

### Exclure un push

Mettre `[skip release]` dans le message du merge commit. Quand le workflow arrive pour la première fois sur `main`, il publie tout l'arriéré depuis le dernier tag en une seule version : sauter ce premier merge si on préfère le faire à la main.

## Ce que ça ne remplace pas

L'auto-release tague et annonce ce qui est déjà mergé, elle ne juge pas si le code est sûr à livrer. Les bloquants avant merge restent humains, dans la PR de release `dev` vers `main` : migrations et tables Supabase exigées par la doc présentes en prod, variables Vercel de prod définies. [bundle-release](bundle-release) garde ce chemin soigné pour les releases majeures ou risquées.

Les deux coexistent : une release manuelle tague le merge commit lui-même, donc le run automatique sur ce push voit le tag déjà sur HEAD et ne fait rien.

## Déboguer

- Ouvrir le run dans Actions puis Release. L'étape « Compute next version and notes » affiche la version choisie, la plage et le nombre de commits.
- Release absente : la plage ne contenait que des types non livrables, ou le tag existait déjà.
- Refaire une release : supprimer le tag et la release GitHub, puis relancer le job ou pousser un commit vide sur `main`.
- Mauvaise version : presque toujours un titre de commit qui ne suit pas Conventional Commits. `git log <lastTag>..HEAD --no-merges --pretty=%s` montre ce que le script a analysé.

---
Source : [skills/bundle-auto-release/SKILL.md](https://github.com/LuluH19/bundle-events-skills/blob/main/skills/bundle-auto-release/SKILL.md)
