# bundle-council

> Exemple : « Council : relis cette branche avant que j'ouvre la PR. »

**Déclencheur** : l'utilisateur dit « council ».

## À quoi il sert

Faire relire un changement par plusieurs modèles en parallèle, en lecture seule. L'agent principal vérifie chaque constat dans le code, corrige, puis relance un tour jusqu'à ce que les délégués soient satisfaits, sans laisser la PR grossir.

## Comment l'utiliser

Ouvrez votre agent dans la copie locale de l'application Bundle Events (voir [Utiliser les skills](Utiliser-les-skills)).

**Lancer** : mettez le mot `council` dans votre message. Ou nommez le skill : `/bundle-council` dans Claude Code ou Cursor, `$bundle-council` dans Codex.

**Prérequis**

- Le changement est sur une branche (ou en local).
- Pour avoir plusieurs fournisseurs, votre harness doit pouvoir les joindre (par ex. T3 Code). Avec un seul abonnement, il prend plusieurs modèles du même fournisseur.

**À fournir dans la demande**

- La branche ou la PR à relire (sinon : la branche courante).
- Les membres voulus, si vous avez une préférence.
- Un délégué « non bloquant », si vous ne voulez pas l'attendre.

**Exemples de demandes**

- « Council sur cette branche avant que j'ouvre la PR. »
- « Council sur la PR #230, avec Opus, Sonnet et Haiku. »
- « Council, mais Gemini non bloquant. »

**Ce que vous obtenez** : Il corrige d'abord ce qui est déjà connu, lance les délégués en parallèle, vérifie chaque constat dans le code, corrige ceux qu'il accepte et relance un tour jusqu'à accord. Les scores sur 10 par tour vont dans la description de la PR (section « Council review ») ou dans sa réponse s'il n'y a pas de PR.

## Comment il fonctionne

### 1. Préparer avant l'audit

Traiter les commentaires de PR en attente, corriger les problèmes connus, puis lancer `npm run lint`, `npm run typecheck` et `npm test`. Le council reçoit le changement à jour : on ne repousse pas des correctifs connus en attendant les retours. Exception : si l'utilisateur veut jeter l'implémentation pour explorer d'autres idées, on ne corrige pas le code destiné à disparaître.

### 2. Choisir les délégués

Trois délégués, en effort de raisonnement élevé. Si l'utilisateur nomme des membres, on les prend. Sinon, la première ligne qui correspond à ce que le harness peut joindre :

| Ce qui est disponible | Composition |
| --- | --- |
| Trois fournisseurs ou plus | Le modèle le plus fort de trois fournisseurs |
| Un ou deux fournisseurs | Trois modèles différents (par ex. Opus, Sonnet et un autre avec un abonnement Claude seul). Deux délégués si seuls deux modèles sont proposés |
| Un seul modèle | Deux délégués frais sur ce modèle, avec des angles différents |

Un seul abonnement suffit : on ne s'arrête jamais parce qu'un fournisseur manque. La liste des modèles se lit dans l'outil de sous-agents, pas de mémoire. Si un membre demandé n'est pas disponible, on le dit.

### 3. Lancer selon le harness

- **T3 Code** : `orchestrator_capabilities` pour résoudre les modèles, puis un `delegate_task` par modèle, en parallèle.
- **Cursor** : outil `Task` dans le même message, avec `model` explicite, `readonly: true`, `run_in_background: true` et le type `generalPurpose`.
- **Claude Code** : outil `Agent` dans le même message, avec `model` explicite sur chacun.
- **Codex** : nommer un modèle et un effort de raisonnement pour chaque agent.

Si le harness refuse le modèle, garder le modèle hérité et le signaler.

### 4. Le brief de chaque délégué

Autonome : l'objectif en une phrase, les refs base et head, les pointeurs vers AGENTS.md et les fichiers modifiés, et les angles d'attaque que [bundle-review](bundle-review) choisirait pour ce diff. Travail en lecture seule. Constats demandés par ordre d'impact, avec fichier, ligne, entrée déclenchante et conséquence observable.

### 5. Traiter les résultats au fil de l'eau

Pas d'attente passive : dès qu'un résultat arrive, vérifier ses constats contre le code et décider quoi corriger pendant que les autres tournent. Ne pas modifier les fichiers tant qu'un délégué relit le même checkout. Un délégué marqué « non bloquant » n'est pas attendu, son retour tardif compte comme un avis et son score n'est pas noté.

### 6. Scores et tours

Pour une revue de code, chaque délégué donne une note sur 10. Une passe complète de revue = un tour. Une nouvelle revue après correctifs = un nouveau tour.

Si le travail finit en PR, les résultats vont dans la description, sous « Notes for reviewers » :

```markdown
## Council review

Rounds: 2

| Delegate | Round 1 | Round 2 |
| --- | --- | --- |
| Claude Opus | 7/10 | 9/10 |
| GPT Sol | 8/10 | 10/10 |
| Gemini Pro | 7/10 | 9/10 |
```

Indiquer le modèle réellement utilisé par délégué, et préciser sous le tableau s'ils viennent tous du même fournisseur (ces modèles ratent souvent les mêmes choses). Sans note, écrire `no score`, ne jamais en inventer. Si la PR est ouverte, modifier la description, pas de commentaire. Sans PR, les résultats vont dans la réponse finale.

### 7. Boucler sans dériver

Appliquer les recommandations acceptées, puis redemander une revue, jusqu'à satisfaction de tous. Le rôle de l'agent est de **défendre un périmètre limité** : les tours de revue ne doivent pas faire grossir le changement.

Dans [bundle-orchestrate](bundle-orchestrate), la limite de deux tours de correction prime sur cette règle.

---
Source : [skills/bundle-council/SKILL.md](https://github.com/LuluH19/bundle-events-skills/blob/main/skills/bundle-council/SKILL.md)
