# Relevé armoires — centrale de cogénération gaz

Inventaire reconstitué à partir de quatre photos de site (17.09.2026). **Document de travail : les
calibres et références sont lus sur étiquettes, les repères douteux portent la mention « à confirmer ».
Ce n'est pas un schéma unifilaire contractuel.**

Repérage terrain identifiant l'installation : `GE1 / GE2`, `PPE huile neuve / usée`, `PPE glycol`,
`compteur prod / compteur récup`, `V3V aéro HT`, `débitmètre récup` → deux groupes gaz avec
récupération de chaleur.

Version consultable (synoptique + inventaire filtrable) : `index.html` de ce dossier.

## Synoptique — chaîne de distribution

```
Réseau 400 V tri + N
  └─ IG01  inter-sectionneur général (armoire C)
       └─ JEU DE BARRES CUIVRE  (4 barres, capot PMMA)
            ├─ Groupes gaz GE1 / GE2 ....... D30 · D30A (C60N C50) · DM31 · DM32 (GV2ME14)
            ├─ Motorisations hydrauliques ... DM001 · DM01→DM04 · KM001 · KM01→KM04
            ├─ Éclairage & prises ........... D01→D26 · D40 / D41 (Vigi) · PC01 · 4× LC1D09
            ├─ Comptage & régulation ........ D71→D76 (coffret EP) · CPI01 Vigilohm
            └─ Transformation (armoire B) ... TR02 · transfo 400/600 VA · AL01 24 V DC 10 A
                 └─ RAIL 24 V DC  (IG02 · D51→D66)
                      ├─ Relayage KA ........ 18 relais Omron MY4 + T1 / T2 (tempos)
                      │    └─ Contacteurs KM · électrovannes gaz · V3V · volets désenfumage
                      └─ Automatisme (armoire A)
                           ├─ Interfaces ABE7  T01 → T05
                           ├─ Bus WAGO  coupleur 750-352 + 14 modules E/S + fin de bus
                           └─ Télégestion  eWON Flexy (arm. A) · eWON 2001 (arm. B)
```

## Inventaire (127 appareils repérés)

### Armoire C — TGBT & puissance — 62 appareils

Arrivée générale, jeu de barres, départs moteurs et éclairages (photos 3 et 4 : même armoire, parties haute et basse).

**Arrivée & répartition**

| Repère | Référence | Fonction | Qté | Circuit |
|---|---|---|---:|---|
| IG01 | Inter-sectionneur général | Coupure générale de l’armoire, en amont du jeu de barres | 1 | 400 V puissance |
| — | Jeu de barres cuivre 4 barres | Répartition sous capot transparent, repérage par cosses colorées | 1 | 400 V puissance |

**Désenfumage & groupes gaz**

| Repère | Référence | Fonction | Qté | Circuit |
|---|---|---|---:|---|
| D001 | Merlin Gerin C60L MA 4,3 A | Désenfumage — protection moteur (magnéto uniquement) | 1 | 400 V puissance |
| D30 | Merlin Gerin C60N C50 tétra | Module de commande GE1 | 1 | 400 V puissance |
| D30A | Merlin Gerin C60N C50 tétra | Module de commande GE2 | 1 | 400 V puissance |
| DM31 | Telemecanique GV2ME14 (6-10 A) | Compresseur gaz GE1 — disjoncteur-moteur | 1 | 400 V puissance |
| DM32 | Telemecanique GV2ME14 (6-10 A) | Compresseur gaz GE2 — disjoncteur-moteur | 1 | 400 V puissance |
| D321 / D322 | Merlin Gerin C60N C2-C4 | Départs compresseurs GE1 / GE2 _(à confirmer)_ | 2 | 230 V |
| D32A | Merlin Gerin C60N C2-C4 | Électrovannes compresseurs GE1 / GE2 _(à confirmer)_ | 2 | 230 V |

**Éclairages (télécommande BAES 24 V)**

