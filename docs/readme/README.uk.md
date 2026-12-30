# FlashNAS Releases

FlashNAS перетворює домашній комп’ютер на мережеве сховище NAS. З iPhone чи смартфона з Android можна керувати файлами, переглядати альбоми, слухати музику й дивитися відео, створювати резервні копії фото й відео та керувати спільними мережевими ресурсами, синхронізацією й камерами. Файли зберігаються у вибраній вами папці на комп’ютері.

<a name="install"></a>

**[Завантажити](https://flashnas.tech/uk/download/)** · [Офіційний сайт](https://flashnas.tech/uk/) · [▶ Переглянути огляд FlashNAS](https://flashnas.tech/uk/#overview) · [Відеоуроки](https://flashnas.tech/uk/tutorials/)

<p align="center"><a href="https://flashnas.tech/uk/#overview"><img src="https://flashnas.tech/media/overview-brand.webp" width="400" alt="FlashNAS — Small on purpose. Fast by design."></a></p>

<p align="center"><a href="../../README.md">English</a> · <a href="README.zh-Hans.md">简体中文</a> · <a href="README.zh-Hant.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.es.md">Español</a> · <a href="README.it.md">Italiano</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.sv.md">Svenska</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <strong>Українська</strong></p>

<a name="map"></a>

## Завантаження та перевірка

**[GitHub Releases](https://github.com/flashnas-tech/flashnas-releases/releases)** · [`manifests/`](../../manifests/main/) · [`catalog/`](../../catalog/) · [`bootstrap/`](../../bootstrap/main/)

У GitHub Releases виберіть файл для своєї операційної системи й архітектури процесора. Після завантаження порівняйте контрольну суму SHA-256 файлу зі значенням у маніфесті того самого випуску. Якщо значення різняться, не встановлюйте файл.

| Платформа | Файли встановлення · 5.0.7 |
| --- | --- |
| Windows · x64 | [`FlashNAS-5.0.7-windows-x64.exe`](https://download.flashnas.tech/releases/FlashNAS-5.0.7-windows-x64.exe) |
| Debian 13 · ARM64 | [`FlashNAS-5.0.7-debian13-arm64.run`](https://download.flashnas.tech/releases/FlashNAS-5.0.7-debian13-arm64.run) + [`install-5.0.7-16.sh`](https://download.flashnas.tech/releases/install-5.0.7-16.sh) |

У наведених нижче командах замініть `FILE` на назву завантаженого файлу.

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
<summary>Архів випусків · 2026-12-28</summary>

### Архів випусків · [2026-12-28](https://github.com/flashnas-tech/flashnas-releases/tree/20261228)

- **macOS · Apple silicon · 5.0.0** `FlashNAS-5.0.0-macos-arm64.dmg` · [`macos-arm64.json`](https://github.com/flashnas-tech/flashnas-releases/blob/20261228/manifests/main/macos-arm64.json)<br>
  SHA-256 `3d5de34ebb4dca4818550481635b2b187c67c54d69336ef3a6da273aeeffcbdf`

- **Android · ARM64 · 5.0.1** `flashnas-5.0.1-android-arm64.apk` · [`android-arm64.json`](https://github.com/flashnas-tech/flashnas-releases/blob/20261228/manifests/main/android-arm64.json)<br>
  SHA-256 `e65f2b100ad27393e4404dfafdb73845407a609f1323f7fb53068ce48d59c4ab`

</details>

<a name="development"></a>
<a name="license"></a>

## Вихідний код і ліцензія мобільного застосунку

Вихідний код мобільного застосунку поширюється за ліцензією AGPL-3.0-only. Для програмного забезпечення хоста діє окрема ліцензія.

Офіційні інсталяційні пакети мобільних застосунків і локальні збірки використовують той самий повний вихідний код клієнта. Щоб зібрати певний випуск, перейдіть на відповідний тег і дотримуйтеся вказівок у ньому.

**Підписування застосунку** Репозиторій не містить ключів або сертифікатів для підписування офіційних випусків. Перед установленням підпишіть застосунок власним ключем. Для оновлення встановленого застосунку на Android потрібен сумісний підпис. Для встановлення на фізичний пристрій iOS також потрібен відповідний профіль підготовки.

[Android 5.0.1 · `android-v5.0.1`](https://github.com/flashnas-tech/flashnas-mobile/tree/android-v5.0.1) · [`android-release/README.md`](https://github.com/flashnas-tech/flashnas-mobile/blob/android-v5.0.1/android-release/README.md) · [AGPL-3.0-only](https://github.com/flashnas-tech/flashnas-mobile/blob/android-v5.0.1/LICENSE) · [`THIRD-PARTY.md`](https://github.com/flashnas-tech/flashnas-mobile/blob/android-v5.0.1/THIRD-PARTY.md)

[FlashNAS Mobile](https://github.com/flashnas-tech/flashnas-mobile) · [support@flashnas.tech](mailto:support@flashnas.tech)
