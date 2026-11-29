# bundle-e2e-flow

> Exemple : « Ajoute un test Playwright pour le changement d'hôtel. »

**Déclencheur** : un bug ou une fonctionnalité a besoin d'un test Playwright déterministe.

## À quoi il sert

Écrire des tests de bout en bout qui tournent hors ligne, ne consomment jamais de quota fournisseur et échouent vraiment quand le bug revient.

## Comment l'utiliser

Ouvrez votre agent dans la copie locale de l'application Bundle Events (voir [Utiliser les skills](Utiliser-les-skills)).

**Lancer** : décrivez simplement le problème, l'agent choisit ce skill d'après sa description. Pour le forcer : `/bundle-e2e-flow` dans Claude Code ou Cursor, `$bundle-e2e-flow` dans Codex.

**Prérequis**

- Playwright installé dans l'app (`npm run test:e2e`).

**À fournir dans la demande**

- Le parcours à tester, étape par étape, ou le bug à couvrir.
- Ce que l'utilisateur doit voir à la fin.

**Exemples de demandes**

- « Ajoute un test Playwright pour le changement d'hôtel. »
- « Écris un test e2e qui reproduit la perte du trajet retour après un rechargement. »

**Ce que vous obtenez** : Une spec dans e2e/ qui tourne hors ligne (tout est stubbé), lancée trois fois sans instabilité et une fois avec le correctif annulé pour prouver qu'elle échoue.

## Comment il fonctionne

1. **Lire** e2e/home-flow.spec.ts et playwright.config.ts, et réutiliser leurs stubs :
   - le style Mapbox minimal valide (un objet vide fait planter mapbox-gl) ;
   - les réponses de géocodage et de Search Box ;
   - `/api/hotels/search` ;
   - le bundle enregistré avec un UUID synthétique.
2. **Décrire le parcours** en actions utilisateur, avec un résultat visible par étape.
3. **Tout stubber.** Chaque frontière externe et chaque appel interne `/api/*` touché par le parcours, pour que le test tourne hors ligne. Un test qui atteint un vrai fournisseur est un bug.
4. **Sauvegarde et chargement.** Le stub de sauvegarde garde les données soumises et le stub de chargement les renvoie. Une réponse constante cache une sauvegarde cassée.
5. **Vérifier ce que l'utilisateur voit** (l'étape, l'hôtel sélectionné, les totaux, les boutons), pas l'état interne.
6. **Ranger.** Ajouter le cas à la spec existante ou à un fichier voisin dans e2e/, et le lister dans docs/contributing/conventions.md.

## Vérification

```sh
npm run test:e2e -- <spec>
```

Le lancer **trois fois** pour écarter l'instabilité, et **une fois avec le correctif annulé** pour confirmer qu'il échoue.

## Skills liés

Appelé par [bundle-orchestrate](bundle-orchestrate) pour les tests gelés. Utile avec [bundle-snapshot-field](bundle-snapshot-field), [bundle-map-rendering](bundle-map-rendering) et [bundle-ui](bundle-ui) (sélecteurs par rôle).

---
Source : [skills/bundle-e2e-flow/SKILL.md](https://github.com/LuluH19/bundle-events-skills/blob/main/skills/bundle-e2e-flow/SKILL.md)
