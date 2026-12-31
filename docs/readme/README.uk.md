# FlashNAS Releases

FlashNAS перетворює домашній комп’ютер на мережеве сховище NAS. З iPhone чи смартфона з Android можна керувати файлами, переглядати альбоми, слухати музику й дивитися відео, створювати резервні копії фото й відео та керувати спільними мережевими ресурсами, синхронізацією й камерами. Файли зберігаються у вибраній вами папці на комп’ютері.

**[Останній випуск](https://github.com/flashnas-tech/flashnas-releases/releases/latest)** · [Офіційний сайт](https://flashnas.tech/uk/) · [Відеоуроки](https://flashnas.tech/uk/tutorials/)

<p align="center"><a href="https://flashnas.tech/uk/#overview"><img src="https://flashnas.tech/media/overview-brand.webp" width="400" alt="FlashNAS — Small on purpose. Fast by design."></a></p>

<p align="center"><a href="../../README.md">English</a> · <a href="README.zh-Hans.md">简体中文</a> · <a href="README.zh-Hant.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.es.md">Español</a> · <a href="README.it.md">Italiano</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.sv.md">Svenska</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <strong>Українська</strong></p>

## Завантаження й установлення · v5.0.7

| Пристрій | Інсталятор | Додатково | Загалом | Після розпакування |
| --- | ---: | ---: | ---: | ---: |
| macOS 11+<br>Лише для Mac із чипом Apple. Версії для Mac із процесором Intel немає. | [DMG · 32.38 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-macos-arm64.dmg) | 48.35 MB | **80.73 MB** | 209.84 MB |
| Windows x64 · Рекомендовано Windows 11<br>Сумісність із Windows 10 не підтверджено | [EXE · 21.61 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-windows-x64.exe) | 105.27 MB | **126.88 MB** | 371.19 MB |
| Debian 13 (Trixie) ARM64 | [Debian 13 (Trixie) ARM64 сценарій встановлення · 42 KB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/install-5.0.7-16.sh) **(рекомендовано)**<br>[.run · 31.07 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-debian13-arm64.run) | 22.89 MB + APT | **54.01 MB** + APT | 137.83 MB + APT |
| Android 8.0+ · ARM64 | [APK · 29.50 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/flashnas-5.0.7-android-arm64.apk) | — | **29.50 MB** | 71.28 MB |
| iPhone | **Триває підготовка до публікації в App Store.** | — | — | — |

Розмір після розпакування враховує лише файли програми. Фактичний обсяг на диску може відрізнятися.

[SHA-256 · Windows / macOS / Debian / Android](../../versions/5.0.7/SHA256SUMS-all.txt)

- **macOS** — Відкрийте образ диска й перетягніть FlashNAS до папки «Програми». Програму підписано й перевірено Apple.
- **Windows** — Перед запуском непідписаного інсталятора перевірте SHA-256.
- **Android** — Відкрийте APK й натисніть «Установити».

Після запуску сервера підключіть телефон до тієї самої домашньої мережі й відскануйте в застосунку QR-код підключення, а не завантаження. Створіть перший обліковий запис адміністратора. Перевірте оновлення в розділі оновлень ПЗ сервера або в застосунку Android.

### Edge заблокував завантаження або Windows показала попередження?

![Edge заблокував завантаження або Windows показала попередження?](../windows-install-5.0.7.png)

1. Цей інсталятор не має цифрового підпису. В Edge натисніть Ctrl+J і прочитайте попередження для цього файлу. Лише якщо файл походить із цього випуску й попередження стосується тільки того, що його рідко завантажують, виберіть «Додаткові параметри» → «Зберегти» → «Показати більше» → «Усе одно зберегти». Залиште SmartScreen увімкненим.
2. Відкрийте PowerShell у папці завантаження й запустіть цю перевірку. Зупиніться, якщо результат відрізняється від `True`, виявлено загрозу або адміністратор блокує файл.

```powershell
(Get-FileHash -Algorithm SHA256 -LiteralPath '.\FlashNAS-5.0.7-windows-x64.exe').Hash -eq '9815e4448f71eeac5a2b77cea781eafa609ab46ddaf5078d714c8816ab784e41'
```

Якщо після перевірки файлу з’явиться лише попередження про невідомого видавця, виберіть «Докладніше» → «Усе одно виконати», якщо цей пункт доступний.

[Завантажити інсталятор для Windows ще раз](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-windows-x64.exe)

### У Windows немає зображення з камери?

Почніть відтворення. У диспетчері завдань на вкладці «Докладно» клацніть правою кнопкою миші `go2rtc.exe` і виберіть «Відкрити розташування файлу». У програмі «Безпека у Windows» відкрийте «Брандмауер і захист мережі» → «Дозволити програмі працювати через брандмауер» → «Змінити параметри». Виберіть саме цей файл. Якщо його немає у списку, натисніть «Дозволити іншу програму». У довіреній домашній мережі дозвольте доступ лише для приватних мереж. Спробуйте ще раз у тій самій мережі Wi-Fi.

### Debian 13 (Trixie) · ARM64

**Перед встановленням** — Завантажте систему із systemd. Якщо бракує базових утиліт, виконайте команди від root (`su -`) або додайте `sudo` перед кожною. Якщо все вже встановлено, пропустіть цей крок.

```sh
apt-get update
apt-get install --no-upgrade --no-remove bash sudo python3 systemd iproute2 nftables util-linux passwd libc-bin coreutils openssl ca-certificates apt dpkg
```

**Автоматичне встановлення або відновлення за потреби (APT)** · `ffmpeg` (FFmpeg + FFprobe) · `imagemagick` · `imagemagick-7.q16` · `libimage-exiftool-perl`

Якщо APT завершується з помилкою, перегляньте вказаний журнал, усуньте проблему з пакунками та повторіть команду сценарію. `/var/log/flashnas-apt-*.log`

**Онлайн · лише скрипт · рекомендовано**

```sh
sudo bash ./install-5.0.7-16.sh
```

**Локально · обидва файли в одній папці**

```sh
sudo bash ./install-5.0.7-16.sh --local ./FlashNAS-5.0.7-debian13-arm64.run
```

Скрипт за потреби завантажує інсталятор і перевіряє його. В обох випадках сценарій встановлює через APT відсутні медіаінструменти, зокрема FFmpeg. Якщо запустити лише `.run`, встановлення зупиниться за відсутності потрібного інструмента. Після нового встановлення сервер працює від імені root.

### Медіаінструменти й ліцензії сторонніх компонентів

| Компонент | macOS | Windows | Debian |
| --- | ---: | ---: | ---: |
| Обробка відео · FFmpeg + FFprobe | 20.29 MB | 62.41 MB | APT |
| Метадані фото · ExifTool | 8.98 MB | 10.90 MB | APT |
| Перетворення зображень | sips | ImageMagick · 12.29 MB | APT |
| Ліцензії сторонніх компонентів | 0.09 MB | 0.64 MB | 35 KB · .run |

Mac і Windows завантажують повідомлення під час установлення. У Debian вони входять до інсталятора. FlashNAS за потреби оновлює їх на всіх трьох системах.

### Завантаження на вимогу

| Функція | Компонент | macOS | Windows | Debian |
| --- | --- | ---: | ---: | ---: |
| Синхронізація файлів | Syncthing | 13.33 MB | 14.24 MB | 12.84 MB |
| Відео з камер наживо та запис | go2rtc + FlashNAS Camera Management | 7.11 MB | 7.73 MB | 13.80 MB |
| Виконання віддалених завантажень | Gopeed + Remote Downloader | 39.81 MB | 40.39 MB | 38.80 MB |
| Віддалений доступ / пряме з’єднання P2P | Tailcat | 7.06 MB | 7.67 MB | 7.08 MB |
| Віддалений доступ | [ZeroNews](https://zeronews.cc/download) | 7.20 MB | 7.85 MB | 19.15 MB |
| Віддалений доступ | [ngrok](https://ngrok.com/download) | 11.39 MB | 12.34 MB | 11.09 MB |
| Віддалений доступ | [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/get-started/) (cloudflared) | 19.89 MB | 55.47 MB | 37.82 MB |

Для періодичного доступу в материковому Китаї рекомендуємо ZeroNews, в інших регіонах — ngrok. Для великих файлів спочатку спробуйте пряме з’єднання Tailcat.

Налаштуйте Cloudflare Tunnel і домен самостійно та додайте HTTPS-адресу як власну адресу в застосунку. У застосунку немає налаштувань Cloudflare.

Спільні компоненти завантажуються один раз.

## Можливості

✓ Підтримується · △ За певних умов

| Можливості сервера NAS | Windows | macOS | Linux |
| --- | :---: | :---: | :---: |
| Сервер NAS | ✓ | ✓ | ✓ |
| Приймання резервних копій фото й відео | ✓ | ✓ | ✓ |
| Зберігання альбомів і файлів | ✓ | ✓ | ✓ |
| Повнотекстове індексування | ✓ | ✓ | ✓ |
| Синхронізація файлів | ✓ | ✓ | ✓ |
| Кілька користувачів і сімейний доступ | ✓ | ✓ | ✓ |
| SMB / WebDAV | △ | ✓ | ✓ |
| Виконання віддалених завантажень | ✓ | ✓ | ✓ |
| Відео з камер наживо та запис | ✓ | ✓ | ✓ |
| Віддалений доступ / пряме з’єднання P2P | △ | △ | △ |

| Можливості застосунку | Android | iOS |
| --- | :---: | :---: |
| Автоматичне резервне копіювання фото й відео | ✓ | △ |
| Керування альбомами | ✓ | ✓ |
| Швидкість відтворення й сумісність відео | ✓ | ✓ |
| Керування файлами | ✓ | ✓ |
| Повнотекстовий пошук | ✓ | ✓ |
| Перегляд без мережі | ✓ | ✓ |
| Синхронізація файлів | ✓ | △ |
| Кілька користувачів і сімейний доступ | ✓ | ✓ |
| Перемикання між NAS та обліковими записами | ✓ | ✓ |
| Запуск завантажень на NAS | ✓ | ✓ |
| Перегляд відео наживо та записів | ✓ | ✓ |
| Віддалений доступ / пряме з’єднання P2P | △ | △ |

**Фото й відео, які можна одразу переглянути** Переглядайте Motion Photos з Android на iPhone, а Live Photos з iPhone на Android. Вибирайте швидкість відтворення. FlashNAS адаптує відео до пристрою для плавнішого перегляду. Одним дотиком перетворіть відкриту папку на альбом.

**△ Резервні копії та синхронізація на iPhone** iOS визначає час фонового резервного копіювання. У фоновому режимі синхронізація файлів призупиняється й відновлюється, коли ви знову відкриваєте застосунок. На обох платформах дозвольте читання й запис у вибраних папках.

**△ Спільний доступ до файлів Windows** Якщо служба спільного доступу Windows використовує порт 445, SMB у FlashNAS недоступний. WebDAV і далі працює.

**△ P2P** Застосунок спершу пробує локальну мережу, далі Tailcat, якщо його ввімкнено. Tailcat надає перевагу прямому з’єднанню P2P та може передавати зашифровані дані через загальнодоступний сервер DERP. За потреби застосунок автоматично перемикається на інші налаштовані маршрути. NAS має бути в мережі. Коли адміністратор увімкне P2P, один раз увійдіть через домашній Wi-Fi або імпортуйте повний код підключення з надійного джерела. Для прямого з’єднання IPv6 обидві мережі мають бути доступні одна одній.

<details>
<summary>Компонент · Джерело · Ліцензія</summary>

| Компонент | Джерело | Ліцензія |
| --- | --- | --- |
| FFmpeg + FFprobe · macOS | [FFmpeg 6.0 + x264](../../components/ffmpeg/6.0-macos-arm64/) | GPL-3.0-or-later |
| FFmpeg + FFprobe · Windows | [Gyan 7.1 Essentials](../../components/ffmpeg/7.1-windows-x64/) | GPLv3 |
| ExifTool 13.45 | [ExifTool](https://exiftool.org/) | Artistic / GPL |
| ImageMagick · Windows | [ImageMagick 7.1.2-18 Q16-HDRI x64](https://github.com/ImageMagick/ImageMagick/releases/tag/7.1.2-18) | ImageMagick License |
| `vcomp140.dll` · Windows | [Microsoft C/C++ OpenMP 14.50.35719.0](../../components/README.md#windows-image-processing) | Microsoft |
| Syncthing 2.1.7 | [Syncthing](../../components/syncthing/2.1.7/) | MPL-2.0 |
| Gopeed 1.9.3 | [GopeedLab](../../components/gopeed/1.9.3/) | GPLv3 |
| go2rtc 1.9.14.5 | [AlexxIT 1.9.14 + FlashNAS · 6 виправлень](../../components/go2rtc/1.9.14.5/) | MIT |
| Tailcat | [Tailscale 0.8.0](https://github.com/tailscale/tailcat/releases/tag/v0.8.0) | BSD-3-Clause |
| ZeroNews 4.1.6 | [Офіційне завантаження · zeronews.cc](https://zeronews.cc/download) | [Комерційне ПЗ · ZeroNews](https://docs.zeronews.cc/faq/subscription/plan) |
| ngrok 3.39.13 | [Офіційне завантаження · bin.ngrok.com](https://ngrok.com/download) | [Комерційне ПЗ · ngrok](https://ngrok.com/tos) |
| cloudflared 2026.11.2 | [Cloudflare · GitHub](https://github.com/cloudflare/cloudflared/releases/tag/2026.11.2) | [Apache-2.0](https://github.com/cloudflare/cloudflared/blob/2026.11.2/LICENSE) |

У Windows FlashNAS використовує оригінальні збірки FFmpeg і FFprobe від Gyan. Файл `vcomp140.dll`, доданий для ImageMagick, побайтово збігається з файлом із пакета середовища виконання Microsoft для x64.

</details>

<a name="development"></a>
<a name="license"></a>

## Вихідний код і ліцензія мобільного застосунку

Вихідний код мобільного застосунку поширюється за ліцензією [AGPL-3.0-only](https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE). Для програмного забезпечення хоста діє окрема ліцензія.

[Стороннє програмне забезпечення та ліцензії](../../THIRD-PARTY.md) · [Android 5.0.7 · ZIP](../../versions/5.0.7/flashnas-mobile-5.0.7-source.zip) · [Debian ARM64 (EN)](../../docs/debian-arm64.md)

[FlashNAS Mobile](https://github.com/flashnas-tech/flashnas-mobile) · [support@flashnas.tech](mailto:support@flashnas.tech)
