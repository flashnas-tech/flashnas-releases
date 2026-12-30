<p align="center"><a href="https://flashnas.tech/pl/#overview"><img src="https://flashnas.tech/media/product/banner.png" alt="FlashNAS — Small on purpose. Fast by design." width="100%"></a></p>

<p align="center"><a href="https://flashnas.tech/pl/#overview">▶ Obejrzyj film o FlashNAS (1:30)</a></p>

<h1 align="center">FlashNAS Releases</h1>

FlashNAS to oprogramowanie do domowego serwera NAS. Zainstaluj je na komputerze i wybierz folder na dysku. Cała rodzina może tam zapisywać zdjęcia i filmy z iPhone’a lub telefonu z Androidem przez domowe Wi-Fi. Nie trzeba kupować osobnego urządzenia NAS ani zakładać konta w chmurze.

<p align="center"><strong><a href="https://github.com/flashnas-tech/flashnas-releases/releases">Releases</a></strong> &nbsp;·&nbsp; <a href="https://flashnas.tech/pl/#walkthrough">Instrukcje ilustrowane</a> &nbsp;·&nbsp; <a href="#development">Szybka kompilacja</a> &nbsp;·&nbsp; <a href="https://flashnas.tech/pl/">Witryna</a> &nbsp;·&nbsp; <a href="https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE">Mobile · AGPLv3</a> &nbsp;·&nbsp; <a href="https://github.com/flashnas-tech/flashnas-mobile/blob/main/THIRD-PARTY.md">Komponenty innych firm</a></p>

<p align="center"><a href="../../README.md">English</a> · <a href="README.zh-Hans.md">简体中文</a> · <a href="README.zh-Hant.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.es.md">Español</a> · <a href="README.it.md">Italiano</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.nl.md">Nederlands</a> · <strong>Polski</strong> · <a href="README.sv.md">Svenska</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

