# FlashNAS Releases

O FlashNAS transforma o computador da sua casa em um NAS. Pelo iPhone ou celular Android, você pode gerenciar arquivos, navegar pelos álbuns, reproduzir músicas e vídeos, fazer backup de fotos e vídeos e gerenciar compartilhamentos de rede, sincronização e câmeras. Os arquivos ficam na pasta que você escolher no computador.

**[Última versão](https://github.com/flashnas-tech/flashnas-releases/releases/latest)** · [Site oficial](https://flashnas.tech/pt-BR/) · [Tutoriais em vídeo](https://flashnas.tech/pt-BR/tutorials/)

<p align="center"><a href="https://flashnas.tech/pt-BR/#overview"><img src="https://flashnas.tech/media/overview-brand.webp" width="400" alt="FlashNAS — Small on purpose. Fast by design."></a></p>

<p align="center"><a href="../../README.md">English</a> · <a href="README.zh-Hans.md">简体中文</a> · <a href="README.zh-Hant.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.es.md">Español</a> · <a href="README.it.md">Italiano</a> · <strong>Português (Brasil)</strong> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.sv.md">Svenska</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

## Download e instalação · v5.0.7

| Dispositivo | Instalador | Download adicional | Total | Descompactado |
| --- | ---: | ---: | ---: | ---: |
| macOS 11+<br>Somente para Macs com chip da Apple. Não há versão para Macs com Intel. | [DMG · 32.38 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-macos-arm64.dmg) | 48.35 MB | **80.73 MB** | 209.84 MB |
| Windows x64 · Windows 11 recomendado<br>Compatibilidade com Windows 10 não confirmada | [EXE · 21.61 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-windows-x64.exe) | 105.27 MB | **126.88 MB** | 371.19 MB |
| Debian 13 (Trixie) ARM64 | [Debian 13 (Trixie) ARM64 script de instalação · 42 KB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/install-5.0.7-16.sh) **(recomendado)**<br>[.run · 31.07 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-debian13-arm64.run) | 22.89 MB + APT | **54.01 MB** + APT | 137.83 MB + APT |
| Android 8.0+ · ARM64 | [APK · 29.50 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/flashnas-5.0.7-android-arm64.apk) | — | **29.50 MB** | 71.28 MB |
| iPhone | **Publicação na App Store em andamento.** | — | — | — |

O tamanho descompactado considera apenas os arquivos do programa. O uso real do disco varia.

[SHA-256 · Windows / macOS / Debian / Android](../../versions/5.0.7/SHA256SUMS-all.txt)

- **macOS** — Abra a imagem de disco e arraste o FlashNAS para Aplicativos. O app é assinado e autenticado pela Apple.
- **Windows** — Verifique o SHA-256 antes de executar o instalador sem assinatura.
- **Android** — Abra o APK e toque em Instalar.

Com o servidor pronto, use o app na mesma rede doméstica para ler o QR de conexão, não o de download. Crie a primeira conta de administrador. Verifique as atualizações em Atualizações de software no servidor ou no app Android.

### O Edge bloqueou o download ou o Windows exibiu um aviso?

![O Edge bloqueou o download ou o Windows exibiu um aviso?](../windows-install-5.0.7.png)

1. Este instalador não tem assinatura digital. No Edge, pressione Ctrl+J e leia o aviso sobre o arquivo. Somente se o aviso indicar que o download é incomum e o arquivo for desta versão, selecione Mais opções → Manter → Mostrar mais → Manter mesmo assim. Mantenha o SmartScreen ativado.
2. Abra o PowerShell na pasta do download e execute esta verificação. Pare se o resultado for diferente de `True`, se uma ameaça for detectada ou se o administrador bloquear o arquivo.

```powershell
(Get-FileHash -Algorithm SHA256 -LiteralPath '.\FlashNAS-5.0.7-windows-x64.exe').Hash -eq '9815e4448f71eeac5a2b77cea781eafa609ab46ddaf5078d714c8816ab784e41'
```

Se o arquivo verificado gerar apenas um aviso de fornecedor desconhecido, selecione Mais informações → Executar assim mesmo, se disponível.

[Baixar novamente o instalador para Windows](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-windows-x64.exe)

### A câmera não mostra imagem no Windows?

Inicie a reprodução. Em Gerenciador de Tarefas → Detalhes, clique com o botão direito em `go2rtc.exe` → Abrir local do arquivo. Em Segurança do Windows → Firewall e proteção de rede → Permitir um aplicativo pelo firewall → Alterar configurações, selecione exatamente esse arquivo (Permitir outro aplicativo se ele não aparecer). Marque apenas Privada e somente em uma rede doméstica confiável. Tente novamente na mesma rede Wi-Fi.

### Debian 13 (Trixie) · ARM64

**Antes de instalar** — Inicie com systemd. Se faltarem ferramentas básicas, execute os comandos como root (`su -`) ou adicione `sudo` antes de cada um. Caso contrário, pule esta etapa.

```sh
apt-get update
apt-get install --no-upgrade --no-remove bash sudo python3 systemd iproute2 nftables util-linux passwd libc-bin coreutils openssl ca-certificates apt dpkg
```

**Instalação ou reparo automático quando necessário (APT)** · `ffmpeg` (FFmpeg + FFprobe) · `imagemagick` · `imagemagick-7.q16` · `libimage-exiftool-perl`

Se o APT falhar, consulte o log indicado, corrija o problema dos pacotes e repita o comando do script. `/var/log/flashnas-apt-*.log`

**Online · apenas o script · recomendado**

```sh
sudo bash ./install-5.0.7-16.sh
```

**Local · os dois arquivos na mesma pasta**

```sh
sudo bash ./install-5.0.7-16.sh --local ./FlashNAS-5.0.7-debian13-arm64.run
```

O script baixa o instalador se necessário e o verifica. Nos dois casos, o script instala via APT as ferramentas de mídia que faltam, como o FFmpeg. Se faltar alguma, a execução direta do arquivo `.run` será interrompida. Em uma instalação nova, o servidor é executado como root.

### Ferramentas de mídia e licenças de terceiros

| Componente | macOS | Windows | Debian |
| --- | ---: | ---: | ---: |
| Processamento de vídeo · FFmpeg + FFprobe | 20.29 MB | 62.41 MB | APT |
| Metadados de fotos · ExifTool | 8.98 MB | 10.90 MB | APT |
| Conversão de imagens | sips | ImageMagick · 12.29 MB | APT |
| Licenças de terceiros | 0.09 MB | 0.64 MB | 35 KB · .run |

Mac e Windows baixam os avisos durante a instalação. O instalador do Debian já os inclui. O FlashNAS os atualiza quando necessário nos três sistemas.

### Downloads sob demanda

| Recurso | Componente | macOS | Windows | Debian |
| --- | --- | ---: | ---: | ---: |
| Sincronizar arquivos | Syncthing | 13.33 MB | 14.24 MB | 12.84 MB |
| Vídeo ao vivo e gravação | go2rtc + FlashNAS Camera Management | 7.11 MB | 7.73 MB | 13.80 MB |
| Executar downloads remotos | Gopeed + Remote Downloader | 39.81 MB | 40.39 MB | 38.80 MB |
| Acesso remoto / P2P direto | Tailcat | 7.06 MB | 7.67 MB | 7.08 MB |
| Acesso remoto | [ZeroNews](https://zeronews.cc/download) | 7.20 MB | 7.85 MB | 19.15 MB |
| Acesso remoto | [ngrok](https://ngrok.com/download) | 11.39 MB | 12.34 MB | 11.09 MB |
| Acesso remoto | [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/get-started/) (cloudflared) | 19.89 MB | 55.47 MB | 37.82 MB |

Para acesso ocasional, experimente ZeroNews na China continental e ngrok nas demais regiões. Para arquivos grandes, tente primeiro uma conexão direta com Tailcat.

Configure o Cloudflare Tunnel e o domínio por conta própria e adicione a URL HTTPS como endereço personalizado. O app não oferece configuração do Cloudflare.

Os componentes compartilhados são baixados uma vez.

## Recursos

✓ Compatível · △ Com condições

| Recursos do servidor NAS | Windows | macOS | Linux |
| --- | :---: | :---: | :---: |
| Servidor NAS | ✓ | ✓ | ✓ |
| Receber backups de fotos e vídeos | ✓ | ✓ | ✓ |
| Armazenar álbuns e arquivos | ✓ | ✓ | ✓ |
| Indexar o conteúdo de documentos | ✓ | ✓ | ✓ |
| Sincronizar arquivos | ✓ | ✓ | ✓ |
| Vários usuários e compartilhamento em família | ✓ | ✓ | ✓ |
| SMB / WebDAV | △ | ✓ | ✓ |
| Executar downloads remotos | ✓ | ✓ | ✓ |
| Vídeo ao vivo e gravação | ✓ | ✓ | ✓ |
| Acesso remoto / P2P direto | △ | △ | △ |

| Recursos do app | Android | iOS |
| --- | :---: | :---: |
| Backup automático de fotos e vídeos | ✓ | △ |
| Gerenciar álbuns | ✓ | ✓ |
| Velocidade de reprodução e compatibilidade de vídeo | ✓ | ✓ |
| Gerenciar arquivos | ✓ | ✓ |
| Busca no conteúdo dos documentos | ✓ | ✓ |
| Consulta offline | ✓ | ✓ |
| Sincronizar arquivos | ✓ | △ |
| Vários usuários e compartilhamento em família | ✓ | ✓ |
| Alternar entre vários NAS e contas | ✓ | ✓ |
| Iniciar downloads no NAS | ✓ | ✓ |
| Ver câmeras ao vivo e assistir a gravações | ✓ | ✓ |
| Acesso remoto / P2P direto | △ | △ |

**Fotos e vídeos prontos para reproduzir** Veja as Motion Photos do Android no iPhone e as Live Photos do iPhone no Android. Escolha a velocidade de reprodução. O FlashNAS adapta os vídeos ao aparelho para uma reprodução mais fluida. Com um toque, transforme a pasta aberta em álbum.

**△ Backup e sincronização no iPhone** O iOS define quando executar backups em segundo plano. A sincronização de arquivos pausa em segundo plano e continua ao reabrir o app. Nas duas plataformas, permita a leitura e a gravação nas pastas que deseja sincronizar.

**△ Compartilhamento de arquivos do Windows** Se o compartilhamento do Windows usar a porta 445, o SMB do FlashNAS ficará indisponível. O WebDAV continuará funcionando.

**△ P2P** O app tenta a rede local primeiro e depois o Tailcat, se estiver ativo. O Tailcat prioriza o P2P direto e pode retransmitir o tráfego criptografado por um servidor DERP público. Se necessário, o app muda automaticamente para outras conexões configuradas. Mantenha o NAS online. Depois que um administrador ativar o P2P, entre uma vez pelo Wi-Fi de casa ou importe um código de conexão completo de uma fonte confiável. Para IPv6 direto, as duas redes precisam se comunicar.

<details>
<summary>Componente · Origem · Licença</summary>

| Componente | Origem | Licença |
| --- | --- | --- |
| FFmpeg + FFprobe · macOS | [FFmpeg 6.0 + x264](../../components/ffmpeg/6.0-macos-arm64/) | GPL-3.0-or-later |
| FFmpeg + FFprobe · Windows | [Gyan 7.1 Essentials](../../components/ffmpeg/7.1-windows-x64/) | GPLv3 |
| ExifTool 13.45 | [ExifTool](https://exiftool.org/) | Artistic / GPL |
| ImageMagick · Windows | [ImageMagick 7.1.2-18 Q16-HDRI x64](https://github.com/ImageMagick/ImageMagick/releases/tag/7.1.2-18) | ImageMagick License |
| `vcomp140.dll` · Windows | [Microsoft C/C++ OpenMP 14.50.35719.0](../../components/README.md#windows-image-processing) | Microsoft |
| Syncthing 2.1.7 | [Syncthing](../../components/syncthing/2.1.7/) | MPL-2.0 |
| Gopeed 1.9.3 | [GopeedLab](../../components/gopeed/1.9.3/) | GPLv3 |
| go2rtc 1.9.14.5 | [AlexxIT 1.9.14 + FlashNAS · 6 correções](../../components/go2rtc/1.9.14.5/) | MIT |
| Tailcat | [Tailscale 0.8.0](https://github.com/tailscale/tailcat/releases/tag/v0.8.0) | BSD-3-Clause |
| ZeroNews 4.1.6 | [Download oficial · zeronews.cc](https://zeronews.cc/download) | [Comercial · ZeroNews](https://docs.zeronews.cc/faq/subscription/plan) |
| ngrok 3.39.13 | [Download oficial · bin.ngrok.com](https://ngrok.com/download) | [Comercial · ngrok](https://ngrok.com/tos) |
| cloudflared 2026.11.2 | [Cloudflare · GitHub](https://github.com/cloudflare/cloudflared/releases/tag/2026.11.2) | [Apache-2.0](https://github.com/cloudflare/cloudflared/blob/2026.11.2/LICENSE) |

No Windows, o FlashNAS usa o FFmpeg e o FFprobe da Gyan sem alterações. O arquivo `vcomp140.dll` adicionado para o ImageMagick é idêntico, byte a byte, ao do pacote de runtime x64 da Microsoft.

</details>

<a name="development"></a>
<a name="license"></a>

## Código-fonte e licença do aplicativo móvel

O código-fonte do aplicativo móvel é distribuído sob a licença [AGPL-3.0-only](https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE). O software do host tem uma licença separada.

[Software de terceiros e licenças](../../THIRD-PARTY.md) · [Android 5.0.7 · ZIP](../../versions/5.0.7/flashnas-mobile-5.0.7-source.zip) · [Debian ARM64 (EN)](../../docs/debian-arm64.md)

[FlashNAS Mobile](https://github.com/flashnas-tech/flashnas-mobile) · [support@flashnas.tech](mailto:support@flashnas.tech)
