# bundle-fare-check

> Exemple : « Quand je passe en aller simple, le récapitulatif affiche encore un prix aller-retour. Corrige le total. »

**Déclencheur** : un tarif, un sous-total hôtel ou un total de voyage ne concorde pas entre deux écrans ou deux trajets.

## À quoi il sert

Trouver le premier point où un montant diverge, entre le devis du fournisseur, le montant normalisé et le total affiché.

## Comment il fonctionne

1. **Figer un exemple** : dates, sens du voyage, trajets sélectionnés, séjour hôtel, et les deux montants comparés.
2. **Lire** AGENTS.md, puis remonter les valeurs affichées jusqu'à leurs appels dans src/services/prices.ts et src/utils/price-leg.ts, en vérifiant quelles fonctions participent vraiment à ce cas.
3. **Connaître la chaîne de prix** (section « Prix des transports » de docs/features/transport-routing.md) :

| Mode | Source du prix, dans l'ordre |
| --- | --- |
| Avion | Travelpayouts, sinon estimation au km |
| Train | Trainline seulement si `TRAINLINE_LIVE_PRICES=true` (DataDome bloque les IP serveur), puis tarifs open data SNCF, puis estimation client à la distance |
| Bus | FlixBus, sinon estimation |

   `bookableSpans` (src/utils/algorithms/price.ts) chiffre le plus long segment éligible par mode avec billet. Sur un voyage mixte, `isLongDistanceTicket` écarte les trajets d'approche plus courts que le minimum configuré.

4. **Réconcilier avec l'affichage exact.** Un bouton de réservation aller-retour affiche le devis aller par mode **doublé** (`linkPriceLabel` dans src/components/views/BookView.tsx), alors que le total du voyage (src/utils/trip.ts) additionne séparément les prix aller et retour sélectionnés. Avec un retour à prix différent, les deux diffèrent légitimement.
5. **Construire un petit registre**, une ligne par composant sélectionné : montant brut, unités, quantité, source, point de conversion ou d'arrondi, contribution au total. Vérifier si un devis hôtel couvre déjà le séjour et si un devis retour inclut déjà l'aller. Garder un devis manquant distinct d'un zéro explicite.
6. **Recalculer soi-même** l'exemple et trouver la première divergence.

## Vérification

Pour un correctif, exercer la même sélection et le cas contrasté le plus proche (par ex. passer un aller-retour en aller simple). Commencer par :

```sh
npm test -- src/__tests__/price.test.ts
```

Rendu : totaux attendu et observé avec la ligne responsable, ou les preuves manquantes si on ne peut pas réconcilier.

## Skills liés

[bundle-transport-routing](bundle-transport-routing) pour les options de transport elles-mêmes, [bundle-hotels](bundle-hotels) pour le prix par nuit.

---
Source : [skills/bundle-fare-check/SKILL.md](https://github.com/LuluH19/bundle-events-skills/blob/main/skills/bundle-fare-check/SKILL.md)
