# FlashNAS Releases

FlashNAS convierte el ordenador de casa en un NAS. Desde tu iPhone o teléfono Android puedes gestionar archivos, explorar álbumes, reproducir música y vídeos, hacer copias de seguridad de fotos y vídeos y gestionar los recursos compartidos de red, la sincronización y las cámaras. Los archivos se guardan en la carpeta que elijas de tu ordenador.

**[Última versión](https://github.com/flashnas-tech/flashnas-releases/releases/latest)** · [Sitio web oficial](https://flashnas.tech/es/) · [Videotutoriales](https://flashnas.tech/es/tutorials/)

<p align="center"><a href="https://flashnas.tech/es/#overview"><img src="https://flashnas.tech/media/overview-brand.webp" width="400" alt="FlashNAS — Small on purpose. Fast by design."></a></p>

<p align="center"><a href="../../README.md">English</a> · <a href="README.zh-Hans.md">简体中文</a> · <a href="README.zh-Hant.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <strong>Español</strong> · <a href="README.it.md">Italiano</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.sv.md">Svenska</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

## Descarga e instalación · v5.0.7

| Dispositivo | Instalador | Descarga adicional | Descarga total | Descomprimido |
| --- | ---: | ---: | ---: | ---: |
| macOS 11+<br>Solo para Mac con chip de Apple. No hay versión para Mac con Intel. | [DMG · 32.38 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-macos-arm64.dmg) | 48.35 MB | **80.73 MB** | 209.84 MB |
| Windows x64 · Se recomienda Windows 11<br>Compatibilidad con Windows 10 sin confirmar | [EXE · 21.61 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-windows-x64.exe) | 105.27 MB | **126.88 MB** | 371.19 MB |
| Debian 13 (Trixie) ARM64 | [Debian 13 (Trixie) ARM64 script de instalación · 42 KB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/install-5.0.7-16.sh) **(recomendado)**<br>[.run · 31.07 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-debian13-arm64.run) | 22.89 MB + APT | **54.01 MB** + APT | 137.83 MB + APT |
| Android 8.0+ · ARM64 | [APK · 29.50 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/flashnas-5.0.7-android-arm64.apk) | — | **29.50 MB** | 71.28 MB |
| iPhone | **Publicación en el App Store en curso.** | — | — | — |

El tamaño descomprimido solo incluye los archivos del programa. El espacio real varía.

[SHA-256 · Windows / macOS / Debian / Android](../../versions/5.0.7/SHA256SUMS-all.txt)

- **macOS** — Abre la imagen de disco y arrastra FlashNAS a Aplicaciones. La app está firmada y notarizada por Apple.
- **Windows** — Verifica el SHA-256 antes de ejecutar el instalador sin firma.
- **Android** — Abre el APK y toca Instalar.

Con el servidor en marcha, conecta el móvil a la misma red doméstica y escanea con la app el QR de conexión, no el de descarga. Crea la primera cuenta de administrador. Busca actualizaciones en Actualizaciones de software del servidor o en la app de Android.

### ¿Edge bloqueó la descarga o Windows mostró una advertencia?

![¿Edge bloqueó la descarga o Windows mostró una advertencia?](../windows-install-5.0.7.png)

1. Este instalador no está firmado. En Edge, pulsa Ctrl+J y lee la advertencia sobre este archivo. Solo si la advertencia indica que la descarga es poco habitual y el archivo procede de esta versión, selecciona Más opciones → Conservar → Mostrar más → Conservar de todos modos. Mantén SmartScreen activado.
2. Abre PowerShell en la carpeta de la descarga y ejecuta esta comprobación. Detente si el resultado es distinto de `True`, se detecta una amenaza o el administrador bloquea el archivo.

```powershell
(Get-FileHash -Algorithm SHA256 -LiteralPath '.\FlashNAS-5.0.7-windows-x64.exe').Hash -eq '9815e4448f71eeac5a2b77cea781eafa609ab46ddaf5078d714c8816ab784e41'
```

Si el archivo verificado solo muestra una advertencia de editor desconocido, selecciona Más información → Ejecutar de todas formas, si está disponible.

[Volver a descargar el instalador de Windows](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-windows-x64.exe)

### ¿No ves la imagen de la cámara en Windows?

Inicia la reproducción. En Administrador de tareas → Detalles, haz clic con el botón derecho en `go2rtc.exe` → Abrir ubicación del archivo. En Seguridad de Windows → Firewall y protección de red → Permitir una aplicación a través del firewall → Cambiar la configuración, selecciona ese mismo archivo (Permitir otra aplicación si no aparece). Marca solo Privada y únicamente en una red doméstica de confianza. Vuelve a intentarlo en la misma red Wi-Fi.

### Debian 13 (Trixie) · ARM64

**Antes de instalar** — Arranca con systemd. Si faltan herramientas básicas, ejecuta estos comandos como root (`su -`) o antepón `sudo` a cada uno. Si ya están instaladas, omite este paso.

```sh
apt-get update
apt-get install --no-upgrade --no-remove bash sudo python3 systemd iproute2 nftables util-linux passwd libc-bin coreutils openssl ca-certificates apt dpkg
```

**Instalación o reparación automática según sea necesario (APT)** · `ffmpeg` (FFmpeg + FFprobe) · `imagemagick` · `imagemagick-7.q16` · `libimage-exiftool-perl`

Si APT falla, consulta el registro indicado, resuelve el problema de paquetes y repite el comando del script. `/var/log/flashnas-apt-*.log`

**En línea · solo el script · recomendado**

```sh
sudo bash ./install-5.0.7-16.sh
```

**Local · ambos archivos en la misma carpeta**

```sh
sudo bash ./install-5.0.7-16.sh --local ./FlashNAS-5.0.7-debian13-arm64.run
```

El script descarga el instalador si hace falta y lo verifica. En ambos casos, el script instala con APT las herramientas multimedia que falten, como FFmpeg. El archivo `.run` por sí solo se detiene si falta alguna. En una instalación nueva el servidor se ejecuta como root.

### Herramientas multimedia y licencias de terceros

| Componente | macOS | Windows | Debian |
| --- | ---: | ---: | ---: |
| Procesamiento de vídeo · FFmpeg + FFprobe | 20.29 MB | 62.41 MB | APT |
| Metadatos de fotos · ExifTool | 8.98 MB | 10.90 MB | APT |
| Conversión de imágenes | sips | ImageMagick · 12.29 MB | APT |
| Licencias de terceros | 0.09 MB | 0.64 MB | 35 KB · .run |

Mac y Windows descargan los avisos durante la instalación. Debian los incluye en el instalador. FlashNAS los actualiza cuando es necesario en los tres sistemas.

### Descargas bajo demanda

| Función | Componente | macOS | Windows | Debian |
| --- | --- | ---: | ---: | ---: |
| Sincronización de archivos | Syncthing | 13.33 MB | 14.24 MB | 12.84 MB |
| Vídeo en directo y grabación | go2rtc + FlashNAS Camera Management | 7.11 MB | 7.73 MB | 13.80 MB |
| Ejecución de descargas remotas | Gopeed + Remote Downloader | 39.81 MB | 40.39 MB | 38.80 MB |
| Acceso remoto / P2P directo | Tailcat | 7.06 MB | 7.67 MB | 7.08 MB |
| Acceso remoto | [ZeroNews](https://zeronews.cc/download) | 7.20 MB | 7.85 MB | 19.15 MB |
| Acceso remoto | [ngrok](https://ngrok.com/download) | 11.39 MB | 12.34 MB | 11.09 MB |
| Acceso remoto | [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/get-started/) (cloudflared) | 19.89 MB | 55.47 MB | 37.82 MB |

Para acceso ocasional, prueba ZeroNews en China continental y ngrok en otras regiones. Para archivos grandes, prueba primero la conexión directa con Tailcat.

Configura Cloudflare Tunnel y el dominio por tu cuenta y añade la URL HTTPS como dirección personalizada. La app no permite configurar Cloudflare.

Los componentes compartidos se descargan una sola vez.

## Funciones

✓ Compatible · △ Con condiciones

| Funciones del servidor NAS | Windows | macOS | Linux |
| --- | :---: | :---: | :---: |
| Servidor NAS | ✓ | ✓ | ✓ |
| Recepción de copias de fotos y vídeos | ✓ | ✓ | ✓ |
| Almacenamiento de álbumes y archivos | ✓ | ✓ | ✓ |
| Indexación de texto completo | ✓ | ✓ | ✓ |
| Sincronización de archivos | ✓ | ✓ | ✓ |
| Varios usuarios y uso compartido en familia | ✓ | ✓ | ✓ |
| SMB / WebDAV | △ | ✓ | ✓ |
| Ejecución de descargas remotas | ✓ | ✓ | ✓ |
| Vídeo en directo y grabación | ✓ | ✓ | ✓ |
| Acceso remoto / P2P directo | △ | △ | △ |

| Funciones de la app | Android | iOS |
| --- | :---: | :---: |
| Copia automática de fotos y vídeos | ✓ | △ |
| Gestión de álbumes | ✓ | ✓ |
| Velocidad de reproducción y compatibilidad de vídeo | ✓ | ✓ |
| Gestión de archivos | ✓ | ✓ |
| Búsqueda de texto completo | ✓ | ✓ |
| Consulta sin conexión | ✓ | ✓ |
| Sincronización de archivos | ✓ | △ |
| Varios usuarios y uso compartido en familia | ✓ | ✓ |
| Varios NAS y cuentas | ✓ | ✓ |
| Inicio de descargas en el NAS | ✓ | ✓ |
| Vista en directo y reproducción de grabaciones | ✓ | ✓ |
| Acceso remoto / P2P directo | △ | △ |

**Tus fotos y vídeos, listos para ver** Reproduce las Motion Photos de Android en un iPhone y las Live Photos de iPhone en Android. Elige la velocidad de reproducción. FlashNAS adapta el vídeo al dispositivo para que se vea con mayor fluidez. Convierte la carpeta abierta en un álbum con un toque.

**△ Copias y sincronización en iPhone** iOS decide cuándo se hacen las copias en segundo plano. La sincronización de archivos se pausa en segundo plano y se reanuda al abrir la app. En ambas plataformas, concede acceso de lectura y escritura a las carpetas que sincronices.

**△ Uso compartido de archivos de Windows** Si Windows usa el puerto 445 para compartir archivos, el servicio SMB de FlashNAS no estará disponible. WebDAV seguirá funcionando.

**△ P2P** La app prueba primero la red local y después Tailcat, si está activado. Tailcat da prioridad a la conexión P2P directa y puede retransmitir tráfico cifrado a través de un servidor DERP público. Si hace falta, la app cambia automáticamente a otras conexiones configuradas. Mantén el NAS en línea. Una vez que un administrador active P2P, inicia sesión una vez en la red wifi de casa o importa un código de conexión completo de confianza. Para IPv6 directo, ambas redes deben poder comunicarse.

<details>
<summary>Componente · Origen · Licencia</summary>

| Componente | Origen | Licencia |
| --- | --- | --- |
| FFmpeg + FFprobe · macOS | [FFmpeg 6.0 + x264](../../components/ffmpeg/6.0-macos-arm64/) | GPL-3.0-or-later |
| FFmpeg + FFprobe · Windows | [Gyan 7.1 Essentials](../../components/ffmpeg/7.1-windows-x64/) | GPLv3 |
| ExifTool 13.45 | [ExifTool](https://exiftool.org/) | Artistic / GPL |
| ImageMagick · Windows | [ImageMagick 7.1.2-18 Q16-HDRI x64](https://github.com/ImageMagick/ImageMagick/releases/tag/7.1.2-18) | ImageMagick License |
| `vcomp140.dll` · Windows | [Microsoft C/C++ OpenMP 14.50.35719.0](../../components/README.md#windows-image-processing) | Microsoft |
| Syncthing 2.1.7 | [Syncthing](../../components/syncthing/2.1.7/) | MPL-2.0 |
| Gopeed 1.9.3 | [GopeedLab](../../components/gopeed/1.9.3/) | GPLv3 |
| go2rtc 1.9.14.5 | [AlexxIT 1.9.14 + FlashNAS · 6 parches](../../components/go2rtc/1.9.14.5/) | MIT |
| Tailcat | [Tailscale 0.8.0](https://github.com/tailscale/tailcat/releases/tag/v0.8.0) | BSD-3-Clause |
| ZeroNews 4.1.6 | [Descarga oficial · zeronews.cc](https://zeronews.cc/download) | [Comercial · ZeroNews](https://docs.zeronews.cc/faq/subscription/plan) |
| ngrok 3.39.13 | [Descarga oficial · bin.ngrok.com](https://ngrok.com/download) | [Comercial · ngrok](https://ngrok.com/tos) |
| cloudflared 2026.11.2 | [Cloudflare · GitHub](https://github.com/cloudflare/cloudflared/releases/tag/2026.11.2) | [Apache-2.0](https://github.com/cloudflare/cloudflared/blob/2026.11.2/LICENSE) |

En Windows, FlashNAS usa FFmpeg y FFprobe de Gyan sin modificaciones. El archivo `vcomp140.dll` que FlashNAS añade para ImageMagick es idéntico, byte por byte, al del paquete de tiempo de ejecución x64 de Microsoft.

</details>

<a name="development"></a>
<a name="license"></a>

## Código fuente y licencia de la aplicación móvil

El código fuente de la aplicación móvil se distribuye bajo la licencia [AGPL-3.0-only](https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE). El software del equipo anfitrión tiene una licencia independiente.

[Software de terceros y licencias](../../THIRD-PARTY.md) · [Android 5.0.7 · ZIP](../../versions/5.0.7/flashnas-mobile-5.0.7-source.zip) · [Debian ARM64 (EN)](../../docs/debian-arm64.md)

[FlashNAS Mobile](https://github.com/flashnas-tech/flashnas-mobile) · [support@flashnas.tech](mailto:support@flashnas.tech)
