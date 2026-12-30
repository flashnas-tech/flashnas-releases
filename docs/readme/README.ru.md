# FlashNAS Releases

FlashNAS превращает домашний компьютер в сетевое хранилище NAS. На iPhone или смартфоне с Android можно управлять файлами, просматривать альбомы, слушать музыку и смотреть видео, создавать резервные копии фото и видео и управлять общими сетевыми ресурсами, синхронизацией и камерами. Файлы сохраняются в выбранной вами папке на компьютере.

<a name="install"></a>

**[Скачать](https://flashnas.tech/ru/download/)** · [Официальный сайт](https://flashnas.tech/ru/) · [▶ Посмотреть обзор FlashNAS](https://flashnas.tech/ru/#overview) · [Видеоуроки](https://flashnas.tech/ru/tutorials/)

<p align="center"><a href="https://flashnas.tech/ru/#overview"><img src="https://flashnas.tech/media/overview-brand.webp" width="400" alt="FlashNAS — Small on purpose. Fast by design."></a></p>

<p align="center"><a href="../../README.md">English</a> · <a href="README.zh-Hans.md">简体中文</a> · <a href="README.zh-Hant.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.es.md">Español</a> · <a href="README.it.md">Italiano</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.sv.md">Svenska</a> · <strong>Русский</strong> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

<a name="map"></a>

## Скачивание и проверка

**[GitHub Releases](https://github.com/flashnas-tech/flashnas-releases/releases)** · [`manifests/`](../../manifests/main/) · [`catalog/`](../../catalog/) · [`bootstrap/`](../../bootstrap/main/)

В GitHub Releases выберите файл для своей операционной системы и архитектуры процессора. После скачивания сравните контрольную сумму SHA-256 файла со значением в манифесте того же выпуска. Если значения различаются, не устанавливайте файл.

| Платформа | Установочные файлы · 5.0.7 |
| --- | --- |
| Windows · x64 | [`FlashNAS-5.0.7-windows-x64.exe`](https://download.flashnas.tech/releases/FlashNAS-5.0.7-windows-x64.exe) |
| Debian 13 · ARM64 | [`FlashNAS-5.0.7-debian13-arm64.run`](https://download.flashnas.tech/releases/FlashNAS-5.0.7-debian13-arm64.run) + [`install-5.0.7-16.sh`](https://download.flashnas.tech/releases/install-5.0.7-16.sh) |

В командах ниже замените `FILE` именем скачанного файла.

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
<summary>Архив выпусков · 2026-12-28</summary>

### Архив выпусков · [2026-12-28](https://github.com/flashnas-tech/flashnas-releases/tree/20261228)

- **macOS · Apple silicon · 5.0.0** `FlashNAS-5.0.0-macos-arm64.dmg` · [`macos-arm64.json`](https://github.com/flashnas-tech/flashnas-releases/blob/20261228/manifests/main/macos-arm64.json)<br>
  SHA-256 `3d5de34ebb4dca4818550481635b2b187c67c54d69336ef3a6da273aeeffcbdf`

- **Android · ARM64 · 5.0.1** `flashnas-5.0.1-android-arm64.apk` · [`android-arm64.json`](https://github.com/flashnas-tech/flashnas-releases/blob/20261228/manifests/main/android-arm64.json)<br>
  SHA-256 `e65f2b100ad27393e4404dfafdb73845407a609f1323f7fb53068ce48d59c4ab`

</details>

<a name="development"></a>
<a name="license"></a>

## Исходный код и лицензия мобильного приложения

Исходный код мобильного приложения распространяется по лицензии AGPL-3.0-only. Для программного обеспечения хоста действует отдельная лицензия.

Официальные установочные пакеты мобильных приложений и локальные сборки используют один и тот же полный исходный код клиента. Чтобы собрать определённый выпуск, переключитесь на соответствующий тег и следуйте инструкциям в нём.

**Подпись приложения** Репозиторий не содержит ключей и сертификатов подписи официальных выпусков. Перед установкой подпишите приложение собственным ключом. Чтобы обновить установленное приложение на Android, нужна совместимая подпись. Для установки приложения на физическое устройство iOS также требуется соответствующий профиль подготовки.

[Android 5.0.1 · `android-v5.0.1`](https://github.com/flashnas-tech/flashnas-mobile/tree/android-v5.0.1) · [`android-release/README.md`](https://github.com/flashnas-tech/flashnas-mobile/blob/android-v5.0.1/android-release/README.md) · [AGPL-3.0-only](https://github.com/flashnas-tech/flashnas-mobile/blob/android-v5.0.1/LICENSE) · [`THIRD-PARTY.md`](https://github.com/flashnas-tech/flashnas-mobile/blob/android-v5.0.1/THIRD-PARTY.md)

[FlashNAS Mobile](https://github.com/flashnas-tech/flashnas-mobile) · [support@flashnas.tech](mailto:support@flashnas.tech)
