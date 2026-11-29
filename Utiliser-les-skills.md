# Utiliser les skills

## 1. Installer une fois

```sh
git clone https://github.com/LuluH19/bundle-events-skills.git
cd bundle-events-skills
./install.sh claude   # ou codex ou cursor
```

Pour n'installer que certains skills : `./install.sh claude bundle-council bundle-babysit-pr`. Pour mettre à jour : `git pull --ff-only` dans le clone, puis ouvrez une nouvelle session d'agent.

## 2. Ouvrir l'agent dans l'application

Lancez toujours l'agent **depuis votre copie locale de l'application Bundle Events**, pas depuis ce dépôt. Les skills lisent ses fichiers (AGENTS.md, docs/, src/, e2e/) et lancent ses commandes (`npm test`, `npm run dev`...).

```sh
cd ~/chemin/vers/bundle-events
claude     # ou codex, ou ouvrez le dossier dans Cursor
```

## 3. Lancer un skill

Il y a deux façons de faire.

### Sans rien taper de spécial (lancement implicite)

Décrivez votre problème ou votre tâche normalement. L'agent lit la description de chaque skill et charge celui qui correspond.

> « Tous les hôtels près de l'Accor Arena affichent "Prix indisponible". »

L'agent charge [bundle-hotels](bundle-hotels) tout seul.

### En le nommant (lancement explicite)

Utile quand vous voulez être sûr du skill utilisé.

| Agent | Syntaxe | Exemple |
| --- | --- | --- |
| Claude Code | `/nom-du-skill` | `/bundle-hotels les hôtels près de l'Accor Arena n'ont pas de prix` |
| Cursor | `/nom-du-skill` dans le chat Agent | `/bundle-hotels les hôtels près de l'Accor Arena n'ont pas de prix` |
| Codex | `$nom-du-skill`, ou `/skills` pour choisir dans la liste | `$bundle-hotels les hôtels près de l'Accor Arena n'ont pas de prix` |
| T3 Code | Comme l'agent qui tourne dans le thread (Claude Code ou Codex) | |

### Les mots-clés déclencheurs

Trois skills se lancent avec un simple mot dans votre message :

| Mot | Skill |
| --- | --- |
| `council` | [bundle-council](bundle-council) |
| `babysit` | [bundle-babysit-pr](bundle-babysit-pr) |
| `orchestrate` | [bundle-orchestrate](bundle-orchestrate) |

## 4. Bien formuler la demande

Les skills de débogage commencent tous par « figer le cas ». Plus vous donnez ces informations tout de suite, moins l'agent pose de questions :

- **ce que vous avez fait** : écran, boutons cliqués, URL ou UUID du voyage ;
- **les données** : villes ou coordonnées, dates, heures, aller simple ou aller-retour ;
- **ce que vous avez vu** et **ce que vous attendiez** ;
- **l'environnement** : local, preview Vercel ou production.

Chaque page de skill a une section « Comment l'utiliser » avec ce qu'il faut fournir, des exemples de demandes et ce que vous obtenez.

## 5. Combiner les skills

Un enchaînement typique pour une fonctionnalité :

1. un skill de domaine pour coder (par ex. [bundle-hotels](bundle-hotels)) ;
2. [bundle-e2e-flow](bundle-e2e-flow) pour le test ;
3. [bundle-security](bundle-security) avant d'ouvrir la PR ;
4. `council` pour la revue multi-modèles ;
5. `babysit` pour suivre la PR jusqu'au vert.

Ou tout d'un coup : `orchestrate` fait ces étapes à votre place, de l'issue à la PR draft.

## Règles communes

- Aucun skill ne merge, ne publie une release ou ne poste un commentaire GitHub sans que vous le demandiez.
- Ne collez jamais une clé ou un secret dans le chat. Mettez-le dans `.env.local`.
- Les skills ne lancent jamais de SQL sur la production et n'envoient jamais d'e-mail de test à de vrais utilisateurs.

Sources pour les syntaxes : [Codex, Agent Skills](https://developers.openai.com/codex/skills), [Cursor, Agent Skills](https://cursor.com/docs/skills).
