# FlashNAS Releases

FlashNAS превращает домашний компьютер в сетевое хранилище NAS. На iPhone или смартфоне с Android можно управлять файлами, просматривать альбомы, слушать музыку и смотреть видео, создавать резервные копии фото и видео и управлять общими сетевыми ресурсами, синхронизацией и камерами. Файлы сохраняются в выбранной вами папке на компьютере.

**[Последний выпуск](https://github.com/flashnas-tech/flashnas-releases/releases/latest)** · [Официальный сайт](https://flashnas.tech/ru/) · [Видеоуроки](https://flashnas.tech/ru/tutorials/)

<p align="center"><a href="https://flashnas.tech/ru/#overview"><img src="https://flashnas.tech/media/overview-brand.webp" width="400" alt="FlashNAS — Small on purpose. Fast by design."></a></p>

<p align="center"><a href="../../README.md">English</a> · <a href="README.zh-Hans.md">简体中文</a> · <a href="README.zh-Hant.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.es.md">Español</a> · <a href="README.it.md">Italiano</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.sv.md">Svenska</a> · <strong>Русский</strong> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

## Загрузка и установка · v5.0.7

| Устройство | Установщик | Дополнительно | Всего | После распаковки |
| --- | ---: | ---: | ---: | ---: |
| macOS 11+<br>Только для Mac с чипом Apple. Версии для Mac с процессором Intel нет. | [DMG · 32.38 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-macos-arm64.dmg) | 48.35 MB | **80.73 MB** | 209.84 MB |
| Windows x64 · Рекомендуется Windows 11<br>Совместимость с Windows 10 не подтверждена | [EXE · 21.61 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-windows-x64.exe) | 105.27 MB | **126.88 MB** | 371.19 MB |
| Debian 13 (Trixie) ARM64 | [Debian 13 (Trixie) ARM64 скрипт установки · 42 KB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/install-5.0.7-16.sh) **(рекомендуется)**<br>[.run · 31.07 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-debian13-arm64.run) | 22.89 MB + APT | **54.01 MB** + APT | 137.83 MB + APT |
| Android 8.0+ · ARM64 | [APK · 29.50 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/flashnas-5.0.7-android-arm64.apk) | — | **29.50 MB** | 71.28 MB |
| iPhone | **Идёт подготовка к публикации в App Store.** | — | — | — |

Размер после распаковки учитывает только файлы программы. Реальный объём на диске может отличаться.

[SHA-256 · Windows / macOS / Debian / Android](../../versions/5.0.7/SHA256SUMS-all.txt)

- **macOS** — Откройте образ диска и перетащите FlashNAS в «Программы». Приложение подписано и прошло проверку Apple.
- **Windows** — Перед запуском неподписанного установщика проверьте SHA-256.
- **Android** — Откройте APK и нажмите «Установить».

После запуска сервера подключите телефон к той же домашней сети и отсканируйте в приложении QR-код подключения, а не загрузки. Создайте первую учётную запись администратора. Проверьте обновления в разделе обновлений ПО сервера или в приложении Android.

### Edge заблокировал скачивание или Windows показала предупреждение?

![Edge заблокировал скачивание или Windows показала предупреждение?](../windows-install-5.0.7.png)

1. У этого установщика нет цифровой подписи. В Edge нажмите Ctrl+J и прочтите предупреждение для этого файла. Только если файл скачан из этого выпуска и предупреждение касается лишь того, что его редко скачивают, выберите «Другие параметры» → «Сохранить» → «Показать больше» → «Всё равно сохранить». Оставьте SmartScreen включённым.
2. Откройте PowerShell в папке загрузки и выполните эту проверку. Остановитесь, если результат отличается от `True`, обнаружена угроза или администратор блокирует файл.

```powershell
(Get-FileHash -Algorithm SHA256 -LiteralPath '.\FlashNAS-5.0.7-windows-x64.exe').Hash -eq '9815e4448f71eeac5a2b77cea781eafa609ab46ddaf5078d714c8816ab784e41'
```

Если после проверки файла появляется только предупреждение о неизвестном издателе, выберите «Подробнее» → «Выполнить в любом случае», если этот пункт доступен.

[Скачать установщик для Windows ещё раз](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-windows-x64.exe)

### В Windows нет изображения с камеры?

Запустите воспроизведение. В диспетчере задач откройте вкладку «Подробности», нажмите правой кнопкой на `go2rtc.exe` и выберите «Открыть расположение файла». В приложении «Безопасность Windows» откройте «Брандмауэр и защита сети» → «Разрешить работу с приложением через брандмауэр» → «Изменить параметры». Выберите именно этот файл. Если его нет в списке, нажмите «Разрешить другое приложение». В доверенной домашней сети разрешите доступ только для частных сетей. Повторите попытку в той же сети Wi-Fi.

### Debian 13 (Trixie) · ARM64

**Перед установкой** — Загрузите систему с systemd. Если не хватает базовых утилит, выполните команды от root (`su -`) или добавьте `sudo` перед каждой. Если всё установлено, пропустите этот шаг.

```sh
apt-get update
apt-get install --no-upgrade --no-remove bash sudo python3 systemd iproute2 nftables util-linux passwd libc-bin coreutils openssl ca-certificates apt dpkg
```

**Автоматическая установка или восстановление при необходимости (APT)** · `ffmpeg` (FFmpeg + FFprobe) · `imagemagick` · `imagemagick-7.q16` · `libimage-exiftool-perl`

При ошибке APT проверьте указанный журнал, устраните проблему с пакетами и повторите команду скрипта. `/var/log/flashnas-apt-*.log`

**Онлайн · только скрипт · рекомендуется**

```sh
sudo bash ./install-5.0.7-16.sh
```

**Локально · оба файла в одной папке**

```sh
sudo bash ./install-5.0.7-16.sh --local ./FlashNAS-5.0.7-debian13-arm64.run
```

Скрипт при необходимости скачивает установщик и проверяет его. В обоих случаях скрипт устанавливает через APT недостающие медиапрограммы, включая FFmpeg. При прямом запуске `.run` установка остановится, если какой-либо программы не хватает. При новой установке сервер работает от имени root.

### Медиаинструменты и лицензии сторонних компонентов

| Компонент | macOS | Windows | Debian |
| --- | ---: | ---: | ---: |
| Обработка видео · FFmpeg + FFprobe | 20.29 MB | 62.41 MB | APT |
| Метаданные снимков · ExifTool | 8.98 MB | 10.90 MB | APT |
| Преобразование изображений | sips | ImageMagick · 12.29 MB | APT |
| Лицензии сторонних компонентов | 0.09 MB | 0.64 MB | 35 KB · .run |

Mac и Windows загружают уведомления при установке. В Debian они входят в установщик. FlashNAS обновляет их при необходимости на всех трёх системах.

### Загрузка по запросу

| Функция | Компонент | macOS | Windows | Debian |
| --- | --- | ---: | ---: | ---: |
| Синхронизация файлов | Syncthing | 13.33 MB | 14.24 MB | 12.84 MB |
| Прямой эфир и запись с камер | go2rtc + FlashNAS Camera Management | 7.11 MB | 7.73 MB | 13.80 MB |
| Выполнение удалённых загрузок | Gopeed + Remote Downloader | 39.81 MB | 40.39 MB | 38.80 MB |
| Удалённый доступ / прямое P2P-соединение | Tailcat | 7.06 MB | 7.67 MB | 7.08 MB |
| Удалённый доступ | [ZeroNews](https://zeronews.cc/download) | 7.20 MB | 7.85 MB | 19.15 MB |
| Удалённый доступ | [ngrok](https://ngrok.com/download) | 11.39 MB | 12.34 MB | 11.09 MB |
| Удалённый доступ | [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/get-started/) (cloudflared) | 19.89 MB | 55.47 MB | 37.82 MB |

Для редкого доступа в материковом Китае рекомендуем ZeroNews, в других регионах — ngrok. Для больших файлов сначала попробуйте прямое соединение Tailcat.

Настройте Cloudflare Tunnel и домен самостоятельно и добавьте HTTPS-адрес в приложении как пользовательский. В приложении нет настроек Cloudflare.

Общие компоненты загружаются один раз.

## Возможности

✓ Поддерживается · △ Есть условия

| Возможности сервера NAS | Windows | macOS | Linux |
| --- | :---: | :---: | :---: |
| Сервер NAS | ✓ | ✓ | ✓ |
| Приём резервных копий фото и видео | ✓ | ✓ | ✓ |
| Хранение альбомов и файлов | ✓ | ✓ | ✓ |
| Полнотекстовая индексация | ✓ | ✓ | ✓ |
| Синхронизация файлов | ✓ | ✓ | ✓ |
| Несколько пользователей и семейный доступ | ✓ | ✓ | ✓ |
| SMB / WebDAV | △ | ✓ | ✓ |
| Выполнение удалённых загрузок | ✓ | ✓ | ✓ |
| Прямой эфир и запись с камер | ✓ | ✓ | ✓ |
| Удалённый доступ / прямое P2P-соединение | △ | △ | △ |

| Возможности приложения | Android | iOS |
| --- | :---: | :---: |
| Автоматическое резервное копирование фото и видео | ✓ | △ |
| Управление альбомами | ✓ | ✓ |
| Скорость воспроизведения и совместимость видео | ✓ | ✓ |
| Управление файлами | ✓ | ✓ |
| Полнотекстовый поиск | ✓ | ✓ |
| Просмотр без сети | ✓ | ✓ |
| Синхронизация файлов | ✓ | △ |
| Несколько пользователей и семейный доступ | ✓ | ✓ |
| Переключение между NAS и учётными записями | ✓ | ✓ |
| Запуск загрузок на NAS | ✓ | ✓ |
| Просмотр камер в реальном времени и в записи | ✓ | ✓ |
| Удалённый доступ / прямое P2P-соединение | △ | △ |

**Фото и видео, которые легко открыть** Смотрите Motion Photos с Android на iPhone и Live Photos с iPhone на Android. Выбирайте скорость воспроизведения. FlashNAS адаптирует видео к устройству для более плавного просмотра. Одним касанием превратите открытую папку в альбом.

**△ Копирование и синхронизация на iPhone** iOS выбирает время для фонового резервного копирования. Синхронизация файлов приостанавливается в фоне и продолжается при открытии приложения. На обеих платформах разрешите чтение и запись в выбранных папках.

**△ Общий доступ к файлам Windows** Если общий доступ Windows занимает порт 445, служба SMB в FlashNAS недоступна. WebDAV продолжает работать.

**△ P2P** Приложение сначала проверяет локальную сеть, затем Tailcat, если он включён. Tailcat предпочитает прямое P2P-соединение и может передавать зашифрованный трафик через общедоступный сервер DERP. При необходимости приложение автоматически переключается на другие настроенные маршруты. NAS должен быть в сети. Когда администратор включит P2P, войдите один раз через домашний Wi-Fi или импортируйте полный код подключения из надёжного источника. Для прямого доступа по IPv6 обе сети должны быть доступны друг другу.

<details>
<summary>Компонент · Источник · Лицензия</summary>

| Компонент | Источник | Лицензия |
| --- | --- | --- |
| FFmpeg + FFprobe · macOS | [FFmpeg 6.0 + x264](../../components/ffmpeg/6.0-macos-arm64/) | GPL-3.0-or-later |
| FFmpeg + FFprobe · Windows | [Gyan 7.1 Essentials](../../components/ffmpeg/7.1-windows-x64/) | GPLv3 |
| ExifTool 13.45 | [ExifTool](https://exiftool.org/) | Artistic / GPL |
| ImageMagick · Windows | [ImageMagick 7.1.2-18 Q16-HDRI x64](https://github.com/ImageMagick/ImageMagick/releases/tag/7.1.2-18) | ImageMagick License |
| `vcomp140.dll` · Windows | [Microsoft C/C++ OpenMP 14.50.35719.0](../../components/README.md#windows-image-processing) | Microsoft |
| Syncthing 2.1.7 | [Syncthing](../../components/syncthing/2.1.7/) | MPL-2.0 |
| Gopeed 1.9.3 | [GopeedLab](../../components/gopeed/1.9.3/) | GPLv3 |
| go2rtc 1.9.14.5 | [AlexxIT 1.9.14 + FlashNAS · 6 исправлений](../../components/go2rtc/1.9.14.5/) | MIT |
| Tailcat | [Tailscale 0.8.0](https://github.com/tailscale/tailcat/releases/tag/v0.8.0) | BSD-3-Clause |
| ZeroNews 4.1.6 | [Официальная загрузка · zeronews.cc](https://zeronews.cc/download) | [Коммерческое ПО · ZeroNews](https://docs.zeronews.cc/faq/subscription/plan) |
| ngrok 3.39.13 | [Официальная загрузка · bin.ngrok.com](https://ngrok.com/download) | [Коммерческое ПО · ngrok](https://ngrok.com/tos) |
| cloudflared 2026.11.2 | [Cloudflare · GitHub](https://github.com/cloudflare/cloudflared/releases/tag/2026.11.2) | [Apache-2.0](https://github.com/cloudflare/cloudflared/blob/2026.11.2/LICENSE) |

В Windows FlashNAS использует оригинальные сборки FFmpeg и FFprobe от Gyan. Файл `vcomp140.dll`, добавленный для ImageMagick, побайтно совпадает с файлом из пакета среды выполнения Microsoft для x64.

</details>

<a name="development"></a>
<a name="license"></a>

## Исходный код и лицензия мобильного приложения

Исходный код мобильного приложения распространяется по лицензии [AGPL-3.0-only](https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE). Для программного обеспечения хоста действует отдельная лицензия.

[Стороннее ПО и лицензии](../../THIRD-PARTY.md) · [Android 5.0.7 · ZIP](../../versions/5.0.7/flashnas-mobile-5.0.7-source.zip) · [Debian ARM64 (EN)](../../docs/debian-arm64.md)

[FlashNAS Mobile](https://github.com/flashnas-tech/flashnas-mobile) · [support@flashnas.tech](mailto:support@flashnas.tech)
