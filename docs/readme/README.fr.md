# FlashNAS Releases

FlashNAS transforme votre ordinateur personnel en NAS. Depuis votre iPhone ou votre téléphone Android, vous pouvez gérer vos fichiers, parcourir vos albums, lire de la musique et des vidéos, sauvegarder vos photos et vidéos et gérer les partages réseau, la synchronisation et les caméras. Vos fichiers sont conservés dans le dossier de votre choix sur votre ordinateur.

<a name="install"></a>

**[Télécharger](https://flashnas.tech/fr/download/)** · [Site officiel](https://flashnas.tech/fr/) · [▶ Voir la présentation de FlashNAS](https://flashnas.tech/fr/#overview) · [Tutoriels vidéo](https://flashnas.tech/fr/tutorials/)

<p align="center"><a href="https://flashnas.tech/fr/#overview"><img src="https://flashnas.tech/media/overview-brand.webp" width="400" alt="FlashNAS — Small on purpose. Fast by design."></a></p>

<p align="center"><a href="../../README.md">English</a> · <a href="README.zh-Hans.md">简体中文</a> · <a href="README.zh-Hant.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.de.md">Deutsch</a> · <strong>Français</strong> · <a href="README.es.md">Español</a> · <a href="README.it.md">Italiano</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.sv.md">Svenska</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

<a name="map"></a>

## Téléchargement et vérification

**[GitHub Releases](https://github.com/flashnas-tech/flashnas-releases/releases)** · [`manifests/`](../../manifests/main/) · [`catalog/`](../../catalog/) · [`bootstrap/`](../../bootstrap/main/)

Sur GitHub Releases, choisissez le fichier adapté à votre système d’exploitation et à l’architecture de votre processeur. Après le téléchargement, comparez son empreinte SHA-256 à celle indiquée dans le manifeste de la même version. Si elles diffèrent, n’installez pas le fichier.

| Plateforme | Fichiers d’installation · 5.0.7 |
| --- | --- |
| Windows · x64 | [`FlashNAS-5.0.7-windows-x64.exe`](https://download.flashnas.tech/releases/FlashNAS-5.0.7-windows-x64.exe) |
| Debian 13 · ARM64 | [`FlashNAS-5.0.7-debian13-arm64.run`](https://download.flashnas.tech/releases/FlashNAS-5.0.7-debian13-arm64.run) + [`install-5.0.7-16.sh`](https://download.flashnas.tech/releases/install-5.0.7-16.sh) |

Dans les commandes ci-dessous, remplacez `FILE` par le nom du fichier téléchargé.

```sh
# macOS
shasum -a 256 "FILE"

# Linux
sha256sum "FILE"
```

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath "FILE"
```

**Debian 13 · ARM64**

```bash
sudo bash ./install-5.0.7-16.sh --local ./FlashNAS-5.0.7-debian13-arm64.run
```

<details>
<summary>Versions précédentes · 2026-12-28</summary>

### Versions précédentes · [2026-12-28](https://github.com/flashnas-tech/flashnas-releases/tree/20261228)

- **macOS · Apple silicon · 5.0.0** `FlashNAS-5.0.0-macos-arm64.dmg` · [`macos-arm64.json`](https://github.com/flashnas-tech/flashnas-releases/blob/20261228/manifests/main/macos-arm64.json)<br>
  SHA-256 `3d5de34ebb4dca4818550481635b2b187c67c54d69336ef3a6da273aeeffcbdf`

- **Android · ARM64 · 5.0.1** `flashnas-5.0.1-android-arm64.apk` · [`android-arm64.json`](https://github.com/flashnas-tech/flashnas-releases/blob/20261228/manifests/main/android-arm64.json)<br>
  SHA-256 `e65f2b100ad27393e4404dfafdb73845407a609f1323f7fb53068ce48d59c4ab`

</details>

<a name="development"></a>
<a name="license"></a>

## Code source et licence de l’application mobile

Le code source de l’application mobile est distribué sous licence AGPL-3.0-only. Le logiciel hôte fait l’objet d’une licence distincte.

Les paquets d’installation mobiles officiels et les compilations locales utilisent le même code source complet du client. Pour compiler une version précise, placez-vous sur le tag correspondant et suivez les instructions qui y figurent.

**Signature de l’application** Le dépôt ne contient ni les clés ni les certificats de signature des versions officielles. Signez l’application avec vos propres identifiants de signature avant de l’installer. Sur Android, la mise à jour d’une installation existante exige une signature compatible. Sur iOS, l’installation sur un appareil physique nécessite également un profil de provisionnement correspondant.

[Android 5.0.1 · `android-v5.0.1`](https://github.com/flashnas-tech/flashnas-mobile/tree/android-v5.0.1) · [`android-release/README.md`](https://github.com/flashnas-tech/flashnas-mobile/blob/android-v5.0.1/android-release/README.md) · [AGPL-3.0-only](https://github.com/flashnas-tech/flashnas-mobile/blob/android-v5.0.1/LICENSE) · [`THIRD-PARTY.md`](https://github.com/flashnas-tech/flashnas-mobile/blob/android-v5.0.1/THIRD-PARTY.md)

[FlashNAS Mobile](https://github.com/flashnas-tech/flashnas-mobile) · [support@flashnas.tech](mailto:support@flashnas.tech)
