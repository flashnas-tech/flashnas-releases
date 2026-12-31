# FlashNAS 5.0.7 · Components and notices

[Licensing overview](../THIRD-PARTY.md) · [Android notices](https://github.com/flashnas-tech/flashnas-mobile/blob/android-v5.0.7/THIRD-PARTY.md) · [Android build instructions](https://github.com/flashnas-tech/flashnas-mobile/blob/android-v5.0.7/client/README.md)

## Host media tools

| Tool | Distribution | License and source |
| --- | --- | --- |
| FFmpeg and FFprobe | Apple silicon, 6.0 with x264 | [GPLv3 or later · source and build script](ffmpeg/6.0-macos-arm64/) |
| FFmpeg and FFprobe | Windows x64, Gyan 7.1 Essentials | [GPLv3 · source and configuration](ffmpeg/7.1-windows-x64/) |
| [ExifTool](https://exiftool.org/) | macOS and Windows, 13.45 | [Perl terms](https://dev.perl.org/licenses/), Artistic License or GPL. Windows Perl runtime notices are in the license archive. |
| [ImageMagick](https://imagemagick.org/) | Windows, 7.1.2-18-1 | [ImageMagick License](https://imagemagick.org/license/) and delegate notices |
| Microsoft C/C++ OpenMP Runtime | Windows x64, 14.50.35719.0 | [Microsoft runtime](https://learn.microsoft.com/en-us/cpp/parallel/openmp/reference/openmp-library-reference) · separate Microsoft terms |

Debian 13 (Trixie) ARM64 uses system packages for these tools. See [installation and system changes](../docs/debian-arm64.md). macOS also uses the system utility `sips`.

### Windows image processing

FlashNAS packages the [ImageMagick 7.1.2-18 portable Q16-HDRI x64 release](https://github.com/ImageMagick/ImageMagick/releases/tag/7.1.2-18) as revision `7.1.2-18-1`. All 13 upstream files match byte for byte. FlashNAS adds its package manifest and `vcomp140.dll`, which `magick.exe` loads for parallel processing.

The DLL identifies Microsoft Corporation as its publisher. It is separate from the ImageMagick distribution and license. Its original installer and the applicable redistribution grant have not been independently confirmed. See [Microsoft’s redistribution guidance](https://learn.microsoft.com/en-us/cpp/windows/redistributing-visual-cpp-files).

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| `vcomp140.dll` | 213,064 | `31af29c03643f8396a6f26bcd601c6369d26493d7d78b714827ab2801bd284c7` |
| `imagemagick-7.1.2-18-1-windows-x64.zip` | 12,291,740 | `a4d236fae223f92b0222aa6fb3769c4abb90dd92aad37b54bdf58fa74790f0c1` |

## On-demand host components

| Component | Purpose | Origin and license |
| --- | --- | --- |
| [Syncthing 2.1.7](syncthing/2.1.7/) | Folder sync | Syncthing project · MPL-2.0 |
| [Gopeed 1.9.3](gopeed/1.9.3/) | Downloads | GopeedLab · upstream executables · GPLv3 |
| [go2rtc 1.9.14.5](go2rtc/1.9.14.5/) | Camera streams | AlexxIT/go2rtc 1.9.14 with six FlashNAS patches · MIT |
| [Tailcat](https://github.com/tailscale/tailcat/tree/b9491c13c63925af4119aca70bd21b1691ff3d5b) | Peer-to-peer connections | Tailscale · BSD-3-Clause. Desktop component 0.8.1 uses upstream 0.8.0. [Linux ARM64 upstream build](https://github.com/tailscale/tailcat/releases/tag/v0.8.0). |

## Independent remote access providers

FlashNAS downloads ZeroNews and ngrok directly from their official distribution servers. The cloudflared client comes from Cloudflare’s GitHub releases. Each provider sets its own service terms.

| Component | Origin | License |
| --- | --- | --- |
| ZeroNews 4.1.6 | [Official download · zeronews.cc](https://zeronews.cc/download) | [Commercial · ZeroNews](https://docs.zeronews.cc/faq/subscription/plan) |
| ngrok 3.39.13 | [Official download · bin.ngrok.com](https://ngrok.com/download) | [Commercial · ngrok](https://ngrok.com/tos) |
| cloudflared 2026.11.2 | [Cloudflare · GitHub](https://github.com/cloudflare/cloudflared/releases/tag/2026.11.2) | [Apache-2.0](https://github.com/cloudflare/cloudflared/blob/2026.11.2/LICENSE) |

## Platform license archives

- [license-linux-arm64-5.0.7.zip](https://download.flashnas.tech/releases/license-linux-arm64-5.0.7.zip)
  SHA-256: `39d1985e882003512a6ef3a6880f53d5d4a221f185ef8ec764bcfd9b2218480a`
- [license-macos-arm64-5.0.7.zip](https://download.flashnas.tech/releases/license-macos-arm64-5.0.7.zip)
  SHA-256: `dac5fe081121bdcead263149512450567cf95e17e9fb6b19349a2d6a724fcc06`
- [license-windows-x64-5.0.7.zip](https://download.flashnas.tech/releases/license-windows-x64-5.0.7.zip)
  SHA-256: `a5f60ce86ba2c27661226205cfed20063f99262a1a0962f0a0c8af6c5007e863`
