# 🛠 Guide d'Installation — Lab (v3)

> 🔁 **Mise à jour du 10/12/2026 : le PC principal passe sous Windows (plus de Proxmox).** Voir [Guide Installation Poste Windows.md](Guide%20Installation%20Poste%20Windows.md). **La Partie A (étapes 0-10) est obsolète.** Les parties B et C restent valables, avec les ajustements listés dans le nouveau guide.

> Le « comment » de [Architecture Lab.md](Architecture%20Lab.md), étape par étape.
> **Objectif de la v3 : zéro débogage.** Chaque étape donne les valeurs exactes, un bloc **✅ Vérifier** à passer avant d'avancer, et un bloc **🧯 Si ça coince** pour les pannes connues.
>
> **Deux machines.** Le PC principal porte le poste de travail et le lab ; le portable i7 porte l'infrastructure permanente.

---

## 📌 Versions de référence — vérifiées le 13/09/2026

| Logiciel | Version ciblée | Remarque |
|:-|:-|:-|
| **Proxmox VE** | **9.2** (Debian 13.5 « Trixie », noyau 7.0, QEMU 11.0, ZFS 2.4) | Sortie le 21/05/2026 |
| **OPNsense** | **26.7** « Xenial Xenops » (FreeBSD 15.1) → mise à jour vers **26.7.3** | Les ISO n'existent qu'en 26.7 : on met à jour ensuite |
| **Kali Linux** | **2026.2** | 2026.3 pas encore sortie |
| **Ubuntu Server** (VM Wazuh) | **24.04 LTS** — ⚠️ **pas 26.04** | Wazuh 4.14 ne liste officiellement que jusqu'à 24.04 |
| **Wazuh** | **4.14** | Script d'installation épinglé sur `4.14` |
| **Windows 11** | **25H2** | |
| **VirtIO drivers** | ISO **stable** | Ne prends pas la 0.1.302, encore en test |

### Relever tes versions réelles avant de continuer

`pve` → **Shell** :

```bash
pveversion                     # attendu : pve-manager/9.2.x
uname -r                       # attendu : 7.0.x-pve
proxmox-boot-tool status       # indique systemd-boot ou grub
mokutil --sb-state             # SecureBoot enabled / disabled
```

Dans OPNsense : le **Dashboard** affiche la version, ou console option **8** puis `opnsense-version`.

> Si une version diffère (ex. OPNsense 26.1), les menus peuvent porter un autre nom. **Utilise la barre de recherche en haut de l'interface OPNsense** : elle trouve n'importe quelle page par son nom.

---

## 🔁 Ce qui change par rapport à la v2

La v2 contenait des erreurs qui t'auraient fait perdre des soirées. Corrigées ici :

