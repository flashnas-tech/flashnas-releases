# FlashNAS 5.0.7 · Components and notices

[Licensing overview](../THIRD-PARTY.md) · [Android notices](https://github.com/flashnas-tech/flashnas-mobile/blob/android-v5.0.7/THIRD-PARTY.md) · [Android build instructions](https://github.com/flashnas-tech/flashnas-mobile/blob/android-v5.0.7/client/README.md)

## Host media tools

| Tool | Distribution | License and source |
| --- | --- | --- |
| FFmpeg and FFprobe | Apple silicon, 6.0 with x264 | [GPLv3 or later · source and build script](ffmpeg/6.0-macos-arm64/) |
| FFmpeg and FFprobe | Windows x64, Gyan 7.1 Essentials | [GPLv3 · source and configuration](ffmpeg/7.1-windows-x64/) |
| [ExifTool](https://exiftool.org/) | macOS and Windows, 13.45 | [Perl terms](https://dev.perl.org/licenses/), Artistic License or GPL. Windows Perl runtime notices are in the license archive. |
| [ImageMagick](https://imagemagick.org/) | Windows, 7.1.2-18-1 | [ImageMagick License](https://imagemagick.org/license/) and delegate notices |

Debian 13 (Trixie) ARM64 uses system packages for these tools. See [installation and system changes](../docs/debian-arm64.md). macOS also uses the system utility `sips`.

## On-demand host components

| Component | Purpose | Origin and license |
| --- | --- | --- |
| [Syncthing 2.1.7](syncthing/2.1.7/) | Folder sync | Syncthing project · MPL-2.0 |
| [Gopeed 1.9.3](gopeed/1.9.3/) | Downloads | GopeedLab · upstream executables · GPLv3 |
| [go2rtc 1.9.14.5](go2rtc/1.9.14.5/) | Camera streams | AlexxIT/go2rtc 1.9.14 with six FlashNAS patches · MIT |
| [Tailcat](https://github.com/tailscale/tailcat/tree/b9491c13c63925af4119aca70bd21b1691ff3d5b) | Peer-to-peer connections | Tailscale · BSD-3-Clause. Desktop component 0.8.1 uses upstream 0.8.0. [Linux ARM64 upstream build](https://github.com/tailscale/tailcat/releases/tag/v0.8.0). |

## Independent remote access providers

[Cloudflare Tunnel](https://github.com/cloudflare/cloudflared) uses the Apache-2.0 cloudflared client. [ngrok](https://ngrok.com/tos) and [ZeroNews](https://zeronews.cc/download) distribute their own agents. Each provider sets its own service terms.

## Platform license archives

- [license-linux-arm64-5.0.7.zip](https://download.flashnas.tech/releases/license-linux-arm64-5.0.7.zip)
  SHA-256: `39d1985e882003512a6ef3a6880f53d5d4a221f185ef8ec764bcfd9b2218480a`
- [license-macos-arm64-5.0.7.zip](https://download.flashnas.tech/releases/license-macos-arm64-5.0.7.zip)
  SHA-256: `dac5fe081121bdcead263149512450567cf95e17e9fb6b19349a2d6a724fcc06`
- [license-windows-x64-5.0.7.zip](https://download.flashnas.tech/releases/license-windows-x64-5.0.7.zip)
  SHA-256: `a5f60ce86ba2c27661226205cfed20063f99262a1a0962f0a0c8af6c5007e863`
