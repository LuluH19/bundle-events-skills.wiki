# bundle-supabase-migration

> Exemple : « Ajoute une colonne user_id à la table bundles. »

**Déclencheur** : tout changement de base de données au-delà d'une nouvelle clé JSON du snapshot : tables, colonnes, fonctions ou policies.

## À quoi il sert

Écrire une migration Supabase sûre, rejouable et sans élargir les accès, et la transmettre à la release. Pour une nouvelle clé dans le JSON du voyage, utiliser [bundle-snapshot-field](bundle-snapshot-field).

## Comment il fonctionne

1. **Lire** docs/database/schema.md et src/lib/supabase/server.ts.
2. **Écrire le SQL** dans un nouveau fichier `supabase/migrations/<YYYYMMDDHHMMSS>_<name>.sql`, rejouable sans risque avec `if not exists` et `create or replace`.
   - La doc cite une migration api_cache qui n'est pas commitée sur `dev`, et une PR ouverte utilise un autre schéma de nommage. Utiliser le format horodaté et signaler l'incohérence dans la PR plutôt que la corriger en silence.
3. **Sécuriser.**
   - Activer la RLS **sans policy** sur chaque nouvelle table.
   - Pour chaque nouvelle fonction, dans la même migration :

     ```sql
     revoke all on function ... from public, anon, authenticated;
     grant execute on function ... to service_role;
     ```

     Un `grant` seul laisse en place le droit d'exécution `PUBLIC` par défaut de PostgreSQL.
   - Le navigateur ne parle jamais à Supabase. L'accès passe par `getSupabaseAdmin()` dans les route handlers.
4. **Tolérer l'absence.** Gérer le cas où la table ou la colonne n'existe pas encore, car un coéquipier ou un preview peut tourner avant que le SQL soit appliqué. Le cache d'API se dégrade déjà en mémoire seule dans ce cas : suivre son exemple.
5. **Documenter.** Mettre à jour les tableaux de docs/database/schema.md dans le même changement.

## Livraison

Indiquer dans la PR que quelqu'un doit lancer le SQL dans l'éditeur SQL de Supabase avant ou avec le déploiement, et le lister pour [bundle-release](bundle-release). Ne jamais lancer de SQL soi-même contre le projet de production, et ne jamais mettre la clé service role dans un fichier ou un log.

---
Source : [skills/bundle-supabase-migration/SKILL.md](https://github.com/LuluH19/bundle-events-skills/blob/main/skills/bundle-supabase-migration/SKILL.md)
