# FlashNAS Releases

FlashNAS transforme votre ordinateur personnel en NAS. Depuis votre iPhone ou votre téléphone Android, vous pouvez gérer vos fichiers, parcourir vos albums, lire de la musique et des vidéos, sauvegarder vos photos et vidéos et gérer les partages réseau, la synchronisation et les caméras. Vos fichiers sont conservés dans le dossier de votre choix sur votre ordinateur.

**[Dernière version](https://github.com/flashnas-tech/flashnas-releases/releases/latest)** · [Site officiel](https://flashnas.tech/fr/) · [Tutoriels vidéo](https://flashnas.tech/fr/tutorials/)

<p align="center"><a href="https://flashnas.tech/fr/#overview"><img src="https://flashnas.tech/media/overview-brand.webp" width="400" alt="FlashNAS — Small on purpose. Fast by design."></a></p>

<p align="center"><a href="../../README.md">English</a> · <a href="README.zh-Hans.md">简体中文</a> · <a href="README.zh-Hant.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.de.md">Deutsch</a> · <strong>Français</strong> · <a href="README.es.md">Español</a> · <a href="README.it.md">Italiano</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.sv.md">Svenska</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

## Téléchargement et installation · v5.0.7

| Appareil | Fichier | Compléments | Total à télécharger | Décompressé |
| --- | ---: | ---: | ---: | ---: |
| macOS 11+<br>Uniquement pour les Mac avec puce Apple. Aucune version pour Mac Intel. | [DMG · 32.38 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-macos-arm64.dmg) | 48.35 MB | **80.73 MB** | 209.84 MB |
| Windows x64 · Windows 11 recommandé<br>Compatibilité avec Windows 10 non confirmée | [EXE · 21.61 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-windows-x64.exe) | 105.27 MB | **126.88 MB** | 371.19 MB |
| Debian 13 (Trixie) ARM64 | [Debian 13 (Trixie) ARM64 script d’installation · 42 KB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/install-5.0.7-16.sh) **(recommandé)**<br>[.run · 31.07 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-debian13-arm64.run) | 22.89 MB + APT | **54.01 MB** + APT | 137.83 MB + APT |
| Android 8.0+ · ARM64 | [APK · 29.50 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/flashnas-5.0.7-android-arm64.apk) | — | **29.50 MB** | 71.28 MB |
| iPhone | **Publication sur l’App Store en cours.** | — | — | — |

La taille décompressée couvre uniquement les fichiers du programme. L’espace occupé varie.

[SHA-256 · Windows / macOS / Debian / Android](../../versions/5.0.7/SHA256SUMS-all.txt)

- **macOS** — Ouvrez l’image disque et faites glisser FlashNAS dans Applications. L’app est signée et notariée par Apple.
- **Windows** — Vérifiez le SHA-256 avant de lancer le programme non signé.
- **Android** — Ouvrez l’APK et touchez Installer.

Une fois le serveur prêt, sur le même réseau domestique, scannez avec l’application le QR code de connexion et non celui de téléchargement. Créez le premier compte administrateur. Recherchez les mises à jour dans les mises à jour logicielles du serveur ou dans l’application Android.

### Edge a bloqué le téléchargement ou Windows affiche un avertissement ?

![Edge a bloqué le téléchargement ou Windows affiche un avertissement ?](../windows-install-5.0.7.png)

1. Ce programme d’installation n’est pas signé. Dans Edge, appuyez sur Ctrl+J et lisez l’avertissement concernant ce fichier. Uniquement si l’avertissement signale un téléchargement inhabituel et que le fichier provient de cette version, choisissez Plus d’options → Conserver → Afficher plus → Conserver quand même. Laissez SmartScreen activé.
2. Ouvrez PowerShell dans le dossier de téléchargement et lancez cette vérification. Arrêtez-vous si le résultat diffère de `True`, si une menace est signalée ou si votre administrateur bloque le fichier.

```powershell
(Get-FileHash -Algorithm SHA256 -LiteralPath '.\FlashNAS-5.0.7-windows-x64.exe').Hash -eq '9815e4448f71eeac5a2b77cea781eafa609ab46ddaf5078d714c8816ab784e41'
```

Si le fichier vérifié déclenche uniquement un avertissement concernant un éditeur inconnu, choisissez Informations complémentaires → Exécuter quand même si cette option est disponible.

[Télécharger à nouveau le programme d’installation Windows](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-windows-x64.exe)

### Aucune image de la caméra sous Windows ?

Lancez la lecture. Dans le Gestionnaire des tâches → Détails, faites un clic droit sur `go2rtc.exe` → Ouvrir l’emplacement du fichier. Dans Sécurité Windows → Pare-feu et protection du réseau → Autoriser une application via le pare-feu → Modifier les paramètres, sélectionnez ce fichier précis (Autoriser une autre application s’il manque). Cochez uniquement Privé, sur un réseau domestique de confiance. Réessayez sur le même réseau Wi-Fi.

### Debian 13 (Trixie) · ARM64

**Avant l’installation** — Démarrez avec systemd. S’il manque des outils de base, exécutez ces commandes en tant que root (`su -`) ou ajoutez `sudo` devant chacune. Sinon, passez cette étape.

```sh
apt-get update
apt-get install --no-upgrade --no-remove bash sudo python3 systemd iproute2 nftables util-linux passwd libc-bin coreutils openssl ca-certificates apt dpkg
```

**Installation ou réparation automatique si nécessaire (APT)** · `ffmpeg` (FFmpeg + FFprobe) · `imagemagick` · `imagemagick-7.q16` · `libimage-exiftool-perl`

En cas d’échec d’APT, consultez le journal indiqué, corrigez le problème de paquets et relancez la commande du script. `/var/log/flashnas-apt-*.log`

**En ligne · script seul · recommandé**

```sh
sudo bash ./install-5.0.7-16.sh
```

**En local · les deux fichiers dans le même dossier**

```sh
sudo bash ./install-5.0.7-16.sh --local ./FlashNAS-5.0.7-debian13-arm64.run
```

Le script télécharge le paquet si nécessaire et le vérifie. Dans les deux cas, le script installe via APT les outils multimédias manquants, dont FFmpeg. Le fichier `.run` lancé seul s’arrête si un outil manque. Après une nouvelle installation, le serveur fonctionne en tant que root.

### Outils multimédias et licences tierces

| Composant | macOS | Windows | Debian |
| --- | ---: | ---: | ---: |
| Traitement vidéo · FFmpeg + FFprobe | 20.29 MB | 62.41 MB | APT |
| Métadonnées des photos · ExifTool | 8.98 MB | 10.90 MB | APT |
| Conversion des images | sips | ImageMagick · 12.29 MB | APT |
| Licences tierces | 0.09 MB | 0.64 MB | 35 KB · .run |

Mac et Windows téléchargent les notices à l’installation. Debian les inclut dans le paquet. FlashNAS les actualise si nécessaire sur les trois systèmes.

### Téléchargements à la demande

| Fonction | Composant | macOS | Windows | Debian |
| --- | --- | ---: | ---: | ---: |
| Synchronisation de fichiers | Syncthing | 13.33 MB | 14.24 MB | 12.84 MB |
| Vidéo en direct et enregistrement | go2rtc + FlashNAS Camera Management | 7.11 MB | 7.73 MB | 13.80 MB |
| Exécution des téléchargements à distance | Gopeed + Remote Downloader | 39.81 MB | 40.39 MB | 38.80 MB |
| Accès à distance / P2P direct | Tailcat | 7.06 MB | 7.67 MB | 7.08 MB |
| Accès à distance | [ZeroNews](https://zeronews.cc/download) | 7.20 MB | 7.85 MB | 19.15 MB |
| Accès à distance | [ngrok](https://ngrok.com/download) | 11.39 MB | 12.34 MB | 11.09 MB |
| Accès à distance | [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/get-started/) (cloudflared) | 19.89 MB | 55.47 MB | 37.82 MB |

Pour un accès ponctuel, essayez ZeroNews en Chine continentale et ngrok ailleurs. Pour les gros fichiers, privilégiez une connexion directe avec Tailcat.

Configurez vous-même Cloudflare Tunnel et le domaine, puis ajoutez l’URL HTTPS comme adresse personnalisée. L’application ne propose pas de configuration Cloudflare.

Les composants partagés sont téléchargés une seule fois.

## Fonctionnalités

✓ Pris en charge · △ Sous conditions

| Fonctions du serveur NAS | Windows | macOS | Linux |
| --- | :---: | :---: | :---: |
| Serveur NAS | ✓ | ✓ | ✓ |
| Réception des sauvegardes photo et vidéo | ✓ | ✓ | ✓ |
| Stockage des albums et fichiers | ✓ | ✓ | ✓ |
| Indexation en texte intégral | ✓ | ✓ | ✓ |
| Synchronisation de fichiers | ✓ | ✓ | ✓ |
| Comptes multiples et partage familial | ✓ | ✓ | ✓ |
| SMB / WebDAV | △ | ✓ | ✓ |
| Exécution des téléchargements à distance | ✓ | ✓ | ✓ |
| Vidéo en direct et enregistrement | ✓ | ✓ | ✓ |
| Accès à distance / P2P direct | △ | △ | △ |

| Fonctions de l’app | Android | iOS |
| --- | :---: | :---: |
| Sauvegarde automatique des photos et vidéos | ✓ | △ |
| Gestion des albums | ✓ | ✓ |
| Vitesse de lecture et compatibilité vidéo | ✓ | ✓ |
| Gestion des fichiers | ✓ | ✓ |
| Recherche en texte intégral | ✓ | ✓ |
| Consultation hors ligne | ✓ | ✓ |
| Synchronisation de fichiers | ✓ | △ |
| Comptes multiples et partage familial | ✓ | ✓ |
| Accès à plusieurs NAS et comptes | ✓ | ✓ |
| Lancement de téléchargements sur le NAS | ✓ | ✓ |
| Vue en direct et lecture des enregistrements | ✓ | ✓ |
| Accès à distance / P2P direct | △ | △ |

**Des photos et vidéos faciles à lire** Lisez les Motion Photos d’Android sur iPhone et les Live Photos d’iPhone sur Android. Réglez la vitesse de lecture. FlashNAS adapte la vidéo à votre appareil pour une lecture plus fluide. Un geste suffit pour transformer le dossier ouvert en album.

**△ Sauvegarde et synchronisation sur iPhone** iOS planifie les sauvegardes en arrière-plan. La synchronisation des fichiers s’interrompt en arrière-plan et reprend à la réouverture de l’app. Sur les deux plateformes, autorisez la lecture et l’écriture dans les dossiers à synchroniser.

**△ Partage de fichiers Windows** Si le partage de fichiers Windows utilise le port 445, le service SMB de FlashNAS est indisponible. WebDAV reste accessible.

**△ P2P** L’app essaie d’abord le réseau local, puis Tailcat s’il est activé. Tailcat privilégie le P2P direct et peut relayer le trafic chiffré via un serveur DERP public. Au besoin, l’app bascule automatiquement vers les autres connexions configurées. Gardez le NAS en ligne. Une fois le P2P activé par un administrateur, connectez-vous une fois au Wi-Fi de la maison ou importez un code de connexion complet de source fiable. En IPv6 direct, les deux réseaux doivent pouvoir communiquer.

<details>
<summary>Composant · Origine · Licence</summary>

| Composant | Origine | Licence |
| --- | --- | --- |
| FFmpeg + FFprobe · macOS | [FFmpeg 6.0 + x264](../../components/ffmpeg/6.0-macos-arm64/) | GPL-3.0-or-later |
| FFmpeg + FFprobe · Windows | [Gyan 7.1 Essentials](../../components/ffmpeg/7.1-windows-x64/) | GPLv3 |
| ExifTool 13.45 | [ExifTool](https://exiftool.org/) | Artistic / GPL |
| ImageMagick · Windows | [ImageMagick 7.1.2-18 Q16-HDRI x64](https://github.com/ImageMagick/ImageMagick/releases/tag/7.1.2-18) | ImageMagick License |
| `vcomp140.dll` · Windows | [Microsoft C/C++ OpenMP 14.50.35719.0](../../components/README.md#windows-image-processing) | Microsoft |
| Syncthing 2.1.7 | [Syncthing](../../components/syncthing/2.1.7/) | MPL-2.0 |
| Gopeed 1.9.3 | [GopeedLab](../../components/gopeed/1.9.3/) | GPLv3 |
| go2rtc 1.9.14.5 | [AlexxIT 1.9.14 + FlashNAS · 6 correctifs](../../components/go2rtc/1.9.14.5/) | MIT |
| Tailcat | [Tailscale 0.8.0](https://github.com/tailscale/tailcat/releases/tag/v0.8.0) | BSD-3-Clause |
| ZeroNews 4.1.6 | [Téléchargement officiel · zeronews.cc](https://zeronews.cc/download) | [Commercial · ZeroNews](https://docs.zeronews.cc/faq/subscription/plan) |
| ngrok 3.39.13 | [Téléchargement officiel · bin.ngrok.com](https://ngrok.com/download) | [Commercial · ngrok](https://ngrok.com/tos) |
| cloudflared 2026.11.2 | [Cloudflare · GitHub](https://github.com/cloudflare/cloudflared/releases/tag/2026.11.2) | [Apache-2.0](https://github.com/cloudflare/cloudflared/blob/2026.11.2/LICENSE) |

Sous Windows, FlashNAS utilise FFmpeg et FFprobe de Gyan sans modification. Le fichier `vcomp140.dll` ajouté pour ImageMagick est identique, octet pour octet, à celui du runtime x64 de Microsoft.

</details>

<a name="development"></a>
<a name="license"></a>

## Code source et licence de l’application mobile

Le code source de l’application mobile est distribué sous licence [AGPL-3.0-only](https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE). Le logiciel hôte fait l’objet d’une licence distincte.

[Logiciels tiers et licences](../../THIRD-PARTY.md) · [Android 5.0.7 · ZIP](../../versions/5.0.7/flashnas-mobile-5.0.7-source.zip) · [Debian ARM64 (EN)](../../docs/debian-arm64.md)

[FlashNAS Mobile](https://github.com/flashnas-tech/flashnas-mobile) · [support@flashnas.tech](mailto:support@flashnas.tech)
