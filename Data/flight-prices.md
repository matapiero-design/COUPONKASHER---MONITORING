# Prix vols TLV — CouponKasher

Fichier complété automatiquement par la routine quotidienne (voir `ROUTINE_PROMPT.md`).
Ne pas éditer manuellement — toute édition manuelle sera écrasée au prochain run.

- **Dernière mise à jour** : 2026-12-08 (date système) UTC
- **Portée du dernier run** : 7 destinations (PRG, VIE, FCO, PFO, ATH, BUD, TBS), vol seul direct A/R, 1 semaine (dimanche 13/12/2026 → retour 16/12/2026, 3 nuits) — run via connecteur Kiwi.com
- **Statut connecteur Kiwi.com** : OK — connecté, résultats reçus pour 6/7 destinations (PFO sans direct dimanche cette semaine)
- **Statut connecteur Booking.com** : non interrogé ce run (vol seul demandé)

## Prix vols directs — run 2026-12-08 (départ dimanche 13/12/2026 → retour mercredi 16/12/2026, 3 nuits)

Recherche vol seul (aller-retour, 0 escale, 1 adulte) via connecteur Kiwi.com, triée par prix. Comparaison avec le dernier prix connu dans l'historique ci-dessous (fenêtres différentes — haute saison Souccot/post-Souccot en octobre-novembre vs. mi-décembre ici, donc pas strictement comparable).

| Destination | Aéroport | Prix vol A/R ($) | Compagnies | Dernier prix connu (historique) | Écart | Statut |
|---|---|---|---|---|---|---|
| Rome | FCO | 322 | Wizz Air Malta (aller) / Israir (retour) | — (non suivi dans le tableau S1-S8) | — | ✅ |
| Chalkida (Athènes) | ATH | 217 | Blue Bird Airways (aller) / Wizz Air Malta (retour) | 140 (S8, 08/11) | +55 % | ⚠️ au-dessus de l'historique, mais période différente (mi-décembre) |
| Budapest | BUD | 284 | Wizz Air (aller-retour) | 142 (S8, 08/11) | +100 % | ⚠️ écart important — à surveiller, saisonnalité probable |
| Prague | PRG | 521 | TUS Airways (aller) / Smartwings (retour) | 309 (S8, 08/11) | +69 % | ⚠️ écart important |
| Tbilissi | TBS | 408 | Israir (aller-retour) | 210 (S6/S8) | +94 % | ⚠️ écart important |
| Vienne | VIE | 648 | Blue Bird Airways (aller-retour) | 316 (S8, 08/11) | +105 % | ⚠️ écart important |
| Paphos (Chypre) | PFO | — | — | 151-170 (meilleurs prix S4-S5) | — | ⛔ **gap vol** : aucun direct TLV-PFO le dimanche 13/12. Premier direct disponible lundi 14/12 (165$, El Al/Israir) ou mardi 15/12 (162$, El Al) pour 3 nuits — à valider si un décalage de jour de départ est acceptable pour cette destination. |

**Anomalie à signaler** : les 6 destinations avec vol trouvé sont **toutes** en forte hausse (+55 % à +105 %) par rapport au dernier prix connu dans l'historique (runs d'octobre-novembre 2026). L'écart est cohérent et généralisé, pas isolé à une destination — hypothèse la plus probable : effet saisonnier mi-décembre (approche des fêtes de fin d'année en Europe, haute saison sur ces routes), plutôt qu'une anomalie de données. Cette hypothèse est cependant **non confirmée** : il n'existe pas de point de comparaison à la même période l'an dernier dans ce fichier. **Recommandation** : ne pas publier ces prix sans validation de Jacques, et comparer avec le run de la semaine prochaine pour voir si la hausse persiste ou se résorbe (ce qui confirmerait une dynamique de réservation tardive plutôt qu'un vrai niveau de prix saisonnier).

