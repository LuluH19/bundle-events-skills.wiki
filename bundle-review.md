# bundle-review

> Exemple : « Relis cette branche et cherche les régressions à l'ouverture d'un ancien bundle partagé. »

**Déclencheur** : une demande de revue d'une PR ou d'une branche Bundle Events.

## À quoi il sert

Faire une revue de code ciblée sur les régressions réelles, chaque constat étant prouvé par un test, un exemple ou une trace.

## Comment l'utiliser

Ouvrez votre agent dans la copie locale de l'application Bundle Events (voir [Utiliser les skills](Utiliser-les-skills)).

**Lancer** : décrivez simplement le problème, l'agent choisit ce skill d'après sa description. Pour le forcer : `/bundle-review` dans Claude Code ou Cursor, `$bundle-review` dans Codex.

**Prérequis**

- Pour une PR : `gh` connecté.

**À fournir dans la demande**

- Le numéro de PR, le nom de la branche, ou « mes changements locaux ».
- Le risque qui vous inquiète, s'il y en a un (par ex. les anciens liens partagés).

**Exemples de demandes**

- « Relis la PR #230. »
- « Relis mes changements locaux sur le repli des hôtels. »
- « Relis cette branche et cherche les régressions à l'ouverture d'un ancien bundle partagé. »
- « Re-relis la PR #230 après mes corrections, et poste les commentaires sur GitHub. »

**Ce que vous obtenez** : Une revue dans le chat : constats classés par impact, avec fichier, ligne, entrée déclenchante, conséquence et correctif ou test proposé. Les commentaires GitHub ne sont postés que si vous le demandez.

## Comment il fonctionne

1. **Cadrer le diff.** Résoudre la vraie base et le vrai head de la PR, et relire le diff depuis la merge-base. Pour un changement local, inclure les modifications du working tree que l'utilisateur vise.
2. **Lire le contexte.** AGENTS.md et les tests autour du point d'entrée modifié.
3. **Suivre la valeur.** Suivre la valeur modifiée depuis son producteur jusqu'à au moins un consommateur touché avant de signaler un défaut.
4. **Choisir les angles d'attaque selon le diff :**

| Type de changement | Angle d'attaque |
| --- | --- |
| Calcul de prix | Un aller-retour asymétrique ou un prix retour manquant suivi jusqu'au récapitulatif |
| Persistance | Charger un UUID déjà enregistré auquel manque le nouveau champ |
| Adaptateur fournisseur | Une réponse vide ou partielle suivie à travers le repli et l'affichage |
| Workflow CI | L'événement suivi à travers les conditions des jobs et le résultat de check affiché |

5. **Prouver.** Chaque constat s'appuie sur un test ciblé, un petit exemple local ou une trace concrète.

## Format du rendu

- Constats par ordre d'impact, chacun avec fichier et ligne, entrée déclenchante, conséquence visible, et un correctif ciblé ou un test de régression.
- Questions ouvertes séparées des constats confirmés.
- Revue propre : dire ce qui a été relu et les trous importants dans la vérification.
- Rendu dans le chat par défaut. Commentaires GitHub ou review soumise **uniquement** sur demande.
- En re-revue : vérifier le head actuel et les fils existants pour ne pas répéter un retour déjà résolu.

## Skills liés

[bundle-council](bundle-council) donne à ses délégués les angles d'attaque de ce skill. [bundle-orchestrate](bundle-orchestrate) et [bundle-security](bundle-security) s'en servent pour faire revérifier un correctif.

---
Source : [skills/bundle-review/SKILL.md](https://github.com/LuluH19/bundle-events-skills/blob/main/skills/bundle-review/SKILL.md)
