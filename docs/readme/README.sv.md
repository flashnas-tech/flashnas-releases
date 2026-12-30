# FlashNAS Releases

FlashNAS gör din hemdator till en NAS. På din iPhone eller Android-telefon kan du hantera filer, bläddra bland album, spela upp musik och videor och säkerhetskopiera bilder och videor. Du kan även hantera nätverksdelningar, synkronisering och kameror. Filerna sparas i den mapp du väljer på datorn.

<a name="install"></a>

**[Ladda ner](https://flashnas.tech/sv/download/)** · [Officiell webbplats](https://flashnas.tech/sv/) · [▶ Se introduktionsfilmen om FlashNAS](https://flashnas.tech/sv/#overview) · [Videoguider](https://flashnas.tech/sv/tutorials/)

<p align="center"><a href="https://flashnas.tech/sv/#overview"><img src="https://flashnas.tech/media/overview-brand.webp" width="400" alt="FlashNAS — Small on purpose. Fast by design."></a></p>

<p align="center"><a href="../../README.md">English</a> · <a href="README.zh-Hans.md">简体中文</a> · <a href="README.zh-Hant.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.es.md">Español</a> · <a href="README.it.md">Italiano</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <strong>Svenska</strong> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

<a name="map"></a>

## Hämta och verifiera

**[GitHub Releases](https://github.com/flashnas-tech/flashnas-releases/releases)** · [`manifests/`](../../manifests/main/) · [`catalog/`](../../catalog/) · [`bootstrap/`](../../bootstrap/main/)

Välj den fil på GitHub Releases som passar ditt operativsystem och din processorarkitektur. När du har hämtat filen jämför du dess SHA-256-kontrollsumma med värdet i manifestet för samma version. Installera bara filen om värdena stämmer överens.

| Plattform | Installationsfiler · 5.0.7 |
| --- | --- |
| Windows · x64 | [`FlashNAS-5.0.7-windows-x64.exe`](https://download.flashnas.tech/releases/FlashNAS-5.0.7-windows-x64.exe) |
| Debian 13 · ARM64 | [`FlashNAS-5.0.7-debian13-arm64.run`](https://download.flashnas.tech/releases/FlashNAS-5.0.7-debian13-arm64.run) + [`install-5.0.7-16.sh`](https://download.flashnas.tech/releases/install-5.0.7-16.sh) |

Ersätt `FILE` i kommandona nedan med namnet på den hämtade filen.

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
<summary>Tidigare utgåvor · 2026-12-28</summary>

### Tidigare utgåvor · [2026-12-28](https://github.com/flashnas-tech/flashnas-releases/tree/20261228)

- **macOS · Apple silicon · 5.0.0** `FlashNAS-5.0.0-macos-arm64.dmg` · [`macos-arm64.json`](https://github.com/flashnas-tech/flashnas-releases/blob/20261228/manifests/main/macos-arm64.json)<br>
  SHA-256 `3d5de34ebb4dca4818550481635b2b187c67c54d69336ef3a6da273aeeffcbdf`

- **Android · ARM64 · 5.0.1** `flashnas-5.0.1-android-arm64.apk` · [`android-arm64.json`](https://github.com/flashnas-tech/flashnas-releases/blob/20261228/manifests/main/android-arm64.json)<br>
  SHA-256 `e65f2b100ad27393e4404dfafdb73845407a609f1323f7fb53068ce48d59c4ab`

</details>

<a name="development"></a>
<a name="license"></a>

## Mobilappens källkod och licens

Mobilappens källkod omfattas av licensen AGPL-3.0-only. Värdprogramvaran har en separat licens.

De officiella installationspaketen för mobilapparna och lokala byggen använder samma fullständiga källkod för klienten. För att bygga en viss version checkar du ut motsvarande tagg och följer anvisningarna som ingår där.

**Signering av appen** Kodförrådet innehåller varken signeringsnycklar eller certifikat för de officiella utgåvorna. Signera appen med dina egna signeringsuppgifter innan du installerar den. På Android krävs en kompatibel signatur för att uppdatera en befintlig installation. För installation på en fysisk iOS-enhet krävs även en matchande provisioneringsprofil.

[Android 5.0.1 · `android-v5.0.1`](https://github.com/flashnas-tech/flashnas-mobile/tree/android-v5.0.1) · [`android-release/README.md`](https://github.com/flashnas-tech/flashnas-mobile/blob/android-v5.0.1/android-release/README.md) · [AGPL-3.0-only](https://github.com/flashnas-tech/flashnas-mobile/blob/android-v5.0.1/LICENSE) · [`THIRD-PARTY.md`](https://github.com/flashnas-tech/flashnas-mobile/blob/android-v5.0.1/THIRD-PARTY.md)

[FlashNAS Mobile](https://github.com/flashnas-tech/flashnas-mobile) · [support@flashnas.tech](mailto:support@flashnas.tech)
