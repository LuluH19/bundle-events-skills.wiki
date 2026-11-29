Welcome to the bundle-events-skills wiki!

c'est un projet pour [Bundle Event](https://bundleevent.me/) ce projet sert uniquement au contributeur.

C'est un endroit ou les contributeurs peuvent mettre leurs skills favoris et/ou crée de nouveau skill qui peuvent faire avancé le travaille du Dev.

Par exemple pour chaque Début de prompt le Orchestrateur.md. Et ensuite le contributeur choisi le skill qui lui est utile pour la tâche pour moi le meilleur skill est : 

Bundle Council : [bundle-council](bundle-council)

## Comment fonctionne un skill

Un skill est un fichier `skills/<nom>/SKILL.md` avec un en-tête `name` et `description`. L'agent (Claude Code, Codex, Cursor, T3 Code) lit la description pour savoir quand l'utiliser, puis suit les instructions du fichier. Chaque skill fonctionne seul, sauf [bundle-orchestrate](bundle-orchestrate), qui en appelle d'autres.

Les chemins cités dans les pages (docs/, src/, e2e/...) renvoient au dépôt de l'application Bundle Events, depuis lequel on lance l'agent.

Chaque page de ce wiki explique un skill : quand il se déclenche, à quoi il sert, **comment l'utiliser** (prérequis, quoi fournir, exemples de demandes, ce que vous obtenez), les étapes qu'il suit, comment vérifier le résultat et les skills liés.

**Pour commencer, lisez [Utiliser les skills](Utiliser-les-skills)** : où lancer l'agent, comment déclencher un skill dans Claude Code, Cursor, Codex ou T3 Code, et comment bien formuler la demande.

En bref :

- ouvrez l'agent **dans le dossier de l'application Bundle Events** ;
- décrivez votre problème normalement, l'agent choisit le skill tout seul ;
- ou forcez-le : `/bundle-hotels ...` dans Claude Code et Cursor, `$bundle-hotels ...` dans Codex ;
- trois mots suffisent à lancer un skill : `council`, `babysit`, `orchestrate`.

## Installation

```sh
git clone https://github.com/LuluH19/bundle-events-skills.git
cd bundle-events-skills
./install.sh claude   # ou codex ou cursor
```

L'installeur crée des liens vers les skills dans `~/.claude/skills`, `~/.agents/skills` ou `~/.cursor/skills`. Pour n'en installer que certains : `./install.sh cursor bundle-api-cache bundle-babysit-pr`. Mise à jour : `git pull --ff-only` dans le clone. Détails dans le [README](https://github.com/LuluH19/bundle-events-skills#installation-depuis-git).

## Les skills

### Workflow, revue et sécurité

| Skill | Rôle |
| --- | --- |
| [bundle-orchestrate](bundle-orchestrate) | Mener une fonctionnalité de l'issue à la PR draft : tests gelés, code, contrôles, council |
| [bundle-council](bundle-council) | Revue en parallèle par plusieurs modèles, avec scores, jusqu'à accord |
| [bundle-review](bundle-review) | Revue de code ciblée sur les régressions, chaque constat prouvé |
| [bundle-babysit-pr](bundle-babysit-pr) | Surveiller une PR jusqu'à ce qu'elle soit prête : CI, revues, preview, rebase |
| [bundle-security](bundle-security) | Porte blue team sur chaque PR et exercices red team sur notre app |

### Release

| Skill | Rôle |
| --- | --- |
| [bundle-release](bundle-release) | Release manuelle de `dev` vers `main`, avec bloquants et notes en français |
| [bundle-auto-release](bundle-auto-release) | Release automatique à chaque push sur `main` |

### Fonctionnalités du produit

| Skill | Rôle |
| --- | --- |
| [bundle-fare-check](bundle-fare-check) | Réconcilier un prix ou un total qui ne concorde pas |
| [bundle-transport-routing](bundle-transport-routing) | Mode de transport manquant, durée fausse, vol interdit |
| [bundle-hotels](bundle-hotels) | Hôtels manquants, sans prix, éloignés ou mal choisis |
| [bundle-event-search](bundle-event-search) | Événements ou lieux manquants, en double ou mal classés |
| [bundle-booking-links](bundle-booking-links) | Boutons « Réserver » qui ouvrent la mauvaise recherche |
| [bundle-trip-dates](bundle-trip-dates) | Bugs de date et d'heure, calendrier, voyages dans la journée |
| [bundle-map-rendering](bundle-map-rendering) | Carte vide, tracé manquant, mauvais cadrage |
| [bundle-share-email](bundle-share-email) | E-mail de partage absent ou lien faux |
| [bundle-snapshot-field](bundle-snapshot-field) | Ce que stocke un voyage, liens partagés et étapes |

### Infrastructure et API

| Skill | Rôle |
| --- | --- |
| [bundle-api-cache](bundle-api-cache) | Passer un appel fournisseur par le cache partagé |
| [bundle-new-provider](bundle-new-provider) | Intégrer une nouvelle API |
| [bundle-route-guard](bundle-route-guard) | Timeouts, validation d'entrée et erreurs propres sur une route |
| [bundle-env-check](bundle-env-check) | Marche en local mais pas sur Vercel |
| [bundle-supabase-migration](bundle-supabase-migration) | Tables, colonnes, fonctions ou policies Supabase |
| [bundle-analytics-event](bundle-analytics-event) | Ajouter ou déboguer un événement PostHog |

### Tests et interface

| Skill | Rôle |
| --- | --- |
| [bundle-e2e-flow](bundle-e2e-flow) | Test Playwright déterministe, hors ligne |
| [bundle-ui](bundle-ui) | Écrans et composants dans la charte, accessibles et testables |

## Top 5

Si vous n'installez que cinq skills : [bundle-snapshot-field](bundle-snapshot-field), [bundle-api-cache](bundle-api-cache), [bundle-transport-routing](bundle-transport-routing), [bundle-route-guard](bundle-route-guard) et [bundle-babysit-pr](bundle-babysit-pr).
