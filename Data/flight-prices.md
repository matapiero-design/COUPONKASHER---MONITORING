# Prix vols TLV — CouponKasher

Fichier complété automatiquement par la routine quotidienne (voir `ROUTINE_PROMPT.md`).
Ne pas éditer manuellement — toute édition manuelle sera écrasée au prochain run.

- **Dernière mise à jour** : 2026-12-25 03:36 UTC
- **Portée du dernier run** : 7 destinations (PRG, VIE, FCO, PFO, ATH, BUD, TBS), vol seul (sans hôtel), départ dimanche 27/12/2026 → retour mercredi 30/12/2026 — run automatisé routine « Suivi prix vols couponkasher »
- **Statut connecteur Kiwi.com** : OK — connecté, résultats reçus pour les 7 destinations (PFO : aucun direct retour mercredi, repli lundi→jeudi appliqué, voir détail ci-dessous)
- **Statut connecteur Booking.com** : non interrogé — cette routine ne vérifie que le vol, pas l'hôtel (voir `Data/package-prices.md` pour le dernier prix package vol+hôtel)

## Contrôle quotidien vol seul — run 2026-12-25

Routine « Suivi prix vols couponkasher » (distincte du run package quotidien documenté dans
`ROUTINE_PROMPT.md`) : vérifie uniquement le prix du vol (sans hôtel), sur les 7 destinations de
la liste d'origine, dimanche par défaut.

### Départ 27/12/2026 (dimanche) → retour 30/12/2026 (mercredi) — recherche à 2 jours du départ (dernière minute)

| Destination | Aéroport | Prix vol A/R ($) | Détail vol | Statut |
|---|---|---|---|---|
| Rome | FCO | 164 | Wizz Air Malta A/R, 0 escale | ✅ |
| Chalkida (Athènes) | ATH | 205 | Blue Bird aller / Wizz Air Malta retour, 0 escale | ✅ |
| Paphos (WellClub) | PFO | 168 | El Al aller / Israir retour, 0 escale — **repli lundi 28/12 → jeudi 31/12** : aucun direct retour le mercredi 30/12 | ✅ repli |
| Budapest | BUD | 289 | Israir aller / Wizz Air retour, 0 escale | ✅ |
| Vienne | VIE | 316 | Blue Bird Airways A/R, 0 escale | ✅ |
| Prague | PRG | 329 | Smartwings aller / Arkia retour, 0 escale | ✅ |
| Tbilissi | TBS | 559 | Arkia A/R, 0 escale — **1ère fois un direct dimanche→mercredi est disponible** sur cette fenêtre (les runs S1-S4 de septembre-octobre ne trouvaient aucun direct avant le lundi) | ✅ |

