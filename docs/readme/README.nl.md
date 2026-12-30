<p align="center"><a href="https://flashnas.tech/nl/#overview"><img src="https://flashnas.tech/media/product/banner.png" alt="FlashNAS — Small on purpose. Fast by design." width="100%"></a></p>

<p align="center"><a href="https://flashnas.tech/nl/#overview">▶ Bekijk de introductievideo van FlashNAS (1:30)</a></p>

<h1 align="center">FlashNAS Releases</h1>

FlashNAS is NAS-software voor thuis. Installeer het op je computer en kies een map op je schijf. Iedereen in huis kan via wifi foto’s en video’s van een iPhone of Android-telefoon opslaan. Je hebt geen aparte NAS of cloudaccount nodig.

<p align="center"><strong><a href="https://github.com/flashnas-tech/flashnas-releases/releases">Releases</a></strong> &nbsp;·&nbsp; <a href="https://flashnas.tech/nl/#walkthrough">Handleidingen met afbeeldingen</a> &nbsp;·&nbsp; <a href="#development">Snel bouwen</a> &nbsp;·&nbsp; <a href="https://flashnas.tech/nl/">Website</a> &nbsp;·&nbsp; <a href="https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE">Mobile · AGPLv3</a> &nbsp;·&nbsp; <a href="https://github.com/flashnas-tech/flashnas-mobile/blob/main/THIRD-PARTY.md">Onderdelen van derden</a></p>

<p align="center"><a href="../../README.md">English</a> · <a href="README.zh-Hans.md">简体中文</a> · <a href="README.zh-Hant.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.es.md">Español</a> · <a href="README.it.md">Italiano</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <strong>Nederlands</strong> · <a href="README.pl.md">Polski</a> · <a href="README.sv.md">Svenska</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

