# 🔧 Guide de Montage — Build AM5 (Ryzen 9 9950X3D2 Dual Edition / RX 7900 XTX)

> Document de travail à suivre pas à pas le jour du montage.
> Compagnon de [Manual Benchmark.md](Manual%20Benchmark.md) (liste des composants et budget).
>
> **Durée réaliste :** 3 h à 4 h pour le montage physique (premier build, sans se presser) + 1 h pour Windows et les pilotes. **Ne fais pas ça un soir à 23 h.** Prévois une demi-journée.

---

## 🚦 Où tu en es — mis à jour le 5 septembre 2026

**Légende :** ✅ fait · 🔄 en cours ou partiel · ❓ à confirmer · ⏭️ sauté ou sans objet · ☐ à faire

| Phase | Statut | Note |
|:-|:-|:-|
| **0 — Préparation du boîtier** | ✅ | |
| **1 — CPU** | ✅ | Posé avant la mise en boîtier |
| **2 — SSD M.2** | ✅ | 4 To installé. Le 2 To n'est pas encore acheté |
| **3 — RAM** | ✅ | |
| **7 — Carte mère dans le boîtier** | ✅ | Fait **avant** la phase 6, d'où le décalage ci-dessous |
| **4 — Fixation AM5 du watercooling** | ✅ | Backplate conservée, crochets retirés, entretoises vissées. [Schéma](https://claude.ai/code/artifact/c5da78c5-ef89-48af-b1f0-8c8c9a785fc6) |
| **5 — Test POST hors boîtier** | ⏭️ | Sauté — plus possible, la carte est déjà en boîtier |
| **6 — Alimentation et pré-câblage** | ✅ | Alim vissée · 2× EPS 8 broches branchés · 24 broches branché |
| **8 — Radiateur, bloc CPU, câblage** | ✅ | Radiateur fixé · Bloc pompe posé · **Tout le câblage terminé** |
| **9 — GPU** | ✅ | ⚠️ Vérifier que les **3** connecteurs PCIe 8 broches sont branchés |
| **10 + 11 — Rangement et fermeture** | 🔄 | ⬅️ **Tu es ici.** Vérification → rangement → **premier boot boîtier ouvert** → fermeture |
| **Premier démarrage / BIOS / Windows** | ☐ | Clé USB Windows à préparer |

### ⚠️ Les points ouverts

1. ~~Câble 3 pins du panneau avant non identifié~~ → **Résolu :** c'était la bande ARGB 5 V du panneau avant (présente sur les modèles RS), branchée sur `JARGB_V2_1`. À confirmer visuellement au premier démarrage : si la façade s'allume, c'était bien ça.
2. **Le SSD 2 To n'est pas acheté.** Non bloquant : monte et installe Windows sur le 4 To, ajoute le second plus tard en 5 minutes.

### 🔌 Le câblage restant, tranche par tranche

Fais-le **bord par bord** plutôt que fonction par fonction : tu ne cherches pas, et tu ne repasses pas deux fois au même endroit.

#### Chaque fil, son port

| Le fil que tu tiens | Va sur | Où c'est sur la carte | Pourquoi celui-là |
|:-|:-|:-|:-|
| **Pompe** — sort du bloc CPU, 4 broches | `PUMP_SYS1` | Tranche haute, à droite des barrettes | Seul header en **mode PWM 100 % par défaut**, 3 A / 36 W. Rien à régler au BIOS. |
| **Ventilateurs du radiateur ×3** — chaînés entre eux, il n'en ressort **qu'un** câble 4 broches | `CPU_FAN1` | Tranche haute, à côté de `PUMP_SYS1` | 2 A / 24 W : assez pour les trois. Ils suivront la température CPU. |
| **ARGB des ventilateurs du radiateur** — chaînés aussi, **un seul** câble 3 fils en sort | `JARGB_V2_2` ou `_3` | Tranche basse, côté droit | `JARGB_V2_1` est déjà pris par la façade |
| ✅ **ARGB façade du boîtier** — 3 fils | `JARGB_V2_1` | Tranche basse, côté gauche | **Fait** |
| **Ventilateur arrière du boîtier** | `SYS_FAN1` | Tranche haute | Le plus proche |
| **Ventilateurs façade ×3** | `SYS_FAN2`, `SYS_FAN3`, `SYS_FAN4` | Tranche droite (2, 3) et tranche basse (4) | Côté façade du boîtier. **1 A / 12 W par header — un seul ventilateur par header.** |
| **USB 3.0 façade** — gros bloc 19 broches | `JUSB2` ou `JUSB3` | Tranche droite | Les deux sont équivalents |
| **USB-C façade** | `JUSBC1` | Tranche droite | Détrompé, ne rentre que dans un sens |
| **HD Audio** — 9+1 broches | `JAUD1` | Coin bas-gauche | |
| **Bouton power + Power LED** | `JFP1` | Coin bas-droit | Détail du brochage ci-dessous |
| — | `PCIE_PWR1` | Tranche basse | **Reste vide.** Appoint PCIe, inutile avec un seul GPU |
| — | `SYS_FAN5`, `SYS_FAN6` | | Restent libres |

#### Détail de `JFP1`

```
          Power LED      Power Switch
            ┌──┐            ┌──┐
      2 →   [+][-]  [ ][ ]  [×]   ← 10 (pas de pin)
      1 →   [+][-]  [ ][ ]  [ ]   ← 9 (Reserved)
            └──┘            └──┘
           HDD LED      Reset Switch
```

Sur le **FRAME 5000D il n'y a ni HDD LED ni bouton Reset** — la moitié basse gauche et droite restent vides. Seuls le **bouton power** et le **Power LED** sont utilisés.

> ⚠️ **`JRGB1` est juste à côté de `JARGB_V2_1`, sur la même tranche basse.** `JRGB1` est en **12 V** et grillerait définitivement les LED de ton AIO. Distinction : `JARGB_V2` a **4 emplacements dont le 3ᵉ est bouché** ; `JRGB1` a **4 broches pleines**. Si ça ne rentre pas naturellement, c'est le mauvais.

> ⚠️ **Ne mets jamais la pompe sur une courbe de ventilation.** Elle doit tourner à vitesse constante. Sur `PUMP_SYS1` c'est le comportement par défaut.

---

## 📋 Sommaire

1. [Avant de commencer](#1--avant-de-commencer)
2. [Outils et consommables à prévoir](#2--outils-et-consommables-à-prévoir)
3. [Inventaire des composants](#3--inventaire-des-composants)
4. [Décisions à prendre AVANT de visser](#4--décisions-à-prendre-avant-de-visser)
5. [Le montage — étape par étape](#5--le-montage--étape-par-étape)
6. [Premier démarrage et BIOS](#6--premier-démarrage-et-bios)
7. [Windows 11 et pilotes](#7--windows-11-et-pilotes)
8. [Tests de validation](#8--tests-de-validation)
9. [Pièges à éviter](#9--pièges-à-éviter)
10. [Dépannage : ça ne démarre pas](#10--dépannage--ça-ne-démarre-pas)
11. [Index de toutes les vidéos](#11--index-de-toutes-les-vidéos)
12. [Manuels et liens officiels](#12--manuels-et-liens-officiels)

---

## 1. 🎬 Avant de commencer

### Regarde une vidéo complète en entier, la veille

Ne commence pas à visser avant d'avoir vu **un** montage complet du début à la fin. Ça t'évite 90 % des erreurs.

| Vidéo | Pourquoi celle-là | Lien |
|:-|:-|:-|
| **[TUTO] Comment Monter son PC — Guide Ultime 2026** | Le plus complet en français | [YouTube](https://www.youtube.com/watch?v=S3ctgRlViXA) |
| **TUTO COMPLET : Montage PC, Installation Windows, Pilotes et BIOS** | Va jusqu'au bout : Windows + pilotes + BIOS | [YouTube](https://www.youtube.com/watch?v=7Vxp2zhDTUw) |
| **Monter son PC gamer en 2025 : notre GUIDE complet** | Bon complément, explications posées | [YouTube](https://www.youtube.com/watch?v=bldVeApdKgQ) |

### ⚠️ Le seul risque réel : l'électricité statique

Un composant tué par une décharge statique, ça ne se répare pas et ça ne se voit pas. Les règles :

- **Pas de moquette, pas de tapis.** Travaille sur une table en bois ou en verre, en chaussettes de coton ou pieds nus sur du carrelage/parquet.
- **Branche l'alimentation à la prise murale mais laisse son interrupteur sur O (OFF)** pendant le montage → le boîtier est relié à la terre, tu peux te décharger dessus. **Débranche-la complètement avant de brancher/débrancher un composant.**
- Touche une partie métallique nue du boîtier **toutes les 2-3 minutes**, surtout après t'être levé.
- Tiens les composants **par les bords**. Jamais les contacts dorés, jamais les puces.
- Laisse chaque composant dans son sachet antistatique jusqu'au moment de l'installer. **Ne pose jamais une carte mère sur son sachet antistatique** (l'extérieur du sachet est conducteur) → pose-la sur la **boîte en carton** de la carte mère.

### Organisation de l'espace

- **Grande table dégagée** (1,20 m minimum). Le boîtier FRAME 5000D est un mid-tower ATX, il prend de la place et tu vas le coucher.
- **Bonne lumière** + une lampe d'appoint ou frontale pour l'intérieur du boîtier.
- **Un récipient par lot de vis** (ou un plateau à compartiments). Les visseries du boîtier, de l'alim, du watercooling et des M.2 ne se mélangent pas.
- **Garde tous les cartons et manuels** jusqu'à ce que le PC tourne stable pendant une semaine (RMA, et les manuels servent).

---

## 2. 🧰 Outils et consommables à prévoir

### Indispensable

| Objet | Détail / pourquoi |
|:-|:-|
| **Tournevis cruciforme PH2, magnétique, long (≥ 100 mm de tige)** | C'est **l'outil** du montage. 90 % des vis du PC sont des PH2. Le magnétisme est indispensable pour les vis dans les recoins ; il ne présente aucun danger pour les composants. Une tige longue permet d'atteindre les vis de carte mère au fond du boîtier. |
| **Tournevis cruciforme PH1 ou PH0** | Pour les micro-vis M.2 et certaines vis de radiateur. Un kit de précision (type iFixit / Wera) fait le job. |
| **Ciseaux ou cutter** | Déballage + couper les serre-câbles. |
| **Pince coupante** | Pour couper proprement les serre-câbles (au ras, sinon ça coupe les doigts au prochain démontage). |
| **Clé USB 16 Go minimum** | Pour créer le média d'installation Windows 11. **Elle sera effacée.** |
| **Un 2e PC / un téléphone** | Pour créer la clé USB Windows et regarder les vidéos pendant le montage. |
| **Lampe d'appoint / frontale** | L'intérieur d'un boîtier est noir. |
| **Récipients pour les vis** | Bols, boîte à œufs, plateau magnétique. |

### Fortement recommandé

| Objet | Détail |
|:-|:-|
| **Bracelet antistatique** (~8 €) | Pince crocodile sur une partie métallique nue du boîtier. Élimine complètement le risque statique. |
| **Alcool isopropylique 99 %** + chiffon microfibre non pelucheux | Pour nettoyer l'IHS du CPU ou rattraper un débordement de pâte thermique. **Ne prends pas d'alcool ménager à 70 % avec additifs.** |
| **Serre-câbles + bandes velcro** | Le boîtier en fournit, mais on en manque toujours. Les velcros sont réutilisables, préfère-les. |
| **Câble Ethernet RJ45** | Pour la première mise à jour des pilotes. Le Wi-Fi de la carte mère ne marchera pas tant que tu n'as pas installé son pilote → sans Ethernet, tu peux te retrouver bloqué sans réseau juste après l'installation de Windows. **C'est le piège n°1.** (Solution alternative : mettre les pilotes chipset sur une 2e clé USB avant de commencer.) |
| **2 câbles DisplayPort 1.4** | Pour tes deux AOC 27G4X. **En HDMI tu seras limité à 144 Hz ; en DisplayPort tu as les 180 Hz.** Vérifie ce qui est fourni dans les cartons des écrans, sinon commande-les maintenant. |

### Optionnel mais utile

| Objet | Détail |
|:-|:-|
| **Pâte thermique de rechange** (Arctic MX-6, Thermal Grizzly Kryonaut) | Le Nautilus 360 RS arrive avec de la pâte **pré-appliquée** sur la plaque froide, donc tu n'en as pas besoin. Mais si tu la touches, l'étales par erreur, ou dois démonter le waterblock, tu es bloqué sans tube de rechange. ~10 € d'assurance. |
| **Support anti-affaissement GPU (GPU sag bracket)** | La RX 7900 XTX MERC 310 est une carte **triple slot très lourde**. Elle va pencher. Ce n'est pas dramatique à court terme mais un support à 10 € règle le problème définitivement. |
| **Multiprise avec interrupteur / onduleur** | Pratique pour couper l'alimentation d'un coup. |
| **Souffleur d'air / bombe à air sec** | Dépoussiérage ultérieur. Pas nécessaire au montage. |

### ❌ Ce dont tu n'as PAS besoin

- **Pas de tournevis Torx**, pas de clé à pipe, pas de pince à long bec (sauf pour récupérer une vis tombée).
- **Pas de perceuse, pas de force.** Si ça résiste, c'est que c'est mal aligné. **Aucune étape de ce montage ne demande de la force**, sauf deux : clipser la RAM et brancher le 24 broches.

---

## 3. 📦 Inventaire des composants

Déballe tout et vérifie **avant** de commencer. Coche au fur et à mesure.

| ✔ | Composant | Modèle | À vérifier dans le carton |
|:-:|:-|:-|:-|
| ✅ | **Boîtier** | Corsair FRAME 5000D RS White (ATX/E-ATX, verre trempé) | Sachet de visserie, entretoises, serre-câbles, ventilateurs RS pré-installés |
| ✅ | **CPU** | AMD Ryzen 9 **9950X3D2 Dual Edition** (AM5, 200 W) | Le CPU dans son clamshell plastique. **Ne le sors pas maintenant.** |
| ✅ | **Carte mère** | MSI MAG X870 TOMAHAWK WIFI (AM5, DDR5, ATX) | Antennes Wi-Fi, câbles SATA, manuel, vis M.2, socle antenne |
| ✅ | **RAM** | Corsair Vengeance DDR5-5200 96 Go (2×48 Go) | 2 barrettes, mêmes références |
| ✅ | **GPU** | XFX Speedster MERC 310 RX 7900 XTX 24 Go | Carte + éventuel support anti-affaissement fourni |
| ✅ | **Watercooling** | Corsair NAUTILUS 360 RS ARGB (AIO 360 mm) | Kit de fixation **AM5**, 3 ventilateurs, vis de radiateur (2 longueurs !), câbles ARGB/PWM |
| ✅ | **Alimentation** | Corsair RM1000e (2025) 1000 W, full modulaire | Sachet de câbles modulaires, cordon secteur, 4 vis |
| ✅ | **SSD 1 (système)** | WD Black SN850X 4 To M.2 (sans dissipateur) | — |
| 🛒 | **SSD 2 (données)** | WD Black SN850X 2 To **avec dissipateur** | ⚠️ **Pas encore acheté** — voir note ci-dessous |
| ✅ | **Écrans ×2** | AOC 27G4X 27" 1080p 180 Hz IPS | Pieds, câbles DP ou HDMI, alims |

### Notes importantes sur l'inventaire

- **Le SSD 2 To n'est pas encore acheté** (statut « À acheter » dans la liste). **Ce n'est pas bloquant** : monte le PC avec le 4 To seul, installe Windows dessus, et ajoute le 2 To plus tard. L'ajout d'un M.2 secondaire se fait en 5 minutes sur un PC déjà monté, il n'y a aucune raison d'attendre.
- **Ton CPU est bien un « 9950X3D2 Dual Edition »** — ce n'est pas une coquille dans la liste d'achat, c'est un vrai modèle AMD sorti en avril 2026, et c'est **le premier processeur avec de la 3D V-Cache sur ses DEUX CCD**. 16 cœurs Zen 5, **192 Mo de L3** (96 Mo par CCD), **208 Mo de cache total**. Deux conséquences concrètes pour ton montage :
  - **Son TDP est de 200 W**, contre 170 W pour un 9950X3D classique. Ton AIO 360 mm est le bon choix, mais **ça ne pardonne aucune erreur de montage** : un bloc mal serré ou les deux connecteurs EPS non branchés se verront immédiatement en températures et en throttling.
  - **Les deux CCD sont identiques** (cache symétrique), contrairement aux X3D précédents où seul un CCD avait le V-Cache. Tu n'auras donc **pas** les problèmes classiques de répartition des jeux sur le mauvais CCD.
- **La RAM est de la DDR5-5200**, pas de la 6400 comme indiqué ailleurs dans les notes du projet. C'est **normal et attendu** pour un kit 2×48 Go sur AM5 (les kits haute densité montent moins haut). Le profil EXPO affichera donc 5200 MT/s — ce n'est pas un défaut.
- **Le RM1000e est une alimentation ATX 3.1** : elle a un câble **12V-2x6 / 12VHPWR** dans le sachet. **Tu n'en auras pas besoin**, la RX 7900 XTX utilise des connecteurs PCIe 8 broches classiques. Mets-le de côté.

---

## 4. 🧠 Décisions à prendre AVANT de visser

Trois choix à faire maintenant, parce que revenir dessus après coup veut dire tout démonter.

### A. Où mettre le radiateur 360 mm ?

**Recommandation : radiateur en HAUT, en extraction (l'air chaud sort par le dessus).**

| | Radiateur en haut ⭐ | Radiateur en façade |
|:-|:-|:-|
| **Températures CPU** | Bonnes | Meilleures de 2-4 °C |
| **Températures GPU** | Meilleures | Moins bonnes (le GPU respire l'air déjà chauffé par le rad) |
| **Montage** | Plus simple, moins de câbles à faire passer | Plus pénible, il faut déplacer les ventilateurs de façade |
| **Bulles d'air / bruit de pompe** | Idéal (le radiateur est le point haut du circuit) | Correct **si les tuyaux sortent en bas** |

**Règle absolue quel que soit ton choix : la pompe (le bloc sur le CPU) ne doit JAMAIS être le point le plus haut du circuit.** L'air s'accumule dans le point haut ; s'il s'accumule dans la pompe, elle fait un bruit de gravier et s'use prématurément.

**Configuration cible retenue :**
- **Haut** : radiateur 360 + ses 3 ventilateurs → **extraction** (soufflent vers l'extérieur, à travers le radiateur)
- **Façade** : les ventilateurs RS fournis avec le boîtier → **aspiration** (soufflent vers l'intérieur)
- **Arrière** : 1 ventilateur RS → **extraction**

Ça donne un flux d'air avant → arrière/haut, et une légère surpression qui limite la poussière.

> **Le sens des ventilateurs** se lit sur la tranche du cadre : deux flèches gravées, une pour le sens de l'air, une pour le sens de rotation. À défaut : **l'air va toujours du côté de l'étiquette/moyeu vers le côté du cadre ouvert**.

### B. Quel slot M.2 pour quel SSD ?

- **SN850X 4 To (nu, sans dissipateur)** → le **slot M.2_1**, celui juste sous le CPU, relié directement au processeur (le plus rapide). C'est ton **disque système**. Utilise le **dissipateur M.2 Shield Frozr de la carte mère** dessus, et n'oublie pas de retirer le **film plastique de protection** sous le pad thermique.
- **SN850X 2 To (avec son propre dissipateur)** → un slot **plus bas** (M.2_2 ou M.2_3), et là tu **retires complètement le dissipateur de la carte mère** de ce slot. **Ne jamais empiler deux dissipateurs** : ça ne rentre pas, et forcer casse le SSD ou le slot.
- Ouvre le **manuel MSI** au chapitre M.2 : il indique quels slots partagent leurs lignes PCIe. Sur AM5, remplir certains slots peut réduire le nombre de lignes disponibles ailleurs. Avec seulement 2 SSD tu ne devrais rien perdre, mais autant vérifier.

### C. Quels slots RAM ?

**A2 et B2** — c'est-à-dire le **2ᵉ et le 4ᵉ slot en partant du CPU**. Ce sont ceux marqués `DIMMA2` et `DIMMB2` sur le PCB.

C'est **non négociable** : avec 2 barrettes sur une carte à 4 slots, tout autre placement dégrade les performances mémoire ou empêche carrément le démarrage. Les slots sont sérigraphiés directement sur la carte mère, et le manuel MSI a un schéma dédié.

---

## 5. 🔩 Le montage — étape par étape

> **Principe directeur : tout ce qui peut être fait hors du boîtier doit être fait hors du boîtier.** Travailler sur une carte mère posée sur sa boîte, à plat, bien éclairée, est infiniment plus confortable que la même opération à bout de bras dans un boîtier.

### 🎥 Vidéos spécifiques à TON boîtier

Le FRAME 5000D est un boîtier modulaire (rails InfiniRail, panneaux démontables) — regarde une de ces vidéos, ça t'évitera de chercher où les choses se démontent :

| Vidéo | Note | Lien |
|:-|:-|:-|
| **Corsair Frame 5000D RS PC build ft. 9950X3D** | ⭐ **Le plus proche de ton build** : même boîtier RS, même CPU | [YouTube](https://www.youtube.com/watch?v=LaIegaJ9F3w) |
| **Corsair Frame 5000D Build — Step by Step Guide** | Guide pas-à-pas pensé pour un premier montage | [YouTube](https://www.youtube.com/watch?v=2LXEWPI_mWc) |
| **Corsair Frame 5000D Build guide — RS ARGB and non-RGB build tips** | Astuces de montage spécifiques à la version RS | [YouTube](https://www.youtube.com/watch?v=hHEmJG2ZPgg) |

---

### PHASE 0 — Préparation du boîtier (15 min) — ✅ FAIT

**Objectif : un boîtier vide, ouvert, prêt à recevoir les composants.**

✅ Couche le boîtier sur le flanc ou laisse-le debout, au choix.
✅ **Retire le panneau en verre trempé** et **pose-le à plat par terre, contre un mur, hors de la zone de passage.** C'est la pièce la plus chère à remplacer et la plus facile à casser.
✅ Retire le **panneau latéral arrière** (côté gestion des câbles).
✅ Retire le **panneau supérieur** et le **panneau avant** si tu dois y monter des ventilateurs.
✅ Sors le **sachet de visserie**, trie les vis par type dans tes récipients. Le manuel du boîtier a une planche qui identifie chaque type de vis — garde-la ouverte.
✅ **Vérifie les entretoises (standoffs)** : les petits piliers hexagonaux vissés sur le plateau de la carte mère. Il en faut **exactement 9** pour une carte ATX, aux positions marquées `ATX`. **Une entretoise en trop, sous une zone sans trou de vis, court-circuite la carte mère au démarrage.** Corsair les pré-installe généralement au bon endroit, mais compte-les.

---

### PHASE 1 — Le CPU (10 min) 🫀 — ✅ FAIT

**L'étape la plus délicate du montage. Prends ton temps, tu ne la feras qu'une fois.**

✅ Pose la carte mère **sur sa boîte en carton**, à plat, socket vers toi.
✅ Ouvre le socket AM5 : appuie sur le **levier métallique** sur le côté, pousse-le **légèrement vers l'extérieur** pour le libérer du crochet, puis relève-le complètement. Le cadre de rétention se soulève, et **le capot plastique noir de protection peut sauter tout seul — c'est normal, laisse-le partir.**

> ⚠️ **Ne touche JAMAIS les pins dorés du socket.** Sur AM5 (LGA), les broches sont **sur la carte mère**, pas sur le CPU. Elles sont microscopiques et une seule pin tordue = carte mère morte, non garantie.

✅ Sors le CPU de son clamshell **en le tenant par les bords**, entre le pouce et l'index.
✅ **Repère le triangle doré** gravé dans un coin du CPU, et le **triangle correspondant** sur un coin du socket. Ils doivent coïncider.
✅ **Pose** le CPU dans le socket — **verticalement, sans le faire glisser, sans le pencher.** Il doit tomber tout seul dans le berceau et **ne plus bouger latéralement.** Si tu peux le faire pivoter ou glisser, il est mal placé : soulève-le et recommence.
✅ Rabats le cadre de rétention, puis **abaisse le levier**. **Il va y avoir de la résistance et un bruit de craquement** — c'est normal et attendu sur AM5, c'est le mécanisme qui plaque le CPU sur les contacts. Va jusqu'au bout et reclipse le levier sous son crochet.

**Pâte thermique :** le Corsair Nautilus 360 RS arrive avec la **pâte pré-appliquée** sur la plaque froide, protégée par un film ou un capuchon plastique. **Tu n'as rien à appliquer.** Retire simplement la protection au moment de poser le bloc, et **ne touche pas la pâte avec les doigts.**

Si tu dois quand même en appliquer (pâte abîmée, remontage) :

| Vidéo | Sujet | Lien |
|:-|:-|:-|
| **AMD AM5 — How to Apply Thermal Paste (Ryzen 9)** | Spécifique à l'IHS octogonal AM5 : où mettre la pâte et où elle ne doit PAS déborder | [YouTube](https://www.youtube.com/watch?v=xoF5ar9w-ow) |
| **How to Apply Thermal Paste to a CPU** | Les différentes méthodes comparées | [YouTube](https://www.youtube.com/watch?v=NXIrV70AxJk) |

> **Méthode qui marche sur AM5 :** un pois de la taille d'un petit pois au centre, ou 5 petits points. La pression du bloc étale. **Ne pas trop en mettre** : l'IHS AM5 a des découpes sur les côtés où la pâte déborde et coule sur le PCB.

---

### PHASE 2 — Les SSD M.2 (10 min) 💾 — ✅ FAIT

**Toujours hors boîtier, carte mère sur sa boîte.**

✅ **Slot M.2_1** (celui du haut, juste sous le socket CPU) : dévisse et retire la plaque dissipateur **M.2 Shield Frozr**.
✅ **Retire le film plastique de protection** sur le pad thermique bleu/blanc sous cette plaque. **Beaucoup de gens l'oublient et perdent tout l'effet du dissipateur.**
✅ Insère le **SN850X 4 To** dans le slot : à **~30° d'inclinaison**, enfoncé fermement jusqu'à ce que les contacts dorés disparaissent.
✅ Rabats-le à plat et fixe-le. **MSI utilise des clips EZ M.2 sans vis** sur cette carte : un simple loquet à tourner. Si ta carte a une vis, elle est **minuscule** → tournevis PH1, **serrage très léger**, juste jusqu'au contact.
✅ Revisse la plaque dissipateur par-dessus.
⏭️ **Si tu as déjà le 2 To** : même opération dans M.2_2 ou M.2_3, mais **retire complètement le dissipateur de la carte mère** de ce slot (le SSD a le sien).

| Vidéo | Lien |
|:-|:-|
| **How to Install an M.2 SSD — Step-by-Step Beginner Tutorial** | [YouTube](https://www.youtube.com/watch?v=Mf8tQcqJGGc) |
| **How to Install an M.2 SSD — Beginner's Guide for Any Motherboard** | [YouTube](https://www.youtube.com/watch?v=b59mLR9RHtc) |

---

### PHASE 3 — La RAM (5 min) 🧠 — ✅ FAIT

✅ Ouvre les clips **des slots A2 et B2** (2ᵉ et 4ᵉ en partant du CPU). Sur MSI, souvent **seul le clip du bas s'ouvre**, celui du haut est fixe — c'est normal.
✅ **Repère l'encoche** sur le bas de la barrette : elle est **décentrée**. Aligne-la avec l'ergot du slot. **Une barrette DDR5 ne rentre que dans un sens.**
✅ Pose la barrette bien à plat dans le slot, puis **appuie fermement sur les deux extrémités en même temps**, avec les deux pouces.

> ⚠️ **Il faut vraiment appuyer fort.** Bien plus que ce que ton instinct te dit. La barrette est correctement installée quand **le clip se referme tout seul avec un CLAC audible** et que **la barrette est parfaitement horizontale** (regarde-la de profil : les deux côtés doivent être à la même hauteur).
>
> **De la RAM mal enfoncée est la cause n°1 des « mon PC neuf ne démarre pas ».**

✅ Vérifie de profil que les deux barrettes sont au même niveau.

---

### PHASE 4 — Fixation AM5 du watercooling (10 min) 💧 — ✅ FAIT

**Fais cette étape maintenant, hors boîtier — c'est bien plus simple.** Tu montes seulement la **fixation**, pas encore le bloc.

✅ Sur AM5, la carte mère a **déjà une backplate métallique au dos**. **Tu la gardes.** Ne la retire surtout pas.
✅ **Retire les deux crochets plastiques noirs** (les brackets de rétention AMD par défaut) de chaque côté du socket : 2 vis chacun. **Garde-les dans un sachet étiqueté**, ils servent si tu revends la carte ou si tu remets un ventirad AMD.
✅ Visse les **entretoises (standoffs) AM5 fournies par Corsair** dans les trous de la backplate que tu viens de dégager. **À la main d'abord**, puis léger serrage.
✅ Vérifie dans le manuel Corsair que tu utilises bien la visserie **AM5** et pas l'Intel LGA1700 — les sachets se ressemblent.

| Vidéo | Note | Lien |
|:-|:-|:-|
| **How To install Corsair NAUTILUS 360 RS ARGB — Intel and AMD** | ⭐ Exactement ton modèle, partie AMD | [YouTube](https://www.youtube.com/watch?v=qZoBX8zSYeQ) |
| **Unboxing & Installation du Corsair Nautilus 360 RS** 🇫🇷 | En français | [YouTube](https://www.youtube.com/watch?v=5COwkfU8Ork) |
| **Corsair Nautilus 360 RS ARGB — setup and wiring guide** | ⭐ **Le câblage**, la partie qui pose vraiment problème | [YouTube](https://www.youtube.com/watch?v=EbRrLEYi7cQ) |

---

### PHASE 5 (optionnelle mais TRÈS recommandée) — Test POST hors boîtier (20 min) ⚡ — ⏭️ SAUTÉE

**Pourquoi :** si un composant est mort ou mal monté, tu le découvres **maintenant**, sur une table, en 5 minutes — et pas dans 2 h après avoir tout câblé et rangé les câbles.

⏭️ Carte mère toujours sur sa boîte. CPU, RAM et SSD installés.
⏭️ Branche l'alimentation (hors boîtier, posée à côté) : **24 broches ATX** + **8 broches EPS CPU**.
⏭️ Branche le **GPU** dans le slot PCIe x16 du haut + ses câbles PCIe.
⏭️ Branche **un écran sur le GPU** (DisplayPort).
⏭️ Branche **un ventilateur de l'AIO** sur `CPU_FAN1` uniquement pour que la carte ne bloque pas sur une erreur de ventilateur. **Le CPU n'a pas de refroidissement** → tu ne restes allumé que 30 secondes, le temps de voir le BIOS. Un Ryzen se met en throttle et se coupe tout seul avant d'être endommagé, mais ne joue pas avec.
⏭️ **Allume :** mets l'interrupteur de l'alim sur I, puis **touche brièvement ensemble les deux pins `PWR_SW` du connecteur front panel** avec un tournevis (le manuel MSI donne leur position exacte).
⏭️ **Tu dois voir l'écran du BIOS MSI.** Si oui : coupe tout, débranche, et passe à la suite en confiance.

> **Sur le premier démarrage avec 96 Go de DDR5, l'écran peut rester noir 1 à 5 minutes** pendant l'entraînement mémoire (memory training). **Ne coupe pas, ne panique pas, attends au moins 5 minutes** avant de conclure à un problème.

---

### PHASE 6 — Alimentation et pré-câblage du boîtier (30 min) 🔌 — 🔄 PARTIEL

**Fais-le AVANT de monter la carte mère** : passer les câbles dans un boîtier vide est dix fois plus rapide.

❓ Installe le **RM1000e** dans le compartiment bas, **ventilateur vers le BAS** (le boîtier a une grille et un filtre en dessous) — l'alim aspire de l'air frais extérieur.
❓ 4 vis à l'arrière. **Ne serre pas à fond tout de suite**, laisse du jeu pour l'aligner.
✅ **Câbles à brancher côté alim** (elle est full modulaire, tu ne branches que le nécessaire) :

| Câble | Où | Note |
|:-|:-|:-|
| **24 broches ATX** | Carte mère, bord droit | Le plus gros et le plus rigide |
| **8 broches EPS (CPU)** | Coin **haut-gauche** de la carte mère | ⚠️ **La X870 Tomahawk a DEUX connecteurs EPS. Branche les deux** pour un 9950X3D. |
| **3 × PCIe 8 broches (6+2)** | GPU | ⚠️ La MERC 310 a **TROIS** connecteurs 8 broches. Étale-les sur le maximum de câbles distincts. Ne laisse aucun connecteur vide. |
| **SATA power** | Si le hub de ventilateurs / contrôleur ARGB du boîtier ou du kit AIO en a besoin | Vérifie les manuels Corsair |
| **12V-2x6 / 12VHPWR** | ❌ **Inutilisé** | Range-le dans le carton |

❓ **Fais passer chaque câble par le dos du boîtier** (côté gestion des câbles), en les faisant ressortir par le passe-fil le plus proche de sa destination :
   - 24 broches → passe-fil du milieu, à droite
   - EPS 8 broches ×2 → passe-fil **en haut à gauche** (le plus pénible, fais-le **en premier**, avant que la carte mère soit là)
   - PCIe → passe-fils du bas/milieu

| Vidéo | Note | Lien |
|:-|:-|:-|
| **Corsair RM1000e PSU — unboxing and setup guide** | ⭐ Exactement ton alimentation | [YouTube](https://www.youtube.com/watch?v=FUnfuF6nSVw) |
| **How To Install a CORSAIR Fully Modular Power Supply** | Guide officiel Corsair, principe des alims modulaires | [YouTube](https://www.youtube.com/watch?v=Pa2eyoIfxYc) |

---

### PHASE 7 — Carte mère dans le boîtier (15 min) 🏠 — ✅ FAIT

✅ **Clipse le cache I/O (I/O shield)** dans l'ouverture arrière du boîtier — **SAUF si ta X870 Tomahawk a un I/O shield pré-intégré**, ce qui est le cas de la plupart des cartes MSI de cette gamme. Regarde ta carte : si le cache est déjà solidaire du bloc de connectique arrière, **saute cette étape**.
   *(Si c'est un cache séparé : il se clipse de l'intérieur vers l'extérieur, il faut appuyer fort aux 4 coins, et il DOIT être posé avant la carte mère. L'oublier = tout redémonter.)*
✅ Descends la carte mère dans le boîtier **en biais**, connectique arrière en premier, puis pose-la sur les entretoises.
✅ **Aligne les 9 trous.** Pousse légèrement la carte vers l'arrière du boîtier pour que la connectique dépasse bien du cache.
✅ **Visse en croix** (comme une roue de voiture) : commence par la vis centrale, puis les coins opposés. **Serrage doux** — jusqu'au contact, puis un quart de tour. **Ne force jamais**, tu fissurerais le PCB.
✅ Vérifie qu'aucune languette métallique du cache I/O n'est coincée **dans** un port Ethernet ou USB (erreur classique : la carte réseau ne fonctionne pas à cause d'une languette pliée à l'intérieur du port).

| Vidéo | Note | Lien |
|:-|:-|:-|
| **MSI MAG X870 Tomahawk — Unboxing, Build Installation, and Review** | ⭐ Ta carte mère, avec le passage en boîtier | [YouTube](https://www.youtube.com/watch?v=y5F6RAR_U48) |

---

### PHASE 8 — Radiateur, ventilateurs et bloc CPU (30 min) 💧 — 🔄 PARTIEL

☐ **Monte les 3 ventilateurs sur le radiateur** hors du boîtier, orientation **extraction** (l'air traverse le radiateur puis sort par le haut du boîtier).
☐ ⚠️ **Deux longueurs de vis dans le kit Corsair :** les **courtes** pour fixer les ventilateurs au radiateur, les **longues** pour fixer l'ensemble radiateur+ventilateurs au boîtier. **Utiliser les longues au mauvais endroit perce les canaux du radiateur → fuite → radiateur mort.** Compare-les côte à côte avant de visser.
☐ Monte l'ensemble en haut du boîtier, **tuyaux orientés vers l'arrière ou l'avant selon ce qui atteint le CPU sans tension.** Ne visse pas complètement, laisse du jeu pour ajuster.
☐ **Retire la protection plastique** de la plaque froide du bloc CPU (celle qui couvre la pâte pré-appliquée).
☐ Pose le bloc sur le CPU, aligné sur les standoffs AM5.
☐ **Visse en X, par petites touches** : un demi-tour sur une vis, un demi-tour sur la vis diagonalement opposée, et ainsi de suite. **Jamais une vis à fond d'un coup** → ça incline le bloc, la pression est inégale et les températures explosent. Arrête-toi quand les vis ne tournent plus librement — **ces vis sont à ressort, elles sont conçues pour buter.**
☐ Finis de visser le radiateur au boîtier.

**Câblage du watercooling** (repère bien, c'est là qu'on se trompe) :

| Câble | Va sur | Note |
|:-|:-|:-|
| **Pompe** (du bloc CPU) | `PUMP_SYS1` ou `CPU_FAN1` | ⚠️ **La pompe doit tourner à 100 % en permanence.** Sur `PUMP_SYS1` c'est automatique ; si tu la mets sur `CPU_FAN1`, il faudra la passer en mode **PWM 100 % / Full Speed** dans le BIOS. **Ne jamais mettre la pompe sur une courbe de ventilation.** |
| **Ventilateurs du radiateur** (PWM 4 broches) | `CPU_FAN1` / `SYS_FAN` via le splitter Corsair | Eux, oui, sur une courbe |
| **ARGB (3 broches, 5 V)** | Header `JARGB` de la carte mère | ⚠️ **3 broches 5 V ≠ 4 broches 12 V.** Brancher un ARGB 5V sur un header RGB 12V **grille les LED définitivement.** Le connecteur 3 broches a un trou bouché comme détrompeur — **s'il ne rentre pas naturellement, c'est le mauvais header.** |
| **Ventilateurs du boîtier** (façade + arrière) | `SYS_FAN1..4` | Le FRAME 5000D a peut-être un hub — regarde le manuel du boîtier |

🔄 **Connecteurs du panneau avant (front panel)** — la partie la plus pénible du montage :
   - `PWR_SW`, `RESET_SW`, `HDD_LED`, `PWR_LED` → le bloc `JFP1` en bas à droite. **Consulte le schéma du manuel MSI**, la sérigraphie sur la carte est illisible.
   - `USB 3.0` (gros connecteur bleu 19 broches) → header `JUSB`
   - `USB-C` → header `JUSB_C` / Type-C
   - `HD AUDIO` → header `JAUD1`, en bas à gauche
   - 💡 **MSI fournit souvent un adaptateur « M-Connector »** : tu branches les 4 petits câbles dessus, à plat sur la table, puis tu clipses le bloc entier d'un coup sur la carte. **Si tu l'as dans la boîte, utilise-le.**

---

### PHASE 9 — Le GPU (10 min) 🎮 — ☐ À FAIRE

**Toujours l'avant-dernière étape.** La carte est énorme et te gêne pour tout le reste.

☐ Repère le **slot PCIe x16 du haut** (le plus proche du CPU, souvent renforcé métal sur MSI).
☐ **Retire les caches d'extension à l'arrière du boîtier** : la MERC 310 est **triple slot** → retire **3 caches** alignés avec ce slot. (Certains boîtiers ont des caches à casser définitivement — sur le FRAME 5000D ils sont vissés et réutilisables, dévisse-les.)
☐ **Ouvre le loquet** en bout de slot PCIe (il se rabat vers le bas).
☐ Insère la carte **bien perpendiculairement**, en poussant **uniformément des deux mains** jusqu'au **CLIC** du loquet.
☐ Visse les 2 ou 3 vis d'équerre à l'arrière.
☐ **Branche les TROIS câbles PCIe 8 broches** : étale-les sur le maximum de câbles distincts, et ne laisse aucun des trois connecteurs vide. Vérifie qu'ils sont enfoncés jusqu'au clic — un connecteur PCIe à moitié branché est une cause classique de crash sous charge.
☐ Installe le **support anti-affaissement** si tu en as un.

| Vidéo | Lien |
|:-|:-|
| **How to Install a Graphics Card or GPU into a PC** | [YouTube](https://www.youtube.com/watch?v=GoX-6rGZPiI) |
| **MSI HOW-TO — Install graphics card on PCIe x16 slot with butterfly lock** | [YouTube](https://www.youtube.com/watch?v=mG0GZpr9w_A) |

---

### PHASE 10 — Rangement des câbles et vérification finale (30 min) 🧹 — ☐ À FAIRE

☐ **Côté visible** : les câbles doivent être invisibles ou tendus proprement. Fais passer tout ce qui peut l'être par les passe-fils.
☐ **Côté arrière** : regroupe par faisceaux, attache avec les velcros aux points d'ancrage. **Vérifie que le panneau arrière se referme sans forcer** — c'est toujours le côté qui gonfle.
☐ **Coupe les serre-câbles au ras** avec la pince.
☐ ⚠️ **Vérifie qu'aucun câble ne touche une pale de ventilateur.** Fais tourner chaque ventilateur à la main.

**Checklist finale avant de brancher le secteur :**

☐ Les 24 broches sont enfoncés **jusqu'au clic** (il faut appuyer fort)
☐ Les **deux** EPS 8 broches CPU sont branchés
☐ Les câbles PCIe du GPU sont enfoncés jusqu'au clic
☐ La **pompe** est branchée et sur le bon header
☐ Tous les ventilateurs sont branchés
☐ Le front panel est branché (`PWR_SW` surtout, sinon rien ne s'allume)
☐ Les deux barrettes de RAM sont bien à plat et clipsées
☐ **Aucune vis, aucun outil ne traîne dans le boîtier** → penche-le et secoue doucement, écoute
☐ Les entretoises sont toutes sous un trou de vis
☐ L'interrupteur de l'alim est sur **O**, le cordon secteur est branché

---

### PHASE 11 — Fermeture du boîtier (30 min) 🔒 — ☐ À FAIRE

> ⚠️ **Ne referme pas complètement maintenant.** Le premier démarrage se fait **boîtier ouvert** — voir l'étape C. Rouvrir un boîtier rangé et fermé pour aller rebrancher un câble oublié, c'est une heure perdue.

#### Étape A — La vérification avant de refermer

Fais ces contrôles **maintenant**, pendant que tout est encore accessible. C'est le dernier moment où ça coûte 30 secondes au lieu de 30 minutes.

☐ **Le test de la secousse.** Penche doucement le boîtier dans les quatre directions et **écoute**. Une vis tombée sur la carte mère provoque un court-circuit au démarrage. Si tu entends quoi que ce soit, trouve-le avant d'aller plus loin.
☐ **Fais tourner chaque ventilateur à la main**, un par un. Aucun ne doit toucher un câble, un serre-câble, ou un tuyau du watercooling.
☐ **Tire doucement sur chaque connecteur d'alimentation** : 24 broches, les deux EPS, les trois PCIe du GPU. Aucun ne doit bouger. Un connecteur à moitié enfoncé est la cause n°1 des plantages qui n'apparaissent qu'en jeu.
☐ **Vérifie que les tuyaux de l'AIO ne sont ni pincés ni vrillés**, et qu'aucun ne fait un coude serré.
☐ **Compte tes vis restantes.** S'il t'en reste une que tu ne sais pas expliquer, cherche d'où elle vient.
☐ **Retire tout ce qui traîne** dans le boîtier : sachets, protections plastiques, bouts de serre-câbles coupés.

#### Étape B — Le rangement des câbles

☐ **Côté vitre** : tout ce qui peut passer derrière doit passer derrière. Ce qui reste visible doit être tendu et parallèle, jamais en travers.
☐ **Côté arrière** : regroupe en faisceaux et attache-les aux points d'ancrage avec les velcros. Le FRAME 5000D utilise le système **RapidRoute 2.0** — les zones à motif arrondi sont des points de fixation.
☐ **Coupe les serre-câbles au ras** avec la pince. Une languette qui dépasse coupe les doigts au prochain démontage.
☐ **Teste la fermeture du panneau arrière** : il doit se poser **sans que tu aies à appuyer**. S'il bombe, redistribue les faisceaux plutôt que de forcer — c'est toujours le côté câbles qui gonfle.

#### Étape C — Le premier démarrage, boîtier encore ouvert

**Fais la [section 6](#6--premier-démarrage-et-bios) maintenant, avant de remonter les panneaux.** Boîtier ouvert, tu peux :

- **Voir la pompe démarrer** et les ventilateurs tourner
- **Lire les LED EZ Debug** en cas de problème
- **Vérifier que les LED ARGB s'allument** — c'est la confirmation que tes câbles 3 pins sont sur les bons headers
- Rebrancher quelque chose sans tout redémonter

Ne referme qu'une fois que **tu as vu le BIOS**.

#### Étape D — La fermeture définitive

Remonte les panneaux **dans cet ordre** — c'est celui qui évite de coincer un câble :

☐ **1. Panneau arrière** (côté câbles). Le plus difficile, donc le premier : si ça force, tu redistribues avant que le reste soit en place.
☐ **2. Panneau supérieur.** Sur le FRAME 5000D, deux vis moletées captives à l'arrière, puis la sangle caoutchoutée à tirer.
☐ **3. Panneau avant.** Il tient par **deux clips à bille en haut et deux en bas** — tire franchement mais d'un coup sec, sans levier.
☐ **4. Panneau en verre trempé, en dernier.** Tiens-le à deux mains, présente-le d'aplomb, et **ne serre les vis moletées qu'à la main**. Le verre ne pardonne pas un serrage à l'outil.

☐ **Remets les filtres à poussière** : le FRAME 5000D en a **trois préinstallés** plus un quatrième dans la boîte d'accessoires. Vérifie surtout **celui du dessous, sous l'alimentation** — c'est par là qu'elle respire.
☐ **Vérifie les antennes Wi-Fi** vissées à l'arrière et orientées à la verticale.

---

## 6. ⚡ Premier démarrage et BIOS

☐ Branche **un seul écran, en DisplayPort, sur le GPU** (pas sur la carte mère !). Clavier et souris en USB.
☐ Interrupteur de l'alim sur **I**, puis bouton power du boîtier.

### 🕐 Le premier démarrage est lent. C'est normal.

Avec **96 Go de DDR5**, l'entraînement mémoire (*memory training*) peut prendre **1 à 5 minutes d'écran noir**, avec potentiellement 2 ou 3 redémarrages automatiques. **N'éteins surtout pas.** Attends au moins **5 minutes** avant de considérer qu'il y a un problème.

☐ Appuie sur **Suppr (Del)** en boucle dès l'allumage pour entrer dans le BIOS.

### Ce qu'il faut faire dans le BIOS, dans l'ordre

☐ **Vérifie que tout est détecté** sur la page principale (EZ Mode) :
   - CPU : Ryzen 9 9950X3D2 Dual Edition ✔
   - Mémoire : **96 Go** (si tu vois 48 Go → une barrette est mal enfoncée, éteins et réinstalle)
   - Tes SSD M.2 apparaissent dans la liste des disques
   - Températures CPU : **au repos, 35-55 °C.** Si tu vois 90 °C+ à l'idle, **coupe tout** : le bloc CPU est mal serré ou la protection plastique n'a pas été retirée.
☐ **Active EXPO** : c'est le profil qui fait tourner ta RAM à sa vitesse annoncée (5200 MT/s) au lieu de 3600-4800 par défaut. Sur MSI, c'est un bouton **`EXPO` ou `A-XMP`** directement en EZ Mode. Choisis **Profile 1**.
   → Après activation, **nouvel entraînement mémoire, encore plusieurs minutes d'écran noir.** Normal.
☐ **Vérifie le mode de la pompe** : Hardware Monitor → le header de la pompe doit être en **PWM 100 % / Full Speed**, pas sur une courbe.
☐ **Règle les courbes de ventilation** des ventilateurs (radiateur + boîtier) — quelque chose de progressif entre 40 °C et 80 °C.
☐ Vérifie la **date et l'heure**.
☐ **F10** → Save & Exit.

| Vidéo | Note | Lien |
|:-|:-|:-|
| **How to Enable EXPO/A-XMP on MSI Motherboard (AM5)** | ⭐ Interface MSI exactement | [YouTube](https://www.youtube.com/watch?v=BMtuGs6w0FQ) |
| **How to Enable AMD EXPO & Verify It's Working** | Comment vérifier que c'est vraiment actif | [YouTube](https://www.youtube.com/watch?v=WvlC9oPI8Ts) |
| **Exploring the MSI MAG X870 Tomahawk WiFi BIOS** | Visite guidée du BIOS de ta carte | [YouTube](https://www.youtube.com/watch?v=BVksLXzXMFs) |
| **Slow Boot After Enabling DDR5 EXPO — first fix** | Si les démarrages restent très longs après EXPO | [YouTube](https://www.youtube.com/watch?v=o8g5GXyN2ts) |

> **Faut-il mettre à jour le BIOS ?** Une carte X870 est sortie **après** les Ryzen 9000, donc elle supporte ton CPU d'origine — **inutile de flasher avant de monter.** Fais-le seulement plus tard, une fois sous Windows, avec **MSI Center**, si tu rencontres un problème précis. Si jamais la carte refuse de démarrer avec le CPU, la X870 Tomahawk a un port **BIOS Flashback** qui permet de flasher **sans CPU ni GPU** — voir [ce tuto](https://www.youtube.com/watch?v=LI1dyyqaX84).

---

## 7. 💽 Windows 11 et pilotes

### Prépare la clé USB AVANT le montage (sur ton autre PC)

☐ Va sur **microsoft.com/software-download/windows11**
☐ Télécharge l'outil **« Créer un support d'installation »** (Media Creation Tool)
☐ Crée la clé USB (16 Go, elle sera effacée)
☐ 💡 **Sur la même clé (ou une deuxième), copie dès maintenant** :
   - Les **pilotes chipset AMD** (amd.com → Chipset Drivers → X870)
   - Le pilote **LAN/Wi-Fi** depuis la page support MSI de la X870 Tomahawk
   → **C'est ton assurance contre le scénario « Windows installé mais pas de réseau ».**

### Installation

☐ Boot sur la clé : au démarrage, appuie sur **F11** (menu de boot MSI) et choisis la clé USB.
☐ Choisis **« Personnalisé : installer uniquement Windows »**
☐ Sélectionne le **SSD 4 To**, supprime toutes ses partitions pour n'avoir que de l'espace non alloué, et installe dessus. ⚠️ **Vérifie bien la taille du disque** avant de valider si les deux SSD sont présents.
☐ Contourne l'obligation de compte Microsoft si tu veux un compte local : à l'écran réseau, **Maj + F10** → tape `OOBE\BYPASSNRO` → Entrée (la machine redémarre) → « Je n'ai pas Internet ».

| Vidéo | Lien |
|:-|:-|
| **How to Install Windows 11 Onto a New PC [2025]** | [YouTube](https://www.youtube.com/watch?v=M2DT-ZVm8Yo) |
| **Windows 11 Clean Install from USB — ENTIRE PROCESS** | [YouTube](https://www.youtube.com/watch?v=JGSeN0cZqno) |

### Pilotes, dans cet ordre exact

1. **Pilotes chipset AMD** (X870) → **en premier, toujours.** Ils installent le gestionnaire d'alimentation Ryzen et le pilote CPPC, sans lesquels Windows répartit mal les charges sur les 16 cœurs. **Redémarre.**
2. **Pilote LAN / Wi-Fi / Bluetooth** (site MSI, page de ta carte)
3. **AMD Software: Adrenalin Edition** (pilote GPU) → depuis **amd.com**, pas depuis Windows Update
4. **Windows Update** en boucle jusqu'à ce qu'il n'y ait plus rien
5. **MSI Center** (optionnel — utile pour le BIOS et le RGB, mais lourd)
6. **iCUE** (Corsair) pour piloter le RGB de l'AIO et surveiller la pompe
7. **Dashboard WD** pour le firmware des SSD

### Réglages Windows à ne pas oublier

☐ **Écrans en 180 Hz** : Paramètres → Système → Affichage → Affichage avancé → **Fréquence d'actualisation : 180 Hz** sur **chacun** des deux écrans. **Windows démarre par défaut à 60 Hz** — c'est le réglage le plus souvent oublié après un build.
☐ **Active FreeSync** dans Adrenalin **et** dans l'OSD des écrans.
☐ **Mode d'alimentation** Windows : Performances élevées.
☐ Vérifie dans le **Gestionnaire des tâches → Performance** que la RAM affiche bien **96 Go à 5200 MT/s**.

---

## 8. ✅ Tests de validation

À faire dans les 48 h, pour être sûr que tout est bon avant que la garantie/retour ne devienne compliquée.

| Test | Outil | Ce que tu cherches |
|:-|:-|:-|
| **Stabilité mémoire** | **TestMem5** ou **OCCT** (test mémoire), 1 h | **0 erreur.** La moindre erreur = EXPO instable → repasse en DDR5-4800 dans le BIOS |
| **Charge CPU** | **Cinebench R23/2024**, 10 min en boucle | Températures **< 90 °C**. Si ça dépasse ou throttle tôt, le bloc AIO est mal serré |
| **Charge GPU** | **3DMark Steel Nomad** ou **FurMark** 15 min | **< 90 °C** sur le GPU, **< 110 °C** sur les hotspots. Pas d'artefacts, pas de crash |
| **Charge combinée** | **OCCT « Power »**, 30 min | Le vrai test de l'alimentation. Aucun reboot ni écran noir |
| **Vitesse SSD** | **CrystalDiskMark** | Le SN850X doit sortir **~7000 Mo/s** en lecture séquentielle. Beaucoup moins = mauvais slot M.2 |
| **Surveillance** | **HWiNFO64** en arrière-plan | Vérifie que la **pompe tourne** (RPM non nul !) et que rien ne throttle |

---

## 9. ⚠️ Pièges à éviter

Les erreurs qui reviennent systématiquement sur un premier montage :

1. **RAM pas assez enfoncée** → le PC ne démarre pas, LED DRAM allumée. Il faut appuyer beaucoup plus fort que tu ne le crois.
2. **RAM dans les mauvais slots** → utilise **A2 et B2**, jamais A1/B1 avec seulement 2 barrettes.
3. **Film plastique laissé sur le pad thermique M.2** ou **sur la plaque froide de l'AIO** → températures catastrophiques.
4. **Vis longues du radiateur utilisées pour les ventilateurs** → radiateur percé, fuite, kit mort.
5. **Un seul EPS 8 broches branché** au lieu de deux → instabilité sous forte charge CPU.
6. **Câbles PCIe en daisy-chain** sur la 7900 XTX → crashs sous charge GPU.
7. **Écran branché sur la carte mère** au lieu du GPU → pas d'image, ou performances catastrophiques.
8. **ARGB 3 broches 5 V branché sur un header 12 V** → LED grillées définitivement.
9. **Pompe branchée sur une courbe de ventilation** → elle ralentit quand le CPU chauffe. Exactement l'inverse de ce qu'il faut.
10. **Panique au premier démarrage** parce que l'écran reste noir 3 minutes → c'est le memory training, avec 96 Go c'est long.
11. **Entretoise en trop** sous la carte mère → court-circuit, aucun démarrage.
12. **Pas de câble Ethernet** → Windows installé, pas de pilote Wi-Fi, pas d'accès Internet pour télécharger le pilote Wi-Fi. Boucle infinie.
13. **Écrans laissés à 60 Hz** dans Windows après le montage.

---

## 10. 🚨 Dépannage : ça ne démarre pas

**Reste calme, c'est presque toujours un câble.** La X870 Tomahawk a **4 LED « EZ Debug »** en bord de carte — elles te disent exactement où ça bloque :

| LED allumée | Signification | À faire |
|:-|:-|:-|
| 🔴 **CPU** | Problème d'alimentation CPU | Vérifie les **deux connecteurs EPS 8 broches**. Vérifie que le levier du socket est bien verrouillé. |
| 🟡 **DRAM** | Mémoire non détectée | **Réinstalle les barrettes** en appuyant à fond. Teste avec **une seule barrette dans A2**, puis l'autre, pour isoler. |
| ⚪ **VGA** | Carte graphique non détectée | Réinsère le GPU jusqu'au clic. Vérifie les câbles PCIe. |
| 🟢 **BOOT** | Pas de périphérique de démarrage | Normal avant l'installation de Windows. Sinon : le SSD n'est pas détecté, vérifie le M.2. |

### Rien ne s'allume du tout (aucun ventilateur, aucune LED)

1. Interrupteur de l'alim sur **I** ? Cordon secteur bien enfoncé des deux côtés ? Prise murale fonctionnelle ?
2. Le connecteur **24 broches** est-il vraiment enfoncé (clip refermé) ?
3. Le câble **`PWR_SW` du front panel** est-il sur les bonnes broches de `JFP1` ? → **Test décisif :** court-circuite les deux broches `PWR_SW` avec un tournevis. Si le PC démarre, c'est le bouton du boîtier ou son branchement qui est en cause, pas le matériel.
4. **Test du trombone** sur l'alim seule (débranchée de tout) pour vérifier qu'elle démarre.

### Ça démarre, ventilateurs tournent, mais écran noir

1. **Attends 5 minutes.** Memory training.
2. L'écran est-il branché sur le **GPU** et pas sur la carte mère ?
3. L'écran est-il sur la **bonne source d'entrée** (DP1 / DP2 / HDMI dans son menu OSD) ?
4. Teste avec **l'autre écran** et **un autre câble**.
5. Retire **une barrette de RAM** et réessaie, puis l'autre.
6. **Clear CMOS** : bouton dédié à l'arrière de la carte, ou retirer la pile CR2032 pendant 5 minutes, alimentation débranchée.

### Ça boucle : allumage 2 s, extinction, rallumage

C'est le comportement typique du **memory training AM5**. Laisse-le faire **jusqu'à 10 minutes**. Si ça ne s'arrête pas : désactive EXPO (Clear CMOS) et redémarre en vitesse par défaut.

---

## 11. 🎥 Index de toutes les vidéos

### Vue d'ensemble (à regarder la veille)
- 🇫🇷 [TUTO] Comment Monter son PC — Guide Ultime 2026 → https://www.youtube.com/watch?v=S3ctgRlViXA
- 🇫🇷 TUTO COMPLET : Montage PC, Installation Windows, Pilotes et BIOS → https://www.youtube.com/watch?v=7Vxp2zhDTUw
- 🇫🇷 Monter son PC gamer en 2025 : notre GUIDE complet → https://www.youtube.com/watch?v=bldVeApdKgQ

### Boîtier — Corsair FRAME 5000D RS
- ⭐ Corsair Frame 5000D RS build ft. 9950X3D → https://www.youtube.com/watch?v=LaIegaJ9F3w
- Corsair Frame 5000D Build — Step by Step Guide → https://www.youtube.com/watch?v=2LXEWPI_mWc
- Corsair Frame 5000D Build guide — RS ARGB tips → https://www.youtube.com/watch?v=hHEmJG2ZPgg
- Corsair Frame 5000D Review and Build Guide → https://www.youtube.com/watch?v=zzuVL1S7eJQ

### CPU — Ryzen 9 9950X3D / socket AM5
- AMD AM5 — How to Apply Thermal Paste → https://www.youtube.com/watch?v=xoF5ar9w-ow
- How to Apply Thermal Paste to a CPU → https://www.youtube.com/watch?v=NXIrV70AxJk

### Carte mère — MSI MAG X870 Tomahawk WIFI
- ⭐ Unboxing, Build Installation, and Review → https://www.youtube.com/watch?v=y5F6RAR_U48
- Exploring the MSI MAG X870 Tomahawk WiFi BIOS → https://www.youtube.com/watch?v=BVksLXzXMFs
- Flasher le BIOS sans CPU ni GPU (BIOS Flashback) → https://www.youtube.com/watch?v=LI1dyyqaX84

### SSD M.2 NVMe — WD Black SN850X
- How to Install an M.2 SSD — Beginner Tutorial → https://www.youtube.com/watch?v=Mf8tQcqJGGc
- How to Install an M.2 SSD — Guide for Any Motherboard → https://www.youtube.com/watch?v=b59mLR9RHtc

### Watercooling — Corsair NAUTILUS 360 RS ARGB
- ⭐ How To install Corsair NAUTILUS 360 RS ARGB (Intel + AMD) → https://www.youtube.com/watch?v=qZoBX8zSYeQ
- ⭐ Corsair Nautilus 360 RS ARGB — setup and wiring guide → https://www.youtube.com/watch?v=EbRrLEYi7cQ
- 🇫🇷 Unboxing & Installation du Corsair Nautilus 360 RS → https://www.youtube.com/watch?v=5COwkfU8Ork

### Alimentation — Corsair RM1000e
- ⭐ Corsair RM1000e PSU — unboxing and setup guide → https://www.youtube.com/watch?v=FUnfuF6nSVw
- How To Install a CORSAIR Fully Modular PSU → https://www.youtube.com/watch?v=Pa2eyoIfxYc

### GPU — RX 7900 XTX
- How to Install a Graphics Card or GPU into a PC → https://www.youtube.com/watch?v=GoX-6rGZPiI
- MSI HOW-TO — Install GPU on PCIe x16 with butterfly lock → https://www.youtube.com/watch?v=mG0GZpr9w_A

### BIOS / EXPO
- ⭐ How to Enable EXPO/A-XMP on MSI (AM5) → https://www.youtube.com/watch?v=BMtuGs6w0FQ
- How to Enable AMD EXPO & Verify It's Working → https://www.youtube.com/watch?v=WvlC9oPI8Ts
- Slow Boot After Enabling DDR5 EXPO — first fix → https://www.youtube.com/watch?v=o8g5GXyN2ts

### Windows 11
- How to Install Windows 11 Onto a New PC [2025] → https://www.youtube.com/watch?v=M2DT-ZVm8Yo
- Windows 11 Clean Install from USB — ENTIRE PROCESS → https://www.youtube.com/watch?v=JGSeN0cZqno

---

## 12. 📖 Manuels et liens officiels

**Ce sont eux qui font autorité, pas ce document ni les vidéos.** En cas de contradiction, le manuel du fabricant gagne toujours.

### ⭐ Les 4 à garder ouverts sur ton téléphone pendant le montage

| Composant | Ce que tu y cherches | Manuel |
|:-|:-|:-|
| **Carte mère MSI X870 Tomahawk WIFI** | Schéma `JFP1` (front panel), slots RAM `DIMMA2/B2`, slots M.2 et partage des lignes PCIe, position des headers ventilateurs et ARGB | [📄 PDF anglais (direct)](https://download-2.msi.com/archive/mnu_exe/mb/MAGX870TOMAHAWKWIFI_English.pdf) · [Toutes langues (dont FR)](https://www.msi.com/support/download-manual/MAG-X870-TOMAHAWK-WIFI) |
| **Boîtier Corsair FRAME 5000D** | Démontage des panneaux, rails InfiniRail, emplacements radiateur, RapidRoute 2.0, filtres | [Guide de montage officiel](https://www.corsair.com/us/en/explorer/diy-builder/cases/frame-5000d-modular-mid-tower-case/) · [Doc produit — version RS White](https://www.corsair.com/us/en/explorer/products/16370/) |
| **AIO Corsair NAUTILUS 360 RS ARGB** | **Visserie AM5 (≠ Intel)**, les deux longueurs de vis, chaînage PWM/ARGB des ventilateurs | [Manuel / QSG](https://www.corsair.com/us/en/explorer/diy-builder/cpu-coolers/nautilus-240-360-rs-argb/) · [Doc produit](https://www.corsair.com/us/en/explorer/products/14648/) |
| **Alim Corsair RM1000e (2025)** | Correspondance des câbles modulaires, libellés des prises côté alim | [Manuel série RMe 2025](https://www.corsair.com/us/en/explorer/diy-builder/power-supply-units/corsair-rme-series-2025/) · [Doc produit](https://www.corsair.com/ww/en/explorer/products/10969/) |

### Le reste

| Composant | Liens |
|:-|:-|
| **CPU — Ryzen 9 9950X3D2 Dual Edition** | [Fiche produit AMD](https://www.amd.com/en/products/processors/desktops/ryzen/9000-series/amd-ryzen-9-9950x3d2-dual-edition.html) · [Annonce officielle](https://www.amd.com/en/newsroom/press-releases/2026-4-22-amd-launches-ryzen-9-9950x3d2-dual-edition-processor.html) |
| **GPU — XFX Speedster MERC 310 RX 7900 XTX** | [Page produit XFX](https://www.xfxforce.com/shop/xfx-speedster-merc-310-7900xtx-black-edition) · [Manuel utilisateur](https://manuals.plus/asin/B0BNLSW23M) *(miroir non officiel)* |
| **SSD — WD_BLACK SN850X** | [Support Western Digital](https://support-en.wd.com/app/products/detail/p/8695) |
| **RAM — Corsair Vengeance DDR5** | [Index des manuels Corsair](https://www.corsair.com/us/en/explorer/product-manuals/) — la RAM n'a pas de manuel dédié, tout se passe dans le BIOS via EXPO |
| **Écrans — AOC 27G4X** | [Téléchargements et manuel](https://aoc.com/in-en/gaming/products/monitors/27g4x/downloads) · [Fiche technique](https://aoc.com/us/gaming/products/monitors/27g4x/specification) |

### Pilotes et logiciels à télécharger

| Quoi | Où | Quand |
|:-|:-|:-|
| **Pilotes chipset AMD X870** | [Support AMD](https://www.amd.com/en/support) | ⚠️ **À mettre sur ta clé USB AVANT le montage** |
| **Pilotes LAN / Wi-Fi / BIOS MSI** | [Support MSI X870 Tomahawk WIFI](https://www.msi.com/Motherboard/MAG-X870-TOMAHAWK-WIFI/support) | ⚠️ **Idem, sur la clé USB** |
| **AMD Software: Adrenalin (pilote GPU)** | [Support AMD](https://www.amd.com/en/support) | Après Windows |
| **Corsair iCUE** (RGB de l'AIO + suivi de la pompe) | [Téléchargements Corsair](https://www.corsair.com/us/en/s/downloads) | Après Windows |
| **Windows 11 (Media Creation Tool)** | [microsoft.com/software-download/windows11](https://www.microsoft.com/software-download/windows11) | Avant le montage |

> Les liens PDF directs peuvent bouger avec le temps ; les pages de support (MSI, Corsair, AMD, WD, AOC) restent stables. Si un PDF ne répond pas, passe par la page de support du produit.

---

> ⚠️ **Règle d'or : n'utilise jamais un câble modulaire d'une autre marque ou d'un autre modèle d'alimentation.** Le brochage côté alim n'est pas standardisé — un câble d'une autre alim détruit instantanément tout ce qui est branché dessus.


---

*Bon montage. Prends ton temps, aucune étape n'est pressée, et rien de ce qui est là-dedans ne demande de la force.*
