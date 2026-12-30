<p align="center"><a href="https://flashnas.tech/es/#overview"><img src="https://flashnas.tech/media/product/banner.png" alt="FlashNAS — Small on purpose. Fast by design." width="100%"></a></p>

<p align="center"><a href="https://flashnas.tech/es/#overview">▶ Ver la presentación de FlashNAS (1:30)</a></p>

<h1 align="center">FlashNAS Releases</h1>

FlashNAS es un programa para montar un NAS en casa. Instálalo en tu ordenador y elige una carpeta del disco. Toda la familia podrá guardar fotos y vídeos desde el iPhone o un móvil Android por la red wifi de casa, sin comprar un NAS ni crear una cuenta en la nube.

<p align="center"><strong><a href="https://github.com/flashnas-tech/flashnas-releases/releases">Releases</a></strong> &nbsp;·&nbsp; <a href="https://flashnas.tech/es/#walkthrough">Guías ilustradas</a> &nbsp;·&nbsp; <a href="#development">Compilación rápida</a> &nbsp;·&nbsp; <a href="https://flashnas.tech/es/">Sitio web</a> &nbsp;·&nbsp; <a href="https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE">Mobile · AGPLv3</a> &nbsp;·&nbsp; <a href="https://github.com/flashnas-tech/flashnas-mobile/blob/main/THIRD-PARTY.md">Componentes de terceros</a></p>

<p align="center"><a href="../../README.md">English</a> · <a href="README.zh-Hans.md">简体中文</a> · <a href="README.zh-Hant.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <strong>Español</strong> · <a href="README.it.md">Italiano</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.sv.md">Svenska</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

