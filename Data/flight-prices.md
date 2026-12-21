# Prix vols TLV — CouponKasher

Fichier complété automatiquement par la routine quotidienne (voir `ROUTINE_PROMPT.md`).
Ne pas éditer manuellement — toute édition manuelle sera écrasée au prochain run.

- **Dernière mise à jour** : 2026-12-21 03:36 UTC
- **Portée du dernier run** : 7 destinations (PRG, VIE, FCO, PFO, ATH, BUD, TBS), **vol direct uniquement, sans hôtel** — trigger dédié "Suivi prix vols couponkasher" (`trig_01J9DoDxdGxjbtGYaqCXUtnt`), distinct de la routine package vol+hôtel décrite dans `ROUTINE_PROMPT.md`. Départ dimanche 27/12/2026 → retour mercredi 30/12 (3 nuits), sauf PFO (aucun direct dimanche, repli lundi 28/12 → jeudi 31/12, voir note ci-dessous).
- **Statut connecteur Kiwi.com** : OK — connecté, résultats reçus pour les 7 destinations
- **Statut connecteur Booking.com** : non interrogé — ce run ne porte que sur le vol

## Run du 21/12/2026 — vérification vols seuls (semaine de Nouvel An, 7 destinations)

Départ dimanche 27/12/2026 → retour mercredi 30/12/2026 (A/R, 3 nuits), vol direct uniquement
(`max_sector_stopovers=0`), 1 adulte, USD, meilleur prix retenu.

| Destination | Aéroport | Prix vol A/R ($) | Compagnies (aller/retour) | Statut |
|---|---|---|---|---|
| Rome | FCO | 156 | Wizz Air Malta / Wizz Air Malta | ✅ |
| Budapest | BUD | 229 | Wizz Air / Wizz Air | ⚠️ voir anomalie ci-dessous |
| Athènes | ATH | 237 | Wizz Air Malta / Wizz Air Malta | ⚠️ voir anomalie ci-dessous |
| Vienne | VIE | 326 | Blue Bird Airways / Blue Bird Airways | ✅ |
| Prague | PRG | 335 | Smartwings / Smartwings | ✅ |
| Tbilissi | TBS | 533 | El Al / Israir | ⚠️ voir anomalie ci-dessous |
| Paphos | PFO | 136 | El Al / Israir | ⚠️ repli lundi 28/12 → jeudi 31/12 (voir note) |

**Note PFO** : zéro résultat direct sur dimanche 27/12 → mercredi 30/12 (fenêtre élargie testée
27/12-02/01, 3 nuits strictes). Le premier direct disponible sur cette fenêtre est lundi 28/12 →
jeudi 31/12 à 136 $ (El Al LY5137 aller / Israir 6H594 retour). Prix retenu ci-dessus avec repli de
date, comme prévu par la règle du skill `dashboard-suivi-prix-sejours-casher`. Vendable sous
réserve : le retour jeudi 31/12 est la veille du Nouvel An civil, pas une contrainte Shabbat/vendredi
— aucune règle métier violée.

**⚠️ Anomalies de prix signalées (pas de comparaison fiable, écart > 15 % vs dernière donnée
connue mais semaines non comparables)** :
- **Tbilissi (TBS) : 533 $**, contre 210-212 $ lors des derniers runs comparables (02026-10-25 et
  01-11, S6/S7) — **+154 %**. Une seule option directe à moins de 650 $ trouvée (El Al aller /
  Israir retour) ; toutes les autres combinaisons direct dépassent 650 $, jusqu'à 826 $. Écart très
  supérieur au seuil de 15 %.
- **Budapest (BUD) : 229 $**, contre 142 $ le 08/11/2026 (S8) — **+61 %**.
- **Athènes (ATH) : 237 $**, contre 140 $ le 08/11/2026 (S8) — **+69 %**.
- Prague et Vienne restent dans la fourchette déjà observée (301-579 $ et 301-567 $
  respectivement) — pas d'anomalie.

