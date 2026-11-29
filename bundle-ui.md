# bundle-ui

> Exemple : « Ajoute une fenêtre pour choisir le nombre de voyageurs, en partant d'un composant 21st.dev. »

**Déclencheur** : ajouter ou modifier un écran, un composant, un panneau, un bouton ou un texte, ou quand l'accessibilité Lighthouse baisse ou qu'un sélecteur par rôle Playwright ne trouve plus rien.

## À quoi il sert

Garder chaque changement d'interface dans la charte du projet, accessible et testable, même quand on part d'un brouillon généré.

## Comment l'utiliser

Ouvrez votre agent dans la copie locale de l'application Bundle Events (voir [Utiliser les skills](Utiliser-les-skills)).

**Lancer** : décrivez simplement le problème, l'agent choisit ce skill d'après sa description. Pour le forcer : `/bundle-ui` dans Claude Code ou Cursor, `$bundle-ui` dans Codex.

**Prérequis**

- `npm run dev` pour vérifier à 375 px et 1280 px.
- Optionnel : le skill ui-ux-pro-max et le MCP 21st.dev Magic pour un premier jet.

**À fournir dans la demande**

- L'écran concerné et ce que vous voulez ajouter ou changer.
- Si vous partez d'un composant 21st.dev, son lien ou son nom.

**Exemples de demandes**

- « Ajoute une fenêtre pour choisir le nombre de voyageurs, en partant d'un composant 21st.dev. »
- « Le score d'accessibilité Lighthouse est passé sous 0.9. »
- « Mon test Playwright ne trouve plus le bouton "Voir mon voyage". »

**Ce que vous obtenez** : Un composant dans la charte (tokens, `Sheet`, `Dropdown`, textes en français), accessible et testable par rôle, vérifié au clavier et aux deux largeurs, avec la doc du design system à jour si besoin.

## Comment il fonctionne

À lire avant d'écrire du markup : docs/design/design-system.md, src/styles/theme.css, src/components/ui.tsx et src/components/Sheet.tsx. Les écrans sont src/components/views/HomeView.tsx, TripView.tsx et BookView.tsx, avec les morceaux du voyage dans src/components/trip/.

### 1. Ramener les outils de génération dans la charte

L'UI se conçoit avec le skill ui-ux-pro-max et le MCP 21st.dev Magic, pour les idées et un premier jet. Ce skill l'emporte en cas de désaccord :

- **ui-ux-pro-max** : garder sa mise en page, sa hiérarchie et ses contrôles UX, mais jeter sa palette et ses polices. La charte « Nuit de concert, billet rouge » et les trois polices sont fixes. Pas de nouveau fichier de design system à côté de docs/design/design-system.md.
- **21st.dev** : les composants arrivent avec shadcn/ui, Radix, lucide-react, framer-motion, `cn()` (clsx + tailwind-merge), des chemins `@/components/ui/*` et du texte anglais. Rien de tout ça n'est dans package.json. Réécrire sur ui.tsx, `Sheet` et `Dropdown`, les tokens du thème et des classes en template string simples, avec les animations CSS dans globals.css. Ajouter une dépendance est une décision à part, à soulever dans la PR (la CI mesure la taille du bundle client et `npm audit` bloque sur les alertes hautes).
- Remplacer toute couleur générée (`zinc-*`, `neutral-*`, `primary`, `muted-foreground`, variantes `dark:`, dégradés) par un token. Un seul thème clair : pas de classes `dark:`.
- Traduire le texte en français avec le ton du projet, et ranger les fichiers dans src/components/, pas dans un nouveau dossier components/ui/.

### 2. Réutiliser avant de construire

- Icônes, `MODE_ICON`, `Eyebrow`, `Chip` et `Button` (`primary`, `dark`, `ghost`) sont dans ui.tsx.
- Tout panneau, tiroir ou modale est un `Sheet` : bottom sheet sur mobile, tiroir latéral ou modale centrée à partir de `md:`.
- Un sélecteur de liste est un `Dropdown`, qui gère déjà `listbox`, `option` et les flèches.
- Une nouvelle icône va dans ui.tsx avec la même signature `IconProps`, pas en ligne dans une vue.