> **[Compilar FlashNAS desde el código fuente](https://github.com/flashnas-tech/flashnas-mobile/blob/main/client/README.md)**
>
> FlashNAS Mobile · [AGPL-3.0-only](https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE) · [Licencia comercial](https://github.com/flashnas-tech/flashnas-mobile/blob/main/COMMERCIAL.md)

<p align="center"><a href="#first-photo">La primera foto en el disco</a> · <a href="#features">Funciones</a> · <a href="#install">Instalación y actualizaciones</a> · <a href="#map">Mapa del repositorio</a> · <a href="#community">Comunidad y comentarios</a></p>

<a name="first-photo"></a>

## ¿Dónde se guarda la primera foto?

1. **Instala en el ordenador** En Windows elige x64. En un Mac con chip de Apple abre el DMG y arrastra la aplicación a Aplicaciones. Para empezar de cero elige una carpeta de sistema vacía y espera a que arranque el servicio. El destino de las fotos se elige después en el móvil.
2. **Escanea el código correcto** Si aún no tienes la aplicación, elige «QR de descarga» en el Mac y usa la cámara del móvil. Tras instalarla, conecta ambos equipos a la misma red. Elige «Código de conexión» en el Mac y escanea ese código con «Escanear código QR» en FlashNAS APP. Crea la primera cuenta de administrador y su carpeta personal o inicia sesión.
3. **Copia un álbum** En «Yo → Copia de seguridad de álbumes», permite el acceso, elige los álbumes y el destino y pulsa «Realizar copia de seguridad ahora». Después abre el original en Finder o en el Explorador de archivos.

<p align="center"><a href="https://flashnas.tech/media/product/finder.webp"><img src="https://flashnas.tech/media/product/finder.webp" alt="IMG_0428.jpg con sus datos en Finder." width="100%"></a></p>

> **¿Qué pasa si borro una foto del iPhone?**
>
> Si ya terminó la copia, borrar la foto del álbum del iPhone no elimina la del NAS. Búscala en la carpeta de destino.

[Ver dónde se guardan](https://flashnas.tech/es/#get-photo) · [Configurar el NAS](https://flashnas.tech/help/server-desktop/es/) · [Guía del móvil](https://flashnas.tech/help/mobile-client/es/)

<a name="features"></a>

## Funciones

**Small on purpose. Fast by design.** Guarda los archivos en tu ordenador de casa y gestiónalos con la app móvil sin anuncios. La versión web está en desarrollo. Los archivos se quedan en tu disco. FlashNAS no gestiona almacenamiento en la nube ni servidores de retransmisión de archivos, así que no cobra suscripción.

✓ Compatible · △ Con condiciones · [Funciones y descargas](https://flashnas.tech/es/download/#features)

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

<a name="remote"></a>

### △ Acceso remoto · Aplicación oficial

La app prueba primero la red local y después Tailcat, si está activado. Tailcat da prioridad a la conexión P2P directa y puede retransmitir tráfico cifrado a través de un servidor DERP público. Si hace falta, la app cambia automáticamente a otras conexiones configuradas. Mantén el NAS en línea. Una vez que un administrador active P2P, inicia sesión una vez en la red wifi de casa o importa un código de conexión completo de confianza. Para IPv6 directo, ambas redes deben poder comunicarse.

**Otras conexiones** Elige ZeroNews, ngrok o Cloudflare Tunnel. El plan gratuito de ngrok incluye 1 GB de tráfico saliente al mes. Cloudflare Tunnel requiere un dominio que gestiones en Cloudflare. Utiliza tu propia cuenta o token. Se aplican las condiciones y tarifas del proveedor.

[Tailcat](https://github.com/tailscale/tailcat) · [ZeroNews](https://docs.zeronews.cc/faq/subscription/plan) · [ngrok](https://ngrok.com/docs/pricing-limits/free-plan-limits/) · [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/get-started/)

### Varios dispositivos y consulta sin conexión

Conecta varios NAS y cambia de cuenta en cada uno. Sin conexión puedes ver las vistas previas guardadas en el móvil para la cuenta activa. Descarga los originales de antemano.

**Busca dentro de los documentos** Busca en archivos DOCX, XLSX, PPTX y TXT, y en PDF sin cifrar con texto seleccionable.

**Carpetas compartidas y sincronización** Da acceso a tus familiares mediante sus cuentas del NAS. FlashNAS no crea enlaces públicos ni guarda un historial de versiones. Puedes sincronizar el móvil con el NAS. La sincronización directa entre dos NAS aún no está disponible.

**Elige una carpeta en el móvil y otra en el NAS. Los cambios y las eliminaciones se sincronizan en ambos sentidos.**

<details>
<summary><strong>Ubicación de las fotos · Condición de la copia</strong></summary>

- **¿Y la próxima foto?** Activa «Copia de seguridad automática». Las nuevas fotos se transfieren cuando el móvil permite ejecutar la aplicación y se cumplen las condiciones de wifi o carga. El ordenador apagado o en reposo no puede recibirlas.
- En la página ver los completados y el total, o hacer clic en "Registro de copias de seguridad" en la esquina superior derecha para ver las tareas específicas. Para pausar, hacer clic en "Pausar"; después, hacer clic en "Reanudar".

<p align="center"><a href="https://flashnas.tech/media/product/ios-backup.webp"><img src="https://flashnas.tech/media/product/ios-backup.webp" alt="Destino · Interfaz en inglés" width="44%"></a> &nbsp; <a href="https://flashnas.tech/media/product/android-backup.webp"><img src="https://flashnas.tech/media/product/android-backup.webp" alt="Álbumes y wifi · Interfaz en chino" width="44%"></a></p>

Destino · Interfaz en inglés · Álbumes y wifi · Interfaz en chino

</details>

<details>
<summary><strong>Archivos compartidos y transferencias</strong></summary>

- Abre la carpeta de destino y elige el archivo mediante «Archivos → Añadir → Subir archivo». Consulta el historial de transferencias y abre el archivo en su destino.
- Descargar al teléfono: mantenga presionado un archivo en la lista de archivos para entrar al estado de selección, marque los archivos necesarios y haga clic en 'Descargar'. Después de completar la descarga en Android, podrá encontrarla en la sección 'Descargar' de la aplicación de gestión de archivos del teléfono; cuando el sistema solicite elegir una ubicación de guardado, siga las instrucciones.
- Haga clic en el icono de transferencia en la parte superior de la página de archivos, o abra 'Yo → Registros de tareas' para ver el progreso y el resultado de cada archivo. Las tareas puestas en pausa pueden continuar, y las tareas fallidas pueden reintentarse.

</details>

<details>
<summary><strong>Archivos por SMB · WebDAV</strong></summary>

1. En los ajustes de recursos compartidos, comprueba que SMB esté activo. Anota la dirección del equipo y el nombre del recurso.
2. En Finder pulsa ⌘K y escribe la dirección SMB. En Windows escribe la ruta en la barra de direcciones del Explorador.
3. Entra con tu cuenta del NAS. Cada persona accede según sus permisos.

Abra "Más → Compartir red" en la App móvil, busque WebDAV y copie la dirección completa. Primero, conecte el teléfono, la computadora que accede a los archivos y el NAS a la misma red doméstica.

</details>

<details>
<summary><strong>Descargas remotas</strong></summary>

- Añade un enlace en las descargas remotas del móvil.
- Elige el destino y envía la tarea. Al aceptarla el NAS, puedes cerrar la aplicación. Mantén el ordenador conectado.
- Consulta el progreso, pausa o reanuda la descarga y abre el archivo en su carpeta al terminar.

<p align="center"><a href="https://flashnas.tech/media/product/download-ui.webp"><img src="https://flashnas.tech/media/product/download-ui.webp" alt="Descargas remotas" width="60%"></a></p>

</details>

### Cámaras

Ve el directo y las grabaciones con sonido si la cámara ofrece una pista de audio compatible. Graba de forma continua o con un horario semanal en la carpeta del NAS que elijas. Define el periodo de conservación y el límite de espacio por cámara. También influyen la tasa de bits y el espacio libre. La app no ofrece audio bidireccional, control PTZ ni alertas de movimiento.

[Guía de conexión de cámaras](https://flashnas.tech/es/camera-compatibility/)

<details>
<summary><strong>Cámaras</strong></summary>

- En el móvil, elige cámara, fecha y hora. El espacio disponible y la tasa de bits influyen en cuánto se conserva.
- Deja las grabaciones de la entrada en su propio álbum, fuera de la vista de todas las fotos.

<p align="center"><a href="https://flashnas.tech/media/product/nvr-ui.webp"><img src="https://flashnas.tech/media/product/nvr-ui.webp" alt="Cámaras" width="60%"></a></p>

</details>

<details>
<summary><strong>Conexión y cuentas</strong></summary>

- Copia el enlace de conexión en el ordenador o consíguelo de alguien de confianza. Elige Pegar en la pantalla de conexión del teléfono y verifica el dispositivo mostrado.
- Inicie sesión con su cuenta para ese NAS. Si la identidad del dispositivo no coincide, deténgase y verifíquelo con el propietario. No introduzca su contraseña en un dispositivo desconocido.

</details>

<a name="privacy"></a>

## Seguridad y privacidad

Basta con tu cuenta del NAS, sin cuenta en la nube de FlashNAS. El equipo de asistencia solo recibe los registros de diagnóstico cuando los envías.

- Una vez configurado, puedes hacer copias y abrir archivos aunque fallen Internet o la web de FlashNAS, siempre que los dispositivos se comuniquen por la red local.
- Antes de liberar espacio abre el original en el ordenador. La copia no elimina fotos del móvil. Guarda otra copia independiente de lo importante.

[Privacidad](https://flashnas.tech/es/privacy/) · [Condiciones](https://flashnas.tech/es/terms/)

<a name="install"></a>

## Instalación y actualizaciones

El instalador del servidor ocupa unos 16–32 MB para Windows x64, Mac con chip de Apple y dispositivos compatibles con Debian 13 ARM64. La app ocupa unos 30 MB. La instalación descarga los componentes necesarios y añade los opcionales bajo demanda. Mantén el ordenador encendido, sin suspensión y con espacio para las copias y grabaciones.

### Verificar actualizaciones

Las actualizaciones de Android requieren una firma compatible. Para proteger tus datos, prueba tu compilación en un dispositivo sin FlashNAS instalado.

- **Servidor NAS** Abra en el ordenador 'Más → Actualizaciones' y espere a que termine la comprobación. La página mostrará la versión instalada y las versiones actualizables. Cuando sea necesario actualizar, espere primero a que se hayan completado las tareas de subida o copia de seguridad en el móvil, y luego pulse 'Actualizar y reiniciar'. La página mostrará el progreso de la descarga e instalación.
- **Android APK** Abra en el teléfono "Yo → Configuración → Sobre" y haga clic en "Buscar actualizaciones". Una vez que se detecte una nueva versión, revise la versión y las notas de actualización, y haga clic en "Descargar actualización". Espera a que la descarga se complete.
- Si falla la verificación, detén la instalación. Si usaste una tienda o TestFlight, actualiza desde el mismo canal.

<a name="cost"></a>

### Servidor NAS · 30 días de prueba · Pago único

La prueba empieza cuando el administrador termina la configuración. No hay pagos por adelantado ni cargos automáticos. Si al vencer no tienes licencia, podrás seguir viendo, descargando y exportando los archivos a los que tengas acceso. Se limitarán las subidas, los cambios y las nuevas copias.

Cada licencia cubre un NAS a la vez. Puedes seguir usando la versión que compraste tanto tiempo como quieras. Tu NAS verifica el certificado sin conexión. Si lo pierdes, puedes recuperarlo por correo electrónico.

[Precios y prueba](https://flashnas.tech/es/pricing/) · [Condiciones](https://flashnas.tech/es/terms/)

<a name="why"></a>

## Por qué creamos FlashNAS

Creamos FlashNAS para aprovechar el ordenador y los discos que ya teníamos en casa.

En nuestros discos todavía cabían los documentos, las fotos y las grabaciones.

Instala la aplicación y elige una carpeta. Sigue usando el ordenador sin formatear el disco, cambiar el sistema ni configurar contenedores.

<p align="center"><a href="https://flashnas.tech/media/crew/first-light.mp4?v=502865fbe41d"><img src="https://flashnas.tech/media/crew/first-light.webp" alt="Ver el vídeo" width="52%"></a><br>
<a href="https://flashnas.tech/media/crew/first-light.mp4?v=502865fbe41d">Ver el vídeo</a> &nbsp;·&nbsp; <a href="https://flashnas.tech/es/#walkthrough">Guías ilustradas · 6</a></p>

<a name="compare"></a>

## ¿Dónde guardar los archivos familiares?

|  | NAS dedicado | Disco en la nube | FlashNAS |
| --- | --- | --- | --- |
| Equipo | Caja y discos aparte | Espacio del proveedor | Tu ordenador y tu disco |
| Configuración | Configurar el equipo | Entrar en el servicio | Instalar la aplicación y elegir una carpeta |
| Ubicación | Discos del NAS | Servidores del proveedor | Carpeta de tu disco |
| Gastos habituales | Electricidad, discos y extras | Según el plan | Electricidad y discos, sin suscripción a FlashNAS |

FlashNAS se centra en el almacenamiento cotidiano. Para administrar máquinas virtuales, contenedores y RAID, sigue usando tus herramientas habituales.

<a name="community"></a>

## Comunidad y comentarios

En el teléfono, abra «Yo → Contáctanos». Indique cuándo ocurrió, qué hizo y qué mensaje apareció. Por ejemplo, indique en qué foto se detuvo la copia de seguridad.

No publiques códigos de conexión, registros sin filtrar ni fotos personales. Informa en privado de los problemas de seguridad desde la web.

[Informar de un problema de seguridad](https://github.com/flashnas-tech/flashnas-mobile/blob/main/SECURITY.md)

<p><a href="https://flashnas.tech/es/support/">Ayuda</a> &nbsp;·&nbsp; <a href="https://www.reddit.com/user/FlashNAS/">Reddit</a> &nbsp;·&nbsp; <a href="https://www.youtube.com/@FlashNAS">YouTube</a> &nbsp;·&nbsp; <a href="https://x.com/FlashNASTech">X</a></p>

<a name="partners"></a>

### Colaboraciones y componentes de terceros

Multimedia (FFmpeg) · Sincronización (Syncthing) · Descargas (Gopeed) · Cámaras (go2rtc)

[Ayuda](https://flashnas.tech/es/support/) · [Código abierto](https://flashnas.tech/es/licenses/) · [Componentes de terceros](https://github.com/flashnas-tech/flashnas-mobile/blob/main/THIRD-PARTY.md)

<a name="development"></a>

## Compilar FlashNAS desde el código fuente

[FlashNAS Mobile · Android / iOS](https://github.com/flashnas-tech/flashnas-mobile/blob/main/client/README.md)

<a name="map"></a>

## Mapa del repositorio

[GitHub Releases](https://github.com/flashnas-tech/flashnas-releases/releases) · [FlashNAS Mobile](https://github.com/flashnas-tech/flashnas-mobile/blob/main/README.md)

<a name="license"></a>

## FlashNAS Mobile · License · Licencia

**Código de FlashNAS** [GNU Affero General Public License v3.0 (AGPL-3.0-only)](https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE)

Puedes usar, modificar y distribuir el código propio de FlashNAS Mobile, incluso con fines comerciales. Al distribuirlo, facilita el código fuente correspondiente según la licencia. Si tu versión modificada admite interacción por red, ofrece de forma destacada a todos los usuarios que interactúen con ella a distancia acceso gratuito a su código fuente correspondiente.

**[Licencia comercial](https://github.com/flashnas-tech/flashnas-mobile/blob/main/COMMERCIAL.md)** La AGPL permite el uso comercial. Contáctanos si necesitas otras condiciones para integraciones de código cerrado, preinstalaciones o distribución OEM.

**[Política de marca](https://github.com/flashnas-tech/flashnas-mobile/blob/main/TRADEMARK.md)** El nombre y el logotipo de FlashNAS se rigen por la política de marca. Los componentes externos conservan sus licencias.

[Licencia del código fuente](https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE) · [Componentes de terceros](https://github.com/flashnas-tech/flashnas-mobile/blob/main/THIRD-PARTY.md) · [Cómo contribuir](https://github.com/flashnas-tech/flashnas-mobile/blob/main/CONTRIBUTING.md) · [Acuerdo de colaboración](https://github.com/flashnas-tech/flashnas-mobile/blob/main/CLA.md) · [Informar de un problema de seguridad](https://github.com/flashnas-tech/flashnas-mobile/blob/main/SECURITY.md)
