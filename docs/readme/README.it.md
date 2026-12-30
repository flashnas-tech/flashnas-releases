# FlashNAS Releases

FlashNAS trasforma il computer di casa in un NAS. Da iPhone o da un telefono Android puoi gestire i file, sfogliare gli album, riprodurre musica e video, eseguire il backup di foto e video e gestire condivisioni di rete, sincronizzazione e videocamere. I file vengono salvati in una cartella a tua scelta sul computer.

<a name="install"></a>

**[Scarica](https://flashnas.tech/it/download/)** · [Sito ufficiale](https://flashnas.tech/it/) · [▶ Guarda il video di presentazione di FlashNAS](https://flashnas.tech/it/#overview) · [Video tutorial](https://flashnas.tech/it/tutorials/)

<p align="center"><a href="https://flashnas.tech/it/#overview"><img src="https://flashnas.tech/media/overview-brand.webp" width="400" alt="FlashNAS — Small on purpose. Fast by design."></a></p>

<p align="center"><a href="../../README.md">English</a> · <a href="README.zh-Hans.md">简体中文</a> · <a href="README.zh-Hant.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.es.md">Español</a> · <strong>Italiano</strong> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.sv.md">Svenska</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

<a name="map"></a>

## Download e verifica

**[GitHub Releases](https://github.com/flashnas-tech/flashnas-releases/releases)** · [`manifests/`](../../manifests/main/) · [`catalog/`](../../catalog/) · [`bootstrap/`](../../bootstrap/main/)

Su GitHub Releases scegli il file adatto al tuo sistema operativo e all’architettura del processore. Dopo il download, confronta la somma di controllo SHA-256 del file con il valore riportato nel manifesto della stessa versione. Se i valori non coincidono, non installare il file.

| Piattaforma | File di installazione · 5.0.7 |
| --- | --- |
| Windows · x64 | [`FlashNAS-5.0.7-windows-x64.exe`](https://download.flashnas.tech/releases/FlashNAS-5.0.7-windows-x64.exe) |
| Debian 13 · ARM64 | [`FlashNAS-5.0.7-debian13-arm64.run`](https://download.flashnas.tech/releases/FlashNAS-5.0.7-debian13-arm64.run) + [`install-5.0.7-16.sh`](https://download.flashnas.tech/releases/install-5.0.7-16.sh) |

Nei comandi seguenti, sostituisci `FILE` con il nome del file scaricato.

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
<summary>Versioni precedenti · 2026-12-28</summary>

### Versioni precedenti · [2026-12-28](https://github.com/flashnas-tech/flashnas-releases/tree/20261228)

- **macOS · Apple silicon · 5.0.0** `FlashNAS-5.0.0-macos-arm64.dmg` · [`macos-arm64.json`](https://github.com/flashnas-tech/flashnas-releases/blob/20261228/manifests/main/macos-arm64.json)<br>
  SHA-256 `3d5de34ebb4dca4818550481635b2b187c67c54d69336ef3a6da273aeeffcbdf`

- **Android · ARM64 · 5.0.1** `flashnas-5.0.1-android-arm64.apk` · [`android-arm64.json`](https://github.com/flashnas-tech/flashnas-releases/blob/20261228/manifests/main/android-arm64.json)<br>
  SHA-256 `e65f2b100ad27393e4404dfafdb73845407a609f1323f7fb53068ce48d59c4ab`

</details>

<a name="development"></a>
<a name="license"></a>

## Codice sorgente e licenza dell’app mobile

Il codice sorgente dell’app mobile è distribuito con licenza AGPL-3.0-only. Il software host ha una licenza separata.

I pacchetti di installazione ufficiali per dispositivi mobili e le build locali utilizzano lo stesso codice sorgente completo del client. Per compilare una versione specifica, esegui il checkout del tag corrispondente e segui le istruzioni che contiene.

**Firma dell’app** Il repository non contiene le chiavi o i certificati di firma delle versioni ufficiali. Firma l’app con le tue credenziali prima di installarla. Su Android, per aggiornare un’installazione esistente serve una firma compatibile. Su iOS, per installare l’app su un dispositivo fisico serve anche un profilo di provisioning corrispondente.

[Android 5.0.1 · `android-v5.0.1`](https://github.com/flashnas-tech/flashnas-mobile/tree/android-v5.0.1) · [`android-release/README.md`](https://github.com/flashnas-tech/flashnas-mobile/blob/android-v5.0.1/android-release/README.md) · [AGPL-3.0-only](https://github.com/flashnas-tech/flashnas-mobile/blob/android-v5.0.1/LICENSE) · [`THIRD-PARTY.md`](https://github.com/flashnas-tech/flashnas-mobile/blob/android-v5.0.1/THIRD-PARTY.md)

[FlashNAS Mobile](https://github.com/flashnas-tech/flashnas-mobile) · [support@flashnas.tech](mailto:support@flashnas.tech)
