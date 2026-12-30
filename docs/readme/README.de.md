# FlashNAS Releases

FlashNAS macht deinen Computer zu Hause zum NAS. Auf deinem iPhone oder Android-Smartphone kannst du Dateien verwalten, Alben durchsehen, Musik und Videos abspielen, Fotos und Videos sichern sowie Netzwerkfreigaben, Synchronisierung und Kameras verwalten. Deine Dateien liegen in einem Ordner deiner Wahl auf dem Computer.

<a name="install"></a>

**[Download](https://flashnas.tech/de/download/)** · [Offizielle Website](https://flashnas.tech/de/) · [▶ FlashNAS im Video kennenlernen](https://flashnas.tech/de/#overview) · [Videoanleitungen](https://flashnas.tech/de/tutorials/)

<p align="center"><a href="https://flashnas.tech/de/#overview"><img src="https://flashnas.tech/media/overview-brand.webp" width="400" alt="FlashNAS — Small on purpose. Fast by design."></a></p>

<p align="center"><a href="../../README.md">English</a> · <a href="README.zh-Hans.md">简体中文</a> · <a href="README.zh-Hant.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <strong>Deutsch</strong> · <a href="README.fr.md">Français</a> · <a href="README.es.md">Español</a> · <a href="README.it.md">Italiano</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.sv.md">Svenska</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

<a name="map"></a>

## Download und Überprüfung

**[GitHub Releases](https://github.com/flashnas-tech/flashnas-releases/releases)** · [`manifests/`](../../manifests/main/) · [`catalog/`](../../catalog/) · [`bootstrap/`](../../bootstrap/main/)

Wählen Sie unter GitHub Releases die Datei für Ihr Betriebssystem und Ihre Prozessorarchitektur aus. Vergleichen Sie nach dem Download die SHA-256-Prüfsumme der Datei mit dem Wert im Manifest derselben Version. Installieren Sie die Datei nur, wenn die Werte übereinstimmen.

| System | Installationsdateien · 5.0.7 |
| --- | --- |
| Windows · x64 | [`FlashNAS-5.0.7-windows-x64.exe`](https://download.flashnas.tech/releases/FlashNAS-5.0.7-windows-x64.exe) |
| Debian 13 · ARM64 | [`FlashNAS-5.0.7-debian13-arm64.run`](https://download.flashnas.tech/releases/FlashNAS-5.0.7-debian13-arm64.run) + [`install-5.0.7-16.sh`](https://download.flashnas.tech/releases/install-5.0.7-16.sh) |

Ersetzen Sie `FILE` in den folgenden Befehlen durch den Namen der heruntergeladenen Datei.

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
<summary>Frühere Versionen · 2026-12-28</summary>

### Frühere Versionen · [2026-12-28](https://github.com/flashnas-tech/flashnas-releases/tree/20261228)

- **macOS · Apple silicon · 5.0.0** `FlashNAS-5.0.0-macos-arm64.dmg` · [`macos-arm64.json`](https://github.com/flashnas-tech/flashnas-releases/blob/20261228/manifests/main/macos-arm64.json)<br>
  SHA-256 `3d5de34ebb4dca4818550481635b2b187c67c54d69336ef3a6da273aeeffcbdf`

- **Android · ARM64 · 5.0.1** `flashnas-5.0.1-android-arm64.apk` · [`android-arm64.json`](https://github.com/flashnas-tech/flashnas-releases/blob/20261228/manifests/main/android-arm64.json)<br>
  SHA-256 `e65f2b100ad27393e4404dfafdb73845407a609f1323f7fb53068ce48d59c4ab`

</details>

<a name="development"></a>
<a name="license"></a>

## Quellcode und Lizenz der mobilen App

Der Quellcode der mobilen App steht unter AGPL-3.0-only. Für die Hostsoftware gilt eine separate Lizenz.

Die offiziellen Installationspakete der mobilen Apps und lokale Builds verwenden denselben vollständigen Client-Quellcode. Um eine bestimmte Version zu bauen, checke das zugehörige Tag aus und folge der dort enthaltenen Anleitung.

**App-Signierung** Das Repository enthält weder die Signaturschlüssel noch die Zertifikate der offiziellen Releases. Signieren Sie die App vor der Installation mit Ihren eigenen Anmeldedaten für die Codesignatur. Unter Android erfordert die Aktualisierung einer vorhandenen Installation eine kompatible Signatur. Für die Installation auf einem physischen iOS-Gerät benötigen Sie zusätzlich ein passendes Provisioning-Profil.

[Android 5.0.1 · `android-v5.0.1`](https://github.com/flashnas-tech/flashnas-mobile/tree/android-v5.0.1) · [`android-release/README.md`](https://github.com/flashnas-tech/flashnas-mobile/blob/android-v5.0.1/android-release/README.md) · [AGPL-3.0-only](https://github.com/flashnas-tech/flashnas-mobile/blob/android-v5.0.1/LICENSE) · [`THIRD-PARTY.md`](https://github.com/flashnas-tech/flashnas-mobile/blob/android-v5.0.1/THIRD-PARTY.md)

[FlashNAS Mobile](https://github.com/flashnas-tech/flashnas-mobile) · [support@flashnas.tech](mailto:support@flashnas.tech)