**Explication la plus probable, à confirmer par Jacques avant toute décision commerciale** : la
fenêtre testée (27-30/12) est la semaine du Nouvel An civil — pic de demande sur les vols au
départ d'Israël (vacances scolaires + Sylvestre), structurellement différente des semaines
S1-S8 d'octobre-novembre testées lors des runs précédents. Ce n'est probablement pas une anomalie
de données mais un effet saisonnier. TBS reste l'exception la plus marquée : une seule option
sous les 650 $ contre 9 options trouvées au total, ce qui suggère une offre directe TLV-TBS déjà
tendue sur cette période (cf. note du run du 25/08/2026 sur la restriction structurelle de cette
ligne). Ceci est un **signalement, pas un blocage** (conformément à la décision du 26/08/2026) :
aucun fichier publié (`site/`) n'est touché par ce run.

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
| 2026-12-21 03:36 | PRG, VIE, FCO, PFO, ATH, BUD, TBS (7/7, vol seul — trigger "Suivi prix vols couponkasher") — dimanche 27/12 → mercredi 30/12, 3 nuits | **Gap** : PFO aucun direct dimanche/mercredi, repli lundi 28/12 → jeudi 31/12 (136$, vendable, pas de contrainte vendredi/samedi violée). **Anomalies signalées (> 15 %, saison Nouvel An probable, à confirmer par Jacques)** : TBS 533$ (+154 % vs 210-212$ fin oct./déb. nov.), BUD 229$ (+61 % vs 142$ le 08/11), ATH 237$ (+69 % vs 140$ le 08/11). PRG (335$) et VIE (326$) dans la fourchette déjà observée. Hypothèse : pic de demande vacances scolaires + Sylvestre, pas une erreur de données — à confirmer sur les prochains runs. Aucune écriture dans `site/`. | OK |
| 2026-09-15 03:32 | PRG, VIE, AMS, PFO (WellClub + Brown Hills), ATH, BUD, TBS, LON, MNE (10 dest. Groupe A — Venise bloquée cacherout contestée). S1-S8 complet (run manuel, 3 semaines sans run) | **Haggim 5787** : S1 (retour 23/09 = RH j2) et S3/S4 partiellement bloquées — CORRECTION calendrier Israël : S3 (retour 07/10 = Hol HaMoed) et S4 (retour 14/10 = post-Shimini Atzeret) VALIDES pour clientèle israélienne. S2 (retour 30/09 = Erev YK) : à valider par Jacques. **Gaps vol** : TBS aucun direct S1-S4 (premier direct S5 18/10) ; AMS pas de direct dimanche S3, S4, S6, S7 ; MNE uniquement S3 + S5. **Gap hôtel** : Brown Hills Paphos pas de dispo S5, disponible S6 (761,48$ total). **Écarts > 15 %** : Prague (meilleur 2690₪ vs publié 3260₪, -17%), Vienne (meilleur 1930₪ vs publié 2520₪, -23%), Amsterdam (meilleur 2610₪ vs publié 1900₪, +37%) — les 3 nécessitent arbitrage Jacques avant publication. **Trigger** : trig_01AC9Z8TrgTpLToieNmSJ6G4 sans connecteurs (blocage API connu) — run manuel via session interactive avec Kiwi.com + Booking.com. Action requise : recréer la routine depuis claude.ai/routines avec les 2 connecteurs. | OK (manuel) |
| 2026-08-25 03:33 | PRG, VIE, FCO, PFO, ATH, BUD, TBS (7/7) | Baisse de prix marquée et généralisée sur les 7 destinations vs le run du 2026-08-20 (de -27% pour TBS à -75% pour PRG). Explication la plus probable : date de départ testée plus éloignée (30/08 contre 23/08 lors du run précédent, soit 5 jours d'avance au lieu de 3) → sortie des tarifs de dernière minute les plus chers et ouverture de classes tarifaires moins chères, avec beaucoup plus d'options directes disponibles (PRG : 15 options directes ce run contre 1 seule le run précédent ; VIE : 15 contre 8). Ceci résout les deux anomalies notées le run précédent (PRG à 1723$ sur une seule option, VIE à 1284$) — elles semblent avoir été un effet de dernière minute plutôt qu'un problème de données. TBS reste l'exception avec seulement 4 options directes trouvées (contre 15 pour les autres destinations) et le prix le plus élevé du groupe (587$) — cohérent avec une offre directe TLV-TBS structurellement plus restreinte (Israir + El Al uniquement), pas une anomalie de données. À confirmer sur les prochains runs quotidiens pour distinguer volatilité de dernière minute vs tendance de fond. | OK |
| 2026-08-20 03:33 | PRG, VIE, FCO, PFO, ATH, BUD, TBS (7/7, run initial) | PRG : une seule option directe (Smartwings aller / El Al retour) à 1723$, ~3x le prix des autres destinations du groupe (cluster ATH/FCO/BUD/PFO entre 364$ et 566$) — à surveiller les prochains jours pour confirmer si c'est structurel (peu de compagnies low-cost sur TLV-PRG direct) ou une anomalie ponctuelle. VIE également élevé (1284$, 8 options) mais cohérent avec l'absence de low-cost direct sur cette route — pas d'anomalie de données identifiée. Pas d'historique antérieur disponible pour comparaison (premier run avec données réelles). | OK |