**Gap PFO** : à noter séparément — pas d'anomalie de prix mais une absence de vol direct le dimanche sur cette fenêtre, cohérent avec les gaps ponctuels déjà observés dans l'historique (ex. S1, S2, S3 pour d'autres destinations).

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
| 2026-12-08 (run quotidien) | PRG, VIE, FCO, PFO, ATH, BUD, TBS (7/7 interrogées, 6/7 avec résultat). Vol seul, dimanche 13/12 → retour 16/12 (3 nuits), 0 escale. | **Hausse généralisée** : les 6 destinations avec vol direct sont toutes +55 % à +105 % au-dessus du dernier prix connu dans l'historique (VIE +105 %, TBS +94 %, BUD +100 %, PRG +69 %, ATH +55 %, FCO non comparable). Hypothèse privilégiée : saisonnalité mi-décembre (haute saison en Europe), à confirmer sur le run suivant — comparaison non fiable car fenêtres temporelles différentes (oct-nov vs déc) et pas d'historique décembre antérieur. **Gap vol** : PFO — aucun direct dimanche 13/12 (premier direct lundi 14/12 à 165$ ou mardi 15/12 à 162$ pour 3 nuits). Décision requise : publier malgré l'écart, attendre confirmation, ou arbitrer avec Jacques — voir section détaillée ci-dessus. | OK (connecteur Kiwi.com) |
| 2026-09-15 03:32 | PRG, VIE, AMS, PFO (WellClub + Brown Hills), ATH, BUD, TBS, LON, MNE (10 dest. Groupe A — Venise bloquée cacherout contestée). S1-S8 complet (run manuel, 3 semaines sans run) | **Haggim 5787** : S1 (retour 23/09 = RH j2) et S3/S4 partiellement bloquées — CORRECTION calendrier Israël : S3 (retour 07/10 = Hol HaMoed) et S4 (retour 14/10 = post-Shimini Atzeret) VALIDES pour clientèle israélienne. S2 (retour 30/09 = Erev YK) : à valider par Jacques. **Gaps vol** : TBS aucun direct S1-S4 (premier direct S5 18/10) ; AMS pas de direct dimanche S3, S4, S6, S7 ; MNE uniquement S3 + S5. **Gap hôtel** : Brown Hills Paphos pas de dispo S5, disponible S6 (761,48$ total). **Écarts > 15 %** : Prague (meilleur 2690₪ vs publié 3260₪, -17%), Vienne (meilleur 1930₪ vs publié 2520₪, -23%), Amsterdam (meilleur 2610₪ vs publié 1900₪, +37%) — les 3 nécessitent arbitrage Jacques avant publication. **Trigger** : trig_01AC9Z8TrgTpLToieNmSJ6G4 sans connecteurs (blocage API connu) — run manuel via session interactive avec Kiwi.com + Booking.com. Action requise : recréer la routine depuis claude.ai/routines avec les 2 connecteurs. | OK (manuel) |
| 2026-08-25 03:33 | PRG, VIE, FCO, PFO, ATH, BUD, TBS (7/7) | Baisse de prix marquée et généralisée sur les 7 destinations vs le run du 2026-08-20 (de -27% pour TBS à -75% pour PRG). Explication la plus probable : date de départ testée plus éloignée (30/08 contre 23/08 lors du run précédent, soit 5 jours d'avance au lieu de 3) → sortie des tarifs de dernière minute les plus chers et ouverture de classes tarifaires moins chères, avec beaucoup plus d'options directes disponibles (PRG : 15 options directes ce run contre 1 seule le run précédent ; VIE : 15 contre 8). Ceci résout les deux anomalies notées le run précédent (PRG à 1723$ sur une seule option, VIE à 1284$) — elles semblent avoir été un effet de dernière minute plutôt qu'un problème de données. TBS reste l'exception avec seulement 4 options directes trouvées (contre 15 pour les autres destinations) et le prix le plus élevé du groupe (587$) — cohérent avec une offre directe TLV-TBS structurellement plus restreinte (Israir + El Al uniquement), pas une anomalie de données. À confirmer sur les prochains runs quotidiens pour distinguer volatilité de dernière minute vs tendance de fond. | OK |
| 2026-08-20 03:33 | PRG, VIE, FCO, PFO, ATH, BUD, TBS (7/7, run initial) | PRG : une seule option directe (Smartwings aller / El Al retour) à 1723$, ~3x le prix des autres destinations du groupe (cluster ATH/FCO/BUD/PFO entre 364$ et 566$) — à surveiller les prochains jours pour confirmer si c'est structurel (peu de compagnies low-cost sur TLV-PRG direct) ou une anomalie ponctuelle. VIE également élevé (1284$, 8 options) mais cohérent avec l'absence de low-cost direct sur cette route — pas d'anomalie de données identifiée. Pas d'historique antérieur disponible pour comparaison (premier run avec données réelles). | OK |