| # | Problème dans la v2 | Conséquence | Correction |
|--:|:-|:-|:-|
| 1 | **Secure Boot désactivé** au BIOS | **EA FC 26 refuse de se lancer en bare metal** : son anti-triche exige Secure Boot + TPM | [Décision à prendre maintenant](#-décision-à-prendre-maintenant--secure-boot) |
| 2 | Proxmox en `192.168.1.10` | **Dans la plage DHCP de la Livebox** (.10 à .150) → conflit d'IP aléatoire | [Bail statique](#étape-3--réglages-post-installation) |
| 3 | Menus OPNsense d'avant 2025 | En 26.7, **Dnsmasq remplace ISC DHCP**, VLAN dans *Devices*, nouvelle page de règles | [Étape 5](#étape-5--opnsense-267-en-vm) réécrite |
| 4 | Aucun moyen d'ouvrir l'interface web d'OPNsense | `vmbr1` n'a aucune machine dessus → **interface injoignable** | [5.6](#56-ouvrir-linterface-web) |
| 5 | Kali en VLAN 10 « Internet bloqué »… puis `apt full-upgrade` | **La mise à jour échoue** | Règle Internet **désactivable** |
| 6 | VLAN 20/30 : « aucune exception » | **Les agents Wazuh des cibles ne remontent jamais** | Exception vers Wazuh uniquement |
| 7 | Nettoyage `rm machine-id && systemd-machine-id-setup` | **Tous les clones ont le même identifiant** → même IP DHCP, conflits | [6.3](#63-nettoyer-avant-de-figer) corrigé |
| 8 | Disque Windows en VirtIO Block | Démarrage bare metal risqué + **BitLocker** bloque au changement de TPM | [Étape 9](#étape-9--la-vm-windows) : passthrough du **contrôleur NVMe** |
| 9 | — | Tes deux SN850X ont **le même identifiant PCI** : un `vfio-pci ids=` sur le NVMe **volerait le disque de Proxmox** | Avertissement [9.1](#91-identifier-le-ssd-2-to) |
| 10 | Pas de `softdep` pour le GPU | `amdgpu` peut saisir la 7900 XTX avant `vfio-pci` | [8.3](#83-lier-la-7900-xtx-à-vfio-pci) |
| 11 | Wazuh « 200 Go minimum », script `4.x` | Exigence surestimée ; version non figée | 50-100 Go, script `4.14` |
| 12 | Syslog OPNsense → Wazuh port 514 | **Wazuh n'écoute pas le syslog par défaut** | Bloc `<remote>` [13.3](#133-syslog-dopnsense) |
| 13 | DNS dynamique sans précision | Derrière la Livebox, OPNsense voit une **IP privée** → DNS faux | Méthode `web` [14.1](#141-dns-dynamique) |
| 14 | Sauvegarde de « toutes les VMs » | **vzdump ne sauvegarde pas un disque en passthrough** | [Étape 10](#étape-10--les-sauvegardes) |

---

## 📋 Sommaire

### Partie A — Le PC principal (Proxmox)

| # | Étape | Durée | Statut |
|--:|:-|:-|:-|
| 0 | [Plan d'adressage et téléchargements](#étape-0--plan-dadressage-et-téléchargements) | 1 h | ✅ |
| 1 | [Le BIOS](#étape-1--le-bios) | 15 min | ⚠️ Secure Boot à revoir |
| 2 | [Proxmox VE 9.2](#étape-2--proxmox-ve-92) | 45 min | ✅ — voir la décision Secure Boot |
| 3 | [Réglages post-installation](#étape-3--réglages-post-installation) | 30 min | ☐ à re-vérifier |
| 4 | [Le réseau du lab](#étape-4--le-réseau-du-lab) | 15 min | ☐ à re-vérifier |
| 5 | [OPNsense 26.7 en VM](#étape-5--opnsense-267-en-vm) | 3 h | ⬅️ **tu es ici** |
| 6 | [Le template Kali](#étape-6--le-template-kali) | 2 h | ☐ |
| 7 | [Les cibles](#étape-7--les-cibles) | 2 h | ☐ |
| 8 | [Le passthrough GPU](#étape-8--le-passthrough-gpu) | 1 soirée | ☐ |
| 9 | [La VM Windows](#étape-9--la-vm-windows) | 3 h | ☐ **SSD 2 To pas encore acheté** |
| 10 | [Les sauvegardes](#étape-10--les-sauvegardes) | 30 min | ☐ |

### Partie B — Le portable (infrastructure 24/7)

| # | Étape | Durée |
|--:|:-|:-|
| 11 | [Préparer le portable](#étape-11--préparer-le-portable) | 1 h |
| 12 | [Wazuh 4.14 — le SOC](#étape-12--wazuh-414--le-soc) | 2 h |
| 13 | [Brancher les sources](#étape-13--brancher-les-sources) | 2 h |

### Partie C — Vers l'extérieur, puis vers la maison

| # | Étape | Coût |
|--:|:-|--:|
| 14 | [WireGuard et DNS dynamique](#étape-14--wireguard-et-dns-dynamique) | 0 € |
| 15 | [Migrer OPNsense sur le portable](#étape-15--migrer-opnsense-sur-le-portable) | ~45 € |
| 16 | [Le Wi-Fi derrière le pare-feu](#étape-16--le-wi-fi-derrière-le-pare-feu) | ~100 € |
| 17 | [Supprimer la Livebox](#étape-17--supprimer-la-livebox) | 0 € |

Annexes : [🧯 Dépannage](#-dépannage--index-des-pannes) · [🧰 Aide-mémoire](#-aide-mémoire) · [📺 Vidéos](#-index-des-vidéos)

### 🎬 À regarder avant de commencer

- ⭐ [I'm Building A NEW Cybersecurity Homelab — Proxmox Setup](https://www.youtube.com/watch?v=gno9k9RxkQ8)
- [Build your hacking lab with Proxmox — Omar Santos](https://www.youtube.com/watch?v=guv8dFNpdrI)

> 🎥 **Les vidéos datent souvent de Proxmox 8 / OPNsense 24-25.** Elles servent à voir les écrans. **Quand une vidéo et ce guide divergent sur un nom de menu ou une valeur, suis le guide.**

---

# PARTIE A — Le PC principal

## Étape 0 — Plan d'adressage et téléchargements

### 0.1 Le plan d'adressage — la référence de tout le guide

Toutes les adresses utilisées plus bas sont ici. **Ne les improvise pas en cours de route.**

**Réseau maison (Livebox, `192.168.1.0/24`)**

| Machine | Adresse | Comment l'obtenir |
|:-|:-|:-|
| Livebox | `192.168.1.1` | — |
| `pve` — PC principal | `192.168.1.10` | IP fixe dans Proxmox **+ bail statique Livebox** |
| `pve2` — portable | `192.168.1.11` | IP fixe dans Proxmox **+ bail statique Livebox** |
| `opnsense` — WAN | `192.168.1.20` | DHCP **+ bail statique Livebox** sur la MAC de `net0` |
| `wazuh` | `192.168.1.30` | **Bail statique Livebox** |
| **Ton poste d'admin** (celui où tu ouvres les interfaces web) | `192.168.1.50` | **Bail statique Livebox** — c'est la seule source autorisée vers l'interface d'OPNsense |

**Lab (derrière OPNsense, sur `vmbr1`)**

| Réseau | Passerelle OPNsense | DHCP | Usage |
|:-|:-|:-|:-|
| LAN — non tagué | `10.10.0.1/24` | `.100` → `.199` | Gestion du lab |
| VLAN 10 — `LAB10` | `10.10.10.1/24` | `.100` → `.199` | Attaque (clones Kali) |
| VLAN 20 — `LAB20` | `10.10.20.1/24` | `.100` → `.199` | Cibles vulnérables |
| VLAN 30 — `LAB30` | `10.10.30.1/24` | `.100` → `.199` | AD de test |

**Identifiants de VM**

| Plage | Contenu |
|:-|:-|
| `100` | `opnsense` |
| `101-199` | Clones de mission |
| `201-299` | Cibles |
| `300` | `win11` |
| `900` | `kali-golden` (template) |

### 0.2 Les baux statiques sur la Livebox

La plage DHCP par défaut de la Livebox va de **`192.168.1.10` à `192.168.1.150`** : toutes les adresses ci-dessus sauf `.1` sont dedans. Sans bail statique, la Livebox peut donner l'adresse de Proxmox à ton téléphone.

☐ Ouvre `http://192.168.1.1` → **Réseau** → **DHCP** → section des **adresses IP statiques** *(le libellé varie selon le modèle de Livebox)*
☐ Pour chaque machine : sélectionne-la ou saisis sa **MAC**, attribue l'adresse du tableau

| Machine | Où lire la MAC |
|:-|:-|
| `pve` | Shell Proxmox : `ip -br link show nic0` |
| `opnsense` WAN | Proxmox → VM 100 → **Hardware** → `net0` *(après sa création à l'étape 5)* |
| Ton poste d'admin | Windows : `ipconfig /all` · macOS/Linux : `ip link` |

### 0.3 Ce qu'il faut télécharger

| Fichier | Version | Où |
|:-|:-|:-|
| **Proxmox VE ISO** | 9.2, **x86-64** | [proxmox.com](https://www.proxmox.com/en/downloads/proxmox-virtual-environment) |
| **OPNsense** | 26.7, type **`dvd`**, **amd64** — fichier `.iso.bz2` **compressé** | Téléchargé directement depuis Proxmox à l'[étape 5.2](#52-récupérer-liso) |
| **Kali Linux Installer** (pas *Live*) | 2026.2, amd64 | [kali.org/get-kali](https://www.kali.org/get-kali/) |
| **Ubuntu Server** | **24.04 LTS** | [ubuntu.com](https://ubuntu.com/download/server) |
| **Windows 11** | 25H2, français, x64 | [microsoft.com](https://www.microsoft.com/software-download/windows11) |
| **VirtIO drivers** | ISO **stable** | [virtio-win.iso](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso) |

☐ Une clé USB 8 Go · ☐ **Un câble Ethernet** (le Wi-Fi 7 de la carte mère ne peut pas servir de pont sous Proxmox) · ☐ **Un écran branché sur la sortie HDMI de la carte mère** (l'iGPU sert de console à Proxmox ; la 7900 XTX partira dans Windows)

> 💡 **Mettre une ISO dans Proxmox sans passer par ton PC :** `pve` → `local` → **ISO Images** → **Download from URL** → colle le lien → **Query URL** → **Download**. Plus rapide et sans limite de taille d'envoi.

---

## Étape 1 — Le BIOS

Carte mère **MSI MAG X870 TOMAHAWK WIFI**. `Suppr` au démarrage, puis `F7` pour l'**Advanced Mode**. Si un libellé ne correspond pas, **utilise la recherche du BIOS** (icône loupe).

| Réglage | Chemin | Valeur | Pourquoi |
|:-|:-|:-|:-|
| **SVM Mode** | `OC` → `CPU Features` | `Enabled` | Virtualisation |
| **IOMMU** | `Settings` → `Advanced` → `AMD CBS` → `NBIO Common Options` | `Enabled` | Passthrough |
| **Above 4G Decoding** | `Settings` → `Advanced` → `PCIe/PCI Sub-system Settings` | `Enabled` | Passthrough GPU |
| **Re-Size BAR** | Même menu, juste en dessous | `Enabled` | Voir 🧯 étape 8 si écran noir |
| **Initiate Graphic Adapter** | `Settings` → `Advanced` → `Integrated Graphics Configuration` | **`IGD`** | Proxmox affiche sur l'iGPU |
| **EXPO** | `OC`, tout en haut | `Profile 1` | RAM à 5200 |
| **Security Device Support** | `Settings` → `Security` → `Trusted Computing` | `Enabled` · **AMD fTPM** | TPM 2.0 pour Windows bare metal |
| **Secure Boot** | `Settings` → `Security` → `Secure Boot` | **`Enabled`** · mode **`Standard`** | **EA FC 26 l'exige** — voir la décision ci-dessous |

> ⚠️ `Re-Size BAR` reste **invisible** tant qu'`Above 4G Decoding` est désactivé. Fais-les dans cet ordre.

> ⚠️ **Mets le BIOS à jour avant d'activer Secure Boot.** Les certificats Microsoft de 2011 expirent en 2026 et les chargeurs de démarrage récents sont signés avec ceux de 2023. Un BIOS ancien peut refuser de démarrer avec **« Secure Boot Violation »**. Mise à jour via **M-Flash** avec le fichier de la [page support MSI](https://www.msi.com/Motherboard/MAG-X870-TOMAHAWK-WIFI/support). **Une mise à jour efface tous tes réglages : refais le tableau ensuite.**

### ✅ Vérifier

☐ Au démarrage, l'écran de l'iGPU (HDMI carte mère) affiche le logo MSI
☐ Dans `Settings` → `Security` → `Secure Boot`, l'état indique **Enabled / Active**

---

## Étape 2 — Proxmox VE 9.2

**🎥** [Complete Proxmox VE 9.0 Installation Guide](https://www.youtube.com/watch?v=6i_8LctzPYc) ⭐

### 🔴 Décision à prendre maintenant — Secure Boot

**Le constat :** EA FC 26 (anti-triche EA Javelin) **refuse de démarrer si Secure Boot est désactivé** et si le TPM est absent. Ton plan prévoit de jouer en **bare metal via F11**, donc c'est le **BIOS** qui doit avoir Secure Boot actif.

**Le problème :** la v2 t'a fait installer Proxmox **Secure Boot désactivé**. Sur ZFS, l'installeur a alors choisi **systemd-boot**, qui n'est pas signé. Si tu actives Secure Boot maintenant, **Proxmox ne démarrera plus**.

Vérifie ton cas :

```bash
mokutil --sb-state          # "SecureBoot disabled" = tu es concerné
proxmox-boot-tool status    # "systemd-boot" = tu es concerné
```

| Option | Ce que tu fais | Coût | Au quotidien |
|:-|:-|:-|:-|
| **A — Réinstaller maintenant** ⭐ | BIOS à jour → Secure Boot **Enabled** → réinstaller Proxmox. Sur ZFS **avec** Secure Boot, l'installeur choisit **GRUB signé (shim)** tout seul | ~1 h 15 : réinstallation + étapes 3-4. Tu perds ta config OPNsense en cours | **Rien à faire.** Proxmox et Windows démarrent tous les deux avec Secure Boot |
| **B — Garder l'installation** | Rien maintenant | 0 | **À chaque session FIFA** : BIOS → Secure Boot `Enabled` → F11 Windows. Au retour : BIOS → Secure Boot `Disabled` → Proxmox |

> 💡 **Je recommande A.** Tu n'es qu'à l'étape 5 : c'est le moment où ça coûte le moins cher. Convertir une installation existante vers GRUB signé est possible, mais c'est une manipulation manuelle de clés MOK — exactement le genre de chose qui fait perdre une soirée.
>
> **Et la VM Windows ?** Elle a son propre Secure Boot virtuel (OVMF avec clés Microsoft) et son propre TPM virtuel. Elle n'est pas concernée par ce choix.

### 2.1 L'installation

☐ Clé USB créée avec **Rufus** (mode **DD** si demandé) ou **balenaEtcher**
☐ `F11` au démarrage → la clé USB → **Install Proxmox VE (Graphical)**

| Écran | Valeur |
|:-|:-|
| Target Harddisk | **SN850X 4 To** (vérifie la taille : ~3,64 TiB) → `Options` → Filesystem **`zfs (RAID0)`** |
| Country / Timezone / Keyboard | France · `Europe/Paris` · **French** |
| Password / Email | Mot de passe fort · ton email |
| Management Interface | **`nic0`** — le port Ethernet Realtek 5G de la carte mère |
| Hostname (FQDN) | `pve.lab.internal` |
| IP Address (CIDR) | `192.168.1.10/24` |
| Gateway / DNS Server | `192.168.1.1` / `192.168.1.1` |

> ⚠️ **Le SSD 2 To ne doit pas être branché** pendant l'installation (il n'est de toute façon pas encore acheté). Il sera réservé à Windows.

> 💡 **Proxmox 9 nomme les cartes réseau `nic0`, `nic1`…** selon leur adresse MAC, pour que les noms ne changent plus après une mise à jour du noyau ou du BIOS. Les tutos plus anciens parlent d'`enp6s0` : c'est normal que tu ne voies pas ça.

### ✅ Vérifier

☐ Depuis ton poste d'admin : **`https://192.168.1.10:8006`** → login `root`, realm **Linux PAM**
☐ Shell :

```bash
pveversion                  # pve-manager/9.2.x
ip -br addr show vmbr0      # 192.168.1.10/24
ping -c3 1.1.1.1            # Internet OK
mokutil --sb-state          # option A : SecureBoot enabled
```

---

## Étape 3 — Réglages post-installation

### 3.1 Le bail statique

☐ Fais **maintenant** le bail statique `pve` → `192.168.1.10` sur la Livebox ([0.2](#02-les-baux-statiques-sur-la-livebox))

### 3.2 Les dépôts

Proxmox 9 active **deux** dépôts payants par défaut : `pve-enterprise` **et** `ceph` (enterprise). Si tu n'en désactives qu'un, `apt update` renvoie une **erreur 401**.

☐ `pve` → **Updates** → **Repositories**
☐ Sélectionne la ligne **`enterprise.proxmox.com/debian/pve`** → **Disable**
☐ Sélectionne la ligne **`enterprise.proxmox.com/debian/ceph-…`** → **Disable**
☐ **Add** → **No-Subscription** → **Add**
☐ **Updates** → **Refresh** → **Upgrade** → dans la fenêtre qui s'ouvre, tape `y` → **Reboot** si un nouveau noyau est installé

> La popup « No valid subscription » à la connexion est normale. Clique **OK**.

### 3.3 Limiter la RAM de ZFS

Par défaut, ZFS peut prendre une grosse part de la RAM pour son cache (ARC). On le plafonne à **8 Go** pour laisser la place aux VMs.

```bash
# Valeur actuelle (0 = automatique)
cat /sys/module/zfs/parameters/zfs_arc_max

# Plafond permanent à 8 Gio
echo "options zfs zfs_arc_max=8589934592" > /etc/modprobe.d/zfs.conf

# Appliqué tout de suite, sans redémarrer
echo 8589934592 > /sys/module/zfs/parameters/zfs_arc_max

# Intègre le réglage au démarrage (Proxmox resynchronise ses partitions EFI tout seul)
update-initramfs -u -k all
```

### 3.4 La virtualisation imbriquée

Indispensable pour les émulateurs Android dans Windows. Sur les noyaux récents, elle est **déjà active** sur AMD : vérifie avant de toucher quoi que ce soit.

```bash
cat /sys/module/kvm_amd/parameters/nested     # 1 ou Y = déjà bon, ne fais rien
```

Seulement si la réponse est `0` ou `N` :

```bash
echo "options kvm-amd nested=1" > /etc/modprobe.d/kvm-amd.conf
update-initramfs -u -k all && reboot
```

### ✅ Vérifier

```bash
apt update                                          # aucune ligne "401"
lscpu | grep -i virtualization                      # AMD-V
dmesg | grep -i -e AMD-Vi -e IOMMU | head           # "AMD-Vi: ..." = IOMMU actif
cat /sys/module/zfs/parameters/zfs_arc_max          # 8589934592
cat /sys/module/kvm_amd/parameters/nested           # 1
```

> Sur AMD, **inutile d'ajouter `amd_iommu=on`** au noyau : l'IOMMU est actif par défaut dès qu'il est activé au BIOS.

---

## Étape 4 — Le réseau du lab

**🎥** [Proxmox Networking Explained — Bridges, Bonds, VLANs & SDN](https://www.youtube.com/watch?v=orZ5LqUbTik) ⭐ · [Linux Bridge — réseau isolé](https://www.youtube.com/watch?v=n-Aylc5OLNk)

`pve` → **System** → **Network** → **Create** → **Linux Bridge**

| Champ | Valeur |
|:-|:-|
| Name | `vmbr1` |
| IPv4/CIDR · Gateway (IPv4) · IPv6/CIDR · Gateway (IPv6) | **tous vides** |
| Autostart | ✅ |
| **VLAN aware** | ✅ **coché** |
| Bridge ports | **vide** |
| Comment | `LAB ISOLE - aucune route` |

☐ **Create** → **Apply Configuration**

> 💡 **Un bridge sans IP côté hôte, c'est une absence de chemin, pas une règle de pare-feu.** Proxmox ne peut structurellement pas router entre ton lab et ta maison. La seule porte entre les deux sera OPNsense.

### ✅ Vérifier

```bash
grep -A7 "iface vmbr1" /etc/network/interfaces
```

Tu dois lire exactement :

```
iface vmbr1 inet manual
        bridge-ports none
        bridge-stp off
        bridge-fd 0
        bridge-vlan-aware yes
        bridge-vids 2-4094
#LAB ISOLE - aucune route
```

```bash
ip -br addr show vmbr1      # AUCUNE adresse IP : c'est voulu
```

> 🧯 **`bridge-vlan-aware` absent ?** Les VLAN 10/20/30 ne passeront jamais. Retourne dans l'interface, édite `vmbr1`, coche **VLAN aware**, **Apply Configuration**.

---

## Étape 5 — OPNsense 26.7 en VM

**🎥** [Install OPNsense on Proxmox](https://www.youtube.com/watch?v=8-9wNbjgpCY) ⭐ · [Don't Deploy OPNsense Without Watching This Suricata Setup](https://www.youtube.com/watch?v=Tup6ObRwOos) ⭐ · [VLANs + OPNsense](https://www.youtube.com/watch?v=5MY5FhMjs94)

> **Phase 1 :** OPNsense tourne ici, en VM, et ne protège que le lab. Il migrera sur le portable à l'étape 15.

### 5.0 Tu avais déjà commencé ?

Passe chaque bloc **✅ Vérifier** ci-dessous dans l'ordre. **Au premier qui échoue, reprends à cette sous-étape.**

Si tu as choisi l'**option A** (réinstallation de Proxmox), repars de 5.1. Si ta VM a été créée avec d'autres réglages (OVMF, disque IDE, LAN en `192.168.1.x`…), **supprime-la et recommence** : c'est plus rapide que de la corriger.

### 5.1 Le schéma à avoir en tête

```
 Livebox 192.168.1.1
        │
   vmbr0 (maison)                 vmbr1 (lab, VLAN aware, sans IP hôte)
        │                                 │
   net0 = vtnet0 = WAN            net1 = vtnet1 = LAN (10.10.0.1, non tagué)
   192.168.1.20 (DHCP)                    ├── vlan0.10 = LAB10  10.10.10.1
        └────────── OPNsense ─────────────├── vlan0.20 = LAB20  10.10.20.1
                                          └── vlan0.30 = LAB30  10.10.30.1
```

**L'ordre des cartes compte :** `net0` devient `vtnet0` (WAN), `net1` devient `vtnet1` (LAN). Ne les crée pas dans l'autre sens.

### 5.2 Récupérer l'ISO

Le téléchargement OPNsense est **compressé en `.bz2`** : Proxmox ne peut pas l'utiliser tel quel. On le télécharge et on le décompresse directement sur l'hôte.

`pve` → **Shell** :

```bash
cd /var/lib/vz/template/iso
wget https://pkg.opnsense.org/releases/26.7/OPNsense-26.7-dvd-amd64.iso.bz2
wget https://pkg.opnsense.org/releases/26.7/OPNsense-26.7-checksums-amd64.sha256
sha256sum -c --ignore-missing OPNsense-26.7-checksums-amd64.sha256   # doit afficher : OK
bunzip2 OPNsense-26.7-dvd-amd64.iso.bz2
ls -lh OPNsense-26.7-dvd-amd64.iso
```

> 🧯 **`wget` renvoie 404 ?** Va sur [opnsense.org/download](https://opnsense.org/download/), choisis **amd64** · **dvd** · un miroir en France, **copie le lien** du fichier et remplace l'URL. Même chose pour le fichier `checksums`.

### 5.3 Créer la VM

**Méthode rapide — une seule commande** (même résultat que l'interface, sans risque d'oubli) :

```bash
qm create 100 \
  --name opnsense --ostype other \
  --machine q35 --bios seabios \
  --cpu host --cores 2 --memory 4096 --balloon 0 \
  --scsihw virtio-scsi-single \
  --scsi0 local-zfs:32,discard=on,ssd=1,iothread=1 \
  --ide2 local:iso/OPNsense-26.7-dvd-amd64.iso,media=cdrom \
  --boot order='scsi0;ide2' \
  --net0 virtio,bridge=vmbr0 \
  --net1 virtio,bridge=vmbr1 \
  --agent enabled=1 \
  --onboot 1 --startup order=1
```

<details>
<summary><b>Méthode interface web — onglet par onglet</b></summary>

| Onglet | Réglage |
|:-|:-|
| General | VM ID `100` · Name `opnsense` · ✅ **Start at boot** · Start/Shutdown order `1` |
| OS | ISO `OPNsense-26.7-dvd-amd64.iso` · Guest OS Type **Other** |
| System | Machine **`q35`** · BIOS **SeaBIOS** · SCSI Controller **VirtIO SCSI single** · ✅ **Qemu Agent** |
| Disks | Bus **SCSI** · Storage `local-zfs` · **32** GiB · ✅ Discard · ✅ SSD emulation · ✅ IO thread |
| CPU | 1 socket · **2** cores · Type **`host`** |
| Memory | **4096** MiB · *Advanced* → ☐ **Ballooning Device décoché** |
| Network | Bridge **`vmbr0`** · Model **VirtIO** · VLAN tag vide · ☐ **Firewall décoché** |
| Confirm | ☐ **Start after created décoché** |

Puis **Hardware** → **Add** → **Network Device** → Bridge **`vmbr1`** · VirtIO · VLAN tag **vide** · ☐ Firewall → **Add**

</details>

**Pourquoi ces choix**

| Réglage | Raison |
|:-|:-|
| **SeaBIOS**, pas OVMF | FreeBSD + UEFI pose des problèmes de démarrage, et OPNsense ne gagne rien à l'UEFI |
| **Ballooning désactivé** | Un pare-feu dont la RAM fluctue, c'est Suricata qui plante |
| **`vmbr1` sans VLAN tag** | La carte reçoit **tous** les VLAN (trunk) : c'est OPNsense qui les sépare |
| **Firewall Proxmox décoché** | Un seul pare-feu à comprendre : OPNsense |

☐ **Relève la MAC de `net0`** (Hardware → `net0`) et crée le bail statique **`192.168.1.20`** sur la Livebox **avant de démarrer la VM**

### ✅ Vérifier

```bash
qm config 100
```

Tu dois voir : `bios: seabios` · `machine: q35` · `balloon: 0` · `net0: virtio=…,bridge=vmbr0` · `net1: virtio=…,bridge=vmbr1` (sans `tag=`) · `scsi0: local-zfs:vm-100-disk-0,…` · `agent: enabled=1`.

### 5.4 Installer OPNsense

☐ VM 100 → **Start** → **Console**
☐ Attends l'invite `login:` (1 à 2 min — des messages défilent, c'est normal)
☐ Login **`installer`** · mot de passe **`opnsense`**

| Écran de l'installeur | Choix |
|:-|:-|
| Keymap | **French** (`fr.kbd`) si ton clavier est AZERTY → **Continue with fr.kbd** |
| Task | **Install (UFS)** |
| Disque | **`da0`** (32 Go) |
| Confirmation d'effacement | **Yes** |
| Swap | Valeur proposée |
| Root password | Mot de passe **fort**, noté dans ton gestionnaire |
| Fin | **Complete Install** → **Reboot now** |

☐ Pendant le redémarrage : VM 100 → **Hardware** → `ide2` → **Edit** → **Do not use any media**

> **Pourquoi UFS et pas ZFS ?** Proxmox est déjà sur ZFS. Un second ZFS dans la VM double le cache mémoire et les écritures, pour aucun bénéfice.

> 🧯 **Mot de passe refusé au premier login ?** Tu l'as tapé avec une disposition de clavier différente de celle choisie dans l'installeur (`a`↔`q`, `z`↔`w`, chiffres sans Maj). Retape-le comme si le clavier était en QWERTY, ou réinstalle en choisissant la bonne disposition.

### 5.5 Configurer les interfaces à la console

☐ Login **`root`** + ton mot de passe → le menu numéroté s'affiche

#### Option `1` — Assign interfaces

| Question | Réponse |
|:-|:-|
| Configure LAGGs now? | **`n`** |
| Configure VLANs now? | **`n`** — on les crée dans l'interface web |
| WAN interface name | **`vtnet0`** |
| LAN interface name | **`vtnet1`** |
| Optional interface 1 | **Entrée** (aucune) |
| Proceed? | **`y`** |

#### Option `2` — Set interface IP address → **LAN d'abord**

> 🔴 **Pourquoi le LAN en premier :** l'adresse LAN par défaut d'OPNsense est **`192.168.1.1/24`**. C'est **le même réseau que ta Livebox** côté WAN. Deux interfaces sur le même réseau : OPNsense ne sait plus router, et rien ne fonctionne, sans aucun message d'erreur.

Choisis l'interface **LAN** :

| Question *(libellés approximatifs)* | Réponse |
|:-|:-|
| Configure IPv4 address LAN interface via DHCP? | **`n`** |
| Enter the new LAN IPv4 address | **`10.10.0.1`** |
| Enter the new LAN IPv4 subnet bit count | **`24`** |
| Upstream gateway address (for a LAN, press ENTER) | **Entrée** |
| Configure IPv6 address LAN interface via WAN tracking? | **`n`** |
| Configure IPv6 address LAN interface via DHCP6? | **`n`** |
| Enter the new LAN IPv6 address | **Entrée** |
| Enable the DHCP server on LAN? | **`y`** → début **`10.10.0.100`** → fin **`10.10.0.199`** |
| Change the web GUI protocol from HTTPS to HTTP? | **`n`** |
| Generate a new self-signed web GUI certificate? | **`y`** |
| Restore web GUI access defaults? | **`n`** |

#### Option `2` à nouveau → **WAN**

| Question | Réponse |
|:-|:-|
| Configure IPv4 address WAN interface via DHCP? | **`y`** |
| Configure IPv6 address WAN interface via DHCP6? | **`n`** — pas d'IPv6 en phase 1, la Livebox complique tout |
| Enter the new WAN IPv6 address | **Entrée** |

### ✅ Vérifier

L'en-tête du menu console doit afficher :

```
LAN (vtnet1)  -> v4: 10.10.0.1/24
WAN (vtnet0)  -> v4/DHCP4: 192.168.1.20/24
```

Puis option **`8`** (Shell) :

```sh
ping -c3 192.168.1.1      # la Livebox répond
ping -c3 1.1.1.1          # Internet répond
drill opnsense.org        # le DNS répond (section ANSWER non vide)
exit
```

> 🧯 **WAN en `192.168.1.x` mais pas `.20` ?** Le bail statique n'est pas pris en compte : vérifie la MAC saisie sur la Livebox, puis option `2` → WAN pour renouveler.
> 🧯 **WAN sans adresse ?** `net0` n'est pas sur `vmbr0`, ou les cartes ont été créées dans le mauvais ordre. `qm config 100`.

### 5.6 Ouvrir l'interface web

**Le piège absent de la v2 :** l'interface web écoute sur le LAN (`10.10.0.1`), mais **aucune machine n'existe encore sur `vmbr1`**. Et côté WAN, OPNsense bloque tout par défaut. On autorise **uniquement ton poste d'admin**, depuis le réseau de la maison.

> Le WAN d'OPNsense est ici **le réseau de ta Livebox**, pas Internet. Tant qu'aucune redirection de port n'existe sur la Livebox vers `192.168.1.20`, rien d'extérieur ne peut atteindre cette interface.

#### a) Couper le filtrage quelques minutes

☐ Console → option **`8`** (Shell) :

```sh
pfctl -d
```

> Le filtrage reste coupé jusqu'au prochain **Apply** de règles, qui le réactive automatiquement. C'est exactement ce qu'on veut.

#### b) Première connexion

☐ Depuis ton poste d'admin (`192.168.1.50`) : **`https://192.168.1.20`** → accepte l'avertissement de certificat
☐ Login **`root`** + ton mot de passe

**Si l'assistant de configuration s'ouvre :**

| Écran | Valeur |
|:-|:-|
| Hostname / Domain | `opnsense` / `lab.internal` |
| Langue / Fuseau | Français · `Europe/Paris` |
| DNS servers | **Vides** — Unbound résout lui-même |
| WAN | **DHCP**, ne change rien d'autre · ☐ **Block RFC1918 Private Networks décoché** · ☐ **Block bogon networks décoché** |
| LAN | **Ne change pas** `10.10.0.1/24` |
| Root password | Laisse vide pour garder l'actuel |

> 🔴 **« Block RFC1918 Private Networks » est coché par défaut dans l'assistant.** Si tu le laisses, OPNsense bloquera ton poste d'admin (`192.168.1.50` est une adresse privée) et tu perdras l'accès dès le prochain Apply.

#### c) Rendre l'accès permanent

☐ **Interfaces** → **[WAN]** → section *Generic configuration* : ☐ **Block private networks** décoché · ☐ **Block bogon networks** décoché → **Save** → **Apply changes**

☐ **Firewall** → **Aliases** → **+**

| Champ | Valeur |
|:-|:-|
| Name | `ADMIN_POSTE` |
| Type | **Host(s)** |
| Content | `192.168.1.50` |
| Description | `Poste d'admin autorisé sur la GUI` |

→ **Save** → **Apply**

☐ **Firewall** → **Rules** → interface **WAN** → **+**

| Champ | Valeur |
|:-|:-|
| Action | **Pass** |
| Interface | WAN |
| Direction | in |
| TCP/IP Version | IPv4 |
| Protocol | **TCP** |
| Source | **`ADMIN_POSTE`** |
| Destination | **WAN address** |
| Destination port | **HTTPS** (443) |
| Log | ✅ |
| Description | `GUI depuis poste admin uniquement` |

→ **Save** → **Apply** *(le filtrage se réactive ici)*

> 💡 **« Firewall ‣ Rules »** : en 26.7, c'est la nouvelle page de règles, devenue la page par défaut. En 26.1, elle s'appelait **« Rules [new] »** et l'ancienne page existait à côté.

### ✅ Vérifier

☐ Recharge `https://192.168.1.20` depuis ton poste d'admin → **toujours accessible** (le filtrage est pourtant réactivé)
☐ Depuis un **autre** appareil de la maison (téléphone en Wi-Fi) → **ne répond pas**

> 🧯 **Accès perdu ?** Console → `8` → `pfctl -d` → reconnecte-toi → corrige la règle ou les cases du WAN → **Apply**.

### 5.7 Mettre à jour vers 26.7.3

☐ **System** → **Firmware** → **Status** → **Check for updates**
☐ Onglet **Updates** → **Update** → attends la fin → **reboot** si demandé
☐ Recommence jusqu'à ce qu'il n'y ait plus de mise à jour

### ✅ Vérifier

☐ **Lobby** → **Dashboard** : version **26.7.3** (ou plus récente en 26.7.x)

### 5.8 L'agent QEMU

Sans lui, Proxmox ne peut pas éteindre proprement la VM : un arrêt de l'hôte reste bloqué plusieurs minutes.

☐ **System** → **Firmware** → **Plugins** → cherche **`os-qemu-guest-agent`** → **+** (installer)
☐ **Power** → **Reboot**

### ✅ Vérifier

☐ Proxmox → VM 100 → **Summary** : la section **IPs** affiche `192.168.1.20` et `10.10.0.1`

### 5.9 Réglages des cartes virtuelles

☐ **Interfaces** → **Settings** — vérifie ces valeurs, qui sont normalement celles par défaut :

| Option | Valeur attendue |
|:-|:-|
| Hardware CRC | ✅ **Disable** hardware checksum offload |
| Hardware TSO | ✅ **Disable** hardware TCP segmentation offload |
| Hardware LRO | ✅ **Disable** hardware large receive offload |
| VLAN Hardware Filtering | **Disable VLAN Hardware Filtering** |

☐ Si tu as dû changer quelque chose : **Save** puis **redémarre OPNsense** (ces réglages ne s'appliquent qu'au démarrage)

> 🧯 **Débits bizarrement faibles, ou VLAN qui perdent des paquets** = un de ces réglages n'est pas désactivé.

### 5.10 Les VLAN

#### a) Créer les périphériques VLAN

☐ **Interfaces** → **Devices** → **VLAN** → **+**

| Champ | VLAN 10 | VLAN 20 | VLAN 30 |
|:-|:-|:-|:-|
| Device | *(laisser vide : généré automatiquement)* | idem | idem |
| Parent | **`vtnet1` [LAN]** | idem | idem |
| VLAN tag | **`10`** | **`20`** | **`30`** |
| VLAN priority | vide | vide | vide |
| Description | `lab_attaque` | `lab_cibles` | `lab_ad` |

→ **Save** après chacun → **Apply**. Les périphériques s'appellent **`vlan0.10`**, **`vlan0.20`**, **`vlan0.30`**.

#### b) Les assigner

☐ **Interfaces** → **Assignments** → *Assign a new interface*

| Device | Description |
|:-|:-|
| `vlan0.10` | `LAB10` |
| `vlan0.20` | `LAB20` |
| `vlan0.30` | `LAB30` |

→ **Add** pour chacun → **Save**

#### c) Les configurer

☐ **Interfaces** → **[LAB10]** :

| Champ | Valeur |
|:-|:-|
| Enable | ✅ |
| Lock | ☐ |
| Block private networks | ☐ **décoché** |
| Block bogon networks | ☐ **décoché** |
| IPv4 Configuration Type | **Static IPv4** |
| IPv6 Configuration Type | **None** |
| IPv4 address | **`10.10.10.1`** / **`24`** |
| IPv4 Upstream Gateway | **Auto-detect** — ⚠️ **surtout pas de passerelle** |

→ **Save** → **Apply changes**

☐ Même chose pour **[LAB20]** en `10.10.20.1/24` et **[LAB30]** en `10.10.30.1/24`

> 🔴 **Une passerelle sur une interface interne** fait croire à OPNsense qu'il y a un second accès Internet par là. Symptôme : Internet coupé de façon intermittente pour tout le lab.

### ✅ Vérifier

☐ **Interfaces** → **Overview** : `LAN`, `LAB10`, `LAB20`, `LAB30` sont **up**, chacune avec sa bonne adresse

### 5.11 Le DHCP — Dnsmasq

**Depuis OPNsense 26.1, les nouvelles installations utilisent Dnsmasq pour le DHCP.** ISC DHCP n'est plus inclus et Kea est une alternative. Les tutos qui parlent de *Services ‣ ISC DHCPv4* ne s'appliquent plus.

> **DNS et DHCP ne se marchent pas dessus :** Unbound garde le **port 53** (le DNS de tes clients) ; Dnsmasq écoute son DNS sur le **port 53053** et ne fait ici que le DHCP. Ne modifie pas ces ports.

#### a) Réglages généraux

☐ **Services** → **Dnsmasq DNS & DHCP** → **General**

| Champ | Valeur |
|:-|:-|
| Enable | ✅ |
| Listen port | **`53053`** — valeur par défaut, **ne pas mettre 53** |
| Interface | **LAN**, **LAB10**, **LAB20**, **LAB30** |
| DHCP register firewall rules | ✅ — crée automatiquement les règles qui autorisent le DHCP |

→ **Apply**

#### b) Les plages

☐ Onglet **DHCP ranges** → vérifie la plage **LAN** créée à la console (`10.10.0.100` → `10.10.0.199`), puis **+** pour chaque VLAN :

| Interface | Start address | End address |
|:-|:-|:-|
| LAB10 | `10.10.10.100` | `10.10.10.199` |
| LAB20 | `10.10.20.100` | `10.10.20.199` |
| LAB30 | `10.10.30.100` | `10.10.30.199` |

→ **Save** après chaque plage → **Apply**

> 🧯 **Deux plages sur LAN ?** Supprime le doublon. Deux plages identiques sur une interface = des baux incohérents.

#### c) Le DNS pour les clients

☐ **Services** → **Unbound DNS** → **General** : **Enable** ✅ · Listen Port **`53`** · Network Interfaces **All** → **Apply**

### 5.12 Les règles du lab

**Principe :** une interface sans règle bloque tout par défaut. Les règles DHCP ont été créées automatiquement en 5.11. On ajoute seulement ce qui doit passer, puis un blocage final **journalisé** pour que Wazuh voie les tentatives.

**Évaluation :** première règle qui correspond, de haut en bas, **sur l'interface d'entrée du trafic**. Une réponse à une connexion autorisée repasse toujours : pas besoin de règle retour.

#### a) Les alias

☐ **Firewall** → **Aliases** → **+** :

| Name | Type | Content | Description |
|:-|:-|:-|:-|
| `LAB_CIBLES` | Network(s) | `10.10.20.0/24`, `10.10.30.0/24` | Cibles + AD |
| `RESEAUX_PRIVES` | Network(s) | `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` | RFC1918 |
| `WAZUH` | Host(s) | `192.168.1.30` | Serveur Wazuh (portable) |
| `WAZUH_PORTS` | Port(s) | `1514`, `1515` | Agents (données + inscription) |

→ **Apply**

#### b) LAB10 — attaque

☐ **Firewall** → **Rules** → interface **LAB10** → crée **dans cet ordre** :

| # | Action | Proto | Source | Destination | Port | Log | Actif | Description |
|--:|:-|:-|:-|:-|:-|:-|:-|:-|
| 1 | Pass | TCP/UDP | LAB10 net | **LAB10 address** | **53** (DNS) | ☐ | ✅ | `DNS vers OPNsense` |
| 2 | Pass | any | LAB10 net | **`LAB_CIBLES`** | any | ☐ | ✅ | `Attaque vers cibles et AD` |
| 3 | Pass | TCP | LAB10 net | **`WAZUH`** | **`WAZUH_PORTS`** | ☐ | ✅ | `Agents Wazuh` |
| 4 | Pass | any | LAB10 net | **`RESEAUX_PRIVES`** + ✅ **Invert** (= tout sauf le privé) | any | ✅ | ☐ **désactivée** | `INTERNET - activer uniquement pour les mises à jour` |
| 5 | Block | any | any | any | any | ✅ | ✅ | `Tout le reste` |

→ **Apply**

> 💡 **La règle 4 est ton interrupteur Internet.** Tu l'actives (case *Enabled* → Apply) le temps d'un `apt full-upgrade` ou d'une mission autorisée, puis tu la désactives. Grâce à l'**Invert** sur les réseaux privés, même activée, elle n'ouvre **jamais** la maison (`192.168.1.0/24`) au lab.

#### c) LAB20 — cibles et LAB30 — AD

☐ **Firewall** → **Rules** → interface **LAB20** :

| # | Action | Proto | Source | Destination | Port | Log | Description |
|--:|:-|:-|:-|:-|:-|:-|:-|
| 1 | Pass | TCP | LAB20 net | **`WAZUH`** | **`WAZUH_PORTS`** | ☐ | `Agents Wazuh - seule sortie autorisée` |
| 2 | Block | any | any | any | any | ✅ | `Cibles : aucun sortant` |

☐ **Même chose sur LAB30** avec `LAB30 net`
→ **Apply**

> **La seule sortie des cibles, c'est Wazuh.** Sans la règle 1, les agents installés sur les cibles ne remontent jamais rien, et ton SOC ne voit que la moitié de l'exercice.

#### d) Le NAT

☐ **Firewall** → **NAT** → **Source NAT** (ou **Outbound** si c'est le libellé affiché) : mode **Automatic** → rien à faire. C'est ce qui permet au VLAN 10 de sortir quand la règle 4 est active.

### ✅ Vérifier — la matrice de tests

À faire **après l'étape 6**, depuis un clone Kali en VLAN 10, puis depuis une cible en VLAN 20. Ouvre en parallèle **Firewall** → **Log Files** → **Live View** : chaque blocage doit y apparaître.

| Depuis | Commande | Règle 4 désactivée | Règle 4 activée |
|:-|:-|:-|:-|
| Kali (VLAN 10) | `ip -4 addr` | Adresse en `10.10.10.1xx` | idem |
| Kali | `dig opnsense.org @10.10.10.1` | ✅ réponse | ✅ |
| Kali | `ping -c3 1.1.1.1` | ❌ **bloqué** | ✅ |
| Kali | `ping -c3 192.168.1.1` | ❌ **bloqué** | ❌ **bloqué** |
| Kali | `ping -c3 10.10.20.1xx` (une cible) | ✅ | ✅ |
| Cible (VLAN 20) | `ping -c3 1.1.1.1` | ❌ **bloqué** | ❌ |
| Cible | `ping -c3 10.10.10.1xx` (Kali) | ❌ **bloqué** | ❌ |

### 5.13 Suricata en mode IDS

**Mode IDS = détection seule.** En IPS, Suricata bloquerait tes propres attaques et tu déboguerais ton pare-feu au lieu de t'entraîner. Reste en IDS les premiers mois.

#### a) Administration

☐ **Services** → **Intrusion Detection** → **Administration** → onglet **Settings**

| Champ | Valeur |
|:-|:-|
| Enabled | ✅ |
| Capture mode | **PCAP live mode (IDS)** |
| Promiscuous mode | ✅ |
| Pattern matcher | **Hyperscan** (sinon *Default*) |
| Interfaces | **LAB10**, **LAB20**, **LAB30** — ⚠️ **pas le WAN** |
| Home networks | `10.10.0.0/16` |
| Enable syslog alerts | ✅ |
| Enable eve syslog output | ✅ — pour Wazuh à l'étape 13 |

→ **Apply**

> **Pourquoi pas le WAN ?** Derrière le NAT, tu n'y verrais que l'adresse d'OPNsense, jamais celle de la machine du lab qui a déclenché l'alerte.

#### b) Télécharger les règles

☐ Onglet **Download** → coche :
- **ET open** — toutes les catégories `emerging-*`
- **abuse.ch** — *SSL Blacklist*, *Feodo Tracker*, *URLhaus*

☐ **Download & Update Rules** → attends la fin (quelques minutes)

#### c) La politique d'alerte

☐ Onglet **Policies** → **+**

| Champ | Valeur |
|:-|:-|
| Enabled | ✅ |
| Priority | `1` |
| Description | `Tout en alerte - mode IDS` |
| Rulesets | **tous** ceux téléchargés |
| Action | **Alert** — ⚠️ **jamais Drop** en phase d'apprentissage |

→ **Save** → **Apply**

#### d) Mise à jour quotidienne

☐ **System** → **Settings** → **Cron** → **+**

| Champ | Valeur |
|:-|:-|
| Minutes / Hours | `0` / `3` |
| Day of month / Months / Days of week | `*` / `*` / `*` |
| Command | **Update and reload intrusion detection rules** |
| Description | `MAJ regles Suricata` |

→ **Save** → **Apply**

### ✅ Vérifier

Depuis un clone Kali en VLAN 10, **règle 4 activée** :

```bash
curl http://testmynids.org/uid/index.html
```

☐ **Services** → **Intrusion Detection** → **Administration** → onglet **Alerts** : une alerte **`GPL ATTACK_RESPONSE id check returned root`** apparaît dans la minute.

> 🧯 **Aucune alerte ?** Dans l'ordre : Suricata *Enabled* ? interface LAB10 cochée ? règles téléchargées (onglet *Download*, dates remplies) ? politique créée et **Apply** fait ? le `curl` a-t-il vraiment répondu (règle 4 active) ?
> 🧯 **Suricata ne démarre pas** après le téléchargement de toutes les règles : manque de mémoire. Passe la VM à **8192** Mo.

### 5.14 Sauvegarder

☐ **System** → **Configuration** → **Backups** → **Download configuration** → ✅ chiffrer avec un mot de passe → range le fichier **hors de cette machine**
☐ Proxmox → Shell :

```bash
qm snapshot 100 opnsense-base --description "OPNsense 26.7.3 configure, VLAN + regles + IDS"
```

> **Refais les deux avant chaque changement important.** Le fichier XML est ta vraie sauvegarde : c'est lui qui servira à la migration de l'étape 15.

---

## Étape 6 — Le template Kali

**🎥** [Kali sur Proxmox](https://www.youtube.com/watch?v=MxRJ2DlWbaw) · [Templates & Snapshots Explained](https://www.youtube.com/watch?v=KymIW8Tzj_I) ⭐ · [Full vs Linked Clones](https://www.youtube.com/watch?v=ukngmqjuwr0)

### 6.1 Créer la VM

☐ ISO `kali-linux-2026.2-installer-amd64.iso` dans `local` → ISO Images (**Download from URL**)
☐ **OPNsense** → Firewall → Rules → LAB10 → **active la règle 4 (Internet)** → **Apply** — l'installeur Kali télécharge des paquets

```bash
qm create 900 \
  --name kali-golden --ostype l26 \
  --machine q35 --bios seabios \
  --cpu host --cores 4 --memory 8192 \
  --scsihw virtio-scsi-single \
  --scsi0 local-zfs:80,discard=on,ssd=1,iothread=1 \
  --ide2 local:iso/kali-linux-2026.2-installer-amd64.iso,media=cdrom \
  --boot order='scsi0;ide2' \
  --net0 virtio,bridge=vmbr1,tag=10 \
  --agent enabled=1 --vga std
```

> ⚠️ **`tag=10` est indispensable.** Sans lui, Kali atterrit sur le LAN de gestion au lieu du VLAN d'attaque.

### 6.2 Installer

☐ **Start** → **Console** → **Graphical install**

| Écran | Valeur |
|:-|:-|
| Langue / Pays / Clavier | Français · France · Français |
| Réseau | Configuré automatiquement par DHCP (adresse `10.10.10.1xx`) |
| Hostname / Domaine | `kali-golden` / `lab.internal` |
| Utilisateur | Ton nom d'utilisateur + mot de passe fort |
| Partitionnement | **Assisté — utiliser un disque entier** · tout dans une seule partition |
| Logiciels | Bureau **Xfce** + **top10** (le reste s'ajoute après) |
| GRUB | **Oui**, sur `/dev/sda` |

☐ Au redémarrage : VM 900 → Hardware → `ide2` → **Do not use any media**

☐ Dans Kali :

```bash
sudo apt update && sudo apt full-upgrade -y
sudo apt install -y qemu-guest-agent
sudo systemctl enable --now qemu-guest-agent
sudo reboot
```

☐ Ajoute ton outillage, tes dotfiles, tes wordlists

### ✅ Vérifier

☐ Proxmox → VM 900 → **Summary** → **IPs** : `10.10.10.1xx`
☐ Passe la **matrice de tests de 5.12** (lignes Kali), règle 4 activée puis désactivée

### 6.3 Nettoyer avant de figer

**L'étape que tout le monde saute — et que la v2 faisait mal.** Regénérer le `machine-id` dans le template donne **le même identifiant à tous les clones** : même adresse DHCP, conflits d'IP, agents Wazuh qui s'écrasent. Il faut **le vider**, pour que chaque clone génère le sien à son premier démarrage.

```bash
# Historique
history -c && rm -f ~/.bash_history ~/.zsh_history

# Identifiant machine : vidé (regénéré au 1er boot de chaque clone)
sudo truncate -s 0 /etc/machine-id
sudo rm -f /var/lib/dbus/machine-id
sudo ln -s /etc/machine-id /var/lib/dbus/machine-id

# Clés SSH de l'hôte : supprimées (recréées dans chaque clone)
sudo rm -f /etc/ssh/ssh_host_*

# Caches et baux DHCP
sudo apt clean
sudo rm -f /var/lib/dhcp/*.leases /var/lib/NetworkManager/*.lease

sudo poweroff
```

> ⚠️ **Aucune donnée client, aucun credential, aucune clé privée dans le template.** Un golden image contaminé contamine toutes les missions futures.

☐ **OPNsense : désactive la règle 4** → Apply

### 6.4 Figer et cloner

☐ VM 900 **éteinte** → clic droit → **Convert to template**

Pour chaque mission :

```bash
qm clone 900 101 --name mission-client-2026-09       # clone lié (par défaut depuis un template)
qm start 101
```

☐ **Au premier démarrage du clone**, dans Kali :

```bash
sudo hostnamectl set-hostname mission-client-2026-09
sudo dpkg-reconfigure openssh-server       # recrée les clés SSH
cat /etc/machine-id                         # doit être rempli, et différent d'un clone à l'autre
```

☐ `qm snapshot 101 avant-exploitation` avant chaque phase risquée
☐ Fin de mission : **exporte tes preuves**, puis `qm destroy 101 --purge`

> 🔁 **Reconstruis le template tous les 2-3 mois** : convertis-le en clone complet (`qm clone 900 950 --full 1`), mets-le à jour avec la règle 4 activée, refais 6.3, reconvertis.

---

## Étape 7 — Les cibles

**Principe pour ne jamais te battre avec le réseau :** une cible se **construit** là où Internet est accessible (VLAN 10, règle 4 activée), puis se **déplace** en VLAN 20 ou 30 une fois prête. Installe l'**agent Wazuh avant le déplacement** (après l'étape 12).

☐ **Snapshot juste après installation** de chaque cible
☐ Changer de VLAN sans changer de MAC : VM → **Hardware** → `net0` → **Edit** → VLAN Tag `20` → **OK** *(par l'interface, la MAC est conservée)*

### 7.1 Metasploitable 2

Un vieux système (Ubuntu 8.04) : il ne connaît **ni VirtIO ni le SCSI moderne**. Carte réseau **e1000**, disque **IDE**.

```bash
apt install -y unzip
cd /root
wget -O msf2.zip "https://sourceforge.net/projects/metasploitable/files/Metasploitable2/metasploitable-linux-2.0.0.zip/download"
unzip msf2.zip

qm create 201 --name msf2 --ostype l26 --cores 1 --memory 1024 \
  --net0 e1000,bridge=vmbr1,tag=20
qm disk import 201 Metasploitable2-Linux/Metasploitable.vmdk local-zfs
qm set 201 --ide0 local-zfs:vm-201-disk-0 --boot order=ide0
qm snapshot 201 propre
qm start 201
```

Login `msfadmin` / `msfadmin`. Pas d'agent Wazuh possible sur un système aussi ancien : il sert à la vue réseau (Suricata).

### 7.2 DVWA

☐ VM Ubuntu Server 24.04 (`202`, 2 cœurs, 2 Go, 20 Go, `tag=10`), règle 4 activée :

```bash
sudo apt update && sudo apt install -y docker.io docker-compose-v2 git
git clone https://github.com/digininja/DVWA.git && cd DVWA
sudo docker compose up -d
```

☐ Vérifie `http://<ip>:4280` depuis Kali → **Setup / Reset DB**
☐ Agent Wazuh (étape 13) → **tag VLAN `20`** → règle 4 désactivée → snapshot

### 7.3 VulnHub (fichiers `.ova`)

```bash
tar -xvf machine.ova                    # extrait un .ovf et un .vmdk
qm create 203 --name vulnhub-xxx --ostype l26 --cores 2 --memory 2048 \
  --net0 e1000,bridge=vmbr1,tag=20
qm disk import 203 machine-disk1.vmdk local-zfs
qm set 203 --sata0 local-zfs:vm-203-disk-0 --boot order=sata0
```

> 🧯 **La VM ne démarre pas ?** Essaie `--ide0` au lieu de `--sata0`. **Pas d'adresse IP ?** Garde `e1000` : beaucoup d'images VulnHub n'ont pas le pilote VirtIO.

### 7.4 AD de test (VLAN 30)

☐ ISO **Windows Server 2025 Evaluation** (180 jours, fonctionne hors ligne) + 2 clients Windows 11
☐ Réseau `tag=30` · disque SCSI + ISO VirtIO pour le pilote `vioscsi\2k25\amd64`
☐ Le contrôleur de domaine est le **DNS** de ses clients (configuration statique dans le VLAN 30)

---

## Étape 8 — Le passthrough GPU

**🎥** [Passthrough GPU sur Proxmox 9 — AMD & NVIDIA](https://www.youtube.com/watch?v=ys6VaIA4MDE) ⭐ · [What Every Tutorial Gets Wrong](https://www.youtube.com/watch?v=M1b_HGSKsds)

> 🔴 **L'étape la plus difficile. Compte une soirée.** Tout le reste tourne déjà : tu peux échouer sans rien casser.

### 8.0 Ce qu'il faut savoir sur ta carte avant de commencer

**AMD ne supporte pas officiellement le passthrough de la RX 7900 XTX.** La communauté le fait fonctionner, mais la série RX 7000 a un **défaut de réinitialisation** (*reset bug*) : une fois la VM arrêtée, la carte peut refuser de redémarrer tant que l'hôte n'a pas redémarré.

**Les règles qui évitent 90 % des soucis :**

| ✅ Fais | ❌ Ne fais pas |
|:-|:-|
| Éteins Windows **proprement** (menu Démarrer → Arrêter) | **Reboot** de la VM depuis Proxmox |
| Si la VM ne redémarre pas après un arrêt → **redémarre l'hôte** | Passer la carte successivement à plusieurs VMs |
| Garde un écran sur l'**iGPU** pour la console Proxmox | Blacklister `amdgpu` (tu perdrais aussi l'iGPU) |

### 8.1 Vérifier les groupes IOMMU

```bash
for d in /sys/kernel/iommu_groups/*/devices/*; do
  n=${d#*/iommu_groups/*}; n=${n%%/*}
  printf 'Groupe %s ' "$n"; lspci -nns "${d##*/}"
done | sort -V
```

☐ Repère les deux lignes de la **7900 XTX** : `VGA compatible controller` **et** `Audio device`, même adresse `XX:00.0` / `XX:00.1`
☐ **Elles doivent être seules dans leur groupe** (ou uniquement avec le pont PCIe au-dessus d'elles)

### 8.2 Relever les identifiants

```bash
lspci -nn | grep -i -e "VGA" -e "Audio"
```

Tu verras **deux cartes AMD** : l'iGPU du Ryzen et la 7900 XTX. Prends les identifiants `[1002:xxxx]` de la **carte dédiée** — celle de la même adresse `XX:00` que tu as repérée en 8.1.

> Pour une RX 7900 XTX (Navi 31), c'est **généralement** `1002:744c` (vidéo) et `1002:ab30` (audio). **Utilise ceux que tu lis à l'écran**, pas ceux-ci.

### 8.3 Lier la 7900 XTX à vfio-pci

```bash
cat > /etc/modprobe.d/vfio.conf <<'EOF'
options vfio-pci ids=1002:XXXX,1002:YYYY disable_vga=1
softdep amdgpu pre: vfio-pci
softdep snd_hda_intel pre: vfio-pci
EOF

cat > /etc/modules-load.d/vfio.conf <<'EOF'
vfio
vfio_iommu_type1
vfio_pci
EOF

update-initramfs -u -k all
reboot
```

**Pourquoi chaque ligne**

| Ligne | Rôle |
|:-|:-|
| `ids=…` | `vfio-pci` réclame **uniquement** la 7900 XTX, par identifiant. L'iGPU a un autre identifiant : `amdgpu` le garde |
| `softdep amdgpu pre: vfio-pci` | Charge `vfio-pci` **avant** `amdgpu`. Sans ça, `amdgpu` peut saisir la 7900 XTX le premier au démarrage |
| `softdep snd_hda_intel pre: vfio-pci` | Même chose pour la fonction audio HDMI |
| `update-initramfs` | L'ordre de chargement est figé dans l'initramfs : sans reconstruction, rien ne change |

> ⚠️ **LE piège de ta machine : ne blackliste PAS `amdgpu`.** Ton iGPU **et** ta 7900 XTX utilisent le même pilote. Le bloquer priverait l'hôte de sa console.
> `vfio_virqfd` n'existe plus sur les noyaux récents : ne l'ajoute pas, contrairement aux anciens tutos.

### ✅ Vérifier

```bash
lspci -nnk | grep -A3 -i -e vga -e audio
```

☐ **7900 XTX** (vidéo **et** audio) → `Kernel driver in use: vfio-pci`
☐ **iGPU** → `Kernel driver in use: amdgpu`
☐ L'écran de la carte mère affiche toujours la console Proxmox

**Si c'est le cas, tu as gagné.**

> 🧯 **La 7900 XTX est encore en `amdgpu`** : les `softdep` manquent, ou l'initramfs n'a pas été reconstruit. `cat /etc/modprobe.d/vfio.conf`, puis `update-initramfs -u -k all && reboot`.
> 🧯 **Écran noir dans Windows / erreur Code 43** : désactive **Re-Size BAR** au BIOS en premier. C'est la cause la plus fréquente sur les cartes AMD.

---

## Étape 9 — La VM Windows

**🎥** 🇫🇷 [Windows 11 en VM sur Proxmox avec VirtIO](https://www.youtube.com/watch?v=8JkV2b81a3M) · ⭐ [Step-by-Step with VirtIO](https://www.youtube.com/watch?v=J7kCLHVwjj4) · [Nested virtualization, WSL et Docker](https://www.youtube.com/watch?v=Xduub52ERmc)

> ⚠️ **Prérequis : le SSD 2 To.** Il est encore « À acheter » dans [Manual Benchmark.md](Manual%20Benchmark.md). Installe-le dans le slot **`M2_3`** (relié au chipset X870 — **pas `M2_2`**, qui partage sa bande passante avec l'USB4).

### 9.0 Le changement de méthode par rapport à la v2

La v2 donnait le disque à Windows en **VirtIO Block**. Pour ton double usage VM + bare metal, c'est le mauvais choix :

| | VirtIO Block (v2) | **Passthrough du contrôleur NVMe** (v3) ✅ |
|:-|:-|:-|
| Ce que Windows voit | Un disque virtuel Red Hat | **Le vrai SN850X** |
| Pilote à charger à l'installation | Oui | **Aucun** |
| Démarrage bare metal (F11) | Risque d'écran bleu `INACCESSIBLE_BOOT_DEVICE` | **Même pilote NVMe dans les deux modes** |
| Performances | Bonnes | **Natives** |

### 9.1 Identifier le SSD 2 To

> 🔴 **Tes deux SN850X ont le même identifiant PCI.** N'ajoute **jamais** l'identifiant du NVMe dans `/etc/modprobe.d/vfio.conf` : `vfio-pci` saisirait **aussi le SSD 4 To de Proxmox** et l'hôte ne démarrerait plus. Le NVMe se passe **par son adresse PCI**, uniquement dans la configuration de la VM.

```bash
for n in /sys/class/nvme/nvme*; do
  addr=$(basename "$(readlink -f "$n/device")")
  grp=$(basename "$(readlink -f "$n/device/iommu_group")")
  printf '%s  %s  groupe %s  %s  %s\n' "$(basename "$n")" "$addr" "$grp" \
    "$(cat "$n/model" | xargs)" "$(numfmt --to=iec $(( $(cat /sys/block/$(basename "$n")n1/size) * 512 )))"
done
zpool status rpool          # le disque listé ici est celui de Proxmox : NE PAS le passer
```

☐ Note l'**adresse** (ex. `0000:0a:00.0`) de la ligne **~1,8 Gio** qui n'apparaît **pas** dans `zpool status`
☐ Vérifie que son groupe ne contient que lui : `ls /sys/kernel/iommu_groups/<groupe>/devices/`

> 🧯 **Le groupe contient d'autres périphériques du chipset ?** Le passthrough du contrôleur n'est pas possible proprement. Repli : passer le disque entier par identifiant — `qm set 300 --scsi1 /dev/disk/by-id/nvme-WD_BLACK_SN850X_2000GB_XXXX` — en acceptant le risque au démarrage bare metal.

### 9.2 Créer la VM

☐ ISO Windows 11 25H2 et `virtio-win.iso` dans `local` → ISO Images

```bash
qm create 300 \
  --name win11 --ostype win11 \
  --machine q35 --bios ovmf \
  --efidisk0 local-zfs:1,efitype=4m,pre-enrolled-keys=1 \
  --tpmstate0 local-zfs:1,version=v2.0 \
  --cpu host --cores 8 --memory 32768 --balloon 0 \
  --agent enabled=1 \
  --ide2 local:iso/Win11_25H2_French_x64.iso,media=cdrom \
  --ide0 local:iso/virtio-win.iso,media=cdrom \
  --net0 e1000e,bridge=vmbr0 \
  --hostpci0 0000:0a:00.0,pcie=1 \
  --boot order=ide2
```

*(remplace `0000:0a:00.0` par l'adresse relevée en 9.1, et le nom de l'ISO par le tien)*

| Réglage | Pourquoi |
|:-|:-|
| `pre-enrolled-keys=1` | Secure Boot actif **dans** la VM, avec les clés Microsoft |
| `tpmstate0 … v2.0` | TPM 2.0 exigé par Windows 11 |
| `cpu host` | Indispensable pour la virtualisation imbriquée (WSL, émulateurs) |
| **`e1000e`** pour l'installation | Windows a ce pilote intégré : **Internet fonctionne pendant l'installation**, sans pilote à charger. On passe en VirtIO ensuite |
| Pas de GPU pour l'instant | On installe d'abord avec l'affichage virtuel : un seul problème à la fois |

### 9.3 Installer Windows

☐ **Start** → **Console** → appuie sur une touche quand *« Press any key to boot from CD »* s'affiche
☐ À l'écran de choix du disque : **le SN850X 2 To apparaît directement** — supprime ses partitions éventuelles → installe dessus
☐ Termine l'installation normalement

☐ Dans Windows, depuis le lecteur `virtio-win` :
- `virtio-win-gt-x64.msi` → installe tout
- `guest-agent\qemu-ga-x86_64.msi`

☐ **Arrête Windows** → Proxmox → Hardware → `net0` → **Edit** → Model **VirtIO (paravirtualized)** → **OK** → démarre

### 9.4 🔴 Désactiver le chiffrement avant tout démarrage bare metal

Windows 11 25H2 active souvent le **chiffrement de l'appareil (BitLocker)** tout seul. La clé est scellée dans le **TPM virtuel**. Au premier démarrage bare metal, c'est le **fTPM** de la carte mère qui répond : Windows exige alors la **clé de récupération**.

☐ **Paramètres** → **Confidentialité et sécurité** → **Chiffrement de l'appareil** → **Désactivé**
☐ Vérifie en PowerShell administrateur :

```powershell
manage-bde -status C:          # "Protection désactivée" / "Entièrement déchiffré"
```

☐ Si tu tiens au chiffrement : **sauvegarde la clé de récupération** hors de la machine *avant* le premier F11

### 9.5 GPU et USB

☐ Windows **arrêté**
☐ GPU — `XX:00` sans `.0`, pour passer **toutes les fonctions** (vidéo + audio) :

```bash
qm set 300 --hostpci1 0000:XX:00,pcie=1
```

☐ USB — repère un contrôleur **seul dans son groupe IOMMU** (liste de 8.1, lignes `USB controller`) :

```bash
qm set 300 --hostpci2 0000:ZZ:00.0,pcie=1
```

☐ Branche les écrans sur la **7900 XTX**, clavier et souris sur un port du contrôleur passé
☐ Démarre → installe **AMD Adrenalin** → une fois l'image sur les écrans de la 7900 XTX : `qm set 300 --vga none`

> 🧯 **La VM ne démarre plus depuis le NVMe** après avoir retiré l'ISO : touche `Échap` au logo Proxmox → **Boot Manager** → choisis le périphérique NVMe. Puis Options → **Boot Order** → coche `hostpci0`.
> 🧯 **Quel port USB appartient à quel contrôleur ?** Branche une clé sur un port, puis `lsusb -t` et `ls -l /sys/bus/usb/devices/` sur l'hôte. Recommence port par port.

### 9.6 Le démarrage bare metal (FIFA)

☐ Arrête proprement la VM, redémarre le PC
☐ **F11** → **Windows Boot Manager (WD_BLACK SN850X 2000GB)**
☐ Premier démarrage : Windows détecte le vrai matériel, laisse-le finir. Installe les **pilotes chipset AMD X870**
☐ Vérifie : `Win+R` → `msinfo32` → **État du démarrage sécurisé : Activé**
☐ Lance EA FC 26

> **Activation Windows :** la VM et le bare metal n'ont pas la même empreinte matérielle. Windows peut te redemander l'activation en changeant de mode. Pour limiter ça, donne à la VM l'UUID de ta carte mère :
> ```bash
> qm set 300 --smbios1 uuid=$(dmidecode -s system-uuid)
> ```

### 9.7 Les émulateurs Android

Tu empiles **trois hyperviseurs** : Proxmox → Windows → l'émulateur. Ça fonctionne grâce à la virtualisation imbriquée vérifiée en 3.4, mais avec une perte de performance réelle.

| Option dans Windows | Condition | Conséquence |
|:-|:-|:-|
| **WHPX** | Hyper-V **activé** | Marche en imbriqué, mais Hyper-V dégrade les performances de jeu |
| **AEHD** | Hyper-V **désactivé** | Meilleur pour le gaming, mais moins fiable en imbriqué |

> 🔭 **Si c'est trop lent :** déporte les émulateurs dans **une VM Linux dédiée** sur Proxmox, accélérée directement par KVM — une seule couche au lieu de trois. Tu gardes Android Studio sous Windows pour le développement.

---

## Étape 10 — Les sauvegardes

> ⚠️ **ZFS sur un seul disque ne sauvegarde rien.** Il détecte la corruption, ne la répare pas, et meurt avec le SSD. **C'est aujourd'hui le seul vrai trou de ton architecture.**

### 10.1 Le disque externe

☐ Branche le disque USB → Shell :

```bash
lsblk -o NAME,SIZE,MODEL,SERIAL          # repère-le, ex. /dev/sdb — VÉRIFIE LA TAILLE
```

☐ `pve` → **Disks** → sélectionne le disque USB → **Wipe Disk**
☐ `pve` → **Disks** → **Directory** → **Create: Directory** → Disk = le disque USB · Filesystem **ext4** · Name **`backup-usb`** · ✅ Add Storage

### 10.2 La tâche planifiée

☐ **Datacenter** → **Backup** → **Add**

| Champ | Valeur |
|:-|:-|
| Storage | `backup-usb` |
| Schedule | `sun 02:00` |
| Selection mode | Include selected VMs → **`100` opnsense**, **`900` kali-golden** |
| Mode | **Snapshot** |
| Compression | ZSTD |
| Onglet Retention | Keep Last **`4`** |

☐ **Run now** une première fois → vérifie que la tâche finit en **OK**

### Ce que vzdump ne sauvegarde pas

| Élément | Pourquoi | Comment le protéger |
|:-|:-|:-|
| **Windows (VM 300)** | Son disque est un **périphérique PCI passé**, pas un volume Proxmox | Sauvegarde **depuis Windows** (Veeam Agent Free, ou historique des fichiers) vers le disque externe |
| **Configuration OPNsense** | Déjà dans la VM 100, mais le XML est plus simple à restaurer | Export manuel ([5.14](#514-sauvegarder)) à chaque changement |
| **Clones de mission** | Ce sont des **consommables** | Tes **livrables**, exportés avant destruction |

---

# PARTIE B — Le portable

## Étape 11 — Préparer le portable

### 11.1 Vérifier avant de t'engager

| Point | Minimum | Pourquoi |
|:-|:-|:-|
| **Disque** | **~100 Go libres** pour Wazuh | 50 Go suffisent pour 25 agents sur 90 jours ; 100 Go te laissent de la marge |
| **Port Ethernet** | Un port RJ45, ou un adaptateur USB-Ethernet | Proxmox ne peut pas faire de pont sur une carte Wi-Fi |
| **BIOS** | Virtualisation (VT-x) **activée** | Sans ça, aucune VM |

### 11.2 Installer Proxmox dessus

Même procédure qu'à l'[étape 2](#21-linstallation). Hostname **`pve2.lab.internal`**, IP **`192.168.1.11/24`**, passerelle et DNS `192.168.1.1`. Puis l'[étape 3](#étape-3--réglages-post-installation) (dépôts, ARC plafonné à **4 Go** au lieu de 8 : `4294967296`).

☐ Bail statique `pve2` → `192.168.1.11` sur la Livebox

> ⚠️ **NE crée PAS de cluster entre les deux nœuds.** Un cluster Proxmox à deux nœuds perd son quorum dès qu'un nœud s'arrête, et tes VMs se figent. C'est exactement le scénario à éviter, puisque le PC principal va redémarrer souvent. **Deux nœuds indépendants**, chacun avec son interface web.

### 11.3 Empêcher la mise en veille

Un portable qui ferme son capot s'endort, et ton routeur avec.

```bash
sed -i 's/^#*HandleLidSwitch=.*/HandleLidSwitch=ignore/' /etc/systemd/logind.conf
sed -i 's/^#*HandleLidSwitchExternalPower=.*/HandleLidSwitchExternalPower=ignore/' /etc/systemd/logind.conf
sed -i 's/^#*HandleLidSwitchDocked=.*/HandleLidSwitchDocked=ignore/' /etc/systemd/logind.conf
systemctl restart systemd-logind
```

### ✅ Vérifier

```bash
grep -E '^HandleLidSwitch' /etc/systemd/logind.conf     # 3 lignes, toutes =ignore
```

☐ **Ferme le capot**, attends 2 minutes, puis ouvre `https://192.168.1.11:8006` depuis ton poste d'admin → **ça répond**

> 💡 **Sa batterie est un onduleur gratuit.** Laisse-le branché en permanence.

---

## Étape 12 — Wazuh 4.14 — le SOC

**🎥** [Deploying Wazuh SIEM & XDR on Proxmox](https://www.youtube.com/watch?v=xRlzmovKLt8) ⭐ **exactement ton cas** · [Installation pas à pas](https://www.youtube.com/watch?v=u2pS0Zuzbmc) · [Dashboard SOC](https://www.youtube.com/watch?v=jmW08smYhKI)

### 12.1 La VM, sur le portable

☐ ISO **Ubuntu Server 24.04 LTS** dans `local` de `pve2`

```bash
qm create 110 \
  --name wazuh --ostype l26 \
  --machine q35 --cpu host --cores 4 --memory 12288 --balloon 0 \
  --scsihw virtio-scsi-single \
  --scsi0 local-zfs:100,discard=on,ssd=1,iothread=1 \
  --ide2 local:iso/ubuntu-24.04.3-live-server-amd64.iso,media=cdrom \
  --boot order='scsi0;ide2' \
  --net0 virtio,bridge=vmbr0 \
  --agent enabled=1 --onboot 1
```

*(adapte le nom exact de l'ISO Ubuntu que tu as téléchargée)*

☐ Relève la MAC de `net0` → **bail statique `192.168.1.30`** sur la Livebox **avant** de démarrer

| Écran de l'installeur Ubuntu | Valeur |
|:-|:-|
| Type | **Ubuntu Server** (pas *minimized*) |
| Réseau | DHCP (reçoit `192.168.1.30` grâce au bail) |
| Stockage | Disque entier · ☐ **LVM décoché** (plus simple à agrandir plus tard) |
| Profil | Hostname **`wazuh`** · ton utilisateur |
| SSH | ✅ **Install OpenSSH server** |
| Snaps | Aucun |

☐ Après le redémarrage :

```bash
sudo apt update && sudo apt full-upgrade -y
sudo apt install -y qemu-guest-agent && sudo systemctl enable --now qemu-guest-agent
sudo reboot
```

### 12.2 Installer

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
sudo bash ./wazuh-install.sh -a
```

☐ **Note le mot de passe `admin`** affiché à la fin
☐ Tous les mots de passe restent récupérables :

```bash
sudo tar -O -xvf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt
```

☐ **Bloque les mises à jour automatiques de Wazuh** — un agent plus récent que le serveur ne se connecte plus :

```bash
sudo sed -i "s/^deb /#deb /" /etc/apt/sources.list.d/wazuh.list
sudo apt update
```

### ✅ Vérifier

☐ **`https://192.168.1.30`** → login `admin` → le tableau de bord s'affiche

```bash
sudo systemctl status wazuh-manager wazuh-indexer wazuh-dashboard --no-pager | grep -E 'Active:'
# 3 lignes "active (running)"
```

> 🧯 **L'indexeur refuse de démarrer** : presque toujours `vm.max_map_count`.
> ```bash
> echo "vm.max_map_count=262144" | sudo tee -a /etc/sysctl.conf && sudo sysctl -p
> sudo systemctl restart wazuh-indexer
> ```

---

## Étape 13 — Brancher les sources

**🎥** [Installer les agents Wazuh](https://www.youtube.com/watch?v=OG8V2O-j9FE) · [Setup rapide](https://www.youtube.com/watch?v=xxStl870B6k)

**C'est ça qui transforme l'outil en SOC.** Sans sources, tu as un tableau de bord vide.

### 13.1 Les agents

☐ Tableau de bord Wazuh → **Agents management** → **Deploy new agent**
☐ Choisis l'OS · Server address **`192.168.1.30`** · un nom d'agent **unique** · un groupe → **copie la commande générée** et exécute-la sur la machine

> La commande générée installe **exactement la version du serveur**. Utilise toujours celle-là, jamais un paquet trouvé ailleurs.

| Où | Réseau | Particularité |
|:-|:-|:-|
| **Chaque cible** (DVWA, AD…) | VLAN 10 pendant l'installation, puis 20/30 | Autorisée en permanence par la règle *Agents Wazuh* ([5.12](#512-les-règles-du-lab)) |
| **Clones Kali** | VLAN 10 | Idem |
| **VM Windows** | Maison | Paquet **Windows** |
| **`pve` et `pve2`** | Maison | Paquet **Linux DEB amd64** (Proxmox 9 = Debian 13) |

> 💡 **Tous les agents du lab apparaissent avec l'IP `192.168.1.20`** : leur trafic sort par le NAT d'OPNsense. C'est normal. Tu les distingues par leur **nom**, d'où l'importance de noms uniques.

### ✅ Vérifier

☐ **Agents management** → chaque agent est **Active**

> 🧯 **Agent en *Never connected*** depuis une cible : sur OPNsense, la règle *Agents Wazuh* existe-t-elle sur l'interface de la cible ? **Firewall → Log Files → Live View**, filtre sur `192.168.1.30`.

### 13.2 La bonne pratique des clones

Un clone qui démarre avec l'agent du template **usurpe l'identité** de l'agent précédent. Dans le template (avant 6.3) :

```bash
sudo systemctl disable wazuh-agent
sudo rm -f /var/ossec/etc/client.keys
```

Dans chaque clone : réinscris l'agent avec un nom de mission, puis `sudo systemctl enable --now wazuh-agent`.

### 13.3 Syslog d'OPNsense

**Wazuh n'écoute pas le syslog par défaut** : sans cette étape, OPNsense envoie ses journaux dans le vide.

#### a) Côté Wazuh

```bash
sudo nano /var/ossec/etc/ossec.conf
```

Ajoute ce bloc **à l'intérieur** de `<ossec_config>`, à côté du bloc `<remote>` existant (ne remplace pas celui-ci) :

```xml
<remote>
  <connection>syslog</connection>
  <port>514</port>
  <protocol>udp</protocol>
  <allowed-ips>192.168.1.20</allowed-ips>
  <local_ip>192.168.1.30</local_ip>
</remote>
```

```bash
sudo systemctl restart wazuh-manager
sudo ss -ulnp | grep ':514'          # wazuh-remoted écoute sur 192.168.1.30:514
```

#### b) Côté OPNsense

☐ **System** → **Settings** → **Logging / Targets** → **+**

| Champ | Valeur |
|:-|:-|
| Enabled | ✅ |
| Transport | **UDP(4)** |
| Applications | **filter** (pare-feu) et **suricata** |
| Levels | laisser tout |
| Hostname | `192.168.1.30` |
| Port | `514` |
| RFC5424 | ☐ décoché |
| Description | `Wazuh` |

→ **Save** → **Apply**

### ✅ Vérifier

```bash
sudo tcpdump -ni any udp port 514 -c 5       # des paquets arrivent de 192.168.1.20
```

☐ Relance le test Suricata de [5.13](#513-suricata-en-mode-ids) → l'alerte apparaît dans Wazuh (**Threat Hunting**)

> 🧯 **Les paquets arrivent mais rien ne s'affiche :** Wazuh n'a pas de décodeurs prêts à l'emploi pour tous les journaux OPNsense. Les alertes **Suricata** sont les plus exploitables. Pour confirmer la réception brute, active temporairement `<logall>yes</logall>` dans `ossec.conf` et regarde `/var/ossec/logs/archives/archives.log`.

> 💡 **L'exercice qui fait progresser :** lance une attaque depuis un clone Kali, puis passe côté Wazuh et demande-toi *qu'est-ce que j'aurais vu, et qu'est-ce qui m'a échappé ?*

---

# PARTIE C — Vers l'extérieur, puis vers la maison

> Ces étapes arrivent plus tard. Leur contenu sera **à re-vérifier contre les versions du moment** : OPNsense publie deux versions majeures par an.

## Étape 14 — WireGuard et DNS dynamique

**🎥** [OPNsense — WireGuard Road Warrior Setup](https://www.youtube.com/watch?v=uiJCE-cWCt0) ⭐ · [Set up WireGuard VPN on OPNsense](https://www.youtube.com/watch?v=b58PpuIsQ3A)

### 14.1 DNS dynamique

☐ **System** → **Firmware** → **Plugins** → **`os-ddclient`**
☐ **Services** → **Dynamic DNS** → **Settings** → **+** : ton fournisseur, identifiants, nom d'hôte

| Champ | Valeur |
|:-|:-|
| Check ip method | **Un service web** (ex. *ipify*) — ⚠️ **pas « Interface »** |
| Interface to monitor | WAN |

> 🔴 **Pourquoi pas « Interface » :** tant que la Livebox est là, le WAN d'OPNsense a une adresse **privée** (`192.168.1.20`). Ton nom DNS pointerait vers une adresse injoignable depuis l'extérieur. La méthode web lit ta vraie IP publique Orange.

### 14.2 WireGuard

☐ **VPN** → **WireGuard** → onglet **Instances** → **+** : port `51820`, clés générées, adresse du tunnel **`10.10.50.1/24`**
☐ Onglet **Peers** → **un peer par appareil**, adresse `10.10.50.x/32`
☐ **Interfaces** → **Assignments** → assigne l'instance WireGuard → nom **`VPN`** → Enable
☐ **Firewall** → **Rules** → **WAN** → Pass · UDP · destination **WAN address** · port **51820**
☐ **Livebox** → redirection de port **UDP 51820** → `192.168.1.20` (disparaîtra à l'étape 17)

### ⚠️ Les règles à graver

Tu vas te connecter **depuis le réseau d'un client**. Mal cloisonné, ton VPN crée un pont entre l'infrastructure de ce client et ton lab — donc potentiellement entre deux clients.

| Règle | Où | Pourquoi |
|:-|:-|:-|
| **Réseau VPN séparé** `10.10.50.0/24`, jamais mélangé | Interface `VPN` | Le trafic distant reste identifiable |
| **Split tunnel** : côté client, `AllowedIPs = 10.10.10.0/24` uniquement | Fichier du peer | Le réseau du client n'est pas routé chez toi |
| **Aucune règle VPN → `LAB_CIBLES`** | Règles de l'interface `VPN` | Une cible vulnérable ne doit jamais être joignable de l'extérieur |
| **Une clé par appareil**, révocable | Onglet Peers | Un portable perdu se coupe en une ligne |
| **Connexions journalisées** vers Wazuh | Log ✅ sur les règles `VPN` | Tu sais qui, quand, d'où |

> 🚩 **Ne route jamais tout ton trafic client à travers ton lab domestique.** Au-delà du risque technique, c'est un problème contractuel.

---

## Étape 15 — Migrer OPNsense sur le portable

**Achats : adaptateur USB-Ethernet (~15 €) + switch manageable (~30 €, type TL-SG108E).**

☐ **Sauvegarde la config** : **System** → **Configuration** → **Backups** → **Download**
☐ Sur `pve2` : `vmbr0` sur l'Ethernet intégré (WAN), **`vmbr1` sur l'adaptateur USB** (LAN, VLAN aware, **avec** le port de l'adaptateur en *Bridge ports*)
☐ Crée la VM OPNsense sur `pve2` **avec le même gabarit qu'en 5.3** : `net0` → `vmbr0`, `net1` → `vmbr1`

> 💡 **Réutilise la MAC de l'ancienne `net0`** (Hardware → net0 → Edit → MAC address) : la Livebox lui redonnera `192.168.1.20` sans toucher au bail.
> 💡 **Mêmes cartes VirtIO dans le même ordre** = mêmes noms `vtnet0` / `vtnet1` : la configuration restaurée retrouve ses interfaces sans réassignation.

☐ Installe OPNsense (5.4) → **restaure** la configuration sauvegardée → **éteins la VM OPNsense du PC principal**
☐ Branche le switch sur l'adaptateur USB, bascule les appareils **câblés** dessus

À ce stade, le filaire de la maison est filtré, et ton PC principal est **totalement libre de redémarrer**.

---

## Étape 16 — Le Wi-Fi derrière le pare-feu

**Achat : un point d'accès Wi-Fi (~80-120 €), idéalement multi-SSID mappé sur les VLAN (UniFi, Omada).**

☐ Branche le point d'accès **en aval d'OPNsense**, sur le switch
☐ ⚠️ **Désactive le Wi-Fi de la Livebox** — sinon tes appareils sans fil continuent de la contourner
☐ Un SSID par usage : `home`, `iot` (VLAN 40), `guest`

**À ce stade, 100 % du trafic domestique traverse OPNsense et alimente ton SOC.**

---

## Étape 17 — Supprimer la Livebox

Possible **uniquement** parce que tu as un ONT séparé, pas de décodeur TV et pas de téléphonie fixe.

☐ **Interfaces** → **Devices** → **VLAN** : crée le **VLAN 832** sur la carte WAN, avec **VLAN priority 6**
☐ Assigne ce VLAN comme nouvelle interface WAN
☐ Client DHCP avec l'**authentification Orange** : option 90 dérivée de ton identifiant `fti/…`, plus les options d'identification exigées par Orange
☐ Branche OPNsense **directement sur l'ONT**

> ⚠️ **Orange fait évoluer ses exigences** (options DHCP, priorité CoS des requêtes). Au moment de le faire, **valide la configuration contre un guide récent** plutôt que contre ce document.

**Guides francophones de référence :**
- [Remplacer la Livebox Fibre Orange par pfSense — Not A Robot](https://www.notarobot.fr/2020/05/29/remplacer-la-livebox-orange-par-son-routeur/)
- [Fibre Orange et routeur à la place de la Livebox — gonzague.me](https://gonzague.me/remplacer-sa-livebox-fibre-orange-par-un-routeur-linux)
- [Fibre Orange en DHCP avec routeur — Linux Server Wiki](https://wiki.csnu.org/index.php/Fibre_orange_en_DHCP_avec_routeur_pfsense)

> ⚠️ **Garde la Livebox dans un placard.** En cas de litige avec Orange, la rebrancher est le moyen le plus rapide de prouver que la panne ne vient pas de toi.

---

## 🧯 Dépannage — index des pannes

| Symptôme | Cause probable | Correction | Étape |
|:-|:-|:-|:-|
| `apt update` → **401 Unauthorized** | Un des deux dépôts enterprise encore actif (souvent **ceph**) | Désactiver les deux | [3.2](#32-les-dépôts) |
| Proxmox injoignable par moments | Conflit d'IP avec la plage DHCP de la Livebox | Bail statique | [0.2](#02-les-baux-statiques-sur-la-livebox) |
| « Secure Boot Violation » au démarrage | BIOS trop ancien (certificats 2023 absents) | Mettre à jour le BIOS | [1](#étape-1--le-bios) |
| Proxmox ne démarre plus après activation de Secure Boot | Installé avec systemd-boot (Secure Boot désactivé) | Option A ou B | [2](#-décision-à-prendre-maintenant--secure-boot) |
| OPNsense sans Internet, aucun message | LAN laissé en `192.168.1.1/24` | Console option 2 → LAN `10.10.0.1/24` | [5.5](#55-configurer-les-interfaces-à-la-console) |
| Mot de passe OPNsense refusé | Disposition de clavier différente | Retaper en QWERTY | [5.4](#54-installer-opnsense) |
| Interface web OPNsense injoignable | Pas de règle WAN, ou *Block private networks* coché | Console `pfctl -d`, corriger | [5.6](#56-ouvrir-linterface-web) |
| Arrêt de Proxmox bloqué plusieurs minutes | Plugin agent QEMU absent dans OPNsense | `os-qemu-guest-agent` | [5.8](#58-lagent-qemu) |
| VLAN sans DHCP | Interface non cochée dans Dnsmasq · `tag=` absent sur la VM · `vmbr1` pas VLAN aware | Vérifier les trois | [4](#étape-4--le-réseau-du-lab) · [5.11](#511-le-dhcp--dnsmasq) |
| Internet intermittent dans tout le lab | Passerelle déclarée sur une interface VLAN | *Upstream Gateway* → Auto-detect | [5.10](#510-les-vlan) |
| Kali ne peut pas faire `apt update` | Règle 4 désactivée | L'activer le temps de la mise à jour | [5.12](#512-les-règles-du-lab) |
| Clones Kali avec la même IP | `machine-id` non vidé dans le template | Refaire 6.3 | [6.3](#63-nettoyer-avant-de-figer) |
| Aucune alerte Suricata | Interface, règles ou politique manquante | Suivre le 🧯 de 5.13 | [5.13](#513-suricata-en-mode-ids) |
| 7900 XTX encore en `amdgpu` | `softdep` manquant ou initramfs pas reconstruit | `update-initramfs -u -k all` | [8.3](#83-lier-la-7900-xtx-à-vfio-pci) |
| Code 43 / écran noir dans Windows | Re-Size BAR | Le désactiver au BIOS | [8.3](#83-lier-la-7900-xtx-à-vfio-pci) |
| VM Windows ne redémarre pas après un arrêt | *Reset bug* de la RX 7000 | Redémarrer l'hôte | [8.0](#80-ce-quil-faut-savoir-sur-ta-carte-avant-de-commencer) |
| Hôte ne démarre plus après le passthrough NVMe | Identifiant NVMe ajouté dans `vfio.conf` | Démarrer en mode rescue, retirer la ligne | [9.1](#91-identifier-le-ssd-2-to) |
| Bare metal demande une clé BitLocker | Chiffrement lié au TPM virtuel | Désactiver avant le 1er F11 | [9.4](#94--désactiver-le-chiffrement-avant-tout-démarrage-bare-metal) |
| EA FC 26 ne se lance pas en bare metal | Secure Boot ou fTPM désactivés au BIOS | Les activer | [1](#étape-1--le-bios) |
| Indexeur Wazuh ne démarre pas | `vm.max_map_count` | 262144 | [12.2](#122-installer) |
| Agent Wazuh *Never connected* depuis une cible | Règle *Agents Wazuh* absente | Ajouter la règle | [5.12](#512-les-règles-du-lab) |
| Syslog OPNsense invisible dans Wazuh | Bloc `<remote>` syslog absent | L'ajouter | [13.3](#133-syslog-dopnsense) |

---

## 📺 Index des vidéos

> Rappel : **en cas de divergence avec ce guide sur un menu ou une valeur, suis le guide.**

**Vue d'ensemble** — ⭐ [Cybersecurity Homelab Proxmox](https://www.youtube.com/watch?v=gno9k9RxkQ8) · [Omar Santos](https://www.youtube.com/watch?v=guv8dFNpdrI)

**Proxmox — installation** — ⭐ [VE 9.0 Complete Guide](https://www.youtube.com/watch?v=6i_8LctzPYc) · [Beginner Guide](https://www.youtube.com/watch?v=SBGrknDGXHA) · [Clé USB et réseau](https://www.youtube.com/watch?v=sjcW_7gMmLM)

**Proxmox — réseau** — ⭐ [Bridges, VLANs & SDN](https://www.youtube.com/watch?v=orZ5LqUbTik) · [Bridge isolé](https://www.youtube.com/watch?v=n-Aylc5OLNk) · [VLANs + OPNsense](https://www.youtube.com/watch?v=5MY5FhMjs94)

**Templates et clones** — ⭐ [Templates & Snapshots](https://www.youtube.com/watch?v=KymIW8Tzj_I) · [Full vs Linked Clones](https://www.youtube.com/watch?v=ukngmqjuwr0)

**OPNsense** — ⭐ [Install sur Proxmox](https://www.youtube.com/watch?v=8-9wNbjgpCY) · ⭐ [Suricata](https://www.youtube.com/watch?v=Tup6ObRwOos) · [Suricata + DHCP](https://www.youtube.com/watch?v=8J0yydN1WaU) *(ancienne version : le DHCP y est en ISC, le tien est en Dnsmasq)*

**WireGuard** — ⭐ [Road Warrior Setup](https://www.youtube.com/watch?v=uiJCE-cWCt0) · [Config clients](https://www.youtube.com/watch?v=b58PpuIsQ3A)

**Wazuh** — ⭐ [Sur Proxmox](https://www.youtube.com/watch?v=xRlzmovKLt8) · [Installation](https://www.youtube.com/watch?v=u2pS0Zuzbmc) · [Agents](https://www.youtube.com/watch?v=OG8V2O-j9FE) · [Dashboard](https://www.youtube.com/watch?v=jmW08smYhKI)

**Kali** — [Kali sur Proxmox](https://www.youtube.com/watch?v=MxRJ2DlWbaw)

**GPU passthrough** — ⭐ [Proxmox 9 AMD](https://www.youtube.com/watch?v=ys6VaIA4MDE) · [What Every Tutorial Gets Wrong](https://www.youtube.com/watch?v=M1b_HGSKsds)

**Windows 11** — 🇫🇷 [VirtIO en français](https://www.youtube.com/watch?v=8JkV2b81a3M) · ⭐ [Step-by-Step](https://www.youtube.com/watch?v=J7kCLHVwjj4) · [Nested virt](https://www.youtube.com/watch?v=Xduub52ERmc)

---

## 📚 Documentation officielle utilisée pour la v3

- Proxmox — [Notes de version 9.2](https://forum.proxmox.com/threads/proxmox-virtual-environment-9-2-available.183742/) · [PCI(e) Passthrough](https://pve.proxmox.com/wiki/PCI(e)_Passthrough) · [Windows 11 guest best practices](https://pve.proxmox.com/wiki/Windows_11_guest_best_practices) · [Secure Boot Setup](https://pve.proxmox.com/wiki/Secure_Boot_Setup) · [Host Bootloader](https://pve.proxmox.com/wiki/Host_Bootloader)
- OPNsense — [Notes de version 26.7](https://docs.opnsense.org/releases/CE_26.7.html) · [Installation](https://docs.opnsense.org/manual/install.html) · [VLAN](https://docs.opnsense.org/manual/how-tos/vlan_and_lagg.html) · [Dnsmasq DNS & DHCP](https://docs.opnsense.org/manual/dnsmasq.html) · [Pare-feu](https://docs.opnsense.org/manual/firewall.html) · [IDS/IPS](https://docs.opnsense.org/manual/ips.html) · [Interfaces Settings](https://docs.opnsense.org/manual/interfaces_settings.html) · [Dynamic DNS](https://docs.opnsense.org/manual/dynamic_dns.html)
- Wazuh — [Quickstart 4.14](https://documentation.wazuh.com/current/quickstart.html)
- MSI — [Manuel X870 Tomahawk WiFi](https://download-2.msi.com/archive/mnu_exe/mb/MAGX870TOMAHAWKWIFI_English.pdf)
- EA — [Utiliser Secure Boot pour les jeux EA](https://help.ea.com/en/articles/technical-issues/secure-boot/)

---

## 🧰 Aide-mémoire

```bash
# Versions
pveversion ; uname -r ; proxmox-boot-tool status ; mokutil --sb-state

# Virtualisation, IOMMU, imbriquée
lscpu | grep -i virtualization
dmesg | grep -i -e AMD-Vi -e IOMMU
cat /sys/module/kvm_amd/parameters/nested

# Quel pilote tient quel périphérique ?
lspci -nnk | grep -A3 -i -e vga -e audio -e nvme

# Réseau
ip -br addr ; bridge vlan show ; grep -A7 "iface vmbr1" /etc/network/interfaces

# VMs
qm list
qm config <VMID>
qm snapshot <VMID> avant-expl
qm rollback <VMID> avant-expl
qm clone 900 <NEW_ID> --name mission-x           # clone lié
qm destroy <VMID> --purge

# ZFS
zpool status
zfs list -t snapshot        # purge ce qui traîne en fin de mission
```

**Console OPNsense** — `1` assigner les interfaces · `2` adresses IP · `7` ping · `8` shell (`pfctl -d` coupe le filtrage jusqu'au prochain Apply) · `12` mise à jour

---

## 🎯 L'ordre, en une ligne

**PC principal :** BIOS (Secure Boot ✅) → Proxmox → baux statiques + dépôts → `vmbr1` → OPNsense (console → accès GUI → mise à jour → VLAN → Dnsmasq → règles → Suricata → sauvegarde) → template Kali → cibles → GPU → *SSD 2 To* → Windows → sauvegardes.
**Portable :** Proxmox → capot ignoré → Wazuh 4.14 → agents + syslog.
**Puis :** WireGuard → migration OPNsense → Wi-Fi → suppression de la Livebox.

**Ton SOC tourne dès l'étape 12.** Tu peux t'entraîner bien avant d'avoir touché au GPU.
