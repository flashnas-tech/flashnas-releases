<p align="center"><a href="https://flashnas.tech/it/#overview"><img src="https://flashnas.tech/media/product/banner.png" alt="FlashNAS — Small on purpose. Fast by design." width="100%"></a></p>

<p align="center"><a href="https://flashnas.tech/it/#overview">▶ Guarda il video di presentazione di FlashNAS (1:30)</a></p>

<h1 align="center">FlashNAS Releases</h1>

FlashNAS è un software per creare un NAS domestico. Installalo sul computer e scegli una cartella sul disco. Tutta la famiglia potrà salvare foto e video da iPhone o Android tramite il Wi-Fi di casa, senza comprare un NAS dedicato o creare un account cloud.

<p align="center"><strong><a href="https://github.com/flashnas-tech/flashnas-releases/releases">Releases</a></strong> &nbsp;·&nbsp; <a href="https://flashnas.tech/it/#walkthrough">Guide illustrate</a> &nbsp;·&nbsp; <a href="#development">Compilazione rapida</a> &nbsp;·&nbsp; <a href="https://flashnas.tech/it/">Sito web</a> &nbsp;·&nbsp; <a href="https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE">Mobile · AGPLv3</a> &nbsp;·&nbsp; <a href="https://github.com/flashnas-tech/flashnas-mobile/blob/main/THIRD-PARTY.md">Componenti di terze parti</a></p>

<p align="center"><a href="../../README.md">English</a> · <a href="README.zh-Hans.md">简体中文</a> · <a href="README.zh-Hant.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.es.md">Español</a> · <strong>Italiano</strong> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.sv.md">Svenska</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