| Repère | Référence | Fonction | Qté | Circuit |
|---|---|---|---:|---|
| D01 | Merlin Gerin C60N C2 | Éclairage local groupes | 1 | 230 V |
| D10 | Merlin Gerin C60N C16 + Vigi | Éclairage local HT/BT — différentiel 300 mA | 1 | 230 V |
| D11 → D14 | Merlin Gerin C60N C4-C10 | Éclairage sécurité, extérieur, hydraulique | 4 | 230 V |
| D18 | Merlin Gerin C60N C10 | Départ éclairage complémentaire | 1 | 230 V |
| LC1D09 ×4 | Telemecanique LC1D09 24 V | Contacteurs de télécommande éclairage / BAES | 4 | 24 V DC |

**Prises, ventilation, isolement**

| Repère | Référence | Fonction | Qté | Circuit |
|---|---|---|---:|---|
| D15 | Merlin Gerin C60N C20 | PC local hydraulique | 1 | 230 V |
| D40 | Merlin Gerin C60N + Vigi C60 | Ventilateur arrière (ventillo AR) | 1 | 230 V |
| D41 | Merlin Gerin C60N + Vigi C60 | Éclairage arrière (ECL AR) | 1 | 230 V |
| PC01 | Prise 2P+T 16 A | Prise de service en façade d’armoire | 1 | 230 V |
| D50 / D60 / D70 | Merlin Gerin C60N C20-C30 | Départs sous-tableaux | 3 | 230 V |
| CPI01 | Merlin Gerin Vigilohm | Contrôleur permanent d’isolement (report défaut) | 1 | Terre / mesure |

**Départs techniques**

| Repère | Référence | Fonction | Qté | Circuit |
|---|---|---|---:|---|
| D16 / D17 | Merlin Gerin C60N C16-C18 | PC local HT/BT, convecteurs | 2 | 230 V |
| D20 / D21 | Merlin Gerin C60N C6-C16 (+ Vigi) | Chargeur batterie, EV gaz / poste gaz | 2 | 230 V |
| D22 / D23 | Merlin Gerin C60N C16 (+ Vigi) | Coffret ITI, chauffe-eau | 2 | 230 V |
| D24 → D26 | Merlin Gerin C60N C10 | AR auxiliaire, détecteur de fuite | 3 | 230 V |
| KM32 / KM32A | Telemecanique LC1D18 | Contacteurs de départ (asservissement) | 2 | 400 V puissance |

**Motorisations hydrauliques**

| Repère | Référence | Fonction | Qté | Circuit |
|---|---|---|---:|---|
| DM001 | Telemecanique GV2ME10 (4-6,3 A) | Désenfumage — moteur volet / extracteur | 1 | 400 V puissance |
| DM01 | Telemecanique GV2ME10 (4-6,3 A) | Pompe glycol (PPE glycol) | 1 | 400 V puissance |
| DM02 | Telemecanique GV2ME10 (4-6,3 A) | Pompe huile usée | 1 | 400 V puissance |
| DM03 | Telemecanique GV2ME10 (4-6,3 A) | Pompe huile neuve | 1 | 400 V puissance |
| DM04 | Telemecanique GV2ME20 (13-18 A) | Caisson d’air neuf | 1 | 400 V puissance |
| KM001 → KM03 | Telemecanique LC1D09 24 V | Contacteurs désenfumage, glycol, huiles | 4 | 400 V puissance |
| KM04 | Telemecanique LC1D18 24 V | Contacteur caisson d’air neuf | 1 | 400 V puissance |
| DE1E | IMO 84C1N04A C4 | Départ non étiqueté — fonction à confirmer _(à confirmer)_ | 1 | 230 V |
| — | Schneider DT40 C2 | Départ auxiliaire ph+N _(à confirmer)_ | 1 | 230 V |

**Comptage, régulation, sûreté**