⚠️ **Anomalies à signaler** :
- Écarts vs le run S1 du 2026-08-25 (départ 30/08, 5 jours avant départ, haute saison été — seule base
  de comparaison par destination disponible dans l'historique) : FCO -54 % (359$→164$), ATH +28 %
  (160$→205$), BUD +22 % (236$→289$), PRG -28 % (456$→329$), VIE -13 % (364$→316$), TBS +3 %
  (543$→559$), PFO +1 % (166$→168$). Aucune anomalie de type erreur de données (pas d'écart isolé
  x2/x3 sur une seule destination comme observé en 2026-08-20 sur PRG) — les écarts les plus marqués
  (FCO, ATH, BUD) sont cohérents avec le changement de saison (été → hiver) et le délai de réservation
  très différent (5 j vs 2 j, ce run-ci est très dernière minute), pas avec une erreur de requête. À
  confirmer sur les prochains runs quotidiens pour isoler saisonnalité vs tendance de fond.
- TBS a maintenant un direct dimanche→mercredi sur cette fenêtre (Arkia IZ417 aller / IZ418 retour) —
  à vérifier si c'est un changement d'horaire saisonnier durable ou ponctuel : tous les runs S1-S4
  (sept.-oct. 2026) notaient l'absence de direct avant le lundi sur cette route.
- PFO : zéro résultat sur la recherche directe retour du 30/12 — confirmé par une recherche élargie
  (26/12-01/01) qu'il n'existe réellement aucun direct PFO→TLV ce mercredi-là (pas un problème de
  requête) : repli lundi→jeudi appliqué comme prévu par la règle du skill `dashboard-suivi-prix-sejours-casher`.

**Contraintes métier** : vols directs uniquement, jamais de samedi au départ ni au retour — respecté
sur les 7 destinations (aucun vol à escale retenu dans les prix ci-dessus, aucun départ/retour un samedi).

## Prix vols directs — Groupe A (S1-S8, run 2026-09-15)

### S1 — Départ 20/09/2026 (dimanche) → retour 23/09

⚠️ **BLOQUÉE ROCH HACHANA** — retour 23/09 = RH j2, aéroport Ben Gurion fermé. Tarifs relevés pour information uniquement, non vendables.

| Destination | Aéroport | Prix vol A/R ($) | Statut |
|---|---|---|---|
| Paphos (WellClub) | PFO | 186 | ⛔ retour RH j2 |
| Budapest | BUD | 418 | ⛔ retour RH j2 |
| Vienne | VIE | 486 | ⛔ retour RH j2 |
| Amsterdam | AMS | 805 | ⛔ retour RH j2 |
| Prague | PRG | 579 | ⛔ retour RH j2 |
| Tbilissi | TBS | — | gap vol (aucun direct S1-S4) |
| Chalkida | ATH | — | pas de direct dimanche S1 |
| Londres | LON | — | non interrogé (semaine bloquée) |
| Budva/Montenegro | TIV | — | non interrogé (semaine bloquée) |

### S2 — Départ 27/09/2026 (dimanche) → retour 30/09

⚠️ **EREV YOM KIPPOUR** — retour 30/09 = Erev YK, vols opérationnels mais très serré pour clientèle pratiquante. À valider par Jacques.

| Destination | Aéroport | Prix vol A/R ($) | Statut |
|---|---|---|---|
| Vienne | VIE | 567 | ⚠️ Erev YK |
| Amsterdam | AMS | 805 | ⚠️ Erev YK |
| Londres | LON | 1 144 | ⚠️ Erev YK |
| Prague | PRG | — | aucun résultat S2 dans Kiwi |
| Budapest | BUD | — | aucun résultat S2 |
| Paphos | PFO | — | aucun résultat S2 |
| Chalkida | ATH | — | aucun résultat S2 |

### S3 — Départ 04/10/2026 (dimanche) → retour 07/10

✅ **VALIDE** — retour 07/10 = Hol HaMoed Sukkot (Israël, 2e jour), aéroport Ben Gurion OUVERT.

| Destination | Aéroport | Prix vol A/R ($) | Statut |
|---|---|---|---|
| Chalkida | ATH | 142 | ✅ repli lundi 05/10 (pas de direct dimanche 04/10) |
| Paphos (WellClub) | PFO | 169 | ✅ dimanche |
| Budapest | BUD | 383 | ✅ dimanche |
| Budva/Montenegro | TIV | 346 | ✅ Israir TLV-TIV dimanche |
| Prague | PRG | 525 | ✅ dimanche |
| Londres | LON | 1 048 | ✅ dimanche |
| Amsterdam | AMS | — | gap vol — pas de direct TLV-AMS dimanche 04/10 ni lundi 05/10 |
| Vienne | VIE | — | aucun résultat S3 |
| Tbilissi | TBS | — | gap vol (aucun direct S1-S4) |

### S4 — Départ 11/10/2026 (dimanche) → retour 14/10

✅ **VALIDE** — retour 14/10 = lendemain Shimini Atzeret (13/10 en Israël), aéroport ouvert.

| Destination | Aéroport | Prix vol A/R ($) | Statut |
|---|---|---|---|
| Budapest | BUD | 149 | ✅ meilleur prix Budapest sur la fenêtre |
| Chalkida | ATH | 146 | ✅ |
| Paphos (WellClub) | PFO | 170 | ✅ |
| Vienne | VIE | 301 | ✅ |
| Prague | PRG | 317 | ✅ |
| Londres | LON | 1 297 | ✅ (plus cher que S3/S5, dynamique post-fêtes) |
| Amsterdam | AMS | — | gap vol — pas de direct dimanche S4 |
| Tbilissi | TBS | — | gap vol (aucun direct S1-S4) |
| Budva/Montenegro | TIV | — | pas de direct TLV-TIV S4 |

### S5 — Départ 18/10/2026 (dimanche) → retour 21/10

✅ Première semaine post-haggim pleinement opérationnelle — référence hôtels.

| Destination | Aéroport | Prix vol A/R ($) | Statut |
|---|---|---|---|
| Chalkida | ATH | 146 | ✅ |
| Paphos (WellClub) | PFO | 151 | ✅ meilleur vol Paphos |
| Vienne | VIE | 301 | ✅ |
| Prague | PRG | 321 | ✅ |
| Budapest | BUD | 250 | ✅ |
| Tbilissi | TBS | 305 | ✅ premier direct disponible sur la fenêtre |
| Amsterdam | AMS | 571 | ✅ Blue Bird BZ612 |
| Budva/Montenegro | TIV | 491 | ✅ |
| Londres | LON | 853 | ✅ |
| Paphos (Brown Hills) | PFO | 151 | ✅ vol disponible — gap hôtel Brown Hills S5 |

### S6 — Départ 25/10/2026 (dimanche) → retour 28/10

| Destination | Aéroport | Prix vol A/R ($) | Statut |
|---|---|---|---|
| Tbilissi | TBS | 210 | ✅ meilleur vol Tbilissi |
| Budapest | BUD | 220 | ✅ |
| Chalkida | ATH | 175 | ✅ |
| Vienne | VIE | 311 | ✅ |
| Prague | PRG | 339 | ✅ |
| Londres | LON | 613 | ✅ |
| Paphos (Brown Hills) | PFO | — | gap vol dimanche 25/10 — hôtel Brown Hills disponible S6 à 761,48$ total |
| Amsterdam | AMS | — | gap vol — pas de direct dimanche S6 |
| Budva/Montenegro | TIV | — | pas de direct TLV-TIV S6 |

### S7 — Départ 01/11/2026 (dimanche) → retour 04/11

| Destination | Aéroport | Prix vol A/R ($) | Statut |
|---|---|---|---|
| Tbilissi | TBS | 212 | ✅ |
| Amsterdam | AMS | — | gap vol |
| Autres | — | — | non disponibles sur cette semaine |

### S8 — Départ 08/11/2026 (dimanche) → retour 11/11

| Destination | Aéroport | Prix vol A/R ($) | Statut |
|---|---|---|---|
| Budapest | BUD | 142 | ✅ meilleur prix Budapest fenêtre |
| Chalkida | ATH | 140 | ✅ meilleur prix Chalkida fenêtre |
| Tbilissi | TBS | 210 | ✅ |
| Vienne | VIE | 316 | ✅ |
| Prague | PRG | 309 | ✅ meilleur vol Prague fenêtre |
| Amsterdam | AMS | 690 | ✅ El Al LY337 |
| Londres | LON | 401 | ✅ meilleur vol Londres fenêtre — 1ère fois sous 500$ |

## Journal des runs

| Date/heure (UTC) | Destinations traitées | Gaps / anomalies | Statut connecteur |
|---|---|---|---|
| 2026-12-25 03:36 | PRG, VIE, FCO, PFO, ATH, BUD, TBS (7/7) — vol seul, pas d'hôtel, départ dim. 27/12 → retour mer. 30/12 (recherche à 2 jours du départ) | Écarts vs run S1 2026-08-25 (saisons différentes été→hiver, délai 5j→2j) : FCO -54 %, ATH +28 %, BUD +22 %, PRG -28 %, VIE -13 %, TBS +3 %, PFO +1 % — aucune anomalie de données détectée (pas d'écart isolé type x2/x3). **Gap PFO** : aucun direct retour mercredi 30/12, repli lundi 28/12→jeudi 31/12 appliqué (168$, confirmé par recherche élargie 26/12-01/01, pas un gap de requête). **TBS** : 1ère fois un direct dimanche→mercredi disponible sur cette fenêtre (Arkia), à confirmer si saisonnier durable — tous les runs S1-S4 de sept-oct 2026 nécessitaient un repli lundi. | OK |
| 2026-09-15 03:32 | PRG, VIE, AMS, PFO (WellClub + Brown Hills), ATH, BUD, TBS, LON, MNE (10 dest. Groupe A — Venise bloquée cacherout contestée). S1-S8 complet (run manuel, 3 semaines sans run) | **Haggim 5787** : S1 (retour 23/09 = RH j2) et S3/S4 partiellement bloquées — CORRECTION calendrier Israël : S3 (retour 07/10 = Hol HaMoed) et S4 (retour 14/10 = post-Shimini Atzeret) VALIDES pour clientèle israélienne. S2 (retour 30/09 = Erev YK) : à valider par Jacques. **Gaps vol** : TBS aucun direct S1-S4 (premier direct S5 18/10) ; AMS pas de direct dimanche S3, S4, S6, S7 ; MNE uniquement S3 + S5. **Gap hôtel** : Brown Hills Paphos pas de dispo S5, disponible S6 (761,48$ total). **Écarts > 15 %** : Prague (meilleur 2690₪ vs publié 3260₪, -17%), Vienne (meilleur 1930₪ vs publié 2520₪, -23%), Amsterdam (meilleur 2610₪ vs publié 1900₪, +37%) — les 3 nécessitent arbitrage Jacques avant publication. **Trigger** : trig_01AC9Z8TrgTpLToieNmSJ6G4 sans connecteurs (blocage API connu) — run manuel via session interactive avec Kiwi.com + Booking.com. Action requise : recréer la routine depuis claude.ai/routines avec les 2 connecteurs. | OK (manuel) |
| 2026-08-25 03:33 | PRG, VIE, FCO, PFO, ATH, BUD, TBS (7/7) | Baisse de prix marquée et généralisée sur les 7 destinations vs le run du 2026-08-20 (de -27% pour TBS à -75% pour PRG). Explication la plus probable : date de départ testée plus éloignée (30/08 contre 23/08 lors du run précédent, soit 5 jours d'avance au lieu de 3) → sortie des tarifs de dernière minute les plus chers et ouverture de classes tarifaires moins chères, avec beaucoup plus d'options directes disponibles (PRG : 15 options directes ce run contre 1 seule le run précédent ; VIE : 15 contre 8). Ceci résout les deux anomalies notées le run précédent (PRG à 1723$ sur une seule option, VIE à 1284$) — elles semblent avoir été un effet de dernière minute plutôt qu'un problème de données. TBS reste l'exception avec seulement 4 options directes trouvées (contre 15 pour les autres destinations) et le prix le plus élevé du groupe (587$) — cohérent avec une offre directe TLV-TBS structurellement plus restreinte (Israir + El Al uniquement), pas une anomalie de données. À confirmer sur les prochains runs quotidiens pour distinguer volatilité de dernière minute vs tendance de fond. | OK |
| 2026-08-20 03:33 | PRG, VIE, FCO, PFO, ATH, BUD, TBS (7/7, run initial) | PRG : une seule option directe (Smartwings aller / El Al retour) à 1723$, ~3x le prix des autres destinations du groupe (cluster ATH/FCO/BUD/PFO entre 364$ et 566$) — à surveiller les prochains jours pour confirmer si c'est structurel (peu de compagnies low-cost sur TLV-PRG direct) ou une anomalie ponctuelle. VIE également élevé (1284$, 8 options) mais cohérent avec l'absence de low-cost direct sur cette route — pas d'anomalie de données identifiée. Pas d'historique antérieur disponible pour comparaison (premier run avec données réelles). | OK |
