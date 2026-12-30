# FlashNAS Releases

FlashNAS maakt van je computer thuis een NAS. Op je iPhone of Android-telefoon kun je bestanden beheren, albums bekijken, muziek en video's afspelen en back-ups maken van foto's en video's. Ook kun je netwerkshares, synchronisatie en camera's beheren. Je bestanden staan in een map naar keuze op je computer.

<a name="install"></a>

**[Downloaden](https://flashnas.tech/nl/download/)** · [Officiële website](https://flashnas.tech/nl/) · [▶ Bekijk de introductievideo van FlashNAS](https://flashnas.tech/nl/#overview) · [Video-instructies](https://flashnas.tech/nl/tutorials/)

<p align="center"><a href="https://flashnas.tech/nl/#overview"><img src="https://flashnas.tech/media/overview-brand.webp" width="400" alt="FlashNAS — Small on purpose. Fast by design."></a></p>

<p align="center"><a href="../../README.md">English</a> · <a href="README.zh-Hans.md">简体中文</a> · <a href="README.zh-Hant.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.es.md">Español</a> · <a href="README.it.md">Italiano</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <strong>Nederlands</strong> · <a href="README.pl.md">Polski</a> · <a href="README.sv.md">Svenska</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

<a name="map"></a>

## Downloaden en verifiëren

**[GitHub Releases](https://github.com/flashnas-tech/flashnas-releases/releases)** · [`manifests/`](../../manifests/main/) · [`catalog/`](../../catalog/) · [`bootstrap/`](../../bootstrap/main/)

Kies op GitHub Releases het bestand dat past bij je besturingssysteem en processorarchitectuur. Vergelijk na het downloaden de SHA-256-controlesom van het bestand met de waarde in het manifest van dezelfde versie. Installeer het bestand alleen als de waarden overeenkomen.

| Platform | Installatiebestanden · 5.0.7 |
| --- | --- |
| Windows · x64 | [`FlashNAS-5.0.7-windows-x64.exe`](https://download.flashnas.tech/releases/FlashNAS-5.0.7-windows-x64.exe) |
| Debian 13 · ARM64 | [`FlashNAS-5.0.7-debian13-arm64.run`](https://download.flashnas.tech/releases/FlashNAS-5.0.7-debian13-arm64.run) + [`install-5.0.7-16.sh`](https://download.flashnas.tech/releases/install-5.0.7-16.sh) |

Vervang `FILE` in de onderstaande opdrachten door de naam van het gedownloade bestand.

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
<summary>Eerdere versies · 2026-12-28</summary>

### Eerdere versies · [2026-12-28](https://github.com/flashnas-tech/flashnas-releases/tree/20261228)

- **macOS · Apple silicon · 5.0.0** `FlashNAS-5.0.0-macos-arm64.dmg` · [`macos-arm64.json`](https://github.com/flashnas-tech/flashnas-releases/blob/20261228/manifests/main/macos-arm64.json)<br>
  SHA-256 `3d5de34ebb4dca4818550481635b2b187c67c54d69336ef3a6da273aeeffcbdf`

- **Android · ARM64 · 5.0.1** `flashnas-5.0.1-android-arm64.apk` · [`android-arm64.json`](https://github.com/flashnas-tech/flashnas-releases/blob/20261228/manifests/main/android-arm64.json)<br>
  SHA-256 `e65f2b100ad27393e4404dfafdb73845407a609f1323f7fb53068ce48d59c4ab`

</details>

<a name="development"></a>
<a name="license"></a>

## Broncode en licentie van de mobiele app

De broncode van de mobiele app valt onder AGPL-3.0-only. Voor de hostsoftware geldt een aparte licentie.

De officiële mobiele installatiepakketten en lokale builds gebruiken dezelfde volledige broncode van de client. Wil je een specifieke release bouwen, check dan de bijbehorende tag uit en volg de instructies die daarin staan.

**De app ondertekenen** De repository bevat geen ondertekeningssleutels of certificaten van de officiële releases. Onderteken de app voor installatie met je eigen ondertekeningsgegevens. Op Android is voor het bijwerken van een bestaande installatie een compatibele handtekening vereist. Voor installatie op een fysiek iOS-apparaat heb je ook een bijbehorend provisioningprofiel nodig.

[Android 5.0.1 · `android-v5.0.1`](https://github.com/flashnas-tech/flashnas-mobile/tree/android-v5.0.1) · [`android-release/README.md`](https://github.com/flashnas-tech/flashnas-mobile/blob/android-v5.0.1/android-release/README.md) · [AGPL-3.0-only](https://github.com/flashnas-tech/flashnas-mobile/blob/android-v5.0.1/LICENSE) · [`THIRD-PARTY.md`](https://github.com/flashnas-tech/flashnas-mobile/blob/android-v5.0.1/THIRD-PARTY.md)

[FlashNAS Mobile](https://github.com/flashnas-tech/flashnas-mobile) · [support@flashnas.tech](mailto:support@flashnas.tech)