> **[Kompilowanie FlashNAS ze źródeł](https://github.com/flashnas-tech/flashnas-mobile/blob/main/client/README.md)**
>
> FlashNAS Mobile · [AGPL-3.0-only](https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE) · [Licencja komercyjna](https://github.com/flashnas-tech/flashnas-mobile/blob/main/COMMERCIAL.md)

<p align="center"><a href="#first-photo">Pierwsze zdjęcie na dysku</a> · <a href="#features">Funkcje</a> · <a href="#install">Instalacja i aktualizacje</a> · <a href="#map">Przewodnik po repozytorium</a> · <a href="#community">Społeczność i opinie</a></p>

<a name="first-photo"></a>

## Gdzie trafia pierwsze zdjęcie?

1. **Zainstaluj na komputerze** W systemie Windows wybierz x64. Na Macu z układem Apple otwórz DMG i przeciągnij aplikację do folderu Aplikacje. Dla nowego systemu wybierz pusty folder systemowy i poczekaj na uruchomienie usługi. Folder zdjęć wybierzesz na telefonie.
2. **Zeskanuj właściwy kod** Aby pobrać aplikację, wybierz na Macu „QR do pobrania” i użyj aparatu telefonu. Po instalacji połącz urządzenia z tą samą siecią. Wybierz na Macu „Kod połączenia”, a w FlashNAS APP „Skanuj kod QR” i zeskanuj kod połączenia. Utwórz pierwsze konto administratora i folder osobisty lub zaloguj się.
3. **Zapisz kopię albumu** W „Ja → Kopia zapasowa albumów” zezwól na dostęp, wybierz albumy oraz cel i dotknij „Utwórz kopię teraz”. Po zakończeniu otwórz oryginał w Finderze lub Eksploratorze plików.

<p align="center"><a href="https://flashnas.tech/media/product/finder.webp"><img src="https://flashnas.tech/media/product/finder.webp" alt="Plik IMG_0428.jpg ze szczegółami w Finderze." width="100%"></a></p>

> **Co się stanie po usunięciu zdjęcia z iPhone’a?**
>
> Gdy kopiowanie się zakończy, usunięcie zdjęcia z albumu iPhone’a nie usuwa kopii z folderu na NAS.

[Zobacz, dokąd trafiają zdjęcia](https://flashnas.tech/pl/#get-photo) · [Konfiguracja NAS](https://flashnas.tech/help/server-desktop/pl/) · [Poradnik mobilny](https://flashnas.tech/help/mobile-client/pl/)

<a name="features"></a>

## Funkcje

**Small on purpose. Fast by design.** Przechowuj pliki na domowym komputerze i zarządzaj nimi w aplikacji mobilnej bez reklam. Trwają prace nad wersją internetową. Pliki pozostają na Twoim dysku. FlashNAS nie utrzymuje chmury ani usługi pośredniczącej w przesyłaniu plików, dlatego nie pobiera abonamentu.

✓ Obsługiwane · △ Pod pewnymi warunkami · [Funkcje i pobieranie](https://flashnas.tech/pl/download/#features)

| Funkcje serwera NAS | Windows | macOS | Linux |
| --- | :---: | :---: | :---: |
| Serwer NAS | ✓ | ✓ | ✓ |
| Odbieranie kopii zdjęć i filmów | ✓ | ✓ | ✓ |
| Przechowywanie albumów i plików | ✓ | ✓ | ✓ |
| Indeksowanie pełnotekstowe | ✓ | ✓ | ✓ |
| Synchronizacja plików | ✓ | ✓ | ✓ |
| Wielu użytkowników i udostępnianie rodzinie | ✓ | ✓ | ✓ |
| SMB / WebDAV | △ | ✓ | ✓ |
| Realizacja zdalnego pobierania | ✓ | ✓ | ✓ |
| Obraz na żywo i nagrywanie z kamer | ✓ | ✓ | ✓ |
| Dostęp zdalny / bezpośrednie P2P | △ | △ | △ |

| Funkcje aplikacji | Android | iOS |
| --- | :---: | :---: |
| Automatyczna kopia zdjęć i filmów | ✓ | △ |
| Zarządzanie albumami | ✓ | ✓ |
| Prędkość odtwarzania i zgodność formatów wideo | ✓ | ✓ |
| Zarządzanie plikami | ✓ | ✓ |
| Wyszukiwanie pełnotekstowe | ✓ | ✓ |
| Przeglądanie offline | ✓ | ✓ |
| Synchronizacja plików | ✓ | △ |
| Wielu użytkowników i udostępnianie rodzinie | ✓ | ✓ |
| Przełączanie między serwerami NAS i kontami | ✓ | ✓ |
| Uruchamianie pobierania na NAS | ✓ | ✓ |
| Podgląd na żywo i odtwarzanie nagrań | ✓ | ✓ |
| Dostęp zdalny / bezpośrednie P2P | △ | △ |

**Zdjęcia i filmy gotowe do odtworzenia** Oglądaj Motion Photos z Androida na iPhonie i Live Photos z iPhone’a na Androidzie. Ustaw prędkość odtwarzania. FlashNAS dostosowuje sposób odtwarzania do urządzenia, aby filmy działały płynniej. Jednym dotknięciem zamień otwarty folder w album.

**△ Kopie i synchronizacja na iPhonie** System iOS decyduje, kiedy tworzyć kopie w tle. Synchronizacja plików zatrzymuje się w tle i jest wznawiana po otwarciu aplikacji. Na obu platformach zezwól na odczyt i zapis w synchronizowanych folderach.

**△ Udostępnianie plików w Windows** Jeśli udostępnianie plików w Windows zajmuje port 445, usługa SMB w FlashNAS jest niedostępna. WebDAV nadal działa.

<a name="remote"></a>

### △ Dostęp zdalny · Oficjalna aplikacja

Aplikacja najpierw próbuje połączenia przez sieć lokalną, a następnie przez Tailcat, jeśli jest włączony. Tailcat preferuje bezpośrednie P2P i może przekazywać zaszyfrowane dane przez publiczny serwer DERP. W razie potrzeby aplikacja automatycznie przełącza się na inne skonfigurowane połączenia. NAS musi być online. Po włączeniu P2P przez administratora zaloguj się raz przez domowe Wi-Fi lub zaimportuj pełny kod połączenia z zaufanego źródła. Bezpośrednie połączenie IPv6 wymaga wzajemnej dostępności obu sieci.

**Inne połączenia** Do wyboru są ZeroNews, ngrok i Cloudflare Tunnel. Bezpłatny plan ngrok obejmuje 1 GB ruchu wychodzącego miesięcznie. Cloudflare Tunnel wymaga domeny zarządzanej przez Ciebie w Cloudflare. Użyj własnego konta lub tokena. Obowiązują ceny i warunki dostawcy.

[Tailcat](https://github.com/tailscale/tailcat) · [ZeroNews](https://docs.zeronews.cc/faq/subscription/plan) · [ngrok](https://ngrok.com/docs/pricing-limits/free-plan-limits/) · [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/get-started/)

### Kilka urządzeń i przeglądanie offline

Połącz kilka serwerów NAS i przełączaj konta na każdym z nich. Offline możesz przeglądać podglądy zapisane w telefonie dla bieżącego konta. Oryginały pobierz wcześniej.

**Szukaj w dokumentach** Przeszukuj pliki DOCX, XLSX, PPTX, TXT oraz niezaszyfrowane dokumenty PDF z tekstem, który można zaznaczyć.

**Udostępnianie i synchronizacja** Udostępnij foldery członkom rodziny przez ich konta NAS. FlashNAS nie tworzy publicznych linków ani nie zapisuje historii wersji. Synchronizacja działa między telefonem a NAS. Bezpośrednia synchronizacja dwóch serwerów NAS jest obecnie niedostępna.

**Wybierz po jednym folderze w telefonie i na serwerze NAS. Zmiany i usunięcia są synchronizowane w obu kierunkach.**

<details>
<summary><strong>Lokalizacja zdjęć · Warunek kopiowania</strong></summary>

- **A następne zdjęcie?** Włącz „Automatyczna kopia zapasowa”. Zdjęcia są przesyłane, gdy telefon zezwala na działanie aplikacji i są spełnione warunki Wi-Fi lub ładowania. Wyłączony albo uśpiony komputer nie odbiera plików.
- Na stronie zobacz liczbę zakończonych i całkowitą liczbę zadań lub kliknij „Historia kopii zapasowych” w prawym górnym rogu, aby zobaczyć konkretne zadania. Aby wstrzymać, kliknij „Wstrzymaj”, a następnie kliknij „Wznów”.

<p align="center"><a href="https://flashnas.tech/media/product/ios-backup.webp"><img src="https://flashnas.tech/media/product/ios-backup.webp" alt="Miejsce docelowe · Interfejs angielski" width="44%"></a> &nbsp; <a href="https://flashnas.tech/media/product/android-backup.webp"><img src="https://flashnas.tech/media/product/android-backup.webp" alt="Albumy i Wi-Fi · Interfejs chiński" width="44%"></a></p>

Miejsce docelowe · Interfejs angielski · Albumy i Wi-Fi · Interfejs chiński

</details>

<details>
<summary><strong>Udostępnianie i przesyłanie plików</strong></summary>

- Otwórz folder docelowy i wybierz plik przez „Pliki → Dodaj → Prześlij plik”. Sprawdź historię transferów i otwórz plik w miejscu docelowym.
- Pobieranie na urządzenie mobilne: Przytrzymaj palec na pliku na liście plików, aby przejść do trybu zaznaczania, zaznacz potrzebne pliki i kliknij „Pobierz”. Po zakończeniu pobierania na Androidzie znajdziesz plik w folderze „Pobrane” w menedżerze plików urządzenia mobilnego; jeśli pojawi się monit o wybór miejsca zapisu, postępuj zgodnie z instrukcjami.
- Kliknij ikonę transferu na górze strony plików lub otwórz „Ja → Historia zadań”, aby zobaczyć postęp i wyniki każdego pliku. Wstrzymane zadania można wznowić, a nieudane ponowić.

</details>

<details>
<summary><strong>Udostępnianie SMB · WebDAV</strong></summary>

1. W ustawieniach udostępniania sprawdź, czy SMB jest aktywny. Zapisz adres hosta i nazwę udziału.
2. Na Macu naciśnij ⌘K w Finderze i wpisz adres SMB. W Windows wpisz ścieżkę na pasku adresu Eksploratora plików.
3. Zaloguj się na swoje konto NAS. Każdy widzi pliki zgodnie z uprawnieniami.

Otwórz „More → Network sharing” w aplikacji mobilnej, znajdź opcję WebDAV i skopiuj pełny adres. Upewnij się najpierw, że telefon, komputer uzyskujący dostęp do plików oraz NAS są połączone z tą samą siecią domową.

</details>

<details>
<summary><strong>Zdalne pobieranie</strong></summary>

- Dodaj link w sekcji zdalnego pobierania na telefonie.
- Wybierz cel i wyślij zadanie. Po przyjęciu go przez NAS możesz zamknąć aplikację. Zostaw komputer online.
- Sprawdź postęp, wstrzymaj lub wznów pobieranie i otwórz gotowy plik w folderze docelowym.

<p align="center"><a href="https://flashnas.tech/media/product/download-ui.webp"><img src="https://flashnas.tech/media/product/download-ui.webp" alt="Zdalne pobieranie" width="60%"></a></p>

</details>

### Kamery

Oglądaj obraz na żywo i nagrania z dźwiękiem, jeśli kamera dostarcza zgodną ścieżkę audio. Nagrywaj stale lub według tygodniowego harmonogramu w wybranym folderze NAS. Ustaw czas przechowywania i limit miejsca dla każdej kamery. Znaczenie mają też przepływność i wolne miejsce. Aplikacja nie obsługuje rozmów dwukierunkowych, sterowania PTZ ani powiadomień o ruchu.

[Poradnik podłączania kamer](https://flashnas.tech/pl/camera-compatibility/)

<details>
<summary><strong>Kamery</strong></summary>

- Na telefonie wybierz kamerę, dzień i godzinę. Wolne miejsce i przepływność wpływają na czas przechowywania.
- Trzymaj nagrania z wejścia w osobnym albumie, poza widokiem wszystkich zdjęć.

<p align="center"><a href="https://flashnas.tech/media/product/nvr-ui.webp"><img src="https://flashnas.tech/media/product/nvr-ui.webp" alt="Kamery" width="60%"></a></p>

</details>

<details>
<summary><strong>Połączenie i konta</strong></summary>

- Skopiuj link połączenia na komputerze lub uzyskaj go od osoby, której ufasz. Na ekranie połączenia telefonu wybierz Wklej i sprawdź wyświetlane urządzenie.
- Zaloguj się na swoje konto dla tego NAS-a. Jeśli tożsamość urządzenia nie pasuje, zatrzymaj się i skontaktuj się z właścicielem. Nie wprowadzaj hasła na nieznanym urządzeniu.

</details>

<a name="privacy"></a>

## Bezpieczeństwo i prywatność

Wystarczy konto na serwerze NAS. Konto w chmurze FlashNAS nie jest potrzebne. Pomoc techniczna otrzyma dzienniki diagnostyczne tylko wtedy, gdy je wyślesz.

- Po konfiguracji możesz tworzyć kopie i otwierać pliki nawet bez internetu lub przy niedostępnej stronie FlashNAS. Urządzenia muszą mieć ze sobą łączność w sieci domowej.
- Przed zwolnieniem miejsca otwórz oryginał na komputerze. Kopiowanie nie usuwa zdjęć z telefonu. Ważne pliki przechowuj również osobno.

[Prywatność](https://flashnas.tech/pl/privacy/) · [Warunki](https://flashnas.tech/pl/terms/)

<a name="install"></a>

## Instalacja i aktualizacje

Instalator serwera ma ok. 16–32 MB. Obsługuje Windows x64, komputery Mac z układem Apple i zgodne urządzenia z systemem Debian 13 ARM64. Aplikacja ma ok. 30 MB. Wymagane składniki pobierają się przy instalacji, a opcjonalne w razie potrzeby. Komputer musi być włączony i nie może przejść w tryb uśpienia. Zostaw miejsce na kopie i nagrania.

### Weryfikacja aktualizacji

Aktualizacje Androida wymagają zgodnego podpisu. Aby chronić istniejące dane, testuj własną kompilację na urządzeniu bez zainstalowanej aplikacji FlashNAS.

- **Serwer NAS** Otwórz „Więcej → Aktualizacje oprogramowania” na komputerze i poczekaj na zakończenie sprawdzania. Na stronie zostanie wyświetlona zainstalowana wersja oraz wersja dostępna do aktualizacji. Jeśli wymagana jest aktualizacja, najpierw poczekaj na zakończenie wszystkich zadań przesyłania lub tworzenia kopii zapasowych na telefonie, a następnie kliknij „Zaktualizuj i uruchom ponownie”. Na stronie zostanie wyświetlony postęp pobierania i instalacji.
- **Android APK** Otwórz na telefonie „Ja → Ustawienia → O aplikacji” i kliknij „Sprawdź aktualizacje”. Po wykryciu nowej wersji wyświetl informacje o wersji i notatki aktualizacyjne, a następnie kliknij „Pobierz aktualizację”. Poczekaj na zakończenie pobierania.
- Jeśli weryfikacja się nie powiedzie, przerwij instalację. Wersje ze sklepu lub TestFlight aktualizuj tym samym kanałem.

<a name="cost"></a>

### Serwer NAS · 30 dni bezpłatnie · Jednorazowy zakup

Okres próbny zaczyna się po zakończeniu konfiguracji przez administratora. Nie ma przedpłat ani automatycznych obciążeń. Po upływie tego czasu bez licencji nadal możesz wyświetlać, pobierać i eksportować dostępne pliki. Przesyłanie, edycja i nowe kopie są ograniczone.

Każda licencja obejmuje jeden serwer NAS w danym momencie. Z kupionej wersji możesz korzystać tak długo, jak chcesz. Twój serwer NAS sprawdza certyfikat offline. Jeśli go zgubisz, możesz go odzyskać pocztą elektroniczną.

[Ceny i okres próbny](https://flashnas.tech/pl/pricing/) · [Warunki](https://flashnas.tech/pl/terms/)

<a name="why"></a>

## Dlaczego powstał FlashNAS

Stworzyliśmy FlashNAS, by wykorzystać komputer i dyski, które już mieliśmy w domu.

Na naszych dyskach było jeszcze miejsce na dokumenty, zdjęcia i nagrania.

Zainstaluj aplikację i wybierz folder. Korzystaj z komputera jak zwykle, bez formatowania dysku, zmiany systemu czy konfigurowania kontenerów.

<p align="center"><a href="https://flashnas.tech/media/crew/first-light.mp4?v=502865fbe41d"><img src="https://flashnas.tech/media/crew/first-light.webp" alt="Obejrzyj film" width="52%"></a><br>
<a href="https://flashnas.tech/media/crew/first-light.mp4?v=502865fbe41d">Obejrzyj film</a> &nbsp;·&nbsp; <a href="https://flashnas.tech/pl/#walkthrough">Instrukcje ilustrowane · 6</a></p>

<a name="compare"></a>

## Gdzie przechowywać rodzinne pliki?

|  | Osobny NAS | Dysk w chmurze | FlashNAS |
| --- | --- | --- | --- |
| Sprzęt | Osobna obudowa i dyski | Przestrzeń dostawcy | Twój komputer i dysk |
| Konfiguracja | Konfiguracja urządzenia | Logowanie do usługi | Instalacja aplikacji i wybór folderu |
| Lokalizacja | Dyski w NAS | Serwery dostawcy | Folder na Twoim dysku |
| Koszty bieżące | Energia, dyski i dodatkowe usługi | Według planu | Energia i dyski, bez abonamentu FlashNAS |

FlashNAS służy do codziennego przechowywania danych. Do zarządzania maszynami wirtualnymi, kontenerami i RAID używaj dotychczasowych narzędzi.

<a name="community"></a>

## Społeczność i opinie

Na telefonie otwórz „Ja → Skontaktuj się z nami”. Podaj godzinę, wykonane czynności i treść komunikatu. Możesz na przykład wskazać zdjęcie, na którym zatrzymała się kopia zapasowa.

Nie publikuj kodów połączenia, surowych dzienników ani prywatnych zdjęć. Problemy z bezpieczeństwem zgłaszaj prywatnie przez stronę.

[Zgłoś problem bezpieczeństwa](https://github.com/flashnas-tech/flashnas-mobile/blob/main/SECURITY.md)

<p><a href="https://flashnas.tech/pl/support/">Pomoc</a> &nbsp;·&nbsp; <a href="https://www.reddit.com/user/FlashNAS/">Reddit</a> &nbsp;·&nbsp; <a href="https://www.youtube.com/@FlashNAS">YouTube</a> &nbsp;·&nbsp; <a href="https://x.com/FlashNASTech">X</a></p>

<a name="partners"></a>

### Współpraca i komponenty zewnętrzne

Multimedia (FFmpeg) · Synchronizacja (Syncthing) · Pobieranie (Gopeed) · Kamery (go2rtc)

[Pomoc](https://flashnas.tech/pl/support/) · [Otwarte oprogramowanie](https://flashnas.tech/pl/licenses/) · [Komponenty innych firm](https://github.com/flashnas-tech/flashnas-mobile/blob/main/THIRD-PARTY.md)

<a name="development"></a>

## Kompilowanie FlashNAS ze źródeł

[FlashNAS Mobile · Android / iOS](https://github.com/flashnas-tech/flashnas-mobile/blob/main/client/README.md)

<a name="map"></a>

## Przewodnik po repozytorium

[GitHub Releases](https://github.com/flashnas-tech/flashnas-releases/releases) · [FlashNAS Mobile](https://github.com/flashnas-tech/flashnas-mobile/blob/main/README.md)

<a name="license"></a>

## FlashNAS Mobile · License · Licencja

**Kod FlashNAS** [GNU Affero General Public License v3.0 (AGPL-3.0-only)](https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE)

Możesz używać, modyfikować i rozpowszechniać własny kod FlashNAS Mobile również w celach komercyjnych. Przy rozpowszechnianiu udostępnij odpowiadający mu kod źródłowy zgodnie z licencją. Jeśli zmodyfikowana wersja obsługuje interakcję przez sieć, wyraźnie zaoferuj wszystkim użytkownikom korzystającym z niej zdalnie bezpłatny dostęp do odpowiedniego kodu źródłowego.

**[Licencja komercyjna](https://github.com/flashnas-tech/flashnas-mobile/blob/main/COMMERCIAL.md)** AGPL pozwala na użytek komercyjny. Skontaktuj się z nami, jeśli potrzebujesz innych warunków dla integracji z zamkniętym oprogramowaniem, preinstalacji lub dystrybucji OEM.

**[Zasady używania marki](https://github.com/flashnas-tech/flashnas-mobile/blob/main/TRADEMARK.md)** Użycie nazwy i logo FlashNAS podlega zasadom marki. Zewnętrzne komponenty zachowują własne licencje.

[Licencja na kod źródłowy](https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE) · [Komponenty innych firm](https://github.com/flashnas-tech/flashnas-mobile/blob/main/THIRD-PARTY.md) · [Jak współtworzyć](https://github.com/flashnas-tech/flashnas-mobile/blob/main/CONTRIBUTING.md) · [Umowa dla współtwórców](https://github.com/flashnas-tech/flashnas-mobile/blob/main/CLA.md) · [Zgłoś problem bezpieczeństwa](https://github.com/flashnas-tech/flashnas-mobile/blob/main/SECURITY.md)
