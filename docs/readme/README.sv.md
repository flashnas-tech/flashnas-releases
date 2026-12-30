<p align="center"><a href="https://flashnas.tech/sv/#overview"><img src="https://flashnas.tech/media/product/banner.png" alt="FlashNAS — Small on purpose. Fast by design." width="100%"></a></p>

<p align="center"><a href="https://flashnas.tech/sv/#overview">▶ Se introduktionsfilmen om FlashNAS (1:30)</a></p>

<h1 align="center">FlashNAS Releases</h1>

FlashNAS är ett NAS-program för hemmet. Installera det på datorn och välj en mapp på disken. Hela familjen kan sedan säkerhetskopiera foton och videor från iPhone och Android via hemmets wifi. Du behöver varken köpa en separat NAS eller skapa ett molnkonto.

<p align="center"><strong><a href="https://github.com/flashnas-tech/flashnas-releases/releases">Releases</a></strong> &nbsp;·&nbsp; <a href="https://flashnas.tech/sv/#walkthrough">Bildguider</a> &nbsp;·&nbsp; <a href="#development">Snabbbygge</a> &nbsp;·&nbsp; <a href="https://flashnas.tech/sv/">Webbplats</a> &nbsp;·&nbsp; <a href="https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE">Mobile · AGPLv3</a> &nbsp;·&nbsp; <a href="https://github.com/flashnas-tech/flashnas-mobile/blob/main/THIRD-PARTY.md">Tredjepartskomponenter</a></p>

<p align="center"><a href="../../README.md">English</a> · <a href="README.zh-Hans.md">简体中文</a> · <a href="README.zh-Hant.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.es.md">Español</a> · <a href="README.it.md">Italiano</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <strong>Svenska</strong> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

