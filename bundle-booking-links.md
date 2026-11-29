# bundle-booking-links

> Exemple : « Le lien retour Trainline ouvre une recherche en aller simple. »

**Déclencheur** : un bouton « Réserver » ouvre la mauvaise recherche Kayak, Trainline, FlixBus, Google Maps ou Booking.com.

## À quoi il sert

Vérifier que chaque lien de réservation ouvre chez le fournisseur les bonnes gares, villes et dates.

## Comment il fonctionne

1. **Lire** docs/features/booking-links.md, src/utils/booking.ts et les proxies src/app/api/booking/train/route.ts et src/app/api/booking/bus/route.ts.
2. **Figer un voyage** : mode de chaque trajet, noms et coordonnées de départ et d'arrivée, dates, aller simple ou aller-retour. Les liens sont reconstruits à partir des noms, coordonnées et dates du snapshot : partir de ce que le snapshot contient réellement.
3. **Contrôler selon le mode :**

| Mode | Règle |
| --- | --- |
| Avion | L'aéroport le plus proche dans un rayon de 80 km donne les codes IATA du chemin Kayak. Sans aéroport, repli sur Google Flights |
| Train | Le proxy résout la gare en URN Trainline côté serveur et doit envoyer un passager adulte, sinon Trainline affiche une erreur. Pour un retour, vérifier `journeySearchType=return` et la date retour |
| Bus | Le proxy résout la ville en UUID FlixBus, dates au format `DD.MM.YYYY` |
| Voiture, marche | Liens affichés seulement quand tout le voyage utilise ce mode |
| Hôtel | Booking.com avec les champs séparés `checkin_year`, `checkin_month`, `checkin_monthday`, `lang=fr` et EUR |

4. **Aller-retour** : un mode présent dans les deux sens est réservé une seule fois depuis la carte aller, et la carte retour indique qu'il est inclus.

## Vérification

Reproduire en appelant la fonction dans un cas Vitest, ou en appelant la route proxy sur `npm run dev` et en lisant l'en-tête `Location`. Ouvrir l'URL finale et confirmer que le fournisseur affiche les bonnes gares et dates. Mettre à jour docs/features/booking-links.md si le comportement change.

## Skills liés

[bundle-security](bundle-security) pour les règles d'open redirect sur ces proxies, [bundle-analytics-event](bundle-analytics-event) pour les événements de clic de réservation.

---
Source : [skills/bundle-booking-links/SKILL.md](https://github.com/LuluH19/bundle-events-skills/blob/main/skills/bundle-booking-links/SKILL.md)
