# Prix vols TLV — CouponKasher

Fichier complété automatiquement par la routine quotidienne (voir `ROUTINE_PROMPT.md`).
Ne pas éditer manuellement — toute édition manuelle sera écrasée au prochain run.

- **Dernière mise à jour** : 2026-12-09 03:36 UTC
- **Portée du dernier run** : 7 destinations (PRG, VIE, FCO, PFO, ATH, BUD, TBS), **vol seul** (pas de package), fenêtre unique 3 nuits/4 jours — run ponctuel hors cadence S1-S8 habituelle
- **Statut connecteur Kiwi.com** : OK — connecté, résultats reçus pour toutes destinations
- **Statut connecteur Booking.com** : non interrogé sur ce run (portée vol seul)

## Prix vols directs — run ponctuel 2026-12-09

### Fenêtre 13/12/2026 (dimanche) → 16/12/2026 (mercredi) — 3 nuits / 4 jours, départ dimanche par défaut

⚠️ Recherche effectuée à 4 jours du départ (lead time court) — voir anomalies ci-dessous, les écarts à la hausse vs les runs précédents sont probablement en partie dus à ce délai très court plutôt qu'à une tendance de fond (cf. le run du 2026-08-25 qui avait déjà documenté cet effet).

| Destination | Aéroport | Prix vol A/R ($) | Vols (aller / retour) | Statut |
|---|---|---|---|---|
| Prague | PRG | 448 | QS1285 TLV 18:25→PRG 21:35 / QS1284 PRG 12:45→TLV 17:35 (Smartwings) | ✅ direct dimanche |
| Vienne | VIE | 650 | BZ316 TLV 10:30→VIE 13:15 / BZ317 VIE 14:45→TLV 19:15 (Blue Bird) | ✅ direct dimanche |
| Rome | FCO | 299 | W46044 TLV 19:35→FCO 22:30 (Wizz Air Malta) / AZ806 FCO 09:10→TLV 13:30 (ITA Airways) | ⚠️ voir anomalie 2 — Rome n'est plus dans Groupe A |
| Paphos | PFO | 165 | **repli lundi 14/12 → jeudi 17/12** (aucun direct dimanche/mercredi) — LY5137 TLV 05:55→PFO 07:10 / 6H594 PFO 15:25→TLV 16:25 | ✅ direct lundi uniquement |
| Chalkida (Athènes) | ATH | 220 | IZ213 TLV 18:10→ATH 20:20 (Arkia) / W48402 ATH 09:50→TLV 11:55 (Wizz Air Malta) | ✅ direct dimanche |
| Budapest | BUD | 284 | W62330 TLV 20:50→BUD 23:25 / W62325 BUD 05:00→TLV 09:15 (Wizz Air) | ✅ direct dimanche |
| Tbilissi | TBS | 452 | 6H891 TLV 20:00→TBS 00:35+1 / 6H898 TBS 03:50→TLV 04:30 (Israir) | ✅ direct dimanche |

**Anomalies à signaler** :