| Repère | Référence | Fonction | Qté | Circuit |
|---|---|---|---:|---|
| D71 | Merlin Gerin Multi9 3 A ph+N | Coffret EP (éclairage public / extérieur) | 1 | 230 V |
| D72 / D73 | Merlin Gerin Multi9 1-2 A ph+N | Compteur production, compteur récupération | 2 | 230 V |
| D74 / D75 | Merlin Gerin Multi9 1-2 A ph+N | Régulation V3V, débitmètre récupération | 2 | 230 V |
| D76 | Merlin Gerin Multi9 2 A ph+N | V3V aéro HT | 1 | 230 V |
| — | Schneider iC60N C4 / C2 | Alarme intrusion, contrôle d’accès (étiquetage manuscrit) | 2 | 230 V |
| — | Borniers de raccordement | Deux rangées de borniers terrain en pied d’armoire | 1 | Terre / mesure |


### Armoire B — Distribution 24 V & relayage — 37 appareils

Transformation, protections de commande, relais Omron, télémaintenance eWON 2001.

**Transformation & alimentation**

| Repère | Référence | Fonction | Qté | Circuit |
|---|---|---|---:|---|
| TR02 | Transformateur de commande Legrand | 230 V → 24 V, protégé par capot à bornes | 1 | 230 V |
| — | Legrand 44236 — 400/600 VA | 230-400 V → 24/48 V, sans repère visible _(à confirmer)_ | 1 | 230 V |
| AL01 | Legrand 466 24 | Alimentation à découpage 100-240 V AC → 24 V DC 10 A | 1 | 24 V DC |

**Protections « V3V HT BT »**

| Repère | Référence | Fonction | Qté | Circuit |
|---|---|---|---:|---|
| D51 → D55 | Merlin Gerin DT40 C6-C18 ph+N | Départs V3V et auxiliaires basse puissance | 5 | 230 V |
| ST1 | Inter / parafoudre (réf. partielle) | Appareil de tête de rangée — à identifier _(à confirmer)_ | 1 | 230 V |
| D61 → D66 | Merlin Gerin C60N C2-C10 | Départs « boost EP » ×2 et commandes | 6 | 230 V |

**Relayage 24 V DC**

| Repère | Référence | Fonction | Qté | Circuit |
|---|---|---|---:|---|
| IG02 | Legrand 048 80 — 100 A | Inter + répartiteur de rangée (Icc 20 kA) | 1 | 24 V DC |
| KA01A / KA01B | Omron MY4 24 V DC + embase | Relais de commande doublés | 2 | 24 V DC |
| KA02A / KA03A | Omron MY4 24 V DC + embase | Relais de commande | 2 | 24 V DC |
| KA04A / KA04B | Omron MY4 24 V DC + embase | Relais de commande doublés | 2 | 24 V DC |
| KA05A → KA07A | Omron MY4 24 V DC + embase | Relais de commande | 3 | 24 V DC |
| KA08 → KA10 | Omron MY4 24 V DC + embase | Relais de commande | 3 | 24 V DC |
| KA20 → KA23A | Omron MY4 24 V DC + embase | Relais rangée basse | 4 | 24 V DC |
| KA24 | Relais 24 V DC (sans voyant) | Relais rangée basse — type à confirmer _(à confirmer)_ | 1 | 24 V DC |
| KA07B | Omron MY4 24 V DC + embase | Relais déporté en extrémité de rail | 1 | 24 V DC |
| T1 / T2 | Temporisateurs 24 V DC (RCL) | Temporisations de séquence, molettes de réglage | 2 | 24 V DC |

**Télégestion**

| Repère | Référence | Fonction | Qté | Circuit |
|---|---|---|---:|---|
| — | eWON 2001 | Passerelle de télémaintenance — Ethernet + liaison série RS232 | 1 | Automatisme |


### Armoire A — Automatisme & télégestion — 28 appareils

Bus WAGO, interfaces ABE7 T01 → T05, passerelle eWON Flexy.

**Niveau 1 — télégestion**

