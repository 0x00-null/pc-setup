# 🪟 Guide d'Installation — Poste Windows : dev, VM, Docker, IA locale (v4)

> **Remplace la Partie A (Proxmox) de [Guide Installation Lab.md](Guide%20Installation%20Lab.md).** Les parties B (portable : Wazuh) et C (WireGuard, OPNsense, Wi-Fi, Livebox) restent valables ; voir [ce qui change pour elles](#-ce-qui-change-pour-le-portable-et-le-réseau).
> Matériel : [Manual Benchmark.md](Manual%20Benchmark.md) · Montage : [Guide de Montage.md](Guide%20de%20Montage.md)

---

## 🔁 Pourquoi on quitte Proxmox

| Besoin | Avec Proxmox (v3) | Avec Windows comme OS principal (v4) |
|:-|:-|:-|
| Poste de dev Windows | VM + passthrough GPU (1 soirée de galère, *reset bug* de la 7900 XTX) | **Natif** |
| IA locale sur la 7900 XTX | Le GPU est pris par la VM Windows : impossible d'avoir LLM **et** poste | **Le GPU sert à tout**, directement |
| VM + Docker **en même temps** | Oui | **Oui** : Docker (WSL2) et VMware tournent ensemble sur l'hyperviseur Windows |
| Émulateurs Android | 3 couches d'hyperviseur | **1 couche** (WHPX) |
| FIFA (anti-triche) | Bare metal via F11 + SSD 2 To | **Natif**, sinon une entrée de démarrage sans hyperviseur ([étape 8](#étape-8--fifa-et-lanti-triche)) |
| VM de pentest jetables | Clones liés Proxmox | **Clones liés VMware Workstation** (gratuit) |

**Conséquence achat :** le **SSD 2 To n'est plus nécessaire**. Il servait uniquement à Windows en passthrough. Le 4 To suffit pour Windows, les VM et les modèles. Achète-le plus tard seulement si la place manque.

---

## 🗺 Vue d'ensemble

```
PC principal — Windows 11 Pro 25H2 (SN850X 4 To)
├── Dev natif ............ VS Code, Git, Node, Python, Claude Code
├── WSL2 (Ubuntu 24.04) .. outils Linux + moteur de Docker Desktop
├── Docker Desktop ....... Open WebUI, outils, services de dev
├── VMware Workstation ... Kali (template → clone lié par mission) + cibles isolées
└── IA locale (GPU 24 Go + 96 Go RAM)
    ├── LM Studio ........ serveur de modèles (API OpenAI + API Anthropic)
    │   ├── modèle "rapide"  → dev au quotidien
    │   ├── modèle "qualité" → dev difficile
    │   └── modèle "sans refus" → bug bounty / audit de code
    ├── Open WebUI ....... ton "ChatGPT local" + recherche web
    ├── Playwright MCP ... pilotage de navigateur (l'équivalent de Claude in Chrome)
    └── ComfyUI .......... génération / retouche d'images

Portable i7 — inchangé : Wazuh (SOC), puis OPNsense
```

> ⚠️ **24 Go de VRAM = un gros modèle à la fois.** Un LLM de 27-30B prend ~18-20 Go ; un modèle d'image en prend 12-20. LM Studio décharge les modèles inutilisés ([étape 9.4](#94-ne-pas-saturer-la-vram)), mais tu ne fais pas tourner l'agent de code et ComfyUI en parallèle à pleine vitesse.

---

## 📋 Sommaire

| # | Étape | Durée |
|--:|:-|:-|
| 0 | [Avant d'effacer Proxmox](#étape-0--avant-deffacer-proxmox) | 15 min |
| 1 | [BIOS](#étape-1--bios) | 15 min |
| 2 | [Windows 11](#étape-2--windows-11) | 1 h |
| 3 | [Pilotes et outils de dev](#étape-3--pilotes-et-outils-de-dev) | 30 min |
| 4 | [WSL2 + Docker Desktop](#étape-4--wsl2--docker-desktop) | 30 min |
| 5 | [VMware Workstation + réseau du lab](#étape-5--vmware-workstation--réseau-du-lab) | 30 min |
| 6 | [Template Kali + clones par mission](#étape-6--template-kali--clones-par-mission) | 1 h |
| 7 | [Les cibles](#étape-7--les-cibles) | 2 h |
| 8 | [FIFA et l'anti-triche](#étape-8--fifa-et-lanti-triche) | 10 min |
| 9 | [LM Studio et les modèles](#étape-9--lm-studio-et-les-modèles) | 1 h |
| 10 | [Agent de code local](#étape-10--agent-de-code-local) | 30 min |
| 11 | [Bug bounty : le modèle sans refus, dans une cage](#étape-11--bug-bounty--le-modèle-sans-refus-dans-une-cage) | 1 h |
| 12 | [Open WebUI + accès Internet](#étape-12--open-webui--accès-internet) | 20 min |
| 13 | [Navigateur piloté par l'IA](#étape-13--navigateur-piloté-par-lia) | 20 min |
| 14 | [Images : ComfyUI](#étape-14--images--comfyui) | 1 h |
| 15 | [Présentations PowerPoint](#étape-15--présentations-powerpoint) | — |
| 16 | [Sauvegardes](#étape-16--sauvegardes) | 30 min |

**Partie 2 — Accès distant et socle SOC**

| # | Étape | Durée |
|--:|:-|:-|
| 17 | [Le réseau privé Tailscale](#étape-17--le-réseau-privé-tailscale) | 45 min |
| 18 | [Réveiller le PC à distance](#étape-18--réveiller-le-pc-à-distance) | 20 min |
| 19 | [Kali joignable de partout + VPN client](#étape-19--kali-joignable-de-partout--vpn-client) | 1 h |
| 20 | [Le socle SOC : chaque source vers Wazuh](#étape-20--le-socle-soc--chaque-source-vers-wazuh) | 3 h |

---

## Étape 0 — Avant d'effacer Proxmox

Proxmox est installé sur le 4 To. **L'installation de Windows l'efface entièrement.**

☐ Si OPNsense a été configuré : **System → Configuration → Backups → Download** (tu le réutiliseras sur le portable)
☐ Exporte ce que tu veux garder d'autres VM (sinon rien à faire)
☐ Clé USB Windows 11 25H2 : [Media Creation Tool](https://www.microsoft.com/fr-fr/software-download/windows11), clé ≥ 8 Go

---

## Étape 1 — BIOS

MSI MAG X870 TOMAHAWK WIFI.

### Entrer au bon endroit

1. Allume le PC et appuie **plusieurs fois sur `Suppr`** dès l'allumage
2. Le BIOS (**Click BIOS X**) s'ouvre en **EZ Mode**. Appuie sur **`F7`** pour passer en **Advanced** : les menus `System Status`, `Advanced`, `Overclocking`, `Security`, `Boot`, `Save & Exit` apparaissent sur la gauche
3. Navigation : souris, ou flèches + `Entrée` pour ouvrir un menu, `Échap` pour remonter d'un niveau
4. **Un réglage introuvable ?** Clique sur l'icône **loupe** en haut à droite et tape son nom (`SVM`, `IOMMU`…) : le BIOS t'y emmène directement

### 1.0 D'abord : mettre le BIOS à jour

Ta carte est livrée avec le BIOS **1A50 du 29/04/2025**. **Mets-le à jour avant de faire les réglages** : une mise à jour efface tous les réglages, autant ne les faire qu'une fois. Une version récente apporte aussi les correctifs AMD et les certificats Secure Boot de 2023.

☐ Sur un autre PC : [page support MSI](https://www.msi.com/Motherboard/MAG-X870-TOMAHAWK-WIFI/support) → *BIOS* → dernière version → dézippe le fichier sur une **clé USB formatée en FAT32**
☐ Clé branchée, dans le BIOS : loupe → **`M-Flash`** → *Yes* (le PC redémarre dans l'outil) → choisis le fichier → patiente **sans couper le courant** (5 à 10 min, plusieurs redémarrages)

### Les réglages, dans cet ordre

> 🔍 **Chemins vérifiés sur ta capture de Click BIOS X** pour les lignes marquées ✅. Pour les autres, l'emplacement dépend de la version du BIOS : passe par la **loupe**.

| # | Réglage | Chemin | Valeur | Pourquoi |
|--:|:-|:-|:-|:-|
| 1 | **EXPO** | ✅ `Overclocking` → section *DRAM Setting* → **`A-XMP`** (c'est le nom MSI d'EXPO) | **`Profile 1`** | RAM à 5200 (aujourd'hui elle tourne à **4800**) |
| 2 | **SVM Mode** | `Overclocking` → **`Advanced CPU Configuration`** (sinon loupe : **`SVM`**) | **`Enabled`** | VM, WSL2, Docker, émulateurs Android |
| — | **X3D Gaming Mode** | ✅ `Overclocking` → section *CPU Setting* | **Laisse `Disabled`** | Il coupe des cœurs pour les jeux ; le 9950X3D2 a le cache 3D sur ses deux groupes de cœurs, ce mode ne lui sert pas |
| 3 | **IOMMU** | Loupe : **`IOMMU`** (dans `AMD CBS` → `NBIO Common Options`) | **`Enabled`** | Protection DMA, sans inconvénient |
| 4 | **Above 4G Decoding** | ✅ `Advanced` → **`PCIe Subsystem Settings`** | **`Enabled`** | Prérequis du réglage suivant |
| 5 | **Re-Size BAR Support** | Même menu, **juste en dessous** (invisible tant que le 4 est désactivé) | **`Enabled`** | Performances GPU |
| 6 | **ErP Ready** | ✅ `Advanced` → **`Power Management Setup`** | **`Disabled`** | Réveil à distance ([étape 18](#étape-18--réveiller-le-pc-à-distance)) |
| 7 | **Resume By PCI-E Device** | ✅ `Advanced` → **`Wake Up Event Setup`** | **`Enabled`** | Idem |
| 8 | **TPM** | `Security` → `Trusted Computing` → `Security Device Support` | **`Enabled`**, puis `AMD fTPM switch` → **`AMD CPU fTPM`** | Windows 11 + anti-triche |
| 9 | **Secure Boot** | `Security` → `Secure Boot` | **`Enabled`**, `Secure Boot Mode` → **`Standard`** | Exigé par l'anti-triche d'EA FC |
| — | **BIOS UEFI/CSM Mode** | ✅ `Advanced` | **`UEFI`** (déjà bon) | Obligatoire pour Secure Boot |

Puis **`F10`** → *Yes* : sauvegarde et redémarre. Le premier démarrage après EXPO peut rester **plusieurs minutes sur un écran noir** (entraînement de la mémoire) : n'éteins pas.

> 🖥️ **Écrans branchés sur la carte graphique**, pas sur les sorties HDMI/DP de la carte mère. Pas besoin de toucher au réglage iGPU.

> ⚠️ **Si Secure Boot affiche « Secure Boot Violation » au démarrage de la clé Windows**, le BIOS est trop ancien pour les certificats Microsoft de 2023 : mets-le à jour via **M-Flash** (`Settings` → `M-Flash`, fichier sur la [page support MSI](https://www.msi.com/Motherboard/MAG-X870-TOMAHAWK-WIFI/support), sur une clé USB). **Une mise à jour efface tous les réglages : refais ce tableau ensuite.**

> 🎥 [Visite guidée du BIOS de ta carte exacte](https://www.youtube.com/watch?v=BVksLXzXMFs) : pour voir les écrans avant d'y aller.

### ✅ Vérifier
☐ La RAM affiche **96 Go à 5200** dans le BIOS
☐ Après Windows : Gestionnaire des tâches → Performances → Processeur → **Virtualisation : Activé**

---

## Étape 2 — Windows 11

☐ Démarre sur la clé (**F11** = menu de démarrage MSI)
☐ Au choix du disque : **supprime toutes les partitions du SN850X 4 To** (celles de Proxmox), installe sur l'espace non alloué
☐ Édition **Pro** (indispensable pour Hyper-V et BitLocker)

> 💡 Une seule partition C: suffit. Les dossiers `C:\VMs` et `C:\AI` rangent le reste.

> 🔐 **BitLocker** s'active souvent tout seul. Garde-le (le PC contiendra des données client), mais **sauvegarde la clé de récupération** hors du PC : `manage-bde -protectors -get C:` dans un terminal admin.

---

## Étape 3 — Pilotes et outils de dev

☐ **AMD Adrenalin** (dernière version) : [amd.com/support](https://www.amd.com/fr/support/download/drivers.html). Ce pilote fournit aussi ce qu'il faut à LM Studio et ComfyUI
☐ **Chipset AMD** : même page, section chipsets AM5
☐ Windows Update jusqu'à « à jour »

> 💻 **Les deux lignes ci-dessus sont pour le futur PC AMD.** Sur le laptop actuel (GPU Intel/NVIDIA), ne s'appliquent pas.

Puis, **PowerShell en admin**, tout le reste en une fois — cette liste installe sur le **PC neuf**, elle reste complète même si tu as déjà certains de ces outils sur le laptop :

```powershell
winget install --id Microsoft.PowerShell; winget install --id Microsoft.WindowsTerminal
winget install --id Git.Git; winget install --id Microsoft.VisualStudioCode
winget install --id OpenJS.NodeJS.LTS; winget install --id astral-sh.uv
winget install --id Docker.DockerDesktop; winget install --id ElementLabs.LMStudio
winget install --id Google.Chrome; winget install --id 7zip.7zip
```

> `uv` gère Python et ses versions : `uv python install 3.12`. Pas besoin d'installer Python à part.

☐ Claude Code : `npm install -g @anthropic-ai/claude-code`

### Outils du laptop à reproduire sur le PC neuf

Repérés sur le laptop le 10/12/2026 — pas encore dans la liste ci-dessus, mais utilisés au quotidien :

```powershell
winget install --id GitHub.cli; winget install --id GitHub.GitHubDesktop
winget install --id Postman.Postman; winget install --id AgileBits.1Password
winget install --id Bitwarden.Bitwarden; winget install --id Obsidian.Obsidian
winget install --id Insecure.Nmap; winget install --id WiresharkFoundation.Wireshark
winget install --id PortSwigger.BurpSuite.Community
winget install --id Hashicorp.Vagrant; winget install --id MiKTeX.MiKTeX
winget install --id Gyan.FFmpeg; winget install --id GnuPG.GnuPG
winget install --id Graphviz.Graphviz; winget install --id BurntSushi.ripgrep.MSVC
winget install --id Microsoft.VisualStudio.2022.BuildTools
winget install --id OpenVPNTechnologies.OpenVPNConnect
```

☐ **Caido** et ☐ **GlobalProtect** : pas de paquet winget, installeur manuel (sites des éditeurs)
☐ **VirtualBox** : pas nécessaire — [étape 5](#étape-5--vmware-workstation--réseau-du-lab) choisit VMware Workstation à la place

> Nmap, Wireshark, Burp Suite tournaient jusqu'ici dans la Kali ([étape 6](#étape-6--template-kali--clones-par-mission)). Les avoir aussi en natif sur Windows sert pour les missions où la cible n'est pas sur le LAN segment isolé (ex. test externe via le VPN du client, [étape 19.3](#193-le-vpn-du-client-ou-un-vpn-commercial)).

Navigateurs, communication et utilitaires, aussi présents sur le laptop :

```powershell
winget install --id Brave.Brave; winget install --id Opera.Opera
winget install --id Mozilla.Firefox.DeveloperEdition
winget install --id Discord.Discord; winget install --id OpenWhisperSystems.Signal
winget install --id Telegram.TelegramDesktop; winget install --id SlackTechnologies.Slack
winget install --id Zoom.Zoom.EXE; winget install --id Mozilla.Thunderbird
winget install --id Notion.Notion; winget install --id VideoLAN.VLC
winget install --id ShareX.ShareX; winget install --id Microsoft.PowerToys
winget install --id Notepad++.Notepad++
```

☐ **Android Studio**, **Genymotion**, **BlueStacks** : seulement si tu testes des applis mobiles — `winget install --id Google.AndroidStudio` / `--id Genymobile.Genymotion` / `--id BlueStack.BlueStacks`

> WhatsApp, Messenger, Snapchat et les lanceurs de jeux (Battle.net, EA app) sont restés volontairement hors de cette liste : apps personnelles, à réinstaller depuis le Microsoft Store ou leur site au besoin, sans rapport avec le poste de dev/pentest/IA.

---

## Étape 4 — WSL2 + Docker Desktop

```powershell
wsl --install -d Ubuntu-24.04
```

Redémarre, crée ton utilisateur Ubuntu.

**Limite la RAM de WSL** (sinon il peut prendre jusqu'à la moitié des 96 Go). Crée `C:\Users\medka\.wslconfig` :

```ini
[wsl2]
memory=24GB
processors=12
```

Puis `wsl --shutdown` pour appliquer.

☐ Lance **Docker Desktop** → Settings → General : **Use the WSL 2 based engine** coché
☐ Settings → Resources → WSL integration : active **Ubuntu-24.04**

> 📄 **Licence :** Docker Desktop est gratuit pour un usage perso et pour les entreprises de **moins de 250 salariés et 10 M$ de chiffre d'affaires**. Un indépendant est couvert.

### ✅ Vérifier
```powershell
docker run --rm hello-world
wsl -l -v          # Ubuntu-24.04 en VERSION 2
```

> **VM et Docker en même temps : oui.** WSL2 active l'hyperviseur Windows ; VMware Workstation 17 s'y greffe automatiquement (mode « Windows Hypervisor Platform »). Les deux tournent ensemble. Le coût : les VM VMware sont un peu moins rapides qu'en mode exclusif, sans gêne pour Kali.

---

## Étape 5 — VMware Workstation + réseau du lab

**Pourquoi VMware plutôt qu'Hyper-V :** clones liés en deux clics, passthrough USB simple (adaptateurs Wi-Fi d'audit, téléphones de test), images Kali officielles prêtes à l'emploi, segments réseau isolés.

☐ **VMware Workstation Pro**, gratuit depuis fin 2024 (compte Broadcom requis) : [support.broadcom.com](https://support.broadcom.com) → *VMware Cloud Foundation* → *My Downloads* → *VMware Workstation Pro*
☐ Edit → Preferences → Workspace : dossier des VM **`C:\VMs`**

### Le plan réseau du lab (remplace les VLAN d'OPNsense)

| Réseau VMware | Rôle | Internet |
|:-|:-|:-|
| **VMnet8 (NAT)** | Carte 1 de Kali : mises à jour, outils | ✅ |
| **LAN Segment `lab-targets`** | Kali (carte 2) + cibles | ❌ **Jamais** : aucun routeur sur un LAN segment |
| **LAN Segment `lab-ad`** | Kali (carte 3) + domaine AD de test | ❌ **Jamais** |

Création : n'importe quelle VM → Settings → Network Adapter → **LAN segment** → bouton **LAN Segments…** → Add.

> 🔒 **Un LAN segment n'a ni DHCP ni passerelle.** Les cibles y sont vraiment coupées d'Internet et de ta maison. C'est plus simple et plus sûr que l'ancien plan VLAN. Donne des IP fixes (ex. `10.20.0.0/24` pour `lab-targets`, `10.30.0.0/24` pour `lab-ad`).

> ⚠️ **Ne mets jamais une cible sur VMnet0 (Bridged).** Elle serait sur le réseau de ta maison.

---

## Étape 6 — Template Kali + clones par mission

### 6.1 Le template

☐ Télécharge l'**image VMware** de Kali (pas l'ISO) : [kali.org/get-kali → Virtual Machines](https://www.kali.org/get-kali/#kali-virtual-machines)
☐ Extrais l'archive `.7z` dans `C:\VMs\kali-golden`, ouvre le `.vmx` (identifiants `kali` / `kali`)
☐ Settings : **8 Go RAM, 4 cœurs**, 3 cartes réseau : NAT, `lab-targets`, `lab-ad`
☐ Dans Kali : `passwd`, puis `sudo apt update && sudo apt full-upgrade -y`
☐ Installe tes outils et tes configs perso (**aucune donnée client, aucune clé, aucun credential**)
☐ Nettoie avant de figer : **mêmes commandes qu'à l'étape 6.3** de l'[ancien guide](Guide%20Installation%20Lab.md#63-nettoyer-avant-de-figer) (identifiant machine, clés SSH, historique)
☐ Éteins → VM → Snapshot → **Take Snapshot** : `golden-AAAA-MM`

### 6.2 Une mission = un clone lié

☐ Clic droit sur `kali-golden` → Manage → **Clone** → *An existing snapshot* (`golden-…`) → **Create a linked clone** → nom `mission-client-AAAAMM`
☐ Snapshot avant chaque phase risquée
☐ Fin de mission : exporte les livrables → clic droit → Manage → **Delete from Disk**

> Le clone lié pèse quelques Go au lieu de 80. **Ne démarre jamais le template lui-même**, et ne le supprime pas tant qu'un clone en dépend.

---

## Étape 7 — Les cibles

Les procédures de l'[étape 7 de l'ancien guide](Guide%20Installation%20Lab.md#étape-7--les-cibles) restent valables, avec une différence : **importe dans VMware** (File → Open sur le `.ova` ou le `.vmx`) au lieu de Proxmox, et branche la carte réseau sur `lab-targets`.

| Cible | Format | Réseau |
|:-|:-|:-|
| Metasploitable 2 | `.vmx` natif VMware | `lab-targets` |
| VulnHub | `.ova` → File → Open | `lab-targets` |
| DVWA, Juice Shop… | **Docker** (plus rapide qu'une VM) | voir encadré |
| Domaine AD de test | [GOAD](https://github.com/Orange-Cyberdefense/GOAD), provider **vmware** | `lab-ad` |

> 🐳 **Cibles web en Docker** : `docker run -d -p 127.0.0.1:3000:3000 bkimminich/juice-shop`. Le `127.0.0.1:` est important : sans lui, la cible vulnérable est joignable **par tout ton réseau local**.

> GOAD est gourmand (5 VM Windows, ~40 Go RAM). Avec 96 Go, ça passe, mais **pas en même temps qu'un gros modèle chargé en RAM** ([9.2](#92-les-modèles)).

---

## Étape 8 — FIFA et l'anti-triche

Lance d'abord EA FC normalement. L'anti-triche d'EA tolère en général l'hyperviseur Windows (WSL/Docker activés). **Si et seulement si** le jeu refuse de démarrer, crée une entrée de démarrage sans hyperviseur. Terminal **admin** :

```powershell
bcdedit /copy "{current}" /d "Windows - Jeu (sans hyperviseur)"
# la commande renvoie un {GUID} : utilise-le ci-dessous
bcdedit /set "{GUID}" hypervisorlaunchtype off
```

Au redémarrage, Windows te propose les deux entrées. Dans l'entrée « Jeu », WSL, Docker et les VM ne démarrent pas : c'est normal. Ton installation reste la même.

---

## Étape 9 — LM Studio et les modèles

**Pourquoi LM Studio plutôt qu'Ollama :** sur une carte AMD sous Windows, son moteur **Vulkan** est le plus fiable (Ollama retombe parfois en silence sur le CPU), il sait **placer les experts d'un modèle MoE en RAM** (indispensable pour exploiter tes 96 Go), et il expose les API **OpenAI** *et* **Anthropic**, donc Claude Code peut s'y brancher directement.

### 9.1 Réglages

☐ Settings → **Runtime** : *Vulkan llama.cpp*, GPU = **RX 7900 XTX** (pas l'iGPU)
☐ Settings → dossier des modèles : `C:\AI\models`
☐ Onglet **Developer** → *Start server* (port **1234**) · active **Serve on Local Network** (nécessaire pour Docker, [étape 12](#étape-12--open-webui--accès-internet)) · active **Just-in-Time model loading**
☐ Settings → *Run LLM server on login* : le serveur démarre avec Windows

> 🔥 Quand Windows demande l'autorisation du pare-feu pour LM Studio : **Réseaux privés uniquement**.

### 9.2 Les modèles

> 📅 **Repérés le 10/12/2026 dans des guides tiers, non mesurés sur ta machine.** Les modèles ouverts changent tous les 2-3 mois : vérifie dans l'onglet *Discover* de LM Studio qu'il n'existe pas plus récent dans la même famille. Prends du **GGUF Q4_K_M** (ou Q5 si ça rentre).

| Rôle | Modèle | Taille | Où il tourne | Pour |
|:-|:-|--:|:-|:-|
| ⚡ **Rapide** | **Qwen3-Coder-30B-A3B-Instruct** (MoE, 3B actifs) | ~18 Go | 100 % GPU | Agent de code au quotidien, complétion, petites tâches |
| 🎯 **Qualité** | **Qwen3.8-27B** (dense) | ~18 Go | 100 % GPU | Code difficile, revue, architecture. Plus lent que le « rapide » |
| 🧠 **Gros cerveau** | **gpt-oss-120b** (MoE, MXFP4) | ~63 Go | GPU + **experts en RAM** | Réflexion longue, analyse. Lent mais bien plus large |
| 🔓 **Sans refus** | Variante **abliterated / heretic** de Qwen3.8-27B | ~18 Go | 100 % GPU | Bug bounty, exploits, PoC ([étape 11](#étape-11--bug-bounty--le-modèle-sans-refus-dans-une-cage)) |

**Réglages de chargement** (clic sur le modèle → engrenage) :

| Paramètre | Valeur | Pourquoi |
|:-|:-|:-|
| Context length | **32 768** au départ, 65 536 si la VRAM le permet | Un agent de code lit beaucoup de fichiers : en dessous de 32k, il oublie |
| GPU offload | Max | |
| K/V cache quantization | **Q8_0** | Divise par ~2 la mémoire du contexte, perte négligeable |
| gpt-oss-120b uniquement : *Force model expert weights onto CPU* | **On** | Les experts vont en RAM, le reste en VRAM. C'est ce qui rend un modèle de 120B utilisable avec 24 Go |

### 9.3 Sois lucide sur le niveau

**Aucun de ces modèles n'égale Claude Opus ou GPT-5 sur une tâche longue et multi-fichiers.** Ils sont bons sur des tâches bornées : écrire une fonction, un test, un script, corriger une erreur, expliquer du code. La stratégie qui marche :

| Tâche | Qui |
|:-|:-|
| Plan, architecture, bug coriace, refonte de plusieurs fichiers | **Claude Code (Anthropic)** |
| Exécution du plan, tests, boilerplate, petites corrections, doc | **Local** |
| Tout ce qui touche des données client ou du code sous NDA | **Local** (rien ne sort du PC) |

C'est ce partage qui résout ton problème de quota, plus que le remplacement complet.

### 9.4 Ne pas saturer la VRAM

Developer → réglages du serveur → **Auto-evict / TTL** : un modèle inutilisé depuis 10 min est déchargé. Avant une session ComfyUI ou GOAD : `lms unload --all`.

### ✅ Vérifier
```powershell
lms ls                                   # les modèles téléchargés
lms load qwen3-coder-30b-a3b-instruct    # nom exact : celui affiché par lms ls
curl http://localhost:1234/v1/models
```
Dans LM Studio, la fenêtre de chat affiche les **tokens/s**. Note-les : c'est ton benchmark de référence. Si c'est très lent, vérifie que la 7900 XTX (pas l'iGPU) est sélectionnée dans le Runtime.

---

## Étape 10 — Agent de code local

### 10.1 Claude Code branché sur le modèle local

Tu gardes l'outil que tu connais : seul le modèle change. LM Studio expose l'API Anthropic depuis janvier 2026.

Ajoute à ton profil PowerShell (`notepad $PROFILE`) :

```powershell
function claude-local {
    $env:ANTHROPIC_BASE_URL = "http://localhost:1234"
    $env:ANTHROPIC_AUTH_TOKEN = "lmstudio"   # LM Studio ignore la clé
    $env:ANTHROPIC_MODEL = "qwen3-coder-30b-a3b-instruct"
    $env:ANTHROPIC_DEFAULT_OPUS_MODEL = $env:ANTHROPIC_MODEL
    $env:ANTHROPIC_DEFAULT_SONNET_MODEL = $env:ANTHROPIC_MODEL
    $env:ANTHROPIC_DEFAULT_HAIKU_MODEL = $env:ANTHROPIC_MODEL
    claude @args
    Remove-Item Env:ANTHROPIC_* -ErrorAction SilentlyContinue  # le prochain `claude` repart chez Anthropic
}
```

- `claude` → Anthropic, comme aujourd'hui
- `claude-local` → ton GPU, gratuit et illimité

> Pour la version « qualité », copie la fonction en `claude-local-q` avec `qwen3.8-27b` (nom exact : `lms ls`).

### 10.2 L'alternative : OpenCode

[OpenCode](https://opencode.ai) est un agent de code en terminal pensé dès le départ pour les modèles locaux : ses prompts système sont plus courts, ce qui convient mieux à un contexte de 32k. Si `claude-local` s'emmêle (appels d'outils ratés, boucles), essaie-le : `npm i -g opencode-ai`, puis déclare LM Studio comme fournisseur (`http://localhost:1234/v1`).

---

## Étape 11 — Bug bounty : le modèle sans refus, dans une cage

### 11.1 Ce que « sans refus » change vraiment

Les études de 2026 sur les modèles *abliterated* montrent que **leur capacité à trouver des vulnérabilités est la même** que celle du modèle d'origine. La différence est ailleurs : **ils vont jusqu'au PoC et à l'exploit fonctionnel** au lieu de s'arrêter. Pour la lecture de code source et le tri de vulnérabilités, le modèle « qualité » standard suffit souvent. Garde le sans refus pour l'écriture d'exploits.

### 11.2 Choisir et télécharger sans se faire piéger

Des modèles **piégés** circulent sur Hugging Face, et un modèle de sécurité est une cible de choix.

☐ **Format GGUF uniquement** (jamais de `.bin` / pickle, qui peut exécuter du code au chargement)
☐ Uniquement des publieurs connus avec un historique (beaucoup de modèles, de téléchargements, une fiche détaillée)
☐ Cherche dans LM Studio *Discover* : `qwen3.8 27b abliterated` ou `heretic`

### 11.3 La cage

Un modèle sans refus, avec un shell, un navigateur et Internet, **exécute aussi les instructions cachées dans le code ou la page qu'il lit** (*prompt injection*). Le code d'une cible de bug bounty est exactement le genre de contenu qui peut en contenir.

| Règle | Comment |
|:-|:-|
| **L'agent tourne dans la VM Kali de la mission, pas sur Windows** | OpenCode ou Claude Code installé dans le clone Kali, pointé vers `http://<IP-de-ton-PC>:1234` |
| Aucun credential personnel dans cette VM | Pas ton GitHub perso, pas tes cookies, pas tes clés SSH |
| **Le périmètre est dans le prompt et dans tes mains** | L'agent propose, **tu lances** les scans actifs. Un agent qui sort du scope, c'est **toi** qui te fais bannir du programme |
| Code source à auditer | Copié dans la VM, jamais un dépôt cloné avec tes accès en écriture |

> IP du PC vue depuis Kali (réseau NAT VMware) : la passerelle VMnet8, généralement `192.168.x.2`. Plus simple : `ipconfig` sous Windows → adresse de la carte **VMware Network Adapter VMnet8** (`.1`).

---

## Étape 12 — Open WebUI + accès Internet

Ton « ChatGPT local » : interface web, historique, documents, **recherche web**, génération d'images via ComfyUI, tous tes modèles dans un menu déroulant.

```powershell
docker run -d -p 127.0.0.1:3000:8080 --add-host=host.docker.internal:host-gateway `
  -v open-webui:/app/backend/data --name open-webui --restart always `
  ghcr.io/open-webui/open-webui:main
```

☐ Ouvre http://localhost:3000, crée le compte admin
☐ Admin Panel → Settings → **Connections** → OpenAI API : `http://host.docker.internal:1234/v1`, clé `lmstudio`
☐ Admin Panel → Settings → **Web Search** : active, moteur **DuckDuckGo** (aucune clé à créer)

Pour un benchmark : active l'icône 🌐 dans la conversation, puis « compare les prix actuels de X, Y, Z ». Le modèle cherche, lit les pages et cite ses sources.

> **Internet pour tes modèles, bonne idée ?** Oui pour la **recherche** (lecture seule, tu vois les sources). La prudence de l'[étape 11.3](#113-la-cage) s'applique dès que le modèle peut **agir** : shell, navigateur connecté à tes comptes.
>
> Si DuckDuckGo limite tes requêtes, l'étape suivante est **SearXNG** en Docker (moteur de recherche auto-hébergé). Inutile d'y aller d'emblée.

---

## Étape 13 — Navigateur piloté par l'IA

L'équivalent de Claude in Chrome : **[Playwright MCP](https://github.com/microsoft/playwright-mcp)** (Microsoft). C'est un serveur MCP, donc il marche avec Claude Code, `claude-local`, OpenCode et LM Studio.

```powershell
claude mcp add playwright -s user -- cmd /c npx @playwright/mcp@latest
```

(`-s user` : disponible dans tous tes projets, en local comme chez Anthropic.)

| Mode | Lancement | Usage |
|:-|:-|:-|
| **Navigateur séparé** (par défaut) | `npx @playwright/mcp@latest` | Tests, scraping, automatisation : **profil vierge, sans tes comptes**. À privilégier |
| **Ton vrai Chrome** | ajoute `--extension` + l'extension *Playwright MCP Bridge* | Comme Claude in Chrome : il agit dans tes onglets **avec tes sessions**. À réserver aux modèles de confiance, **jamais au modèle sans refus** |

Alternative : **Chrome DevTools MCP** (Google), `cmd /c npx chrome-devtools-mcp@latest`, plus fort pour le débogage front (console, réseau, performances).

> Les modèles locaux sont nettement moins fiables que Claude pour piloter un navigateur sur 20 étapes. Donne-leur des tâches courtes et précises (« ouvre X, remplis le formulaire, fais une capture »), pas « fais mon benchmark de A à Z ».

---

## Étape 14 — Images : ComfyUI

☐ **ComfyUI Desktop** ([comfy.org](https://www.comfy.org/download)), version ≥ 0.7.0 : prise en charge officielle d'AMD ROCm sous Windows. À l'installation, choisis **AMD**
☐ Dossier des modèles : `C:\AI\comfyui`

| Besoin | Modèle | Remarque |
|:-|:-|:-|
| Générer, avec du **texte lisible** dans l'image | **Qwen-Image** | Le meilleur open source pour le texte |
| **Modifier** une image (« enlève ça », « change le fond ») | **Qwen-Image-Edit** | Si l'image sort noire ou bruitée : force le *dtype* en `fp32` dans le nœud de chargement |
| Photoréalisme | FLUX.1 / FLUX.2 [dev] en **GGUF Q4-Q5** | FLUX.2 complet (32B) dépasse 24 Go : version quantifiée obligatoire |

Pars des **Templates** intégrés à ComfyUI (menu Workflow → Browse Templates) : ils téléchargent les bons fichiers aux bons endroits.

☐ Pour générer depuis le chat : Open WebUI → Admin → Settings → **Images** → moteur ComfyUI, URL `http://host.docker.internal:8188` (lance ComfyUI avec `--listen`)

> 🎯 **Honnêtement :** pour suivre une consigne complexe ou retoucher une image en langage naturel, **ChatGPT reste devant**. Le local gagne sur la confidentialité, l'absence de censure sur des sujets légitimes et le volume illimité.

---

## Étape 15 — Présentations PowerPoint

**Il n'existe pas d'équivalent local à ChatGPT ou Claude pour sortir un PowerPoint soigné.** Les modèles locaux savent écrire le contenu, pas faire la mise en page.

| Option | Qualité | Effort |
|:-|:-|:-|
| **Garde ChatGPT** (ou Claude) pour les decks | ⭐⭐⭐ | Aucun |
| Modèle local → Markdown **[Marp](https://marp.app)** → `.pptx` (`npx @marp-team/marp-cli deck.md --pptx`) | ⭐⭐ sobre, propre | Faible : bon pour les rapports de pentest récurrents |

**Recommandation :** garde **un** abonnement web (ChatGPT) pour les images exigeantes et les présentations. Fais tourner en local tout ce qui consomme beaucoup (code, audit, recherche). C'est ce qui donne le meilleur résultat pour le moins de dépense.

---

## Étape 16 — Sauvegardes

L'ancienne remarque reste vraie : **un seul SSD, donc aucune sauvegarde tant que rien n'est copié ailleurs.**

| Quoi | Où | Comment |
|:-|:-|:-|
| Code | GitHub / GitLab | `git push`, tout simplement |
| Documents | OneDrive | Déjà en place |
| Template Kali + livrables de mission | Disque USB externe | VM éteinte → copie du dossier `C:\VMs\kali-golden` |
| Clé BitLocker | Hors du PC (compte Microsoft ou papier) | [Étape 2](#étape-2--windows-11) |

Les modèles et les conteneurs **ne se sauvegardent pas** : ils se retéléchargent.

> 🔐 Livrables client : sur le disque externe **chiffré** (BitLocker To Go : clic droit sur le lecteur → Activer BitLocker).

---

# PARTIE 2 — Accès distant et socle SOC

## 🗺 Le schéma

```
 Toi à Alger (PC portable de voyage, téléphone)
        │  Tailscale : WireGuard chiffré de bout en bout, MFA, aucun port ouvert sur la Livebox
        ▼
 ┌─────────────── tailnet (100.x.x.x) ───────────────┐
 │ tag:infra   pc-principal ...... RDP (Windows)     │
 │             pve2 .............. Proxmox + réveil  │
 │             wazuh ............. tableau de bord   │
 │ tag:mission mission-xxx ....... SSH / RDP (Kali)  │──▶ VPN du client (split tunnel)
 └───────────────────────────────────────────────────┘
        │  logs sur le réseau de la maison (192.168.1.x)
        ▼
 Portable i7 (pve2) ── VM wazuh 192.168.1.30 ◀── agents : PC Windows, Kali, pve2, portable de voyage
```

**Pourquoi Tailscale plutôt que le WireGuard maison de l'ancien guide (étape 14) :**

| | Tailscale (maintenant) | WireGuard sur OPNsense (plus tard, si tu veux) |
|:-|:-|:-|
| Prérequis | Aucun | OPNsense en place, DNS dynamique, redirection de port |
| Port ouvert chez toi | **Aucun** | UDP 51820 exposé |
| Réseau qui bloque l'UDP (hôtel, 4G algérienne bridée) | Bascule seule sur des relais HTTPS (443) | Ne passe pas |
| Dépendance | Service tiers (le trafic reste chiffré de bout en bout, mais Tailscale gère l'annuaire) | Aucune |

Gratuit en usage perso. Si un jour tu veux te passer du service tiers : **Headscale** (serveur de coordination auto-hébergé) ou le WireGuard de la Partie C.

> 🌍 **Avant de travailler depuis l'Algérie sur une mission :** consulter des données client depuis un pays hors UE est un **transfert de données** au sens du RGPD (l'Algérie n'a pas de décision d'adéquation). Vérifie que ton contrat ou ta lettre de mission l'autorise, sinon demande un accord écrit. Les données restent sur ta VM en France, mais ce qui s'affiche à l'écran compte aussi.

> 💡 **Avantage caché :** tes tests partent **de chez toi**, avec ton IP Orange. C'est elle que les clients mettent en liste blanche, où que tu sois.

---

## Étape 17 — Le réseau privé Tailscale

### 17.1 Le compte

☐ Crée le tailnet sur [tailscale.com](https://tailscale.com) avec un compte (Google, Microsoft ou GitHub) **protégé par MFA**. Ce compte est désormais la clé de ton lab
☐ Admin console → Settings → **Device approval** : activé (un nouvel appareil attend ton accord avant de rejoindre)

### 17.2 Les règles d'accès

Admin console → **Access controls**, remplace tout par :

```json
{
  "tagOwners": {
    "tag:infra":   ["autogroup:admin"],
    "tag:mission": ["autogroup:admin"]
  },
  "grants": [
    // Tes appareils personnels → l'infrastructure : RDP, SSH, Wazuh, Proxmox, agents Wazuh
    {"src": ["autogroup:member"], "dst": ["tag:infra"],   "ip": ["22", "443", "3389", "8006", "1514", "1515"]},
    // Tes appareils personnels → les VM de mission : SSH et RDP uniquement
    {"src": ["autogroup:member"], "dst": ["tag:mission"], "ip": ["22", "3389"]}
    // Rien d'autre. Une VM de mission (exposée au réseau d'un client) ne peut joindre AUCUNE autre machine.
  ]
}
```

C'est la traduction des règles de l'ancienne architecture : le trafic distant est identifié, et une machine de mission compromise ne voit rien d'autre que ce qu'elle doit voir.

> ⚠️ **N'active jamais *subnet router* ni *exit node* sur une VM de mission.** Ce serait un pont entre le réseau du client et ton tailnet.

### 17.3 Installer sur chaque machine

| Machine | Installation | Tag |
|:-|:-|:-|
| **PC principal** (Windows) | `winget install --id tailscale.tailscale` → icône de la barre des tâches → connexion → menu **Preferences → Run unattended** ✅ (actif avant toute ouverture de session, indispensable après un réveil à distance) | `tag:infra` |
| **pve2** (portable, hôte Proxmox) | `curl -fsSL https://tailscale.com/install.sh \| sh` puis `tailscale up` | `tag:infra` |
| **VM wazuh** | idem | `tag:infra` |
| **PC de voyage, téléphone** | Application Tailscale | aucun (ce sont tes appareils) |

Appliquer un tag : Admin console → Machines → `…` → **Edit ACL tags**. Une machine taguée n'expire plus et n'appartient plus à ton compte, c'est voulu pour des serveurs.

☐ Sur chaque machine `tag:infra` : Machines → `…` → **Disable key expiry** (sinon tu perds l'accès au bout de 180 jours, depuis l'étranger)

### 17.4 Le bureau à distance de Windows

PowerShell admin, sur le PC principal :

```powershell
# Active RDP avec authentification réseau (NLA)
Set-ItemProperty "HKLM:\System\CurrentControlSet\Control\Terminal Server" fDenyTSConnections 0
Set-ItemProperty "HKLM:\System\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp" UserAuthentication 1
# RDP accepté uniquement depuis le tailnet, jamais depuis la maison ou Internet
Enable-NetFirewallRule -Group "@FirewallAPI.dll,-28752"
Set-NetFirewallRule -Group "@FirewallAPI.dll,-28752" -RemoteAddress 100.64.0.0/10
```

### ✅ Vérifier
Depuis ton téléphone **en 4G, Wi-Fi coupé** (c'est la situation « à l'étranger ») :
☐ Application Tailscale : `pc-principal`, `pve2`, `wazuh` apparaissent **connectés**
☐ Client **Windows App** (ex-Bureau à distance) → `pc-principal` → la session Windows s'ouvre
☐ Navigateur → `https://wazuh` → le tableau de bord Wazuh s'affiche

---

## Étape 18 — Réveiller le PC à distance

Le PC principal ne reste pas allumé jour et nuit. Le portable (`pve2`, allumé en permanence) le réveille.

**BIOS du PC principal :** déjà fait si tu as suivi l'[étape 1](#étape-1--bios), réglages 6 et 7 (**ErP Ready** désactivé, sinon la carte réseau n'est plus alimentée quand le PC est éteint ; **Resume By PCI-E Device** activé).

**Windows**, Gestionnaire de périphériques → carte réseau Ethernet → Propriétés :

☐ Onglet **Avancé** → *Wake on Magic Packet* : **Enabled**
☐ Onglet **Gestion de l'alimentation** → ✅ *Autoriser ce périphérique à sortir l'ordinateur du mode veille* + ✅ *Seul un paquet magique…*
☐ Désactive le démarrage rapide, qui empêche souvent le réveil depuis l'arrêt complet : `powercfg /h off` (admin)
☐ Relève la **MAC** de la carte : `getmac /v`

**Sur pve2 :**
```bash
apt install -y wakeonlan
```

**Depuis Alger :**
```bash
ssh root@pve2 wakeonlan AA:BB:CC:DD:EE:FF
```

Une minute plus tard, `pc-principal` repasse en ligne dans Tailscale (grâce à *Run unattended*) → RDP.

> 🔐 **BitLocker ne bloque pas** tant qu'il déverrouille par le TPM seul (réglage par défaut). Si tu ajoutes un **code PIN au démarrage**, tu ne pourras plus redémarrer le PC à distance. Choisis en connaissance de cause.

### ✅ Vérifier
☐ Éteins le PC → depuis le téléphone en 4G, la commande `wakeonlan` via `pve2` → le PC redémarre et apparaît dans Tailscale

---

## Étape 19 — Kali joignable de partout + VPN client

### 19.1 Dans le template Kali (à faire avant le nettoyage de l'étape 6.1)

```bash
# Accès distant : SSH + bureau à distance pour les outils graphiques (Burp…)
sudo apt install -y openssh-server xrdp openvpn wireguard-tools
sudo systemctl enable ssh xrdp
# Tailscale installé mais PAS connecté : chaque clone aura sa propre identité
curl -fsSL https://tailscale.com/install.sh | sh
```

☐ Mets ta clé SSH publique dans `~/.ssh/authorized_keys`, puis dans `/etc/ssh/sshd_config` : `PasswordAuthentication no`

> ⚠️ Si tu as déjà connecté Tailscale dans le template : `sudo tailscale logout && sudo rm -f /var/lib/tailscale/tailscaled.state` avant de figer. Sinon tous les clones partagent la même identité.

### 19.2 Une clé par mission, éphémère

Admin console → Settings → **Keys** → *Generate auth key* :

| Option | Valeur | Pourquoi |
|:-|:-|:-|
| Reusable | ❌ | Une clé = une VM |
| Expiration | 1 jour | Une clé volée ne sert à rien demain |
| **Ephemeral** | ✅ | La VM disparaît du tailnet quand tu la détruis |
| Tags | `tag:mission` | Les règles de l'étape 17.2 s'appliquent |

Dans le clone de mission :
```bash
sudo tailscale up --auth-key=tskey-auth-XXXX --hostname=mission-client-202612
```

Depuis Alger : `ssh kali@mission-client-202612` ou RDP vers `mission-client-202612`.

### 19.3 Le VPN du client (ou un VPN commercial)

**La règle d'or : seules les plages du client passent dans son VPN.** Si son VPN prend *toute* la route par défaut, il emporte aussi le trafic Tailscale (tu perds l'accès à ta VM) et du trafic qui n'a rien à faire chez lui.

**OpenVPN** (fichier `.ovpn` fourni par le client) :
```bash
sudo openvpn --config client.ovpn --pull-filter ignore redirect-gateway --daemon
ip route   # seules les plages du client passent par tun0
```

**WireGuard** : dans le `.conf` fourni, vérifie que `AllowedIPs` liste **les plages du client**, pas `0.0.0.0/0`. Si c'est `0.0.0.0/0`, remplace par le périmètre de la lettre de mission, puis `sudo wg-quick up ./client.conf`.

> Si le client **impose** que tout ton trafic passe par lui (rare), fais-le, mais garde la console VMware locale ou passe par le RDP du PC Windows (étape 17.4) : le SSH direct vers la VM risque de tomber.

> **VPN commercial** (Mullvad, Proton) pour le bug bounty : il prend la route par défaut, mais Tailscale continue de fonctionner par-dessus, éventuellement via ses relais. Vérifie que le programme de bug bounty n'interdit pas les VPN : certains exigent une IP déclarée.

### 19.4 La variante Docker

Pour une Kali en conteneur, le conteneur **tailscale** porte le réseau et la Kali s'y greffe. Dossier `C:\Docker\kali-mission\` :

`Dockerfile`
```dockerfile
FROM kalilinux/kali-rolling
# kali-linux-headless = les outils sans interface graphique (plusieurs Go)
RUN apt-get update && apt-get install -y kali-linux-headless openssh-server openvpn wireguard-tools \
 && mkdir -p /run/sshd /root/.ssh && rm -rf /var/lib/apt/lists/*
COPY authorized_keys /root/.ssh/authorized_keys
RUN chmod 700 /root/.ssh && chmod 600 /root/.ssh/authorized_keys
CMD ["/usr/sbin/sshd", "-D", "-o", "PasswordAuthentication=no"]
```

`compose.yaml`
```yaml
services:
  ts:
    image: tailscale/tailscale:latest
    environment:
      - TS_AUTHKEY=${TS_AUTHKEY}        # clé éphémère de l'étape 19.2, dans le fichier .env
      - TS_HOSTNAME=kali-docker-mission
      - TS_USERSPACE=false
    devices: ["/dev/net/tun:/dev/net/tun"]
    cap_add: [NET_ADMIN]
  kali:
    build: .
    network_mode: service:ts          # même réseau que le conteneur tailscale
    devices: ["/dev/net/tun:/dev/net/tun"]
    cap_add: [NET_ADMIN]              # nécessaire pour monter le VPN du client
    volumes: ["./work:/work"]         # livrables et fichiers .ovpn
```

`.env` : `TS_AUTHKEY=tskey-auth-XXXX` · `authorized_keys` : ta clé publique.

```powershell
docker compose up -d --build
ssh root@kali-docker-mission
# dans le conteneur, même commande OpenVPN qu'en 19.3 (fichier dans /work)
```

Fin de mission : exporte `work\`, puis `docker compose down` et supprime le dossier.

> **VM ou Docker ?** Docker pour une Kali rapide et jetable en ligne de commande. **VM pour une mission client** : interface graphique, snapshots, et surtout la **traçabilité de l'étape 20**, que la variante Docker n'a pas.

---

## Étape 20 — Le socle SOC : chaque source vers Wazuh

Le socle reste **le portable** : Proxmox (`pve2`) + la VM **wazuh** (`192.168.1.30`), installés comme aux [étapes 11-12 de l'ancien guide](Guide%20Installation%20Lab.md#partie-b--le-portable), sans changement. Ensuite, OPNsense viendra s'y ajouter (Partie C).

### 20.1 L'inventaire des sources

| Source | Comment elle envoie | Ce que tu vois |
|:-|:-|:-|
| **PC principal** (Windows) | Agent Wazuh + **Sysmon** | Processus lancés (y compris par tes agents IA), connexions réseau, connexions RDP, PowerShell, vulnérabilités des logiciels installés |
| **Clones Kali** | Agent Wazuh + **auditd** | **Chaque commande tapée pendant la mission, horodatée** + connexions SSH |
| **pve2** | Agent Wazuh | Connexions à Proxmox, intégrité de l'hôte |
| **PC de voyage** | Agent Wazuh **via Tailscale** | L'appareil que tu emmènes à l'étranger reste surveillé |
| **OPNsense** (plus tard) | Syslog | [Étape 13.3 de l'ancien guide](Guide%20Installation%20Lab.md#133-syslog-dopnsense) |
| Kali Docker, cibles | ❌ Rien | Limite assumée : voir 20.6 |

> 🧾 **La traçabilité Kali est l'argument métier.** Quand un client demande « qu'avez-vous lancé contre notre serveur le 12 à 14 h 32 ? », tu réponds avec un journal horodaté stocké **hors** de la VM de mission.

### 20.2 Les groupes d'agents (la configuration est centralisée)

Tableau de bord Wazuh → **Agents management → Groups** → crée **`windows`**, **`kali`**, **`infra`**. La configuration d'un groupe (bouton *Edit group configuration*) est poussée automatiquement à tous ses agents : tu ne touches jamais aux machines une par une.

**Groupe `windows`** :
```xml
<agent_config>
  <localfile>
    <location>Microsoft-Windows-Sysmon/Operational</location>
    <log_format>eventchannel</log_format>
  </localfile>
  <localfile>
    <location>Microsoft-Windows-PowerShell/Operational</location>
    <log_format>eventchannel</log_format>
  </localfile>
  <localfile>
    <location>Microsoft-Windows-TerminalServices-RemoteConnectionManager/Operational</location>
    <log_format>eventchannel</log_format>
  </localfile>
</agent_config>
```

**Groupe `kali`** :
```xml
<agent_config>
  <localfile>
    <location>/var/log/audit/audit.log</location>
    <log_format>audit</log_format>
  </localfile>
</agent_config>
```

### 20.3 Le PC principal

☐ **Sysmon** : télécharge-le sur [learn.microsoft.com/sysinternals](https://learn.microsoft.com/fr-fr/sysinternals/downloads/sysmon), avec la configuration [sysmon-modular](https://github.com/olafhartong/sysmon-modular) (`sysmonconfig.xml`, celle par défaut, équilibrée) :
```powershell
.\Sysmon64.exe -accepteula -i sysmonconfig.xml
```
☐ **Journalisation PowerShell** (le contenu des scripts exécutés) :
```powershell
$k = "HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging"
New-Item $k -Force | Out-Null; Set-ItemProperty $k EnableScriptBlockLogging 1
```
☐ **Agent** : Agents management → Deploy new agent → Windows · serveur `192.168.1.30` · nom `pc-principal` · groupe **`windows`** → exécute la commande générée dans PowerShell admin, puis `NET START WazuhSvc`

### 20.4 Les clones Kali

**Dans le template** (avant le nettoyage de l'étape 6.1), dans cet ordre :
```bash
# 1. rsyslog AVANT l'agent : l'installeur de l'agent détecte /var/log/auth.log et le surveille tout seul
sudo apt install -y rsyslog auditd
# 2. Journaliser chaque commande lancée par un utilisateur (sudo compris)
sudo tee /etc/audit/rules.d/pentest.rules >/dev/null <<'EOF'
-a always,exit -F arch=b64 -S execve -F auid>=1000 -F auid!=4294967295 -k pentest_cmd
-a always,exit -F arch=b32 -S execve -F auid>=1000 -F auid!=4294967295 -k pentest_cmd
EOF
sudo augenrules --load
```
3. Installe l'agent (commande générée par le tableau de bord, groupe **`kali`**), puis applique l'[étape 13.2 de l'ancien guide](Guide%20Installation%20Lab.md#132-la-bonne-pratique-des-clones) : agent désactivé et `client.keys` supprimé dans le template.

**Dans chaque clone :**
```bash
sudo /var/ossec/bin/agent-auth -m 192.168.1.30 -A mission-client-202612 -G kali
sudo systemctl enable --now wazuh-agent
```

> Les clones joignent `192.168.1.30` par le NAT VMware : ils apparaissent avec l'**IP du PC principal**. C'est normal, tu les distingues par leur nom.

### 20.5 pve2 et le PC de voyage

| Machine | Paquet | Serveur | Groupe |
|:-|:-|:-|:-|
| `pve2` | Linux DEB amd64 | `192.168.1.30` | `infra` |
| PC de voyage | Selon son OS | **`wazuh`** (nom Tailscale) : il joint le SOC de partout, ports 1514/1515 autorisés en 17.2 | `windows` si Windows |

### 20.6 Les alertes « connexion distante »

Wazuh signale déjà les échecs de connexion en rafale. Ajoute une alerte visible pour **chaque connexion réussie via Tailscale** : c'est le journal des accès que demandait l'ancienne architecture.

Tableau de bord → **Server management → Rules → Custom rules** → `local_rules.xml`, ajoute :

```xml
<group name="acces_distant,">
  <!-- SSH réussi depuis le tailnet (Tailscale attribue des IP en 100.64.0.0/10) -->
  <rule id="100100" level="10">
    <if_sid>5715</if_sid>
    <srcip>100.64.0.0/10</srcip>
    <description>SSH distant via Tailscale : $(dstuser) depuis $(srcip)</description>
  </rule>
  <!-- RDP réussi (ouverture de session de type 10) depuis le tailnet -->
  <!-- shortcut: "^100\." couvre un peu plus que 100.64/10, sans conséquence ici -->
  <rule id="100101" level="10">
    <if_sid>60106</if_sid>
    <field name="win.eventdata.logonType">^10$</field>
    <field name="win.eventdata.ipAddress">^100\.</field>
    <description>RDP distant via Tailscale : $(win.eventdata.targetUserName) depuis $(win.eventdata.ipAddress)</description>
  </rule>
</group>
```

→ **Save** → **Restart manager**.

**Les cibles et la Kali Docker n'ont pas d'agent :** les cibles sont sur un LAN segment sans aucune route, c'est voulu (étape 5). Pour un exercice blue team sur une cible, installe l'agent pendant que sa carte est temporairement sur NAT, puis remets-la sur `lab-targets` : l'agent sera simplement « déconnecté ». Le jour où tu veux un SOC qui voit les cibles en continu, ça passe par OPNsense et ses règles d'exception (ancien guide, 5.12).

### ✅ Vérifier — la boucle complète

| Test | Résultat attendu dans Wazuh (**Threat Hunting**) |
|:-|:-|
| Agents management | `pc-principal`, `pve2`, `mission-…` en **Active** |
| Sur le PC : `whoami /priv` dans PowerShell | Événement Sysmon (process creation, ID 1) |
| Dans un clone Kali : `nmap -sn 10.20.0.0/24` | Événement auditd `pentest_cmd` avec la commande complète |
| Depuis le téléphone en 4G : SSH vers le clone | Alerte **100100**, niveau 10 |
| Depuis le téléphone en 4G : RDP vers le PC | Alerte **100101**, niveau 10 |
| Vulnerability Detection → `pc-principal` | La liste des logiciels vulnérables du PC (rempli au bout de quelques heures) |

> 🧯 **Rien de Sysmon n'arrive :** vérifie que l'agent est bien dans le groupe `windows` (Agents → l'agent → *Groups*), puis redémarre-le (`Restart-Service WazuhSvc`). Sur la machine, l'Observateur d'événements doit montrer *Applications and Services Logs → Microsoft → Windows → Sysmon → Operational*.
>
> 🧯 **auditd n'apparaît pas :** `sudo auditctl -l` doit lister les deux règles `pentest_cmd`. Sinon, `sudo augenrules --load`.

---

## 🔌 Ce qui change pour le portable et le réseau

| Ancien guide | Statut |
|:-|:-|
| **Partie A**, étapes 0-10 (Proxmox, OPNsense en VM, passthrough) | ❌ **Remplacée par ce guide** |
| **Partie B**, étapes 11-13 (portable, Wazuh) | ✅ **Inchangée** |
| Étape 13, les sources Wazuh | 🔁 Remplacée par l'[étape 20](#étape-20--le-socle-soc--chaque-source-vers-wazuh) (Sysmon, auditd, groupes d'agents). La partie 13.3, le syslog d'OPNsense, reste valable |
| **Partie C**, étape 14 (WireGuard, DNS dynamique) | ⏸ Optionnelle : Tailscale ([étape 17](#étape-17--le-réseau-privé-tailscale)) assure l'accès distant. À garder comme deuxième accès, ou pour te passer du service tiers |
| Étape 15 « Migrer OPNsense sur le portable » | 🔁 Devient **« installer OPNsense directement sur le portable »**, en restaurant la sauvegarde de l'[étape 0](#étape-0--avant-deffacer-proxmox) si tu en as une |
| Étapes 16-17 (Wi-Fi, Livebox) | ✅ Inchangées |

Le cloisonnement du **lab** ne dépend plus d'OPNsense : il est assuré par les LAN segments de VMware ([étape 5](#étape-5--vmware-workstation--réseau-du-lab)). OPNsense ne sert plus qu'à **la maison**, et peut donc attendre ton budget réseau sans bloquer le lab.

---

## 🧯 Dépannage

| Symptôme | Cause probable | Solution |
|:-|:-|:-|
| VMware : « Device/Credential Guard incompatible » | Version de VMware < 17 | Mets à jour Workstation |
| VM VMware très lente | Normal sur l'hyperviseur Windows, ou trop de RAM prise par WSL | Vérifie `.wslconfig`, `lms unload --all` |
| LM Studio : quelques tokens/s seulement | iGPU sélectionné, ou modèle débordant en RAM | Runtime → 7900 XTX ; réduis le contexte ou prends une quantification plus petite |
| `claude-local` : outils mal appelés, boucles | Modèle trop petit, ou contexte trop court | Contexte ≥ 32k, modèle « qualité », ou essaie OpenCode |
| Open WebUI ne voit pas LM Studio | *Serve on Local Network* désactivé, ou pare-feu | [9.1](#91-réglages) |
| EA FC refuse de démarrer | Anti-triche contre l'hyperviseur | [Étape 8](#étape-8--fifa-et-lanti-triche) |
| ComfyUI : image noire | Problème de précision sous ROCm | *dtype* `fp32` ou `bf16` dans le chargeur |

---

## 🎯 L'ordre, en une ligne

**BIOS → Windows → outils dev → WSL/Docker → VMware + Kali → LM Studio + un modèle → `claude-local` → Open WebUI → Playwright MCP → ComfyUI → sauvegardes.** Tu as un poste de dev complet à la fin de l'étape 4 ; tout le reste s'ajoute sans rien casser.
