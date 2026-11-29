# bundle-babysit-pr

> Exemple : « Babysit ma PR sur le repli des hôtels jusqu'à ce qu'elle soit prête. »

**Déclencheur** : l'utilisateur dit « babysit », ou demande de surveiller une PR Bundle Events.

## À quoi il sert

Accompagner une PR jusqu'à ce qu'elle soit prête : CI verte, revues traitées, preview vérifiée, branche à jour. Il connaît les vrais jobs de CI et fonctionne dans Cursor, Claude Code, Codex et T3 Code.

## Comment l'utiliser

Ouvrez votre agent dans la copie locale de l'application Bundle Events (voir [Utiliser les skills](Utiliser-les-skills)).

**Lancer** : mettez le mot `babysit` dans votre message. Ou nommez le skill : `/bundle-babysit-pr` dans Claude Code ou Cursor, `$bundle-babysit-pr` dans Codex.

**Prérequis**

- `gh` connecté (`gh auth status`).
- La PR est déjà ouverte.

**À fournir dans la demande**

- Le numéro ou le lien de la PR (sinon : la PR de la branche courante).
- Si vous l'autorisez à merger quand tout est vert.

**Exemples de demandes**

- « Babysit la PR #231. »
- « Babysit ma PR sur le repli des hôtels jusqu'à ce qu'elle soit prête. »
- « Babysit la PR #231 et merge-la quand elle est verte. »

**Ce que vous obtenez** : Il surveille la CI, corrige les jobs rouges, répond aux revues, vérifie la preview Vercel et rebase si `dev` a avancé. À la fin : « PR prête » avec le SHA du head, les checks et le lien de preview. Il ne merge que si vous l'avez demandé.

## Comment il fonctionne

### 1. Savoir quel type de PR on surveille

Les PR de fonctionnalité et de correctif ciblent `dev`. Les releases vont de `dev` vers `main`, puis `main` est remergé dans `dev`.

### 2. Un seul watcher par PR, jamais de boucle `sleep`

| Harness | Méthode |
| --- | --- |
| T3 Code | Traiter les checks et commentaires actuels, appeler `watch_pull_request`, finir le tour. `unwatch_pull_request` avant de rendre la main |
| Claude Code | `gh pr checks <pr> --watch --fail-fast` via l'outil Monitor ou en une longue commande en arrière-plan |
| Cursor, Codex | La même commande dans le terminal, et lire le résultat quand elle se termine |

Relancer le watcher après chaque push. Pas de messages « toujours en attente ».

### 3. Lire la CI

Jobs : Detect changes, Commit Lint, PR title, ESLint, TypeScript Check, Unit tests (Vitest), NPM Audit, Build, E2E tests (Playwright), Dev server boot, Secret Scan, puis la porte `CI OK`.

- `CI OK` passe quand chacune de ses dépendances bloquantes a réussi **ou a été sautée**.
- Detect changes repère les PR de doc seule, qui sautent volontairement les jobs de code. Sur une PR de code, vérifier que les jobs nécessaires ont bien tourné.
- Lighthouse est informatif.
- Job rouge : comparer le SHA du run avec le head de la PR, remonter les dépendances jusqu'à la première commande en échec dans le log Actions, et la relancer en local avec la version de Node du workflow.

Le commentaire de synthèse de `github-actions[bot]` doit correspondre aux vrais résultats. Un job sauté n'est pas un succès, sauf sur une PR de doc seule. S'il manque, vérifier le job PR Summary, qui est hors de la porte `CI OK`.

### 4. Vérifier la preview

Ouvrir la preview `vercel[bot]` et cliquer sur le parcours modifié, de la recherche à « Ton voyage » puis « Réserver ». Un build vert ne prouve pas que la page marche.

### 5. Traiter les revues

- Répondre à chaque fil de revue d'un coéquipier.
- Vérifier chaque affirmation dans le code avant de changer quoi que ce soit, corriger les vrais constats, répondre brièvement quand on en décline un.
- N'agir que sur les checks et commentaires plus récents que le dernier push.
- Corriger les vrais bugs du cas visé, et lister les autres idées en suivi dans la description de la PR, pour que la PR ne grossisse pas à chaque tour.

### 6. Garder la branche à jour

`git fetch`, puis vérifier si `dev` a avancé. Si la PR est BEHIND ou en conflit : rebase sur `origin/dev`, relancer `npm run lint`, `npm run typecheck` et `npm test`, pousser, attendre le vert.

### 7. Finir

Merger seulement si l'utilisateur l'a demandé. Sinon, signaler que la PR est prête avec le SHA du head, les résultats des checks et le lien de preview. Ne jamais merger une PR rouge, BEHIND ou en conflit, ni merger `dev` dans `main` sans la décision de release de l'équipe.

## Skills liés

Appelé en fin de [bundle-orchestrate](bundle-orchestrate). Pour la PR de release, voir [bundle-release](bundle-release).

---
Source : [skills/bundle-babysit-pr/SKILL.md](https://github.com/LuluH19/bundle-events-skills/blob/main/skills/bundle-babysit-pr/SKILL.md)
