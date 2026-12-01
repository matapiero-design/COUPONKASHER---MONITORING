# Prix vols TLV — CouponKasher

Fichier complété automatiquement par la routine quotidienne (voir `ROUTINE_PROMPT.md`).
Ne pas éditer manuellement — toute édition manuelle sera écrasée au prochain run.

- **Dernière mise à jour** : 2026-12-01 (run vol seul, voir section ci-dessous) — section package S1-S8 ci-dessous inchangée depuis 2026-09-15 03:32 UTC
- **Portée du dernier run** : 7 destinations (PRG, VIE, FCO, PFO, ATH, BUD, TBS), vol direct seul (sans hôtel), dimanche 06/12/2026 → mercredi 09/12/2026 (3 nuits) — run automatisé Kiwi.com uniquement, Booking.com non sollicité
- **Statut connecteur Kiwi.com** : OK — connecté, résultats reçus pour toutes destinations (PFO en repli lundi, voir plus bas)
- **Statut connecteur Booking.com** : non interrogé sur ce run (portée vol seul) — dernière vérif hôtel : S5 (18-21/10) comme référence

## ⚠️ Anomalie de portée — à vérifier avant tout usage

Ce run couvre PRG, VIE, **FCO**, PFO, ATH, BUD, TBS — une liste qui correspond aux tout premiers
runs (2026-08-20, 2026-08-25), **avant** l'ajout d'AMS/LON/TIV/VCE et surtout avant le retrait de
**FCO/Rome** du Groupe A actif. `pipeline/destinations.json` ne liste aujourd'hui **aucun hôtel Rome
validé** dans `groupe_a` : les 5 options Rome (NEMAN Pantheon, Carmel, HT6, The Home, Lea) sont
toutes en `hors_booking`, soit en attente de certificat de cacherout, soit sans disponibilité
Booking.com. Le prix FCO relevé ci-dessous est une **donnée vol brute, non adossée à un hôtel
vendable** — à ne pas utiliser pour un prix package sans vérification par Jacques. Les 6 autres
destinations (PRG, VIE, PFO, ATH, BUD, TBS) sont bien dans le Groupe A actif.

## Prix vols directs — run 2026-12-01 (vol seul, 7 destinations)

### Départ dimanche 06/12/2026 → retour mercredi 09/12/2026 (3 nuits), sauf PFO

✅ Pas de fête juive sur cette fenêtre, aucun blocage Ben Gourion.

| Destination | Aéroport | Prix vol A/R ($) | Compagnies | Statut |
|---|---|---|---|---|
| Vienne | VIE | 458 | Austrian Airlines (A/R) | ✅ dimanche |
| Chalkida/Athènes | ATH | 332 | Blue Bird (aller) / Wizz Air (retour) | ✅ dimanche |
| Budapest | BUD | 373 | Wizz Air (A/R) | ✅ dimanche |
| Rome | FCO | 496 | Arkia (aller) / Wizz Air Malta (retour) | ⚠️ hors Groupe A actif — voir anomalie ci-dessus |
| Prague | PRG | 527 | TUS Airways (aller) / Arkia (retour) | ✅ dimanche |
| Tbilissi | TBS | 689 | Israir (aller) / El Al (retour) | ✅ dimanche |
| Paphos (WellClub / Brown Hills) | PFO | — | — | ⛔ aucun direct dimanche 06/12 ni retour mercredi 09/12 — repli nécessaire |

### Paphos — repli lundi 07/12/2026 → jeudi 10/12/2026 (3 nuits)

| Destination | Aéroport | Prix vol A/R ($) | Compagnies | Statut |
|---|---|---|---|---|
| Paphos (WellClub / Brown Hills) | PFO | 343 | El Al (aller) / Israir (retour) | ✅ repli lundi — pas de direct dimanche sur cette semaine |

## ⚠️ Anomalie de prix — hausse généralisée vs. derniers relevés Groupe A

