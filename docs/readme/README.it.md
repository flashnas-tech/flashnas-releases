# FlashNAS Releases

FlashNAS trasforma il computer di casa in un NAS. Da iPhone o da un telefono Android puoi gestire i file, sfogliare gli album, riprodurre musica e video, eseguire il backup di foto e video e gestire condivisioni di rete, sincronizzazione e videocamere. I file vengono salvati in una cartella a tua scelta sul computer.

**[Ultima versione](https://github.com/flashnas-tech/flashnas-releases/releases/latest)** · [Sito ufficiale](https://flashnas.tech/it/) · [Video tutorial](https://flashnas.tech/it/tutorials/)

<p align="center"><a href="https://flashnas.tech/it/#overview"><img src="https://flashnas.tech/media/overview-brand.webp" width="400" alt="FlashNAS — Small on purpose. Fast by design."></a></p>

<p align="center"><a href="../../README.md">English</a> · <a href="README.zh-Hans.md">简体中文</a> · <a href="README.zh-Hant.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.es.md">Español</a> · <strong>Italiano</strong> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.sv.md">Svenska</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

## Download e installazione · v5.0.7

| Dispositivo | Installer | Download aggiuntivo | Totale | File estratti |
| --- | ---: | ---: | ---: | ---: |
| macOS 11+<br>Solo per Mac con chip Apple. Nessuna versione per Mac Intel. | [DMG · 32.38 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-macos-arm64.dmg) | 48.35 MB | **80.73 MB** | 209.84 MB |
| Windows x64 · Windows 11 consigliato<br>Compatibilità con Windows 10 non confermata | [EXE · 21.61 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-windows-x64.exe) | 105.27 MB | **126.88 MB** | 371.19 MB |
| Debian 13 (Trixie) ARM64 | [Debian 13 (Trixie) ARM64 script di installazione · 42 KB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/install-5.0.7-16.sh) **(consigliato)**<br>[.run · 31.07 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-debian13-arm64.run) | 22.89 MB + APT | **54.01 MB** + APT | 137.83 MB + APT |
| Android 8.0+ · ARM64 | [APK · 29.50 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/flashnas-5.0.7-android-arm64.apk) | — | **29.50 MB** | 71.28 MB |
| iPhone | **Pubblicazione sull’App Store in corso.** | — | — | — |

La dimensione estratta riguarda solo i file del programma. Lo spazio effettivo varia.

[SHA-256 · Windows / macOS / Debian / Android](../../versions/5.0.7/SHA256SUMS-all.txt)

- **macOS** — Apri l’immagine disco e trascina FlashNAS in Applicazioni. L’app è firmata e autenticata da Apple.
- **Windows** — Verifica SHA-256 prima di avviare il programma di installazione non firmato.
- **Android** — Apri il file APK e tocca Installa.

Quando il server è pronto, sulla stessa rete domestica scansiona con l’app il codice QR di connessione, non quello di download. Crea il primo account amministratore. Cerca gli aggiornamenti in Aggiornamenti software sul server o nell’app Android.

### Edge ha bloccato il download o Windows ha mostrato un avviso?

![Edge ha bloccato il download o Windows ha mostrato un avviso?](../windows-install-5.0.7.png)

1. Il programma di installazione non è firmato. In Edge premi Ctrl+J e leggi l’avviso relativo al file. Solo se l’avviso segnala un download poco comune e il file proviene da questa versione, scegli Altre opzioni → Mantieni → Mostra altro → Mantieni comunque. Lascia SmartScreen attivo.
2. Apri PowerShell nella cartella del download ed esegui questa verifica. Fermati se il risultato è diverso da `True`, se viene segnalata una minaccia o se l’amministratore blocca il file.

```powershell
(Get-FileHash -Algorithm SHA256 -LiteralPath '.\FlashNAS-5.0.7-windows-x64.exe').Hash -eq '9815e4448f71eeac5a2b77cea781eafa609ab46ddaf5078d714c8816ab784e41'
```

Se per il file verificato compare solo un avviso di autore sconosciuto, scegli Ulteriori informazioni → Esegui comunque, se disponibile.

[Scarica di nuovo il programma di installazione per Windows](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-windows-x64.exe)

### La videocamera non mostra immagini su Windows?

Avvia la riproduzione. In Gestione attività → Dettagli, fai clic con il pulsante destro su `go2rtc.exe` → Apri percorso file. In Sicurezza di Windows → Firewall e protezione rete → Consenti app tramite firewall → Modifica impostazioni, seleziona esattamente quel file (Consenti un’altra app se manca). Consenti solo Privata, su una rete domestica attendibile. Riprova sulla stessa rete Wi-Fi.

### Debian 13 (Trixie) · ARM64

**Prima di installare** — Avvia con systemd. Se mancano strumenti di base, esegui questi comandi come root (`su -`) o anteponi `sudo` a ciascuno. Altrimenti salta questo passaggio.

```sh
apt-get update
apt-get install --no-upgrade --no-remove bash sudo python3 systemd iproute2 nftables util-linux passwd libc-bin coreutils openssl ca-certificates apt dpkg
```

**Installazione o riparazione automatica se necessaria (APT)** · `ffmpeg` (FFmpeg + FFprobe) · `imagemagick` · `imagemagick-7.q16` · `libimage-exiftool-perl`

Se APT non riesce, consulta il registro indicato, risolvi il problema dei pacchetti e ripeti il comando dello script. `/var/log/flashnas-apt-*.log`

**Online · solo lo script · consigliato**

```sh
sudo bash ./install-5.0.7-16.sh
```

**Locale · entrambi i file nella stessa cartella**

```sh
sudo bash ./install-5.0.7-16.sh --local ./FlashNAS-5.0.7-debian13-arm64.run
```

Lo script scarica il pacchetto se necessario e lo verifica. In entrambi i casi lo script installa tramite APT gli strumenti multimediali mancanti, come FFmpeg. Se ne manca uno, il file `.run` eseguito da solo si arresta. Con una nuova installazione il server viene eseguito come root.

### Strumenti multimediali e licenze di terze parti

| Componente | macOS | Windows | Debian |
| --- | ---: | ---: | ---: |
| Elaborazione video · FFmpeg + FFprobe | 20.29 MB | 62.41 MB | APT |
| Metadati delle foto · ExifTool | 8.98 MB | 10.90 MB | APT |
| Conversione immagini | sips | ImageMagick · 12.29 MB | APT |
| Licenze di terze parti | 0.09 MB | 0.64 MB | 35 KB · .run |

Mac e Windows scaricano gli avvisi durante la configurazione. Debian li include nel pacchetto. FlashNAS li aggiorna quando serve su tutti e tre i sistemi.

### Download su richiesta

| Funzione | Componente | macOS | Windows | Debian |
| --- | --- | ---: | ---: | ---: |
| Sincronizzazione dei file | Syncthing | 13.33 MB | 14.24 MB | 12.84 MB |
| Video in diretta e registrazione | go2rtc + FlashNAS Camera Management | 7.11 MB | 7.73 MB | 13.80 MB |
| Esecuzione di download remoti | Gopeed + Remote Downloader | 39.81 MB | 40.39 MB | 38.80 MB |
| Accesso remoto / P2P diretto | Tailcat | 7.06 MB | 7.67 MB | 7.08 MB |
| Accesso remoto | [ZeroNews](https://zeronews.cc/download) | 7.20 MB | 7.85 MB | 19.15 MB |
| Accesso remoto | [ngrok](https://ngrok.com/download) | 11.39 MB | 12.34 MB | 11.09 MB |
| Accesso remoto | [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/get-started/) (cloudflared) | 19.89 MB | 55.47 MB | 37.82 MB |

Per accessi occasionali prova ZeroNews nella Cina continentale e ngrok altrove. Per file grandi prova prima la connessione diretta con Tailcat.

Configura autonomamente Cloudflare Tunnel e il dominio, poi aggiungi l’URL HTTPS come indirizzo personalizzato. L’app non offre la configurazione di Cloudflare.

I componenti condivisi si scaricano una sola volta.

## Funzioni

✓ Supportato · △ A determinate condizioni

| Funzioni del server NAS | Windows | macOS | Linux |
| --- | :---: | :---: | :---: |
| Server NAS | ✓ | ✓ | ✓ |
| Ricezione dei backup di foto e video | ✓ | ✓ | ✓ |
| Archiviazione di album e file | ✓ | ✓ | ✓ |
| Indicizzazione del testo completo | ✓ | ✓ | ✓ |
| Sincronizzazione dei file | ✓ | ✓ | ✓ |
| Più utenti e condivisione in famiglia | ✓ | ✓ | ✓ |
| SMB / WebDAV | △ | ✓ | ✓ |
| Esecuzione di download remoti | ✓ | ✓ | ✓ |
| Video in diretta e registrazione | ✓ | ✓ | ✓ |
| Accesso remoto / P2P diretto | △ | △ | △ |

| Funzioni dell’app | Android | iOS |
| --- | :---: | :---: |
| Backup automatico di foto e video | ✓ | △ |
| Gestione degli album | ✓ | ✓ |
| Velocità di riproduzione e compatibilità video | ✓ | ✓ |
| Gestione dei file | ✓ | ✓ |
| Ricerca nel testo completo | ✓ | ✓ |
| Consultazione offline | ✓ | ✓ |
| Sincronizzazione dei file | ✓ | △ |
| Più utenti e condivisione in famiglia | ✓ | ✓ |
| Più NAS e account | ✓ | ✓ |
| Avvio di download sul NAS | ✓ | ✓ |
| Diretta e riproduzione delle registrazioni | ✓ | ✓ |
| Accesso remoto / P2P diretto | △ | △ |

**Foto e video pronti da guardare** Riproduci le Motion Photos di Android su iPhone e le Live Photos di iPhone su Android. Scegli la velocità di riproduzione. FlashNAS adatta i video al dispositivo per una visione più fluida. Con un tocco trasformi la cartella aperta in un album.

**△ Backup e sincronizzazione su iPhone** iOS decide quando eseguire i backup in background. La sincronizzazione dei file si interrompe in background e riprende quando riapri l’app. Su entrambe le piattaforme consenti la lettura e la scrittura nelle cartelle da sincronizzare.

**△ Condivisione file di Windows** Se la condivisione file di Windows usa la porta 445, SMB di FlashNAS non è disponibile. WebDAV continua a funzionare.

**△ P2P** L’app prova prima la rete locale, poi Tailcat se attivo. Tailcat preferisce il P2P diretto e può inoltrare il traffico cifrato tramite un server DERP pubblico. Se necessario l’app passa automaticamente alle altre connessioni configurate. Tieni il NAS online. Dopo che un amministratore ha attivato il P2P, accedi una volta dal Wi-Fi di casa o importa un codice di connessione completo da una fonte affidabile. Per IPv6 diretto le due reti devono poter comunicare.

<details>
<summary>Componente · Origine · Licenza</summary>

| Componente | Origine | Licenza |
| --- | --- | --- |
| FFmpeg + FFprobe · macOS | [FFmpeg 6.0 + x264](../../components/ffmpeg/6.0-macos-arm64/) | GPL-3.0-or-later |
| FFmpeg + FFprobe · Windows | [Gyan 7.1 Essentials](../../components/ffmpeg/7.1-windows-x64/) | GPLv3 |
| ExifTool 13.45 | [ExifTool](https://exiftool.org/) | Artistic / GPL |
| ImageMagick · Windows | [ImageMagick 7.1.2-18 Q16-HDRI x64](https://github.com/ImageMagick/ImageMagick/releases/tag/7.1.2-18) | ImageMagick License |
| `vcomp140.dll` · Windows | [Microsoft C/C++ OpenMP 14.50.35719.0](../../components/README.md#windows-image-processing) | Microsoft |
| Syncthing 2.1.7 | [Syncthing](../../components/syncthing/2.1.7/) | MPL-2.0 |
| Gopeed 1.9.3 | [GopeedLab](../../components/gopeed/1.9.3/) | GPLv3 |
| go2rtc 1.9.14.5 | [AlexxIT 1.9.14 + FlashNAS · 6 patch](../../components/go2rtc/1.9.14.5/) | MIT |
| Tailcat | [Tailscale 0.8.0](https://github.com/tailscale/tailcat/releases/tag/v0.8.0) | BSD-3-Clause |
| ZeroNews 4.1.6 | [Download ufficiale · zeronews.cc](https://zeronews.cc/download) | [Commerciale · ZeroNews](https://docs.zeronews.cc/faq/subscription/plan) |
| ngrok 3.39.13 | [Download ufficiale · bin.ngrok.com](https://ngrok.com/download) | [Commerciale · ngrok](https://ngrok.com/tos) |
| cloudflared 2026.11.2 | [Cloudflare · GitHub](https://github.com/cloudflare/cloudflared/releases/tag/2026.11.2) | [Apache-2.0](https://github.com/cloudflare/cloudflared/blob/2026.11.2/LICENSE) |

Su Windows, FlashNAS usa FFmpeg e FFprobe di Gyan senza modifiche. Il file `vcomp140.dll` aggiunto per ImageMagick è identico, byte per byte, a quello del runtime x64 di Microsoft.

</details>

<a name="development"></a>
<a name="license"></a>

## Codice sorgente e licenza dell’app mobile

Il codice sorgente dell’app mobile è distribuito con licenza [AGPL-3.0-only](https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE). Il software host ha una licenza separata.

[Software di terze parti e licenze](../../THIRD-PARTY.md) · [Android 5.0.7 · ZIP](../../versions/5.0.7/flashnas-mobile-5.0.7-source.zip) · [Debian ARM64 (EN)](../../docs/debian-arm64.md)

[FlashNAS Mobile](https://github.com/flashnas-tech/flashnas-mobile) · [support@flashnas.tech](mailto:support@flashnas.tech)