> **[FlashNAS bouwen vanuit de broncode](https://github.com/flashnas-tech/flashnas-mobile/blob/main/client/README.md)**
>
> FlashNAS Mobile · [AGPL-3.0-only](https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE) · [Commerciële licentie](https://github.com/flashnas-tech/flashnas-mobile/blob/main/COMMERCIAL.md)

<p align="center"><a href="#first-photo">Je eerste foto op schijf</a> · <a href="#features">Functies</a> · <a href="#install">Installatie en updates</a> · <a href="#map">Wegwijs in de repository</a> · <a href="#community">Community en feedback</a></p>

<a name="first-photo"></a>

## Waar komt je eerste foto terecht?

1. **Op je computer installeren** Kies x64 voor Windows. Open op een Mac met Apple silicon het DMG-bestand en sleep de app naar Apps. Kies bij een nieuw systeem een lege systeemmap en wacht tot de dienst start. De fotomap kies je later op je telefoon.
2. **De juiste code scannen** Heb je de app nog niet? Kies ‘Downloadcode’ op de Mac en scan met de telefooncamera. Verbind beide apparaten daarna met hetzelfde netwerk. Kies ‘Verbindingscode’ op de Mac en scan die code via ‘QR-code scannen’ in de FlashNAS APP. Maak het eerste beheerdersaccount en de persoonlijke map aan of meld je aan.
3. **Een album opslaan** Geef bij ‘Ik → Albumback-up’ toegang, kies albums en bestemming en tik op ‘Nu back-uppen’. Open daarna het origineel in Finder of Verkenner.

<p align="center"><a href="https://flashnas.tech/media/product/finder.webp"><img src="https://flashnas.tech/media/product/finder.webp" alt="IMG_0428.jpg met bestandsgegevens in Finder." width="100%"></a></p>

> **Wat als ik een foto van mijn iPhone verwijder?**
>
> Als de back-up klaar is, blijft de kopie in de back-upmap op de NAS staan wanneer je de foto uit je iPhone-album verwijdert.

[Waar komen de foto’s terecht?](https://flashnas.tech/nl/#get-photo) · [NAS instellen](https://flashnas.tech/help/server-desktop/nl/) · [Mobiele handleiding](https://flashnas.tech/help/mobile-client/nl/)

<a name="features"></a>

## Functies

**Small on purpose. Fast by design.** Bewaar bestanden op je computer thuis en beheer ze met de mobiele app zonder advertenties. De webversie is in ontwikkeling. Je bestanden staan op je eigen schijf. FlashNAS biedt geen cloudopslag en beheert geen dienst die je bestanden doorstuurt. Daarom betaal je geen abonnement.

✓ Ondersteund · △ Onder voorwaarden · [Functies en downloads](https://flashnas.tech/nl/download/#features)

| Functies van de NAS-server | Windows | macOS | Linux |
| --- | :---: | :---: | :---: |
| NAS-server | ✓ | ✓ | ✓ |
| Back-ups van foto’s en video’s ontvangen | ✓ | ✓ | ✓ |
| Albums en bestanden opslaan | ✓ | ✓ | ✓ |
| Volledige tekst indexeren | ✓ | ✓ | ✓ |
| Bestanden synchroniseren | ✓ | ✓ | ✓ |
| Meerdere gebruikers en delen met je gezin | ✓ | ✓ | ✓ |
| SMB / WebDAV | △ | ✓ | ✓ |
| Downloads op afstand uitvoeren | ✓ | ✓ | ✓ |
| Live camerabeelden en opnames | ✓ | ✓ | ✓ |
| Toegang op afstand / directe P2P-verbinding | △ | △ | △ |

| Functies van de app | Android | iOS |
| --- | :---: | :---: |
| Automatische back-up van foto’s en video’s | ✓ | △ |
| Albums beheren | ✓ | ✓ |
| Afspeelsnelheid en videocompatibiliteit | ✓ | ✓ |
| Bestanden beheren | ✓ | ✓ |
| Volledige tekst doorzoeken | ✓ | ✓ |
| Offline bladeren | ✓ | ✓ |
| Bestanden synchroniseren | ✓ | △ |
| Meerdere gebruikers en delen met je gezin | ✓ | ✓ |
| Wisselen tussen NAS-apparaten en accounts | ✓ | ✓ |
| Downloads op de NAS starten | ✓ | ✓ |
| Live meekijken en opnames terugkijken | ✓ | ✓ |
| Toegang op afstand / directe P2P-verbinding | △ | △ |

**Foto’s en video’s meteen afspelen** Speel Android Motion Photos af op je iPhone en iPhone Live Photos op Android. Kies zelf de snelheid. FlashNAS past de weergave aan je apparaat aan om video’s vloeiender af te spelen. Maak met één tik een album van de geopende map.

**△ Back-ups en synchronisatie op iPhone** iOS bepaalt wanneer back-ups op de achtergrond worden gemaakt. Bestandssynchronisatie pauzeert op de achtergrond en gaat verder zodra je de app weer opent. Geef op beide platforms lees- en schrijftoegang tot de mappen die je synchroniseert.

**△ Windows-bestandsdeling** Als Windows poort 445 gebruikt om bestanden te delen, is SMB van FlashNAS niet beschikbaar. WebDAV blijft werken.

<a name="remote"></a>

### △ Toegang op afstand · Officiële app

De app probeert eerst je lokale netwerk en daarna Tailcat als je dat hebt ingeschakeld. Tailcat geeft voorrang aan een directe P2P-verbinding en kan versleuteld verkeer doorsturen via een openbare DERP-server. Zo nodig schakelt de app automatisch over op andere ingestelde routes. Houd de NAS online. Zodra een beheerder P2P inschakelt, meld je je één keer aan via je wifi thuis of importeer je een volledige verbindingscode van een vertrouwde bron. Voor direct IPv6 moeten de netwerken elkaar kunnen bereiken.

**Andere verbindingen** Kies uit ZeroNews, ngrok en Cloudflare Tunnel. Bij het gratis abonnement van ngrok krijg je 1 GB uitgaand verkeer per maand. Voor Cloudflare Tunnel heb je een domein nodig dat je in Cloudflare beheert. Gebruik je eigen account of token. De tarieven en voorwaarden van de aanbieder gelden.

[Tailcat](https://github.com/tailscale/tailcat) · [ZeroNews](https://docs.zeronews.cc/faq/subscription/plan) · [ngrok](https://ngrok.com/docs/pricing-limits/free-plan-limits/) · [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/get-started/)

### Meerdere apparaten en offline bladeren

Verbind meerdere NAS-apparaten en wissel op elk apparaat van account. Offline zie je de voorbeelden die je telefoon voor het huidige account heeft bewaard. Download originelen vooraf.

**Documenten doorzoeken** Doorzoek DOCX-, XLSX-, PPTX- en TXT-bestanden en onversleutelde pdf’s met selecteerbare tekst.

**Delen en synchroniseren** Geef gezinsleden via hun NAS-account toegang tot gedeelde mappen. FlashNAS maakt geen openbare links en houdt geen versiegeschiedenis bij. Je kunt synchroniseren tussen telefoon en NAS. Directe synchronisatie tussen twee NAS-apparaten is nog niet beschikbaar.

**Kies een map op je telefoon en een op de NAS. Wijzigingen en verwijderingen worden in beide richtingen gesynchroniseerd.**

<details>
<summary><strong>Opslaglocatie · Voorwaarde voor back-up</strong></summary>

- **En de volgende foto?** Zet ‘Automatische back-up’ aan. Nieuwe foto’s worden verzonden als je telefoon de app laat werken en aan je wifi- of oplaadvoorwaarden is voldaan. Een computer die uitstaat of slaapt, ontvangt niets.
- Bekijk het aantal voltooide en totale taken op de pagina, of klik rechtsboven op "Back-upgeschiedenis" om specifieke taken te bekijken. Om te pauzeren, klik op "Pauzeren", klik daarna op "Hervatten".

<p align="center"><a href="https://flashnas.tech/media/product/ios-backup.webp"><img src="https://flashnas.tech/media/product/ios-backup.webp" alt="Doelmap · Engelse interface" width="44%"></a> &nbsp; <a href="https://flashnas.tech/media/product/android-backup.webp"><img src="https://flashnas.tech/media/product/android-backup.webp" alt="Albums en wifi · Chinese interface" width="44%"></a></p>

Doelmap · Engelse interface · Albums en wifi · Chinese interface

</details>

<details>
<summary><strong>Bestanden delen en overzetten</strong></summary>

- Open de doelmap, selecteer het bestand via ‘Bestanden → Toevoegen → Bestand uploaden’, controleer het overdrachtsoverzicht en open het bestand op de nieuwe plek.
- Downloaden naar mobiel: Houd een bestand in de bestandslijst ingedrukt om de selectiemodus te activeren, vink de gewenste bestanden aan en klik op "Downloaden". Na voltooiing van de download op Android vind je deze in de map "Downloads" van de bestandsbeheer-app van het mobiele apparaat; als je wordt gevraagd een opslaglocatie te kiezen, volg dan de instructies.
- Klik op het overdrachtsicoon bovenaan de bestandspagina, of open "Ik → Taakgeschiedenis" om de voortgang en resultaten van elk bestand te bekijken. Gepauzeerde taken kunnen worden hervat en mislukte taken kunnen opnieuw worden geprobeerd.

</details>

<details>
<summary><strong>Bestanden delen via SMB · WebDAV</strong></summary>

1. Controleer bij netwerkdeling of SMB actief is. Noteer het adres van de host en de naam van de gedeelde map.
2. Druk op de Mac in Finder op ⌘K en vul het SMB-adres in. Typ in Windows het pad in de adresbalk van Verkenner.
3. Meld je aan met je eigen NAS-account. Iedereen krijgt toegang volgens de eigen rechten.

Open 'Meer → Netwerkdeling' in de mobiele app, zoek WebDAV en kopieer het volledige adres. Zorg er eerst voor dat de telefoon, de computer die toegang heeft tot de bestanden en de NAS zijn aangesloten op hetzelfde thuisnetwerk.

</details>

<details>
<summary><strong>Downloads op afstand</strong></summary>

- Voeg op je telefoon een link toe bij downloads op afstand.
- Kies de doelmap en verstuur de opdracht. Zodra de NAS die accepteert, kun je de app sluiten. Laat de host online.
- Volg de voortgang, pauzeer of hervat het downloaden en open het bestand na afloop in de doelmap.

<p align="center"><a href="https://flashnas.tech/media/product/download-ui.webp"><img src="https://flashnas.tech/media/product/download-ui.webp" alt="Downloads op afstand" width="60%"></a></p>

</details>

### Camera’s

Bekijk livebeelden en opnames met geluid als de camera een geschikt audiospoor levert. Neem doorlopend of volgens een weekschema op in een NAS-map naar keuze. Stel per camera de bewaartermijn en opslaglimiet in. Ook de bitsnelheid en de vrije ruimte spelen mee. De app biedt geen terugspreekfunctie, PTZ-bediening of bewegingsmeldingen.

[Handleiding voor het aansluiten van camera’s](https://flashnas.tech/nl/camera-compatibility/)

<details>
<summary><strong>Camera’s</strong></summary>

- Kies camera, datum en tijd op je telefoon. Vrije ruimte en bitsnelheid bepalen mede de bewaartijd.
- Bewaar opnamen van de voordeur in een apart album en verberg ze in het overzicht van alle foto’s.

<p align="center"><a href="https://flashnas.tech/media/product/nvr-ui.webp"><img src="https://flashnas.tech/media/product/nvr-ui.webp" alt="Camera’s" width="60%"></a></p>

</details>

<details>
<summary><strong>Verbinding en accounts</strong></summary>

- Kopieer de verbindingskoppeling op de computer of vraag deze aan iemand die u vertrouwt. Kies 'Plakken' op het verbindingscherm van de telefoon en controleer het getoonde apparaat.
- Meld u aan met uw account voor die NAS. Als de apparaatidentiteit niet overeenkomt, stop dan en controleer dit bij de eigenaar. Voer uw wachtwoord niet in op een onbekend apparaat.

</details>

<a name="privacy"></a>

## Beveiliging en privacy

Je NAS-account volstaat. Je hebt geen FlashNAS-cloudaccount nodig. De ondersteuning ontvangt alleen diagnoselogboeken als je ze zelf verstuurt.

- Na het instellen kun je ook zonder internet of bij een storing van de FlashNAS-site bestanden openen en back-ups maken. Je apparaten moeten elkaar op het thuisnetwerk kunnen bereiken.
- Open het origineel op de computer voordat je opruimt. De back-up laat je foto’s op de telefoon staan. Bewaar belangrijke bestanden ook apart.

[Privacy](https://flashnas.tech/nl/privacy/) · [Voorwaarden](https://flashnas.tech/nl/terms/)

<a name="install"></a>

## Installatie en updates

Het installatiebestand voor Windows x64, een Mac met Apple silicon of ondersteunde apparaten met Debian 13 ARM64 is ongeveer 16–32 MB groot. De app is ongeveer 30 MB. Vereiste onderdelen worden bij de installatie gedownload, extra onderdelen wanneer je ze nodig hebt. Houd de computer aan en uit de slaapstand, met genoeg ruimte voor back-ups en opnames.

### Updates controleren

Android-updates vereisen een compatibele ondertekening. Test je eigen build op een toestel zonder FlashNAS om je gegevens te beschermen.

- **NAS-server** Open "Meer → Software-updates" op de computer en wacht tot de controle is voltooid. De pagina toont de geïnstalleerde versie en de beschikbare updateversie. Als er een update nodig is, wacht dan eerst tot alle upload- of back-uptaken op de telefoon zijn voltooid, klik vervolgens op "Bijwerken en opnieuw starten". De pagina toont de voortgang van het downloaden en installeren.
- **Android APK** Open op uw telefoon 'Ik → Instellingen → Over' en klik op 'Controleren op updates'. Na het vinden van een nieuwe versie bekijkt u de versie en de update-opmerkingen, en klikt u op 'Update downloaden'. Wacht tot de download is voltooid.
- Stop de installatie als de controle mislukt. Werk een versie uit de store of TestFlight bij via hetzelfde kanaal.

<a name="cost"></a>

### NAS-server · 30 dagen gratis proberen · Eenmalige aankoop

De proefperiode begint zodra de beheerder de installatie afrondt. Je hoeft niets vooruit te betalen en er wordt niets automatisch afgeschreven. Ook zonder licentie kun je daarna bestanden waarvoor je toegang hebt bekijken, downloaden en exporteren. Uploads, wijzigingen en nieuwe back-ups zijn beperkt.

Elke licentie geldt voor één NAS tegelijk. Je kunt de gekochte versie blijven gebruiken zolang je wilt. Je NAS controleert het certificaat offline. Als je het kwijtraakt, kun je het via e-mail terugkrijgen.

[Prijzen en proefperiode](https://flashnas.tech/nl/pricing/) · [Voorwaarden](https://flashnas.tech/nl/terms/)

<a name="why"></a>

## Waarom we FlashNAS maakten

We maakten FlashNAS om de computer en schijven die we thuis al hadden te benutten.

Op onze schijven was nog ruimte voor documenten, foto’s en opnamen.

Installeer de app en kies een map. Blijf je computer gebruiken zonder de schijf te formatteren, van besturingssysteem te wisselen of containers in te stellen.

<p align="center"><a href="https://flashnas.tech/media/crew/first-light.mp4?v=502865fbe41d"><img src="https://flashnas.tech/media/crew/first-light.webp" alt="Film bekijken" width="52%"></a><br>
<a href="https://flashnas.tech/media/crew/first-light.mp4?v=502865fbe41d">Film bekijken</a> &nbsp;·&nbsp; <a href="https://flashnas.tech/nl/#walkthrough">Handleidingen met afbeeldingen · 6</a></p>

<a name="compare"></a>

## Waar bewaar je de bestanden van je gezin?

|  | Aparte NAS | Cloudopslag | FlashNAS |
| --- | --- | --- | --- |
| Hardware | Aparte behuizing en schijven | Opslag van de aanbieder | Je eigen computer en schijf |
| Installatie | Apparaat instellen | Aanmelden bij de dienst | App installeren en map kiezen |
| Bestandslocatie | Schijven in de NAS | Servers van de aanbieder | Map op je schijf |
| Terugkerende kosten | Stroom, schijven en extra diensten | Afhankelijk van het abonnement | Stroom en schijven, geen FlashNAS-abonnement |

FlashNAS is bedoeld voor dagelijkse opslag. Gebruik voor het beheer van virtuele machines, containers en RAID je vertrouwde hulpmiddelen.

<a name="community"></a>

## Community en feedback

Open op uw telefoon ‘Ik → Contact opnemen’. Beschrijf wanneer het probleem optrad, wat u deed en welke melding u zag. Vermeld bijvoorbeeld bij welke foto de back-up stopte.

Publiceer geen verbindingscodes, onbewerkte logboeken of privéfoto’s. Meld beveiligingsproblemen vertrouwelijk via de website.

[Beveiligingsprobleem melden](https://github.com/flashnas-tech/flashnas-mobile/blob/main/SECURITY.md)

<p><a href="https://flashnas.tech/nl/support/">Ondersteuning</a> &nbsp;·&nbsp; <a href="https://www.reddit.com/user/FlashNAS/">Reddit</a> &nbsp;·&nbsp; <a href="https://www.youtube.com/@FlashNAS">YouTube</a> &nbsp;·&nbsp; <a href="https://x.com/FlashNASTech">X</a></p>

<a name="partners"></a>

### Samenwerking en software van derden

Media (FFmpeg) · Synchronisatie (Syncthing) · Downloads (Gopeed) · Camera’s (go2rtc)

[Ondersteuning](https://flashnas.tech/nl/support/) · [Open source](https://flashnas.tech/nl/licenses/) · [Onderdelen van derden](https://github.com/flashnas-tech/flashnas-mobile/blob/main/THIRD-PARTY.md)

<a name="development"></a>

## FlashNAS bouwen vanuit de broncode

[FlashNAS Mobile · Android / iOS](https://github.com/flashnas-tech/flashnas-mobile/blob/main/client/README.md)

<a name="map"></a>

## Wegwijs in de repository

[GitHub Releases](https://github.com/flashnas-tech/flashnas-releases/releases) · [FlashNAS Mobile](https://github.com/flashnas-tech/flashnas-mobile/blob/main/README.md)

<a name="license"></a>

## FlashNAS Mobile · License · Licentie

**FlashNAS-code** [GNU Affero General Public License v3.0 (AGPL-3.0-only)](https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE)

Je mag de eigen code van FlashNAS Mobile gebruiken, aanpassen en verspreiden, ook voor commerciële doeleinden. Lever de bijbehorende broncode bij verspreiding volgens de licentie. Ondersteunt je gewijzigde versie interactie via een netwerk, bied dan iedereen die er op afstand mee werkt duidelijk zichtbaar gratis toegang tot de bijbehorende broncode.

**[Commerciële licentie](https://github.com/flashnas-tech/flashnas-mobile/blob/main/COMMERCIAL.md)** De AGPL staat commercieel gebruik toe. Neem contact op als je andere voorwaarden nodig hebt voor integratie in gesloten software, voorinstallatie of OEM-distributie.

**[Merkbeleid](https://github.com/flashnas-tech/flashnas-mobile/blob/main/TRADEMARK.md)** Voor de naam en het logo van FlashNAS geldt het merkbeleid. Voor onderdelen van derden gelden eigen licenties.

[Broncodelicentie](https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE) · [Onderdelen van derden](https://github.com/flashnas-tech/flashnas-mobile/blob/main/THIRD-PARTY.md) · [Bijdragen](https://github.com/flashnas-tech/flashnas-mobile/blob/main/CONTRIBUTING.md) · [Bijdragersovereenkomst](https://github.com/flashnas-tech/flashnas-mobile/blob/main/CLA.md) · [Beveiligingsprobleem melden](https://github.com/flashnas-tech/flashnas-mobile/blob/main/SECURITY.md)
