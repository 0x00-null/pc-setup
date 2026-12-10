# 🧪 Architecture Lab — v2

> 🔁 **Mise à jour du 10/12/2026 : le PC principal passe sous Windows (plus de Proxmox).** Voir [Guide Installation Poste Windows.md](Guide%20Installation%20Poste%20Windows.md). Les sections 3 (rôle du PC), 6 et 8 sont remplacées ; la contrainte C (FIFA) est réglée nativement ; le portable (sections 7 et 9) et les phases réseau restent valables.

> Plan système révisé après cadrage des besoins réels.
> Matériel : voir [Manual Benchmark.md](Manual%20Benchmark.md) · Montage : [Guide de Montage.md](Guide%20de%20Montage.md) · Installation : [Guide Installation Lab.md](Guide%20Installation%20Lab.md)
>
> **Profil :** expert en sécurité offensive. Poste de travail Windows (dev, bureautique, pentest mobile), VM jetable par mission, SOC permanent, pare-feu maison, accès distant depuis chez les clients.

---

## 📋 Sommaire

1. [Le besoin](#1--le-besoin)
2. [Les trois contraintes qui structurent tout](#2--les-trois-contraintes-qui-structurent-tout)
3. [La décision : deux machines, pas une](#3--la-décision--deux-machines-pas-une)
4. [Le plan réseau en quatre phases](#4--le-plan-réseau-en-quatre-phases)
5. [Vue d'ensemble cible](#5--vue-densemble-cible)
6. [Le PC principal — Proxmox](#6--le-pc-principal--proxmox)
7. [Le portable — le nœud permanent](#7--le-portable--le-nœud-permanent)
8. [Windows : VM et bare metal](#8--windows--vm-et-bare-metal)
9. [L'accès distant](#9--laccès-distant)
10. [Ce qu'il reste à acheter](#10--ce-quil-reste-à-acheter)
11. [Ordre de déploiement](#11--ordre-de-déploiement)

---

## 1. 🎯 Le besoin

| # | Besoin | Ce que ça impose |
|--:|:-|:-|
| 1 | **Poste Windows de travail** — bureautique, dev logiciel | GPU, performances, disponibilité quotidienne |
| 2 | **Pentest d'applications mobiles** — émulateurs Android | **Virtualisation imbriquée** — le point le plus exigeant |
| 3 | **Une VM offensive jetable par mission** | Template + clone lié + destruction propre |
| 4 | **SOC local permanent** | Une charge 24/7 indépendante du poste de travail |
| 5 | **Pare-feu routant toute la maison** | Infrastructure critique du foyer |
| 6 | **Accès distant depuis chez les clients** | VPN + IP dynamique + **cloisonnement strict** |
| 7 | **Gaming (FIFA)** | GPU direct **et** compatibilité anti-triche noyau |

---

## 2. ⚖️ Les trois contraintes qui structurent tout

### Contrainte A — Orange fibre, mais les mains libres

La Livebox n'a pas de vrai mode bridge : l'accès Orange passe par du **VLAN 832** avec une **authentification DHCP propriétaire** (option 90, identifiant `fti/…`). Remplacer la box est un chantier.

**Mais ta situation est la plus favorable possible :**

| Élément | Ton cas | Conséquence |
|:-|:-|:-|
| ONT | **Séparé de la Livebox** ✅ | Le bypass complet est techniquement possible |
| TV Orange (décodeur) | **Non utilisée** ✅ | Pas de multicast VLAN 840 à reproduire |
| Téléphonie fixe | **Non utilisée** ✅ | Rien ne te retient à la box |

**Rien ne t'attache à la Livebox à part le Wi-Fi.** C'est une excellente nouvelle : la suppression de la box devient un objectif atteignable, pas un fantasme.

### Contrainte B — Budget réseau nul aujourd'hui

C'est la contrainte qui commande le calendrier, et il faut être direct :

> **Faire passer toute la maison derrière OPNsense est physiquement impossible sans matériel.** Tes appareils domestiques ont besoin d'un *chemin physique* à travers le pare-feu. Ça demande au minimum un second lien réseau, et un switch pour y raccorder la maison. Aucune astuce logicielle ne contourne ça.

Donc : **on livre par étapes**, chacune apportant une valeur réelle, et la première coûte 0 €.

### Contrainte C — FIFA contre Windows en VM

Les anti-triche noyau détectent la virtualisation. **La réconciliation :** Windows sur son **propre SSD physique**, utilisé en VM au quotidien, et **démarrable en bare metal via F11** pour jouer. Une seule installation, deux modes.

> ⚠️ **EA FC 26 exige Secure Boot et un TPM actifs au BIOS.** Proxmox doit donc être installé **avec Secure Boot activé** (il utilise alors GRUB signé). Voir la décision à l'étape 2 du [guide d'installation](Guide%20Installation%20Lab.md).

C'est l'argument décisif pour acheter le SSD 2 To.

---

## 3. 🏗 La décision : deux machines, pas une

**C'est le changement majeur par rapport à la v1.**

Ton portable **i7 / 32 Go** est très largement au-dessus des besoins d'un routeur. Il ne va pas seulement porter OPNsense : il devient **le nœud d'infrastructure permanent**.

| | **PC principal** | **Portable** |
|:-|:-|:-|
| Rôle | Poste de travail + lab | **Infrastructure 24/7** |
| Contenu | Proxmox, Windows, Kali, cibles | OPNsense, Wazuh |
| Allumé | À la demande | **En permanence** |
| Peut redémarrer ? | ✅ **Librement** | ❌ Le moins possible |

### Pourquoi ça change tout

**Le PC principal redevient libre.** Tu vas le redémarrer dix fois en mettant au point le passthrough GPU. Si le pare-feu de la maison tournait dessus, chaque essai couperait Internet à tout le foyer. Là, tu bricoles tranquillement.

**Le SOC collecte en continu.** Wazuh ne s'arrête pas quand tu éteins ton poste. Tes agents remontent, ton historique reste cohérent — c'est ce qui distingue un vrai SOC d'une VM qu'on allume de temps en temps.

**Le PC principal récupère sa RAM.** Plus de socle permanent à héberger : les 96 Go partent intégralement dans le poste de travail et le lab.

**Bonus du portable : sa batterie est un onduleur gratuit.** Ton routeur et ton SOC survivent aux microcoupures.

> ⚠️ **Le seul point à vérifier : l'espace disque du portable.** Selon la documentation Wazuh 4.14, **50 Go** suffisent pour 25 agents sur 90 jours ; prévois **~100 Go** pour avoir de la marge. Si le portable n'a pas cette place, il faudra un disque externe ou réduire la rétention. **Vérifie ça avant de t'engager.**

---

## 4. 🌐 Le plan réseau en quatre phases

### Phase 1 — Aujourd'hui, 0 €

```
ONT ── Livebox ──┬── Wi-Fi maison (non filtré, pour l'instant)
                 │
                 └── PC principal
                       └── Proxmox
                             ├── vmbr0 (WAN)
                             └── vmbr1 (lab, virtuel, aucune sortie)
```

OPNsense tourne **en VM sur Proxmox**, WAN sur `vmbr0`, LAN sur `vmbr1` — un bridge **purement virtuel, sans port physique**. Ça suffit parfaitement à isoler et segmenter **le lab**, sans acheter quoi que ce soit.

La maison reste sur la Livebox, non filtrée. **C'est temporaire et assumé.**

### Phase 2 — ~40 €, le filaire de la maison

**Achats : un adaptateur USB-Ethernet (~15 €) + un switch manageable (~30 €, type TL-SG108E).**

OPNsense **migre sur le portable**, avec deux liens : Ethernet intégré en WAN, adaptateur USB en LAN. Tous les appareils **câblés** de la maison passent derrière le pare-feu.

### Phase 3 — ~80-120 €, le Wi-Fi

**Achat : un point d'accès Wi-Fi**, branché en aval d'OPNsense.

☐ Tu **désactives le Wi-Fi de la Livebox** — sinon tes appareils sans fil continuent de la contourner
☐ Idéalement un modèle multi-SSID mappé sur les VLAN (UniFi, Omada) : un réseau pour toi, un pour l'IoT, un pour les invités

**À ce stade, 100 % du trafic domestique traverse OPNsense et alimente ton SOC.** C'est l'objectif que tu as fixé.

### Phase 4 — 0 €, la Livebox disparaît

OPNsense se branche **directement sur l'ONT**, en VLAN 832 avec l'authentification DHCP Orange. Possible uniquement parce que tu as un ONT séparé et aucun service TV/téléphonie.

Gains : plus de double NAT, IP publique directe, une boîte de moins.

> 💡 **Garde la Livebox dans un placard.** En cas de souci avec Orange, la rebrancher est le moyen le plus rapide de prouver que la panne ne vient pas de toi.

### Le plan VLAN (dès la phase 2)

| VLAN | Nom | Contenu | Internet |
|--:|:-|:-|:-|
| 1 | `home` | Appareils du foyer | ✅ |
| 10 | `lab-attack` | Clones Kali de mission | 🟡 Sur autorisation |
| 20 | `lab-targets` | Cibles vulnérables | ❌ **Jamais** |
| 30 | `lab-ad` | Domaine AD de test | ❌ **Jamais** |
| 40 | `iot` | Objets connectés | 🟡 Sortie seule, aucun accès au reste |
| — | `vpn` | Clients WireGuard — **réseau de tunnel `10.10.50.0/24`**, pas un VLAN | 🟡 Voir [section 9](#9--laccès-distant) |

---

## 5. 🗺 Vue d'ensemble cible

```
   ONT Orange
       │
   [Livebox]  ← disparaît en phase 4
       │
  ┌────┴─────────────────────────────────────────┐
  │  PORTABLE i7 / 32 Go — INFRASTRUCTURE 24/7   │
  │  ├── OPNsense .... routeur · pare-feu ·      │
  │  │                 Suricata · WireGuard      │
  │  └── Wazuh ....... SIEM/XDR · le SOC         │
  └────┬─────────────────────────────────────────┘
       │  switch manageable (VLAN)
       ├── Wi-Fi AP ── maison · IoT · invités
       │
  ┌────┴─────────────────────────────────────────┐
  │  PC PRINCIPAL — PROXMOX (poste + lab)        │
  │  ├── VM win11 ..... RX 7900 XTX + USB        │
  │  │                  8 c · 32 Go · virt. imbr.│
  │  ├── TPL kali ..... → clone lié par mission  │
  │  └── VMs cibles ... VLAN 20/30, hors ligne   │
  └──────────────────────────────────────────────┘
```

---

## 6. 💻 Le PC principal — Proxmox

### Stockage

| Disque | Rôle |
|:-|:-|
| **SN850X 4 To** (`M2_1`) | Proxmox + disques des VMs du lab · ZFS, `compression=lz4`, `zfs_arc_max=8G` |
| **SN850X 2 To** (`M2_3`, relié au chipset) | **Windows dédié** : son **contrôleur NVMe est passé à la VM** (passthrough PCIe), démarrable en bare metal |

> ⚠️ **Pas dans `M2_2`** : ce slot partage sa bande passante avec les ports USB4 du panneau arrière (manuel MSI p. 24).

### Mémoire — les 96 Go entièrement disponibles

| Machine | RAM | Cœurs |
|:-|--:|--:|
| Hôte Proxmox + ARC ZFS | 12 Go | — |
| `win11-desktop` | 32 Go | 8 |
| **Disponible pour le lab** | **~52 Go** | 8 |

Le socle permanent ayant migré sur le portable, tu gardes en permanence de quoi lancer une mission complète **même pendant que Windows tourne**.

### Le workflow par mission

Le template `kali-golden` n'est **jamais démarré directement**. À chaque engagement : **clone lié**, VLAN dédié, snapshots avant les phases risquées, puis **destruction** après export des livrables.

Aucune donnée client, aucun credential, aucune clé dans le template. Reconstruction tous les 2-3 mois.

> **Kali, Parrot ou Ubuntu sur mesure ?** Commence avec **Kali** : c'est le standard du métier, la base la mieux documentée, et tes clients la reconnaîtront dans un rapport. Un golden image Ubuntu sur mesure est un excellent projet, mais fais-le en second, quand tu sauras précisément ce qui te manque dans Kali.

---

## 7. 🔌 Le portable — le nœud permanent

### OPNsense

- **WAN** : Ethernet intégré · **LAN** : adaptateur USB-Ethernet (phase 2)
- **Suricata en mode IDS** — détection seule les premiers mois. En IPS, il bloquerait tes propres attaques et tu passerais ton temps à débugger ton pare-feu au lieu de t'entraîner.
- **WireGuard** pour l'accès distant
- **Dynamic DNS** — indispensable, ton IP Orange change
- Logs expédiés en syslog vers Wazuh

### Wazuh — le SOC

**Wazuh plutôt que Security Onion**, et les chiffres tranchent :

| | **Wazuh** ✅ | **Security Onion 2.4** |
|:-|:-|:-|
| RAM en déploiement autonome | ~8-12 Go | **24 Go minimum** |
| Capacité à cette taille | ~100 agents, 90 j de rétention | Selon volume réseau |
| Points forts | XDR hôte, FIM, MITRE ATT&CK, réponse active | NSM complet : Zeek, PCAP intégral |

Security Onion immobiliserait 24 Go en permanence pour une capacité réseau que **Suricata dans OPNsense te donne déjà en grande partie**.

**Les sources à brancher :** agents sur les cibles, sur la VM Windows, sur l'hôte Proxmox, plus le syslog OPNsense. C'est ça qui fait le SOC — pas l'installation de l'outil.

> 💡 **L'exercice qui fait progresser :** lance une attaque depuis un clone Kali, puis passe côté Wazuh et demande-toi *qu'est-ce que j'aurais vu, et qu'est-ce qui m'a échappé ?*

---

## 8. 🪟 Windows : VM et bare metal

| Paramètre | Valeur |
|:-|:-|
| Machine / BIOS | `q35` · **OVMF (UEFI)** · TPM 2.0 |
| CPU | 8 cœurs, type **`host`**, **virtualisation imbriquée activée** |
| RAM | 32 Go, ballooning **désactivé** |
| Disque | **Contrôleur NVMe du SSD 2 To en passthrough PCIe** — même pilote en VM et en bare metal |
| GPU | RX 7900 XTX + fonction audio, **All Functions** + **PCI-Express** |
| USB | Un contrôleur USB entier (clavier, souris, téléphones de test) |

### Les émulateurs Android — sois lucide

C'est **le point le plus exigeant de ton setup**, et il faut poser les choses honnêtement.

Un émulateur Android dans une VM Windows sur Proxmox, c'est **trois couches d'hyperviseur empilées** : Proxmox → Windows → l'émulateur. Ça fonctionne sur AMD avec la virtualisation imbriquée, mais **avec une perte de performance réelle**. Et sur AMD, l'émulateur Android exige soit AEHD (qui veut Hyper-V *désactivé*), soit WHPX (qui veut Hyper-V *activé*) — un arbitrage à faire, sachant qu'Hyper-V dégrade par ailleurs les performances de jeu.

**La porte de sortie si c'est trop lent :** faire tourner les émulateurs dans **une VM Linux dédiée** sur Proxmox, directement accélérée par KVM. Une seule couche de virtualisation au lieu de trois. Tu gardes Android Studio sous Windows pour le développement, et tu déportes l'exécution.

Commence en imbriqué. Si ça rame, bascule — l'architecture le permet sans rien casser.

### FIFA

Windows sur son SSD dédié reste **démarrable en bare metal via F11**. Tu testes dans la VM ; si EAAC refuse, tu redémarres et tu joues sur le métal. Le lab et le SOC ne bougent pas — ils sont sur l'autre disque et sur l'autre machine.

---

## 9. 🔐 L'accès distant

**WireGuard sur OPNsense**, plus **Dynamic DNS** (ton IP Orange n'est pas fixe). En phase 1-3, il faudra une redirection de port sur la Livebox vers OPNsense ; en phase 4 elle disparaît.

### ⚠️ L'avertissement le plus important de ce document

Tu vas te connecter à ton lab **depuis le réseau d'un client**. Si ton VPN est mal cloisonné, tu crées un pont entre l'infrastructure de ton client et ton lab domestique — c'est-à-dire, potentiellement, entre deux clients.

**Les règles à graver dans OPNsense :**

| Règle | Pourquoi |
|:-|:-|
| **Réseau VPN dédié** (`10.10.50.0/24`), jamais mélangé | Le trafic distant est identifiable et filtrable |
| **Split tunnel** : seul le trafic vers ton lab passe dans le VPN | Le réseau du client ne se retrouve pas routé chez toi |
| **Aucune route entre le VLAN VPN et les VLAN cibles** | Une cible vulnérable ne doit jamais être joignable depuis l'extérieur |
| **Une clé WireGuard par appareil**, révocable | Un portable perdu se coupe en une ligne |
| **Toutes les connexions VPN journalisées vers Wazuh** | Tu sais qui s'est connecté, quand, d'où |

> 🚩 **Ne route jamais l'ensemble de ton trafic client à travers ton lab domestique.** Au-delà du risque technique, c'est un problème contractuel : les données d'un client transiteraient par une infrastructure que tu partages avec d'autres missions.

---

## 10. 🛒 Ce qu'il reste à acheter

| Priorité | Article | Prix | Débloque |
|:-|:-|--:|:-|
| **1** | **SSD WD Black SN850X 2 To** | ~358 € | Windows dédié + le repli bare metal pour FIFA |
| **2** | Adaptateur USB-Ethernet | ~15 € | OPNsense sur le portable (phase 2) |
| **2** | Switch manageable 8 ports (TL-SG108E ou équivalent) | ~30 € | Les VLAN et le filaire de la maison |
| **3** | Point d'accès Wi-Fi (idéalement multi-SSID/VLAN) | 80-120 € | Le Wi-Fi derrière OPNsense (phase 3) |
| **4** | Disque externe ou NAS pour les sauvegardes | ~100 € | **Voir ci-dessous** |

> ⚠️ **Tu n'as aujourd'hui aucune sauvegarde, et c'est le seul vrai trou de cette architecture.**
> ZFS sur un disque unique détecte la corruption mais ne la répare pas, et meurt avec le SSD. Tes livrables clients, ton template et ta configuration OPNsense doivent exister **ailleurs que dans cette machine**. Un simple disque USB avec des sauvegardes Proxmox planifiées suffit pour commencer.

---

## 11. 📅 Ordre de déploiement

| # | Étape | Coût | Résultat |
|--:|:-|--:|:-|
| **1** | Proxmox sur le PC principal (fait ✅) | 0 € | Socle |
| **2** | `vmbr1` isolé + OPNsense **en VM** | 0 € | Le lab est cloisonné |
| **3** | Wazuh **sur le portable** | 0 € | **Le SOC tourne 24/7** |
| **4** | Template Kali + première mission complète | 0 € | Ton workflow métier est opérationnel |
| **5** | Cibles vulnérables, VLAN 20/30 | 0 € | Terrain d'entraînement |
| **6** | Passthrough GPU + VM Windows | 0 € | Poste de travail |
| **7** | Sauvegardes vers un support externe | ~100 € | Le lab devient réparable |
| **8** | WireGuard + Dynamic DNS | 0 € | Accès depuis chez les clients |
| **9** | Migration OPNsense sur le portable + switch | ~45 € | Le filaire de la maison est filtré |
| **10** | Point d'accès Wi-Fi | ~100 € | **Toute la maison derrière le pare-feu** |
| **11** | Suppression de la Livebox, OPNsense sur l'ONT | 0 € | Plus de double NAT |

**Les étapes 1 à 6 ne coûtent rien et couvrent déjà 80 % de ton besoin.** Le « toute la maison » arrive aux étapes 9-10, quand tu voudras y mettre le budget.

---

## 🎯 En une phrase

**Le portable i7 devient ton infrastructure permanente — pare-feu, IDS, VPN et SOC — pendant que le PC principal reste un poste de travail Windows libre de redémarrer, avec un lab cloisonné où chaque mission est un clone jetable ; le pare-feu de la maison se déploie ensuite par étapes, à mesure du budget réseau.**