> **[Bygg FlashNAS från källkoden](https://github.com/flashnas-tech/flashnas-mobile/blob/main/client/README.md)**
>
> FlashNAS Mobile · [AGPL-3.0-only](https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE) · [Kommersiell licens](https://github.com/flashnas-tech/flashnas-mobile/blob/main/COMMERCIAL.md)

<p align="center"><a href="#first-photo">Din första bild på disken</a> · <a href="#features">Funktioner</a> · <a href="#install">Installation och uppdateringar</a> · <a href="#map">Hitta i kodarkivet</a> · <a href="#community">Community och återkoppling</a></p>

<a name="first-photo"></a>

## Var hamnar det första fotot?

1. **Installera på datorn** Välj x64 för Windows. På en Mac med Apple-chip öppnar du DMG-filen och drar appen till Program. Välj en tom systemmapp för ett nytt system och vänta tills tjänsten startar. Fotomappen väljer du senare på mobilen.
2. **Skanna rätt kod** Saknar du appen? Välj ”QR för hämtning” på Macen och skanna med mobilkameran. Anslut sedan båda enheterna till samma nätverk. Välj ”Anslutningskod” på Macen och skanna koden med ”Skanna QR-kod” i FlashNAS APP. Skapa det första administratörskontot och en personlig mapp eller logga in.
3. **Säkerhetskopiera ett album** Under ”Jag → Albumbackup” tillåter du åtkomst, väljer album och mål och trycker på ”Säkerhetskopiera nu”. Öppna sedan originalet i Finder eller Utforskaren.

<p align="center"><a href="https://flashnas.tech/media/product/finder.webp"><img src="https://flashnas.tech/media/product/finder.webp" alt="IMG_0428.jpg med filinformation i Finder." width="100%"></a></p>

> **Vad händer om jag tar bort ett foto från iPhone?**
>
> När säkerhetskopieringen är klar ligger kopian kvar i mappen på din NAS även om du raderar fotot ur albumet på din iPhone.

[Se var bilderna hamnar](https://flashnas.tech/sv/#get-photo) · [Konfigurera NAS](https://flashnas.tech/help/server-desktop/sv/) · [Mobilguide](https://flashnas.tech/help/mobile-client/sv/)

<a name="features"></a>

## Funktioner

**Small on purpose. Fast by design.** Lagra filerna på datorn hemma och hantera dem i den reklamfria mobilappen. En webbapp är under utveckling. Filerna ligger på din egen disk. FlashNAS driver varken molnlagring eller någon tjänst för att vidarebefordra filer, så du behöver inget abonnemang.

✓ Stöds · △ Villkor gäller · [Funktioner och nedladdningar](https://flashnas.tech/sv/download/#features)

| Funktioner på NAS-servern | Windows | macOS | Linux |
| --- | :---: | :---: | :---: |
| NAS-server | ✓ | ✓ | ✓ |
| Ta emot säkerhetskopior av foton och videor | ✓ | ✓ | ✓ |
| Lagra album och filer | ✓ | ✓ | ✓ |
| Indexera för fulltextsökning | ✓ | ✓ | ✓ |
| Filsynkronisering | ✓ | ✓ | ✓ |
| Flera användare och familjedelning | ✓ | ✓ | ✓ |
| SMB / WebDAV | △ | ✓ | ✓ |
| Utföra nedladdningar på distans | ✓ | ✓ | ✓ |
| Direktbild och inspelning från kameror | ✓ | ✓ | ✓ |
| Fjärråtkomst / direkt P2P | △ | △ | △ |

| Funktioner i appen | Android | iOS |
| --- | :---: | :---: |
| Automatisk säkerhetskopiering av foton och videor | ✓ | △ |
| Hantera album | ✓ | ✓ |
| Uppspelningshastighet och videokompatibilitet | ✓ | ✓ |
| Hantera filer | ✓ | ✓ |
| Fulltextsökning | ✓ | ✓ |
| Bläddra offline | ✓ | ✓ |
| Filsynkronisering | ✓ | △ |
| Flera användare och familjedelning | ✓ | ✓ |
| Växla mellan NAS-enheter och konton | ✓ | ✓ |
| Starta nedladdningar på NAS-enheten | ✓ | ✓ |
| Se livevideo och spela upp inspelningar | ✓ | ✓ |
| Fjärråtkomst / direkt P2P | △ | △ |

**Foton och videor som går att spela upp direkt** Spela upp Motion Photos från Android på iPhone och Live Photos från iPhone på Android. Välj hastighet själv. FlashNAS anpassar videon till din enhet för jämnare uppspelning. Gör om den öppna mappen till ett album med ett tryck.

**△ Säkerhetskopiering och synk på iPhone** iOS avgör när säkerhetskopiering körs i bakgrunden. Filsynkronisering pausas i bakgrunden och fortsätter när du öppnar appen igen. Ge läs- och skrivbehörighet till de valda mapparna på båda plattformarna.

**△ Fildelning i Windows** Om fildelningen i Windows använder port 445 är SMB i FlashNAS inte tillgängligt. WebDAV fungerar fortfarande.

<a name="remote"></a>

### △ Fjärråtkomst · Officiell app

Appen provar först det lokala nätverket och sedan Tailcat om det är aktiverat. Tailcat försöker först ansluta direkt via P2P och kan vidarebefordra krypterad trafik via en offentlig DERP-server. Vid behov växlar appen automatiskt till andra anslutningar du har ställt in. Håll NAS-enheten online. När en administratör har aktiverat P2P loggar du in en gång via hemmets wifi eller importerar en fullständig anslutningskod från en betrodd källa. För direkt IPv6 måste nätverken kunna nå varandra.

**Andra anslutningar** Välj ZeroNews, ngrok eller Cloudflare Tunnel. I gratisplanen för ngrok ingår 1 GB utgående trafik per månad. Cloudflare Tunnel kräver en domän som du hanterar i Cloudflare. Använd ditt eget konto eller din egen token. Leverantörens villkor och avgifter gäller.

[Tailcat](https://github.com/tailscale/tailcat) · [ZeroNews](https://docs.zeronews.cc/faq/subscription/plan) · [ngrok](https://ngrok.com/docs/pricing-limits/free-plan-limits/) · [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/get-started/)

### Flera enheter och åtkomst offline

Anslut flera NAS-enheter och växla mellan konton på varje enhet. Offline kan du se förhandsvisningar som mobilen har sparat för det aktuella kontot. Ladda ned originalen i förväg.

**Sök i dokument** Sök i DOCX, XLSX, PPTX, TXT och okrypterade PDF-filer där texten går att markera.

**Delning och synkronisering** Ge familjen åtkomst till delade mappar via deras NAS-konton. FlashNAS skapar inga offentliga länkar och sparar ingen versionshistorik. Du kan synkronisera mellan mobilen och din NAS. Direkt synkronisering mellan två NAS-enheter stöds inte för närvarande.

**Välj en mapp på mobilen och en på din NAS. Ändringar och borttagningar synkroniseras åt båda hållen.**

<details>
<summary><strong>Bildernas plats · Villkor för säkerhetskopiering</strong></summary>

- **Och nästa foto?** Aktivera ”Automatisk säkerhetskopiering”. Foton överförs när mobilen låter appen köras och dina villkor för wifi eller laddning uppfylls. En avstängd eller vilande dator tar inte emot filer.
- Visa antal slutförda och totalt antal på sidan, eller tryck på ”Säkerhetskopieringsposter” högst upp till höger för att visa specifika uppgifter. För att pausa, tryck på ”Pausa”, tryck sedan på ”Återuppta” efteråt.

<p align="center"><a href="https://flashnas.tech/media/product/ios-backup.webp"><img src="https://flashnas.tech/media/product/ios-backup.webp" alt="Målmapp · Engelskt gränssnitt" width="44%"></a> &nbsp; <a href="https://flashnas.tech/media/product/android-backup.webp"><img src="https://flashnas.tech/media/product/android-backup.webp" alt="Album och wifi · Kinesiskt gränssnitt" width="44%"></a></p>

Målmapp · Engelskt gränssnitt · Album och wifi · Kinesiskt gränssnitt

</details>

<details>
<summary><strong>Fildelning och överföringar</strong></summary>

- Öppna målmappen och välj fil via ”Filer → Lägg till → Ladda upp fil”. Kontrollera överföringshistoriken och öppna filen på den nya platsen.
- Ladda ner till mobil: Tryck länge på en fil i fillistan för att aktivera urvalsläget, markera de filer du behöver och tryck på ”Ladda ner”. Efter att nedladdningen är klar på Android kan du hitta den i mappen ”Nedladdningar” i mobila enhetens filhanteringsprogram; följ instruktionerna om du uppmanas att välja en plats att spara på.
- Tryck på överföringsikonen högst upp på filsidan, eller öppna ”Jag → Aktivitetslogg” för att visa förlopp och resultat för varje fil. Pausade uppgifter kan återupptas och misslyckade uppgifter kan försöka igen.

</details>

<details>
<summary><strong>Fildelning via SMB · WebDAV</strong></summary>

1. Kontrollera att SMB är aktiverat under nätverksdelning. Anteckna värddatorns adress och resursens namn.
2. Tryck på ⌘K i Finder på Mac och ange SMB-adressen. I Windows anger du sökvägen i Utforskarens adressfält.
3. Logga in med ditt NAS-konto. Var och en ser filer enligt sina behörigheter.

Öppna 'More → Network sharing' i mobilappen, hitta WebDAV och kopiera den fullständiga adressen. Se först till att telefonen, datorn som ska komma åt filerna och NAS-servern är anslutna till samma hemnätverk.

</details>

<details>
<summary><strong>Fjärrnedladdningar</strong></summary>

- Lägg till en länk i mobilens vy för fjärrhämtning.
- Välj målmapp och skicka uppgiften. När din NAS tagit emot den kan du stänga appen. Låt värddatorn vara ansluten.
- Följ förloppet, pausa eller fortsätt och öppna den färdiga filen i målmappen.

<p align="center"><a href="https://flashnas.tech/media/product/download-ui.webp"><img src="https://flashnas.tech/media/product/download-ui.webp" alt="Fjärrnedladdningar" width="60%"></a></p>

</details>

### Kameror

Se direktsänd video och inspelningar med ljud om kameran skickar ett kompatibelt ljudspår. Spela in dygnet runt eller enligt ett veckoschema i en valfri mapp på din NAS. Välj lagringstid och utrymmesgräns per kamera. Även bithastighet och ledigt utrymme påverkar lagringstiden. Appen saknar tvåvägssamtal, PTZ-styrning och rörelselarm.

[Guide för att ansluta kameror](https://flashnas.tech/sv/camera-compatibility/)

<details>
<summary><strong>Kameror</strong></summary>

- Välj kamera, datum och tid i mobilen. Ledigt utrymme och bithastighet påverkar lagringstiden.
- Låt inspelningar från ytterdörren ligga i ett eget album utan att de visas bland alla bilder.

<p align="center"><a href="https://flashnas.tech/media/product/nvr-ui.webp"><img src="https://flashnas.tech/media/product/nvr-ui.webp" alt="Kameror" width="60%"></a></p>

</details>

<details>
<summary><strong>Anslutning och konton</strong></summary>

- Kopiera anslutningslänken på datorn eller få den från någon du litar på. Välj Klistra in på telefonens anslutningsskärm och kontrollera den visade enheten.
- Logga in med ditt konto för den NAS-enheten. Om enhetsidentiteten inte stämmer överens, avbryt och kontrollera med ägaren. Ange inte ditt lösenord på en okänd enhet.

</details>

<a name="privacy"></a>

## Säkerhet och integritet

Ditt NAS-konto räcker. Du behöver inget molnkonto hos FlashNAS. Supporten får bara diagnostikloggar om du själv skickar dem.

- Efter installationen kan du säkerhetskopiera och öppna filer även om internet eller FlashNAS webbplats ligger nere, så länge enheterna når varandra i hemnätverket.
- Öppna originalet på datorn innan du frigör utrymme. Säkerhetskopieringen behåller fotona på mobilen. Spara även en separat kopia av viktiga filer.

[Integritet](https://flashnas.tech/sv/privacy/) · [Villkor](https://flashnas.tech/sv/terms/)

<a name="install"></a>

## Installation och uppdateringar

Installationspaketet för Windows x64, Mac med Apple-chip eller enheter som stöds med Debian 13 ARM64 är cirka 16–32 MB. Appen är cirka 30 MB. Nödvändiga komponenter hämtas vid installationen och valfria vid behov. Håll datorn på och vaken och lämna tillräckligt med plats för säkerhetskopior och inspelningar.

### Kontrollera uppdateringar

Android-uppdateringar kräver en kompatibel signatur. Skydda befintliga data genom att testa ditt eget bygge på en enhet utan FlashNAS.

- **NAS-server** Öppna ”Mer → Programuppdateringar” på datorn och vänta tills kontrollen är klar. Sidan visar den installerade versionen och den version som finns tillgänglig för uppdatering. Om en uppdatering behövs väntar du först på att eventuella uppladdnings- eller säkerhetskopieringsuppgifter på telefonen ska slutföras, klicka sedan på ”Uppdatera och starta om”. Sidan visar förloppet för nedladdning och installation.
- **Android APK** Öppna "Jag → Inställningar → Om" på din telefon och klicka på "Sök efter uppdateringar". När en ny version har hittats, visa versionsinformation och uppdateringsanteckningar, klicka sedan på "Ladda ner uppdatering". Vänta tills nedladdningen är klar.
- Avbryt installationen om verifieringen misslyckas. Uppdatera via samma butik eller TestFlight som du installerade från.

<a name="cost"></a>

### NAS-server · Prova gratis i 30 dagar · Engångsköp

Provperioden börjar när administratören är klar med installationen. Ingen förskottsbetalning eller automatisk debitering. Efteråt kan du även utan licens visa, ladda ned och exportera filer du har tillgång till. Uppladdningar, ändringar och nya säkerhetskopior begränsas.

Varje licens gäller för en NAS i taget. Du kan fortsätta använda den version du köpt så länge du vill. Din NAS verifierar certifikatet offline. Om du tappar bort det kan du få tillbaka det via e-post.

[Priser och provperiod](https://flashnas.tech/sv/pricing/) · [Villkor](https://flashnas.tech/sv/terms/)

<a name="why"></a>

## Varför vi byggde FlashNAS

Vi skapade FlashNAS för att använda datorn och diskarna vi redan hade hemma.

Vi hade plats kvar på diskarna för dokument, bilder och inspelningar.

Installera appen och välj en mapp. Använd datorn som vanligt utan att formatera om disken, byta operativsystem eller konfigurera containrar.

<p align="center"><a href="https://flashnas.tech/media/crew/first-light.mp4?v=502865fbe41d"><img src="https://flashnas.tech/media/crew/first-light.webp" alt="Visa filmen" width="52%"></a><br>
<a href="https://flashnas.tech/media/crew/first-light.mp4?v=502865fbe41d">Visa filmen</a> &nbsp;·&nbsp; <a href="https://flashnas.tech/sv/#walkthrough">Bildguider · 6</a></p>

<a name="compare"></a>

## Var ska familjens filer ligga?

|  | Separat NAS | Molnlagring | FlashNAS |
| --- | --- | --- | --- |
| Utrustning | Separat chassi och diskar | Utrymme hos leverantören | Din dator och disk |
| Installation | Ställa in enheten | Logga in i tjänsten | Installera appen och välja mapp |
| Filernas plats | Diskar i din NAS | Leverantörens servrar | En mapp på din disk |
| Löpande kostnad | El, diskar och tillval | Beror på abonnemanget | El och diskar, inget FlashNAS-abonnemang |

FlashNAS är till för vardagens lagring. Fortsätt använda dina vanliga verktyg för virtuella maskiner, containrar och RAID.

<a name="community"></a>

## Community och återkoppling

Öppna ”Jag → Kontakta oss” på telefonen. Beskriv när problemet uppstod, vad du gjorde och vilket meddelande du såg. Ange till exempel vid vilket foto säkerhetskopieringen stannade.

Publicera inte anslutningskoder, råloggar eller privata bilder. Rapportera säkerhetsproblem privat via webbplatsen.

[Rapportera ett säkerhetsproblem](https://github.com/flashnas-tech/flashnas-mobile/blob/main/SECURITY.md)

<p><a href="https://flashnas.tech/sv/support/">Support</a> &nbsp;·&nbsp; <a href="https://www.reddit.com/user/FlashNAS/">Reddit</a> &nbsp;·&nbsp; <a href="https://www.youtube.com/@FlashNAS">YouTube</a> &nbsp;·&nbsp; <a href="https://x.com/FlashNASTech">X</a></p>

<a name="partners"></a>

### Samarbeten och tredjepartsprogram

Media (FFmpeg) · Synkronisering (Syncthing) · Nedladdningar (Gopeed) · Kameror (go2rtc)

[Support](https://flashnas.tech/sv/support/) · [Öppen källkod](https://flashnas.tech/sv/licenses/) · [Tredjepartskomponenter](https://github.com/flashnas-tech/flashnas-mobile/blob/main/THIRD-PARTY.md)

<a name="development"></a>

## Bygg FlashNAS från källkoden

[FlashNAS Mobile · Android / iOS](https://github.com/flashnas-tech/flashnas-mobile/blob/main/client/README.md)

<a name="map"></a>

## Hitta i kodarkivet

[GitHub Releases](https://github.com/flashnas-tech/flashnas-releases/releases) · [FlashNAS Mobile](https://github.com/flashnas-tech/flashnas-mobile/blob/main/README.md)

<a name="license"></a>

## FlashNAS Mobile · License · Licens

**FlashNAS-kod** [GNU Affero General Public License v3.0 (AGPL-3.0-only)](https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE)

Du får använda, ändra och distribuera FlashNAS Mobiles egen kod även kommersiellt. Tillhandahåll motsvarande källkod enligt licensen vid distribution. Om din ändrade version stöder interaktion via nätverk ska du tydligt erbjuda alla som interagerar med den på distans kostnadsfri tillgång till motsvarande källkod.

**[Kommersiell licens](https://github.com/flashnas-tech/flashnas-mobile/blob/main/COMMERCIAL.md)** AGPL tillåter kommersiell användning. Kontakta oss om du behöver andra villkor för integration i sluten programvara, förinstallation eller OEM-distribution.

**[Varumärkespolicy](https://github.com/flashnas-tech/flashnas-mobile/blob/main/TRADEMARK.md)** Varumärkespolicyn gäller för namnet och logotypen för FlashNAS. Tredjepartskomponenter har egna licenser.

[Licens för källkoden](https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE) · [Tredjepartskomponenter](https://github.com/flashnas-tech/flashnas-mobile/blob/main/THIRD-PARTY.md) · [Bidra](https://github.com/flashnas-tech/flashnas-mobile/blob/main/CONTRIBUTING.md) · [Avtal för bidragsgivare](https://github.com/flashnas-tech/flashnas-mobile/blob/main/CLA.md) · [Rapportera ett säkerhetsproblem](https://github.com/flashnas-tech/flashnas-mobile/blob/main/SECURITY.md)