> **[Compilare FlashNAS dai sorgenti](https://github.com/flashnas-tech/flashnas-mobile/blob/main/client/README.md)**
>
> FlashNAS Mobile · [AGPL-3.0-only](https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE) · [Licenza commerciale](https://github.com/flashnas-tech/flashnas-mobile/blob/main/COMMERCIAL.md)

<p align="center"><a href="#first-photo">La prima foto sul disco</a> · <a href="#features">Funzioni</a> · <a href="#install">Installazione e aggiornamenti</a> · <a href="#map">Mappa del repository</a> · <a href="#community">Community e feedback</a></p>

<a name="first-photo"></a>

## Dove finisce la prima foto?

1. **Installa sul computer** Su Windows scegli x64. Su un Mac con chip Apple apri il DMG e trascina l’app in Applicazioni. Per un nuovo sistema scegli una cartella di sistema vuota e attendi l’avvio del servizio. Sceglierai la destinazione delle foto sul telefono.
2. **Scansiona il codice giusto** Se non hai l’app, scegli «QR per il download» sul Mac e usa la fotocamera del telefono. Dopo l’installazione collega i due dispositivi alla stessa rete. Seleziona «Codice di connessione» sul Mac e inquadra il codice con «Scansiona il codice QR» in FlashNAS APP. Crea il primo account amministratore e la sua cartella personale oppure accedi.
3. **Salva un album** In «Me → Backup album» consenti l’accesso, scegli album e destinazione e tocca «Backup ora». Poi apri l’originale nel Finder o in Esplora file.

<p align="center"><a href="https://flashnas.tech/media/product/finder.webp"><img src="https://flashnas.tech/media/product/finder.webp" alt="Il file IMG_0428.jpg e le sue informazioni nel Finder." width="100%"></a></p>

> **Se elimino una foto dall’iPhone?**
>
> A backup concluso, se elimini una foto dall’album dell’iPhone la copia sul NAS resta nella cartella di backup.

[Dove finiscono le foto?](https://flashnas.tech/it/#get-photo) · [Configura il NAS](https://flashnas.tech/help/server-desktop/it/) · [Guida per smartphone](https://flashnas.tech/help/mobile-client/it/)

<a name="features"></a>

## Funzioni

**Small on purpose. Fast by design.** Salva i file sul computer di casa e gestiscili dall’app mobile senza pubblicità. La versione web è in fase di sviluppo. I file restano sul tuo disco. FlashNAS non gestisce servizi di archiviazione cloud o di inoltro dei file, quindi non richiede un abbonamento.

✓ Supportato · △ A determinate condizioni · [Funzioni e download](https://flashnas.tech/it/download/#features)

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

<a name="remote"></a>

### △ Accesso remoto · App ufficiale

L’app prova prima la rete locale, poi Tailcat se attivo. Tailcat preferisce il P2P diretto e può inoltrare il traffico cifrato tramite un server DERP pubblico. Se necessario l’app passa automaticamente alle altre connessioni configurate. Tieni il NAS online. Dopo che un amministratore ha attivato il P2P, accedi una volta dal Wi-Fi di casa o importa un codice di connessione completo da una fonte affidabile. Per IPv6 diretto le due reti devono poter comunicare.

**Altre connessioni** Puoi scegliere ZeroNews, ngrok o Cloudflare Tunnel. Il piano gratuito di ngrok include 1 GB di traffico in uscita al mese. Cloudflare Tunnel richiede un dominio che gestisci su Cloudflare. Usa il tuo account o token. Valgono le condizioni e le tariffe del fornitore.

[Tailcat](https://github.com/tailscale/tailcat) · [ZeroNews](https://docs.zeronews.cc/faq/subscription/plan) · [ngrok](https://ngrok.com/docs/pricing-limits/free-plan-limits/) · [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/get-started/)

### Più dispositivi e consultazione offline

Collega più NAS e passa da un account all’altro su ciascuno. Offline puoi vedere le anteprime salvate sul telefono per l’account attivo. Scarica prima gli originali.

**Cerca nei documenti** Puoi cercare nei file DOCX, XLSX, PPTX e TXT e nei PDF non cifrati con testo selezionabile.

**Condivisione e sincronizzazione** Consenti ai familiari di accedere alle cartelle condivise con i loro account NAS. FlashNAS non genera link pubblici e non conserva la cronologia delle versioni. La sincronizzazione funziona tra telefono e NAS. Al momento non è disponibile quella diretta tra due NAS.

**Scegli una cartella sul telefono e una sul NAS. Le modifiche e le eliminazioni si sincronizzano in entrambe le direzioni.**

<details>
<summary><strong>Posizione delle foto · Condizione di backup</strong></summary>

- **E la prossima foto?** Attiva «Backup automatico». Le nuove foto vengono inviate quando il telefono consente di eseguire l’app e sono rispettate le condizioni di Wi-Fi o ricarica. Il computer spento o in stop non riceve file.
- Nella pagina controlla completato e totale, oppure clicca in alto a destra su "Registri di backup" per visualizzare i dettagli del compito. Per sospendere, clicca su "Pausa", successivamente clicca su "Riprendi".

<p align="center"><a href="https://flashnas.tech/media/product/ios-backup.webp"><img src="https://flashnas.tech/media/product/ios-backup.webp" alt="Destinazione · Interfaccia inglese" width="44%"></a> &nbsp; <a href="https://flashnas.tech/media/product/android-backup.webp"><img src="https://flashnas.tech/media/product/android-backup.webp" alt="Album e Wi-Fi · Interfaccia cinese" width="44%"></a></p>

Destinazione · Interfaccia inglese · Album e Wi-Fi · Interfaccia cinese

</details>

<details>
<summary><strong>Condivisione e trasferimento di file</strong></summary>

- Apri la cartella di destinazione e scegli il file con «File → Aggiungi → Carica file». Controlla la cronologia e apri il file nella nuova posizione.
- Scarica sul telefono: tieni premuto un file nell'elenco file per entrare in modalità selezione, segna i file necessari e clicca "Scarica". Dopo il download su Android, puoi trovarlo nella sezione "Scarica" dell'app di gestione file del telefono; quando il sistema richiede di scegliere la posizione di salvataggio, segui le istruzioni.
- Clicca l'icona di trasferimento nella parte superiore della pagina file, oppure apri "Me → Registri dei compiti" per visualizzare lo stato e il risultato di ogni file. I task in pausa possono essere ripresi, i task falliti possono essere riprovati.

</details>

<details>
<summary><strong>Condivisione SMB · WebDAV</strong></summary>

1. Nella condivisione in rete verifica che SMB sia attivo. Annota l’indirizzo del computer e il nome della condivisione.
2. Sul Mac premi ⌘K nel Finder e inserisci l’indirizzo SMB. In Windows inserisci il percorso nella barra degli indirizzi di Esplora file.
3. Accedi con l’account NAS. Ogni familiare vede i file in base ai propri permessi.

Apri "Altro → Condivisione di rete" nell'app mobile, individua WebDAV e copia l'indirizzo completo. Assicurati prima che il telefono, il computer che accede ai file e il NAS siano connessi alla stessa rete domestica.

</details>

<details>
<summary><strong>Download remoti</strong></summary>

- Aggiungi il link ai download remoti sul telefono.
- Scegli la destinazione e invia la richiesta. Quando il NAS la accetta, puoi chiudere l’app. Lascia il computer online.
- Controlla il progresso, sospendi o riprendi il download e apri il file completato nella cartella scelta.

<p align="center"><a href="https://flashnas.tech/media/product/download-ui.webp"><img src="https://flashnas.tech/media/product/download-ui.webp" alt="Download remoti" width="60%"></a></p>

</details>

### Telecamere

Guarda le dirette e le registrazioni con l’audio se la telecamera fornisce una traccia compatibile. Registra in continuo o con una programmazione settimanale in una cartella del NAS a tua scelta. Imposta la durata di conservazione e il limite di spazio per ogni telecamera. Contano anche il bitrate e lo spazio libero. L’app non offre audio bidirezionale, comandi PTZ o avvisi di movimento.

[Guida al collegamento delle telecamere](https://flashnas.tech/it/camera-compatibility/)

<details>
<summary><strong>Telecamere</strong></summary>

- Sul telefono scegli telecamera, data e ora. La durata di conservazione dipende anche da spazio e bitrate.
- Tieni le riprese dell’ingresso in un album dedicato, fuori dalla vista di tutte le foto.

<p align="center"><a href="https://flashnas.tech/media/product/nvr-ui.webp"><img src="https://flashnas.tech/media/product/nvr-ui.webp" alt="Telecamere" width="60%"></a></p>

</details>

<details>
<summary><strong>Connessione e account</strong></summary>

- Copia il link di connessione sul computer o ottienilo da una persona di cui ti fidi. Scegli Incolla nella schermata di connessione del telefono e verifica il dispositivo mostrato.
- Accedi con il tuo account per quel NAS. Se l'identità del dispositivo non corrisponde, fermati e verifica con il proprietario. Non inserire la tua password su un dispositivo sconosciuto.

</details>

<a name="privacy"></a>

## Sicurezza e privacy

Basta il tuo account NAS, senza un account cloud FlashNAS. L’assistenza riceve i registri diagnostici solo quando li invii.

- Dopo la configurazione puoi fare il backup e aprire file anche se Internet o il sito di FlashNAS non sono disponibili. Basta che i dispositivi comunichino sulla rete locale.
- Prima di liberare spazio apri l’originale sul computer. Il backup lascia le foto sul telefono. Conserva un’altra copia separata dei file importanti.

[Privacy](https://flashnas.tech/it/privacy/) · [Condizioni](https://flashnas.tech/it/terms/)

<a name="install"></a>

## Installazione e aggiornamenti

Il pacchetto del server è di circa 16–32 MB per Windows x64, Mac con chip Apple e dispositivi Debian 13 ARM64 supportati. L’app è di circa 30 MB. I componenti necessari vengono scaricati all’installazione, quelli facoltativi su richiesta. Tieni il computer acceso e attivo, con spazio sufficiente per backup e registrazioni.

### Verifica degli aggiornamenti

Gli aggiornamenti Android richiedono una firma compatibile. Per proteggere i dati esistenti, prova la tua build su un dispositivo senza FlashNAS.

- **Server NAS** Apri "Altro → Aggiornamenti" sul computer, attendi il completamento dell'ispezione. La pagina elenca la versione installata e le versioni aggiornabili. Quando è necessario un aggiornamento, attendi prima che i task di caricamento o backup sul telefono siano completi, poi clicca su "Aggiorna e riavvia". La pagina mostrerà il progresso di download e installazione.
- **Android APK** Apri su smartphone "Me → Impostazioni → Informazioni" e clicca su "Controlla aggiornamenti". Dopo aver trovato una nuova versione, consulta la versione e le note di aggiornamento, poi clicca su "Scarica aggiornamento". Aspetta il completamento del download.
- Se la verifica non riesce, interrompi l’installazione. Se hai usato uno store o TestFlight, aggiorna dallo stesso canale.

<a name="cost"></a>

### Server NAS · Prova di 30 giorni · Acquisto unico

La prova inizia quando l’amministratore completa la configurazione. Non sono previsti anticipi o addebiti automatici. Alla scadenza, senza licenza puoi ancora vedere, scaricare ed esportare i file a cui hai accesso. Caricamenti, modifiche e nuovi backup sono limitati.

Ogni licenza vale per un NAS alla volta. Puoi continuare a usare la versione acquistata per tutto il tempo che vuoi. Il tuo NAS verifica il certificato offline. Se lo perdi, puoi recuperarlo via e-mail.

[Prezzi e prova](https://flashnas.tech/it/pricing/) · [Condizioni](https://flashnas.tech/it/terms/)

<a name="why"></a>

## Perché abbiamo creato FlashNAS

Abbiamo creato FlashNAS per usare il computer e i dischi che avevamo già a casa.

Sui nostri dischi c’era ancora spazio per documenti, foto e riprese.

Installa l’app e scegli una cartella. Continua a usare il computer senza formattare il disco, cambiare sistema o configurare container.

<p align="center"><a href="https://flashnas.tech/media/crew/first-light.mp4?v=502865fbe41d"><img src="https://flashnas.tech/media/crew/first-light.webp" alt="Guarda il filmato" width="52%"></a><br>
<a href="https://flashnas.tech/media/crew/first-light.mp4?v=502865fbe41d">Guarda il filmato</a> &nbsp;·&nbsp; <a href="https://flashnas.tech/it/#walkthrough">Guide illustrate · 6</a></p>

<a name="compare"></a>

## Dove tenere i file di famiglia?

|  | NAS dedicato | Spazio cloud | FlashNAS |
| --- | --- | --- | --- |
| Hardware | Unità dedicata e dischi | Spazio del fornitore | Computer e disco che hai già |
| Configurazione | Configurare il dispositivo | Accedere al servizio | Installare l’app e scegliere una cartella |
| Posizione dei file | Dischi del NAS | Server del fornitore | Cartella sul tuo disco |
| Costi ricorrenti | Energia, dischi e opzioni | In base al piano | Energia e dischi, senza abbonamento FlashNAS |

FlashNAS è pensato per l’archiviazione quotidiana. Continua a usare i tuoi strumenti per gestire macchine virtuali, container e RAID.

<a name="community"></a>

## Community e feedback

Sul telefono apri «Me → Contattaci». Indica quando si è verificato il problema, cosa hai fatto e quale messaggio è apparso. Ad esempio, specifica a quale foto si è interrotto il backup.

Non pubblicare codici di connessione, log integrali o foto personali. Segnala in privato i problemi di sicurezza tramite il sito.

[Segnala un problema di sicurezza](https://github.com/flashnas-tech/flashnas-mobile/blob/main/SECURITY.md)

<p><a href="https://flashnas.tech/it/support/">Assistenza</a> &nbsp;·&nbsp; <a href="https://www.reddit.com/user/FlashNAS/">Reddit</a> &nbsp;·&nbsp; <a href="https://www.youtube.com/@FlashNAS">YouTube</a> &nbsp;·&nbsp; <a href="https://x.com/FlashNASTech">X</a></p>

<a name="partners"></a>

### Collaborazioni e componenti di terze parti

Contenuti multimediali (FFmpeg) · Sincronizzazione (Syncthing) · Download (Gopeed) · Videocamere (go2rtc)

[Assistenza](https://flashnas.tech/it/support/) · [Open source](https://flashnas.tech/it/licenses/) · [Componenti di terze parti](https://github.com/flashnas-tech/flashnas-mobile/blob/main/THIRD-PARTY.md)

<a name="development"></a>

## Compilare FlashNAS dai sorgenti

[FlashNAS Mobile · Android / iOS](https://github.com/flashnas-tech/flashnas-mobile/blob/main/client/README.md)

<a name="map"></a>

## Mappa del repository

[GitHub Releases](https://github.com/flashnas-tech/flashnas-releases/releases) · [FlashNAS Mobile](https://github.com/flashnas-tech/flashnas-mobile/blob/main/README.md)

<a name="license"></a>

## FlashNAS Mobile · License · Licenza

**Codice FlashNAS** [GNU Affero General Public License v3.0 (AGPL-3.0-only)](https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE)

Puoi usare, modificare e distribuire il codice di FlashNAS Mobile anche per scopi commerciali. In caso di distribuzione, fornisci il sorgente corrispondente secondo la licenza. Se la versione modificata consente interazioni in rete, offri in modo ben visibile a tutti gli utenti che interagiscono da remoto l’accesso gratuito al sorgente corrispondente.

**[Licenza commerciale](https://github.com/flashnas-tech/flashnas-mobile/blob/main/COMMERCIAL.md)** L’AGPL consente l’uso commerciale. Contattaci per condizioni diverse in caso di integrazioni proprietarie, preinstallazione o distribuzione OEM.

**[Politica sui marchi](https://github.com/flashnas-tech/flashnas-mobile/blob/main/TRADEMARK.md)** La politica sui marchi disciplina l’uso del nome e del logo di FlashNAS. I componenti di terze parti mantengono le loro licenze.

[Licenza del codice sorgente](https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE) · [Componenti di terze parti](https://github.com/flashnas-tech/flashnas-mobile/blob/main/THIRD-PARTY.md) · [Come contribuire](https://github.com/flashnas-tech/flashnas-mobile/blob/main/CONTRIBUTING.md) · [Accordo per i collaboratori](https://github.com/flashnas-tech/flashnas-mobile/blob/main/CLA.md) · [Segnala un problema di sicurezza](https://github.com/flashnas-tech/flashnas-mobile/blob/main/SECURITY.md)