1. **Hausses marquées vs les derniers prix connus** (comparaison aux runs S5-S8, oct-nov 2026, fenêtres différentes donc indicatif) : TBS +115 % (210$→452$), VIE +106 % (316$→650$), BUD +100 % (142$→284$), ATH +57 % (140$→220$), PRG +45 % (309$→448$). Cohérent avec un effet saisonnier (vacances de Noël/Nouvel An, forte demande) et un délai de recherche très court (4 jours avant départ) — cf. le phénomène déjà documenté le 2026-08-25 (recherche trop proche du départ = tarifs de dernière minute, classes tarifaires basses épuisées). **Pas une anomalie de données** à ce stade, mais à confirmer avec une recherche à plus longue échéance avant toute décision commerciale.
2. **Rome (FCO) n'est pas dans Groupe A** : `pipeline/destinations.json` classe toutes les options hôtelières de Rome (NEMAN, Carmel, HT6, The Home, Lea) dans `hors_booking`, avec cacherout **EN ATTENTE** ou disponibilité hôtel non résolue. Le prix vol relevé ici (299$) est donc une donnée de suivi, **non vendable** : aucun hôtel confirmé ne lui est associé actuellement.
3. **Paphos (PFO)** : aucun vol direct trouvé sur la fenêtre dimanche 13/12 → mercredi 16/12 (ni dans un rayon de recherche élargi sur ces jours précis). Le seul direct 3 nuits disponible proche de la fenêtre est un repli lundi 14/12 → jeudi 17/12 à 165$ — cohérent avec la règle du skill (repli lundi→jeudi quand pas de direct dimanche), mais l'hôtel n'a pas été réinterrogé sur ces dates décalées (portée vol seul de ce run).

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
| 2026-12-09 03:36 | PRG, VIE, FCO, PFO, ATH, BUD, TBS (7/7, vol seul, run ponctuel hors cadence S1-S8). Fenêtre unique 13/12→16/12 (dimanche→mercredi, 3 nuits) | **Gap vol** : PFO aucun direct sur la fenêtre dimanche/mercredi — repli lundi 14/12→jeudi 17/12 (165$, hôtel non réinterrogé, portée vol seul). **Hausses à confirmer** (vs derniers prix connus S5-S8, fenêtres différentes) : TBS +115%, VIE +106%, BUD +100%, ATH +57%, PRG +45% — probablement effet saisonnier (période Noël/Nouvel An) + recherche à seulement 4 jours du départ (dernière minute), comme déjà documenté le 2026-08-25 ; à reconfirmer avec une recherche à échéance plus longue avant toute décision commerciale. **Rome (FCO) n'est plus Groupe A** : toutes ses options hôtelières sont en attente de cacherout ou de disponibilité dans `pipeline/destinations.json` (`hors_booking`) — le prix vol (299$) relevé ici n'est pas vendable en l'état, sa présence dans la liste de ce run reflète une portée historique (run 08/2026) devenue obsolète par rapport à Groupe A. | OK |
| 2026-09-15 03:32 | PRG, VIE, AMS, PFO (WellClub + Brown Hills), ATH, BUD, TBS, LON, MNE (10 dest. Groupe A — Venise bloquée cacherout contestée). S1-S8 complet (run manuel, 3 semaines sans run) | **Haggim 5787** : S1 (retour 23/09 = RH j2) et S3/S4 partiellement bloquées — CORRECTION calendrier Israël : S3 (retour 07/10 = Hol HaMoed) et S4 (retour 14/10 = post-Shimini Atzeret) VALIDES pour clientèle israélienne. S2 (retour 30/09 = Erev YK) : à valider par Jacques. **Gaps vol** : TBS aucun direct S1-S4 (premier direct S5 18/10) ; AMS pas de direct dimanche S3, S4, S6, S7 ; MNE uniquement S3 + S5. **Gap hôtel** : Brown Hills Paphos pas de dispo S5, disponible S6 (761,48$ total). **Écarts > 15 %** : Prague (meilleur 2690₪ vs publié 3260₪, -17%), Vienne (meilleur 1930₪ vs publié 2520₪, -23%), Amsterdam (meilleur 2610₪ vs publié 1900₪, +37%) — les 3 nécessitent arbitrage Jacques avant publication. **Trigger** : trig_01AC9Z8TrgTpLToieNmSJ6G4 sans connecteurs (blocage API connu) — run manuel via session interactive avec Kiwi.com + Booking.com. Action requise : recréer la routine depuis claude.ai/routines avec les 2 connecteurs. | OK (manuel) |
| 2026-08-25 03:33 | PRG, VIE, FCO, PFO, ATH, BUD, TBS (7/7) | Baisse de prix marquée et généralisée sur les 7 destinations vs le run du 2026-08-20 (de -27% pour TBS à -75% pour PRG). Explication la plus probable : date de départ testée plus éloignée (30/08 contre 23/08 lors du run précédent, soit 5 jours d'avance au lieu de 3) → sortie des tarifs de dernière minute les plus chers et ouverture de classes tarifaires moins chères, avec beaucoup plus d'options directes disponibles (PRG : 15 options directes ce run contre 1 seule le run précédent ; VIE : 15 contre 8). Ceci résout les deux anomalies notées le run précédent (PRG à 1723$ sur une seule option, VIE à 1284$) — elles semblent avoir été un effet de dernière minute plutôt qu'un problème de données. TBS reste l'exception avec seulement 4 options directes trouvées (contre 15 pour les autres destinations) et le prix le plus élevé du groupe (587$) — cohérent avec une offre directe TLV-TBS structurellement plus restreinte (Israir + El Al uniquement), pas une anomalie de données. À confirmer sur les prochains runs quotidiens pour distinguer volatilité de dernière minute vs tendance de fond. | OK |
| 2026-08-20 03:33 | PRG, VIE, FCO, PFO, ATH, BUD, TBS (7/7, run initial) | PRG : une seule option directe (Smartwings aller / El Al retour) à 1723$, ~3x le prix des autres destinations du groupe (cluster ATH/FCO/BUD/PFO entre 364$ et 566$) — à surveiller les prochains jours pour confirmer si c'est structurel (peu de compagnies low-cost sur TLV-PRG direct) ou une anomalie ponctuelle. VIE également élevé (1284$, 8 options) mais cohérent avec l'absence de low-cost direct sur cette route — pas d'anomalie de données identifiée. Pas d'historique antérieur disponible pour comparaison (premier run avec données réelles). | OK |
