# FlashNAS Releases

O FlashNAS transforma o computador da sua casa em um NAS. Pelo iPhone ou celular Android, você pode gerenciar arquivos, navegar pelos álbuns, reproduzir músicas e vídeos, fazer backup de fotos e vídeos e gerenciar compartilhamentos de rede, sincronização e câmeras. Os arquivos ficam na pasta que você escolher no computador.

<a name="install"></a>

**[Baixar](https://flashnas.tech/pt-BR/download/)** · [Site oficial](https://flashnas.tech/pt-BR/) · [▶ Assista à apresentação do FlashNAS](https://flashnas.tech/pt-BR/#overview) · [Tutoriais em vídeo](https://flashnas.tech/pt-BR/tutorials/)

<p align="center"><a href="https://flashnas.tech/pt-BR/#overview"><img src="https://flashnas.tech/media/overview-brand.webp" width="400" alt="FlashNAS — Small on purpose. Fast by design."></a></p>

<p align="center"><a href="../../README.md">English</a> · <a href="README.zh-Hans.md">简体中文</a> · <a href="README.zh-Hant.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.es.md">Español</a> · <a href="README.it.md">Italiano</a> · <strong>Português (Brasil)</strong> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.sv.md">Svenska</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

<a name="map"></a>

## Download e verificação

**[GitHub Releases](https://github.com/flashnas-tech/flashnas-releases/releases)** · [`manifests/`](../../manifests/main/) · [`catalog/`](../../catalog/) · [`bootstrap/`](../../bootstrap/main/)

No GitHub Releases, escolha o arquivo compatível com seu sistema operacional e com a arquitetura do processador. Após o download, compare a soma de verificação SHA-256 do arquivo com o valor indicado no manifesto da mesma versão. Se os valores forem diferentes, não instale o arquivo.

| Plataforma | Arquivos de instalação · 5.0.7 |
| --- | --- |
| Windows · x64 | [`FlashNAS-5.0.7-windows-x64.exe`](https://download.flashnas.tech/releases/FlashNAS-5.0.7-windows-x64.exe) |
| Debian 13 · ARM64 | [`FlashNAS-5.0.7-debian13-arm64.run`](https://download.flashnas.tech/releases/FlashNAS-5.0.7-debian13-arm64.run) + [`install-5.0.7-16.sh`](https://download.flashnas.tech/releases/install-5.0.7-16.sh) |

Nos comandos abaixo, substitua `FILE` pelo nome do arquivo baixado.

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
<summary>Versões anteriores · 2026-12-28</summary>

### Versões anteriores · [2026-12-28](https://github.com/flashnas-tech/flashnas-releases/tree/20261228)

- **macOS · Apple silicon · 5.0.0** `FlashNAS-5.0.0-macos-arm64.dmg` · [`macos-arm64.json`](https://github.com/flashnas-tech/flashnas-releases/blob/20261228/manifests/main/macos-arm64.json)<br>
  SHA-256 `3d5de34ebb4dca4818550481635b2b187c67c54d69336ef3a6da273aeeffcbdf`

- **Android · ARM64 · 5.0.1** `flashnas-5.0.1-android-arm64.apk` · [`android-arm64.json`](https://github.com/flashnas-tech/flashnas-releases/blob/20261228/manifests/main/android-arm64.json)<br>
  SHA-256 `e65f2b100ad27393e4404dfafdb73845407a609f1323f7fb53068ce48d59c4ab`

</details>

<a name="development"></a>
<a name="license"></a>

## Código-fonte e licença do aplicativo móvel

O código-fonte do aplicativo móvel é distribuído sob a licença AGPL-3.0-only. O software do host tem uma licença separada.

Os pacotes oficiais de instalação para dispositivos móveis e as compilações locais usam o mesmo código-fonte completo do cliente. Para compilar uma versão específica, faça o checkout da tag correspondente e siga as instruções incluídas nela.

**Assinatura do aplicativo** O repositório não contém as chaves nem os certificados de assinatura das versões oficiais. Assine o aplicativo com suas próprias credenciais antes de instalá-lo. No Android, atualizar uma instalação existente requer uma assinatura compatível. No iOS, a instalação em um dispositivo físico também requer um perfil de provisionamento correspondente.

[Android 5.0.1 · `android-v5.0.1`](https://github.com/flashnas-tech/flashnas-mobile/tree/android-v5.0.1) · [`android-release/README.md`](https://github.com/flashnas-tech/flashnas-mobile/blob/android-v5.0.1/android-release/README.md) · [AGPL-3.0-only](https://github.com/flashnas-tech/flashnas-mobile/blob/android-v5.0.1/LICENSE) · [`THIRD-PARTY.md`](https://github.com/flashnas-tech/flashnas-mobile/blob/android-v5.0.1/THIRD-PARTY.md)

[FlashNAS Mobile](https://github.com/flashnas-tech/flashnas-mobile) · [support@flashnas.tech](mailto:support@flashnas.tech)
