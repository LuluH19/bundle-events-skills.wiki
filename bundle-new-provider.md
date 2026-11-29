# bundle-new-provider

> Exemple : « Ajoute Eventbrite comme source d'événements après OpenAgenda. »

**Déclencheur** : intégrer une nouvelle API d'événements, d'hôtels, de transport ou de prix.

## À quoi il sert

Ajouter un fournisseur en respectant la forme du projet : config, adaptateur, route, cache, chaîne de repli, tests et docs.

## Comment l'utiliser

Ouvrez votre agent dans la copie locale de l'application Bundle Events (voir [Utiliser les skills](Utiliser-les-skills)).

**Lancer** : décrivez simplement le problème, l'agent choisit ce skill d'après sa description. Pour le forcer : `/bundle-new-provider` dans Claude Code ou Cursor, `$bundle-new-provider` dans Codex.

**Prérequis**

- La clé du fournisseur dans `.env.local`, jamais dans le chat.

**À fournir dans la demande**

- Le nom du fournisseur et le lien de sa doc d'API.
- Ce qu'il apporte : événements, hôtels, transport ou prix.
- Où il se place dans la chaîne existante (avant ou après quelle source).

**Exemples de demandes**

- « Ajoute Eventbrite comme source d'événements après OpenAgenda. »
- « Intègre l'API Blablacar Bus pour les prix des bus. »

**Ce que vous obtenez** : Config, adaptateur, route avec validation et cache, place dans la chaîne de repli, tests (réponse normale, vide, partielle, repli) et docs à jour. Lint, typecheck et tests lancés.

## Comment il fonctionne

1. **Lire** AGENTS.md, docs/architecture/overview.md et docs/api/external-apis.md.
2. **Copier la forme du voisin le plus proche** :
   - src/adapters/events/ pour les événements et lieux ;
   - src/adapters/hotels/ pour les hôtels ;
   - src/adapters/prices/ pour les tarifs.
3. **Config.** Ajouter `src/config/<provider>.ts` avec l'URL de base, la lecture de la variable d'environnement et un `timeoutMs`, et l'exporter depuis src/config/index.ts. Les secrets restent côté serveur, seules les valeurs `NEXT_PUBLIC_*` peuvent atteindre le navigateur.
4. **Adaptateur.** Mapper le payload brut vers les types internes de src/types. Parser défensivement à cette frontière uniquement. Lever une erreur sur un échec réseau ou HTTP, pour que la chaîne de repli et le cache puissent réagir.
5. **Route.** Appeler l'adaptateur depuis un route handler sous src/app/api/, valider la requête et renvoyer 400 sur une entrée invalide, et envelopper l'appel avec le cache partagé ([bundle-api-cache](bundle-api-cache)).
6. **Place dans la chaîne.** Décider où le fournisseur se place (par ex. pour les événements : Ticketmaster, OpenAgenda, puis Open Data IDF) et tester qu'un échec passe à la source suivante.
7. **Côté client.** Les composants appellent une fonction de src/services/, qui fetch la route interne. Ils n'appellent jamais le fournisseur directement.

## Tests et docs

- Payloads anonymisés couvrant une réponse normale, vide et partielle dans src/__tests__/providers.test.ts ou un fichier voisin, plus un cas de repli.
- Mettre à jour docs/api/external-apis.md, docs/api/internal-routes.md, docs/getting-started/environment.md, .env.example et la liste des API dans AGENTS.md.
- Lancer `npm run lint`, `npm run typecheck` et `npm test`.
- Ne jamais commiter une vraie clé ni un payload qui en contient une.

## Skills liés

[bundle-api-cache](bundle-api-cache), [bundle-route-guard](bundle-route-guard), [bundle-env-check](bundle-env-check).

---
Source : [skills/bundle-new-provider/SKILL.md](https://github.com/LuluH19/bundle-events-skills/blob/main/skills/bundle-new-provider/SKILL.md)
