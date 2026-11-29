# bundle-share-email

> Exemple : « L'e-mail de partage n'arrive jamais en production. »

**Déclencheur** : un e-mail de partage n'arrive pas, le lien partagé est faux, ou la fenêtre de partage affiche le mauvais message.

## À quoi il sert

Déboguer l'enregistrement d'un bundle par e-mail, l'envoi via Brevo et les liens de partage.

## Comment l'utiliser

Ouvrez votre agent dans la copie locale de l'application Bundle Events (voir [Utiliser les skills](Utiliser-les-skills)).

**Lancer** : décrivez simplement le problème, l'agent choisit ce skill d'après sa description. Pour le forcer : `/bundle-share-email` dans Claude Code ou Cursor, `$bundle-share-email` dans Codex.

**Prérequis**

- `npm run dev`. Brevo configuré pour un vrai envoi, sinon l'envoi est simulé.

**À fournir dans la demande**

- L'environnement : local, preview ou production.
- L'UUID du voyage, et ce qui arrive (rien, mauvais lien, mauvais message).

**Exemples de demandes**

- « L'e-mail de partage n'arrive jamais en production. »
- « Le lien dans l'e-mail pointe vers le preview au lieu du site. »
- « La fenêtre dit que l'e-mail est envoyé alors que je ne reçois rien en local. »

**Ce que vous obtenez** : La cause (Brevo non configuré, expéditeur non vérifié, `NEXT_PUBLIC_SITE_URL`...) et la correction. Les tests se font avec votre propre adresse, jamais celle d'un utilisateur.

## Comment il fonctionne

1. **Lire** docs/features/save-and-email.md, src/components/SaveBundleModal.tsx, src/app/api/bundles/[uuid]/save/route.ts et src/lib/email.ts.
2. **Appeler** `POST /api/bundles/{uuid}/save` avec `{ "email": ... }` sur `npm run dev` et lire `{ ok, link, sent }`.
   - `ok: true` avec `sent: false` est normal quand Brevo n'est pas configuré : l'e-mail est enregistré et le stub logue à la place.
3. **Rien n'arrive avec `sent: true`** : vérifier que `EMAIL_FROM` est l'expéditeur Brevo vérifié, que l'envoi transactionnel est activé sur le compte, et le dossier spam. Tester la configuration avec /api/health/email.
4. **Mauvais lien** : `NEXT_PUBLIC_SITE_URL` construit le lien de l'e-mail, alors que la fenêtre construit son lien à copier à partir de `window.location.origin`. Les deux diffèrent entre preview et production.

## Règles

- `GET /api/bundles/{uuid}` ne doit jamais renvoyer l'e-mail, puisque toute personne ayant le lien peut le lire.
- HTML de l'e-mail en tableaux, styles en ligne et couleurs hex, pour Gmail, Outlook et Apple Mail.
- Jamais d'e-mail de test à de vrais utilisateurs : utiliser sa propre adresse.

## Skills liés

[bundle-env-check](bundle-env-check) pour `BREVO_API_KEY` et `EMAIL_FROM` sur Vercel, [bundle-snapshot-field](bundle-snapshot-field) pour le contenu enregistré.

---
Source : [skills/bundle-share-email/SKILL.md](https://github.com/LuluH19/bundle-events-skills/blob/main/skills/bundle-share-email/SKILL.md)