| Repère | Référence | Fonction | Qté | Circuit |
|---|---|---|---:|---|
| — | eWON Flexy | Routeur / passerelle VPN de télégestion, 2 liaisons Ethernet actives | 1 | Automatisme |
| — | Module non identifié (étiquette de côté) | Alimentation ou switch — référence à relever _(à confirmer)_ | 1 | Automatisme |
| — | Bornier de terre Socomec + rail nu | Mise à la terre des platines, rail de réserve | 1 | Terre / mesure |

**Niveau 2 — interfaces API**

| Repère | Référence | Fonction | Qté | Circuit |
|---|---|---|---:|---|
| T05 | Telemecanique ABE7 | Embase de raccordement pré-câblée, repères 200-215 / 300-315 | 1 | Automatisme |
| T01 | Module interface ABE7 16 voies | Interface à relais/LED, nappe vers automate | 1 | Automatisme |

**Niveau 3 — bus WAGO**

| Repère | Référence | Fonction | Qté | Circuit |
|---|---|---|---:|---|
| — | WAGO 750-352 | Coupleur de bus de terrain Ethernet (étiquette « bus wago ») | 1 | Automatisme |
| — | Modules E/S WAGO 750-xxx | Entrées/sorties TOR, voyants verts actifs — quantité estimée _(à confirmer)_ | 14 | Automatisme |
| — | Module de fin de bus | Terminaison de l’îlot WAGO | 1 | Automatisme |
| BN04 / BP03 | Repères manuscrits | Marquage au feutre sur traverse — signification à confirmer _(à confirmer)_ | 2 | Automatisme |
| — | Sectionneurs porte-fusibles + borniers | Sectionnement des boucles de mesure en sortie de bus | 1 | 24 V DC |

**Niveau 4 — interfaces API**

| Repère | Référence | Fonction | Qté | Circuit |
|---|---|---|---:|---|
| T02 / T03 / T04 | Modules interface ABE7 | Interfaces d’E/S déportées, nappes + borniers terrain | 3 | Automatisme |
| — | Borniers de raccordement | Rangée terrain en pied d’armoire | 1 | Terre / mesure |

## Points à vérifier sur site

- **Armoire A** — Le module noir à droite de l'eWON Flexy n'est pas identifiable (étiquette de côté) — probablement une alimentation ou un switch. Relever la référence et son départ d'alimentation.
- **Armoire A** — Le nombre exact de modules d'E/S WAGO est estimé à `14` + fin de bus : les repères de bornes sont illisibles. Un relevé de la configuration du coupleur `750-352` donnerait l'image process exacte.
- **Armoire A** — Repères manuscrits `BN04` et `BP03` au-dessus du rail WAGO : signification à confirmer (n° de boîte/bâtiment ?). Ils ne correspondent à aucune étiquette imprimée.
- **Armoire B** — Le disjoncteur entre `D55` et `D61`, lu `ST1`, porte une référence différente du reste de la rangée — vérifier s'il s'agit d'un parafoudre ou d'un inter général de rangée.
- **Armoire B** — Le second transformateur (Legrand 44236, 400/600 VA, 230-400 V → 24/48 V) n'a pas de repère visible : à étiqueter (`TR01` ?) pour cohérence avec `TR02`.
- **Armoire B** — Relais `KA07B` isolé à droite du rail bas, et `KA24` sans voyant : contrôler le doublement A/B des relais `KA01`, `KA04` et `KA07`.
- **Armoire C** — Les quatre départs électrovannes compresseurs lus `D321` / `D322` / `D32A` se recoupent avec les repères des contacteurs de la rangée éclairage — numérotation à trancher au schéma.
- **Armoire C** — `DE1E` (IMO 84C1N04A C4) et le `DT40 C2` voisin ne portent pas d'étiquette de fonction, contrairement au reste de l'armoire.
- **Global** — Deux repères manuscrits au feutre sur les traverses (`D73 coffret EP`, `D74 centrale DI`, `+ contrôle d'accès`) ne figurent pas sur les porte-étiquettes : à reprendre en étiquetage définitif.

---

Source : 4 photos d'armoires · relevé du 17.09.2026 · test de mise en forme.