Les prix de ce run sont nettement plus élevés que les derniers relevés comparables du tableau
S1-S8 ci-dessous (fenêtre fin sept.–mi-nov. 2026, hors saison) : ATH 140$→332$ (+137 %), BUD
142$→373$ (+163 %), TBS 210$→689$ (+228 %), PRG 309$→527$ (+71 %), VIE 316$→458$ (+45 %).
Explication la plus probable : fenêtre de date différente (06-09/12 vs. fin sept./nov.) tombant en
pleine saison des marchés de Noël européens (Prague, Vienne, Budapest) et à l'approche de Hanouka
2026 (environ 14-15/12) — demande de vol généralement plus forte sur cette période. Pas d'anomalie
de donnée identifiée (connecteur stable sur les 7 destinations), mais écart à confirmer sur les
prochains runs avant d'en tirer une tendance. **Aucune comparaison apples-to-apples FCO
disponible** (FCO absent des tableaux S1-S8 depuis son retrait du Groupe A).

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
| 2026-12-01 (run auto, portée vol seul) | PRG, VIE, FCO, PFO, ATH, BUD, TBS (7/7), dimanche 06/12→09/12, repli lundi 07/12→10/12 pour PFO (aucun direct dimanche) | **Portée obsolète** : cette liste de 7 destinations date des tout premiers runs (08-20/08-25) et inclut FCO/Rome, **retiré du Groupe A actif** depuis — les 5 hôtels Rome de `pipeline/destinations.json` sont tous en attente de certificat cacherout ou sans dispo Booking.com ; le prix FCO relevé (496$) est une donnée vol brute non vendable en l'état, à ne pas publier. Les 6 autres destinations sont bien actives. **Hausse de prix généralisée** vs. derniers relevés S1-S8 (hors saison) : ATH +137 %, BUD +163 %, TBS +228 %, PRG +71 %, VIE +45 % — explication probable : saison des marchés de Noël européens + approche Hanouka (~14-15/12), pas d'anomalie de donnée détectée mais à confirmer sur les prochains runs. Booking.com non interrogé (portée vol seul demandée pour ce run) — aucun prix package calculé. | OK (Kiwi.com seul) |
| 2026-09-15 03:32 | PRG, VIE, AMS, PFO (WellClub + Brown Hills), ATH, BUD, TBS, LON, MNE (10 dest. Groupe A — Venise bloquée cacherout contestée). S1-S8 complet (run manuel, 3 semaines sans run) | **Haggim 5787** : S1 (retour 23/09 = RH j2) et S3/S4 partiellement bloquées — CORRECTION calendrier Israël : S3 (retour 07/10 = Hol HaMoed) et S4 (retour 14/10 = post-Shimini Atzeret) VALIDES pour clientèle israélienne. S2 (retour 30/09 = Erev YK) : à valider par Jacques. **Gaps vol** : TBS aucun direct S1-S4 (premier direct S5 18/10) ; AMS pas de direct dimanche S3, S4, S6, S7 ; MNE uniquement S3 + S5. **Gap hôtel** : Brown Hills Paphos pas de dispo S5, disponible S6 (761,48$ total). **Écarts > 15 %** : Prague (meilleur 2690₪ vs publié 3260₪, -17%), Vienne (meilleur 1930₪ vs publié 2520₪, -23%), Amsterdam (meilleur 2610₪ vs publié 1900₪, +37%) — les 3 nécessitent arbitrage Jacques avant publication. **Trigger** : trig_01AC9Z8TrgTpLToieNmSJ6G4 sans connecteurs (blocage API connu) — run manuel via session interactive avec Kiwi.com + Booking.com. Action requise : recréer la routine depuis claude.ai/routines avec les 2 connecteurs. | OK (manuel) |
| 2026-08-25 03:33 | PRG, VIE, FCO, PFO, ATH, BUD, TBS (7/7) | Baisse de prix marquée et généralisée sur les 7 destinations vs le run du 2026-08-20 (de -27% pour TBS à -75% pour PRG). Explication la plus probable : date de départ testée plus éloignée (30/08 contre 23/08 lors du run précédent, soit 5 jours d'avance au lieu de 3) → sortie des tarifs de dernière minute les plus chers et ouverture de classes tarifaires moins chères, avec beaucoup plus d'options directes disponibles (PRG : 15 options directes ce run contre 1 seule le run précédent ; VIE : 15 contre 8). Ceci résout les deux anomalies notées le run précédent (PRG à 1723$ sur une seule option, VIE à 1284$) — elles semblent avoir été un effet de dernière minute plutôt qu'un problème de données. TBS reste l'exception avec seulement 4 options directes trouvées (contre 15 pour les autres destinations) et le prix le plus élevé du groupe (587$) — cohérent avec une offre directe TLV-TBS structurellement plus restreinte (Israir + El Al uniquement), pas une anomalie de données. À confirmer sur les prochains runs quotidiens pour distinguer volatilité de dernière minute vs tendance de fond. | OK |
| 2026-08-20 03:33 | PRG, VIE, FCO, PFO, ATH, BUD, TBS (7/7, run initial) | PRG : une seule option directe (Smartwings aller / El Al retour) à 1723$, ~3x le prix des autres destinations du groupe (cluster ATH/FCO/BUD/PFO entre 364$ et 566$) — à surveiller les prochains jours pour confirmer si c'est structurel (peu de compagnies low-cost sur TLV-PRG direct) ou une anomalie ponctuelle. VIE également élevé (1284$, 8 options) mais cohérent avec l'absence de low-cost direct sur cette route — pas d'anomalie de données identifiée. Pas d'historique antérieur disponible pour comparaison (premier run avec données réelles). | OK |