### 3. Couleurs, typo, mise en page

- Couleurs uniquement depuis les tokens `@theme`, jamais un hex dans une classe ou un `style`.
- Le rouge `billet` / `ember` est réservé à **l'unique action principale** d'un écran. Un deuxième bouton rouge lui fait concurrence : utiliser `dark` ou `ghost`. `ok` veut dire réservé ou terminé.
- Les couleurs de transport viennent de `MODE_COLOR` (src/utils/constants/transport.ts) et sont toujours à côté d'une icône et d'un libellé.
- TravelMap.tsx et LogoLoader.tsx contiennent volontairement des hex, car les propriétés de peinture MapLibre et le SVG du logo ne lisent pas les variables CSS : les garder alignés sur theme.css quand un token change.
- Titres en `font-display`, heures et codes en `font-mono`, le reste en Figtree.
- Contenu de page dans `mx-auto max-w-6xl px-4 md:px-8`. Les fonds pleine largeur portent la couleur, le conteneur intérieur porte la marge.
- Nouvelles animations dans globals.css, arrêtées par le bloc `prefers-reduced-motion` existant.

### 4. Ton des textes

Tutoiement, phrases courtes, les mots du voyageur (« hôtel », « trajet », « voyage », jamais « bundle » ou « segment »), et des boutons qui disent où ils mènent, comme « Réserver sur Trainline ↗ ». Un lien vers un autre site a `target="_blank"`, `rel="noopener noreferrer"` et `IconExternal`.

### 5. Accessibilité (fait partie du « fini », Lighthouse alerte sous 0.9)

- Un bouton icône seule a un `aria-label` en français, comme « Fermer » sur le bouton de fermeture du `Sheet`. Un élément cliquable est un `<button>` ou un lien, pas une `div` avec `onClick`.
- Texte secondaire en `slate-500` ou `slate-400` sur blanc (contraste 4.5:1). Les gris plus clairs, `opacity-*` sur du texte et le blanc sur plus clair que `billet` échouent.
- Images via `next/image` avec un vrai `alt`, ou `alt=""` si décoratives. Le QR code de SaveBundleModal.tsx est le seul `<img>` autorisé.
- Garder le contour `:focus-visible` : jamais `outline-none` sans remplacement.
- `Sheet` donne le focus à son bouton de fermeture à l'ouverture, mais ne piège pas le focus et ne le rend pas à l'élément d'origine à la fermeture. Si le changement en dépend, corriger Sheet.tsx une fois pour tous les panneaux.

### 6. Les noms accessibles sont l'API des tests

e2e/home-flow.spec.ts trouve les éléments avec `getByRole` et leurs noms français (« Mois suivant », « Voir mon voyage »). Renommer un bouton ou remplacer un `<button>` par une `<div>` casse ces tests : chercher l'ancien nom dans e2e/ et mettre à jour la spec dans le même changement. Un nouvel élément interactif doit être atteignable de la même façon, sans `data-testid`.

## Vérification

- Sur `npm run dev` à 375 px et à 1280 px de large, au clavier seul (Tab, Entrée, Échap dans un sheet).
- Score Lighthouse : `npm run build`, puis

  ```sh
  npx --yes @lhci/cli@0.16.0 collect && npx --yes @lhci/cli@0.16.0 assert
  ```

  qui lit lighthouserc.json. Il n'audite que `/` : vérifier les écrans voyage et réservation à la main avec le panneau Lighthouse de Chrome DevTools sur une URL de bundle enregistré.
- Mettre à jour docs/design/design-system.md quand on ajoute un token, une primitive, un motif de composant ou une règle de texte, dans le même changement.

---
Source : [skills/bundle-ui/SKILL.md](https://github.com/LuluH19/bundle-events-skills/blob/main/skills/bundle-ui/SKILL.md)
