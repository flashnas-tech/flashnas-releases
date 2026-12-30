# FlashNAS Releases

FlashNAS convierte el ordenador de casa en un NAS. Desde tu iPhone o teléfono Android puedes gestionar archivos, explorar álbumes, reproducir música y vídeos, hacer copias de seguridad de fotos y vídeos y gestionar los recursos compartidos de red, la sincronización y las cámaras. Los archivos se guardan en la carpeta que elijas de tu ordenador.

<a name="install"></a>

**[Descargar](https://flashnas.tech/es/download/)** · [Sitio web oficial](https://flashnas.tech/es/) · [▶ Ver la presentación de FlashNAS](https://flashnas.tech/es/#overview) · [Videotutoriales](https://flashnas.tech/es/tutorials/)

<p align="center"><a href="https://flashnas.tech/es/#overview"><img src="https://flashnas.tech/media/overview-brand.webp" width="400" alt="FlashNAS — Small on purpose. Fast by design."></a></p>

<p align="center"><a href="../../README.md">English</a> · <a href="README.zh-Hans.md">简体中文</a> · <a href="README.zh-Hant.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <strong>Español</strong> · <a href="README.it.md">Italiano</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.sv.md">Svenska</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

<a name="map"></a>

## Descarga y verificación

**[GitHub Releases](https://github.com/flashnas-tech/flashnas-releases/releases)** · [`manifests/`](../../manifests/main/) · [`catalog/`](../../catalog/) · [`bootstrap/`](../../bootstrap/main/)

En GitHub Releases, elige el archivo que corresponda a tu sistema operativo y a la arquitectura de tu procesador. Tras descargarlo, compara su suma de verificación SHA-256 con el valor indicado en el manifiesto de esa misma versión. Si los valores difieren, no lo instales.

| Plataforma | Archivos de instalación · 5.0.7 |
| --- | --- |
| Windows · x64 | [`FlashNAS-5.0.7-windows-x64.exe`](https://download.flashnas.tech/releases/FlashNAS-5.0.7-windows-x64.exe) |
| Debian 13 · ARM64 | [`FlashNAS-5.0.7-debian13-arm64.run`](https://download.flashnas.tech/releases/FlashNAS-5.0.7-debian13-arm64.run) + [`install-5.0.7-16.sh`](https://download.flashnas.tech/releases/install-5.0.7-16.sh) |

En los siguientes comandos, sustituye `FILE` por el nombre del archivo descargado.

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
<summary>Versiones anteriores · 2026-12-28</summary>

### Versiones anteriores · [2026-12-28](https://github.com/flashnas-tech/flashnas-releases/tree/20261228)

- **macOS · Apple silicon · 5.0.0** `FlashNAS-5.0.0-macos-arm64.dmg` · [`macos-arm64.json`](https://github.com/flashnas-tech/flashnas-releases/blob/20261228/manifests/main/macos-arm64.json)<br>
  SHA-256 `3d5de34ebb4dca4818550481635b2b187c67c54d69336ef3a6da273aeeffcbdf`

- **Android · ARM64 · 5.0.1** `flashnas-5.0.1-android-arm64.apk` · [`android-arm64.json`](https://github.com/flashnas-tech/flashnas-releases/blob/20261228/manifests/main/android-arm64.json)<br>
  SHA-256 `e65f2b100ad27393e4404dfafdb73845407a609f1323f7fb53068ce48d59c4ab`

</details>

<a name="development"></a>
<a name="license"></a>

## Código fuente y licencia de la aplicación móvil

El código fuente de la aplicación móvil se distribuye bajo la licencia AGPL-3.0-only. El software del equipo anfitrión tiene una licencia independiente.

Los paquetes de instalación oficiales para móviles y las compilaciones locales utilizan el mismo código fuente completo del cliente. Para compilar una versión concreta, selecciona la etiqueta correspondiente con git checkout y sigue las instrucciones que contiene.

**Firma de la aplicación** El repositorio no contiene las claves ni los certificados de firma de las versiones oficiales. Firma la aplicación con tus propias credenciales antes de instalarla. En Android, actualizar una instalación existente requiere una firma compatible. En iOS, la instalación en un dispositivo físico también requiere un perfil de aprovisionamiento adecuado.

[Android 5.0.1 · `android-v5.0.1`](https://github.com/flashnas-tech/flashnas-mobile/tree/android-v5.0.1) · [`android-release/README.md`](https://github.com/flashnas-tech/flashnas-mobile/blob/android-v5.0.1/android-release/README.md) · [AGPL-3.0-only](https://github.com/flashnas-tech/flashnas-mobile/blob/android-v5.0.1/LICENSE) · [`THIRD-PARTY.md`](https://github.com/flashnas-tech/flashnas-mobile/blob/android-v5.0.1/THIRD-PARTY.md)

[FlashNAS Mobile](https://github.com/flashnas-tech/flashnas-mobile) · [support@flashnas.tech](mailto:support@flashnas.tech)
