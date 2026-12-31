# FlashNAS Releases

FlashNAS로 집에 있는 컴퓨터를 NAS로 사용할 수 있습니다. iPhone이나 Android 휴대폰에서 파일 관리, 앨범 탐색, 음악 및 동영상 재생, 사진과 동영상 백업을 할 수 있으며 네트워크 공유, 동기화, 카메라도 관리할 수 있습니다. 파일은 컴퓨터에서 지정한 폴더에 저장됩니다.

**[최신 릴리스](https://github.com/flashnas-tech/flashnas-releases/releases/latest)** · [공식 웹사이트](https://flashnas.tech/ko/) · [동영상 튜토리얼](https://flashnas.tech/ko/tutorials/)

<p align="center"><a href="https://flashnas.tech/ko/#overview"><img src="https://flashnas.tech/media/overview-brand.webp" width="400" alt="FlashNAS — Small on purpose. Fast by design."></a></p>

<p align="center"><a href="../../README.md">English</a> · <a href="README.zh-Hans.md">简体中文</a> · <a href="README.zh-Hant.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <strong>한국어</strong> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.es.md">Español</a> · <a href="README.it.md">Italiano</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.sv.md">Svenska</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

## 다운로드 및 설치 · v5.0.7

| 기기 | 설치 파일 | 추가 다운로드 | 첫 다운로드 합계 | 압축 해제 후 |
| --- | ---: | ---: | ---: | ---: |
| Mac · Apple silicon | [DMG · 32.38 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-macos-arm64.dmg) | 48.35 MB | **80.73 MB** | 209.84 MB |
| Windows x64 | [EXE · 21.61 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-windows-x64.exe) | 105.27 MB | **126.88 MB** | 371.19 MB |
| Debian 13 (Trixie) ARM64 | [SH · 42 KB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/install-5.0.7-16.sh) + [RUN · 31.07 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-debian13-arm64.run) | 22.89 MB + APT | **54.01 MB** + APT | 137.83 MB + APT |
| Android ARM64 | [APK · 29.50 MB](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/flashnas-5.0.7-android-arm64.apk) | — | **29.50 MB** | 71.28 MB |

압축 해제 크기는 프로그램 파일 기준이며 실제 사용량은 환경에 따라 다릅니다.

**SHA-256** · [Windows / Debian](../../versions/5.0.7/SHA256SUMS) · [macOS / Android](../../versions/5.0.7/SHA256SUMS-macOS-Android)

- **macOS** — 디스크 이미지를 열고 FlashNAS를 응용 프로그램으로 드래그하세요. 서명과 Apple 공증을 마쳤습니다.
- **Windows** — 서명되지 않은 설치 파일이므로 실행 전에 SHA-256을 확인하세요.
- **Android** — APK를 열고 설치를 누르세요.

### Debian 13 (Trixie) · ARM64

**온라인 설치 · 스크립트만 다운로드**

```sh
sudo bash ./install-5.0.7-16.sh
```

**로컬 설치 · 두 파일을 같은 폴더에 저장**

```sh
sudo bash ./install-5.0.7-16.sh --local ./FlashNAS-5.0.7-debian13-arm64.run
```

스크립트가 필요하면 설치 파일을 다운로드하고 검증합니다. 두 방식 모두 APT를 사용할 수 있습니다. 새로 설치하면 서버가 root로 실행됩니다.

**APT** · `ffmpeg` · `imagemagick` · `imagemagick-7.q16` · `libimage-exiftool-perl`

### 미디어 도구 및 타사 라이선스 고지

| 구성 요소 | macOS | Windows | Debian |
| --- | ---: | ---: | ---: |
| 동영상 처리 · FFmpeg + FFprobe | 20.29 MB | 62.41 MB | APT |
| 사진 메타데이터 · ExifTool | 8.98 MB | 10.90 MB | APT |
| 이미지 변환 | sips | ImageMagick · 12.29 MB | APT |
| 타사 라이선스 고지 | 0.09 MB | 0.64 MB | 35 KB · .run |

Mac과 Windows에서는 설치 중에 다운로드하며 Debian 설치 파일에는 포함되어 있습니다. 세 플랫폼 모두 FlashNAS 업데이트 시 필요에 따라 갱신합니다.

### 필요할 때 다운로드

| 기능 | 구성 요소 | macOS | Windows | Debian |
| --- | --- | ---: | ---: | ---: |
| 파일 동기화 | Syncthing | 13.33 MB | 14.24 MB | 12.84 MB |
| 카메라 실시간 영상 및 녹화 | go2rtc + FlashNAS Camera Management | 7.11 MB | 7.73 MB | 13.80 MB |
| 원격 다운로드 실행 | Gopeed + Remote Downloader | 39.81 MB | 40.39 MB | 38.80 MB |
| 원격 접속 / P2P 직접 연결 | Tailcat | 7.06 MB | 7.67 MB | 7.08 MB |
| 원격 접속 | [ZeroNews](https://zeronews.cc/download) | 7.20 MB | 7.85 MB | 19.15 MB |
| 원격 접속 | [ngrok](https://ngrok.com/download) | 11.39 MB | 12.34 MB | 11.09 MB |
| 원격 접속 | [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/get-started/) (cloudflared) | 19.89 MB | 55.47 MB | 37.82 MB |

Cloudflare Tunnel을 사용하려면 본인의 Cloudflare 계정에서 도메인과 터널을 설정한 후 FlashNAS에 터널 토큰을 입력하세요.

공유 구성 요소는 한 번만 다운로드합니다.

## 기능

✓ 지원 · △ 조건부 지원

| NAS 호스트 기능 | Windows | macOS | Linux |
| --- | :---: | :---: | :---: |
| NAS 호스트 | ✓ | ✓ | ✓ |
| 사진 및 동영상 백업 받기 | ✓ | ✓ | ✓ |
| 앨범 및 파일 저장 | ✓ | ✓ | ✓ |
| 본문 검색용 색인 생성 | ✓ | ✓ | ✓ |
| 파일 동기화 | ✓ | ✓ | ✓ |
| 여러 사용자 및 가족 공유 | ✓ | ✓ | ✓ |
| SMB / WebDAV | △ | ✓ | ✓ |
| 원격 다운로드 실행 | ✓ | ✓ | ✓ |
| 카메라 실시간 영상 및 녹화 | ✓ | ✓ | ✓ |
| 원격 접속 / P2P 직접 연결 | △ | △ | △ |

| 앱 기능 | Android | iOS |
| --- | :---: | :---: |
| 사진 및 동영상 자동 백업 | ✓ | △ |
| 앨범 관리 | ✓ | ✓ |
| 동영상 배속 및 호환 재생 | ✓ | ✓ |
| 파일 관리 | ✓ | ✓ |
| 본문 검색 | ✓ | ✓ |
| 오프라인 탐색 | ✓ | ✓ |
| 파일 동기화 | ✓ | △ |
| 여러 사용자 및 가족 공유 | ✓ | ✓ |
| 여러 NAS 및 계정 전환 | ✓ | ✓ |
| NAS에서 다운로드 시작 | ✓ | ✓ |
| 카메라 실시간 보기 및 녹화 재생 | ✓ | ✓ |
| 원격 접속 / P2P 직접 연결 | △ | △ |

**사진과 동영상을 바로 재생하세요** Android의 모션 포토(Motion Photos)는 iPhone에서, iPhone의 Live Photos는 Android에서 재생할 수 있습니다. 원하는 재생 속도를 선택하세요. FlashNAS가 기기에 맞게 재생 방식을 조정해 동영상을 더 부드럽게 보여 줍니다. 보고 있는 폴더를 한 번의 탭으로 앨범으로 만들 수 있습니다.

**△ iPhone 백업 및 동기화** 백그라운드 자동 백업 시점은 iOS가 결정합니다. 파일 동기화는 백그라운드에서 일시 중지되며 앱을 다시 열면 재개됩니다. 두 플랫폼 모두 동기화할 폴더에 읽기 및 쓰기 권한을 허용해야 합니다.

**△ Windows 파일 공유** Windows 파일 공유가 445번 포트를 사용하면 FlashNAS의 SMB를 사용할 수 없습니다. WebDAV는 계속 사용할 수 있습니다.

**△ P2P** 앱은 먼저 로컬 네트워크로 연결을 시도한 다음 활성화된 Tailcat을 사용합니다. Tailcat은 P2P 직접 연결을 우선하며 필요하면 공개 DERP 서버를 통해 암호화된 데이터를 중계할 수 있습니다. 그래도 연결되지 않으면 설정한 다른 경로로 자동 전환됩니다. NAS를 온라인으로 유지하세요. 관리자가 P2P를 켠 후 집 Wi-Fi에서 한 번 로그인하거나 신뢰할 수 있는 출처에서 받은 전체 연결 코드를 가져오세요. IPv6 직접 연결은 두 네트워크가 서로 통신할 수 있어야 합니다.

## 구성 요소 · 출처 · 라이선스

| 구성 요소 | 출처 | 라이선스 |
| --- | --- | --- |
| FFmpeg + FFprobe · macOS | [FFmpeg 6.0 + x264](../../components/ffmpeg/6.0-macos-arm64/) | GPL-3.0-or-later |
| FFmpeg + FFprobe · Windows | [Gyan 7.1 Essentials](../../components/ffmpeg/7.1-windows-x64/) | GPLv3 |
| ExifTool 13.45 | [ExifTool](https://exiftool.org/) | Artistic / GPL |
| ImageMagick · Windows | [ImageMagick 7.1.2-18 Q16-HDRI x64](https://github.com/ImageMagick/ImageMagick/releases/tag/7.1.2-18) | ImageMagick License |
| `vcomp140.dll` · Windows | [Microsoft C/C++ OpenMP 14.50.35719.0](../../components/README.md#windows-image-processing) | Microsoft |
| Syncthing 2.1.7 | [Syncthing](../../components/syncthing/2.1.7/) | MPL-2.0 |
| Gopeed 1.9.3 | [GopeedLab](../../components/gopeed/1.9.3/) | GPLv3 |
| go2rtc 1.9.14.5 | [AlexxIT 1.9.14 + FlashNAS · 6 개 패치](../../components/go2rtc/1.9.14.5/) | MIT |
| Tailcat | [Tailscale 0.8.0](https://github.com/tailscale/tailcat/releases/tag/v0.8.0) | BSD-3-Clause |

<a name="development"></a>
<a name="license"></a>

## 모바일 소스 코드 및 라이선스

모바일 소스 코드에는 [AGPL-3.0-only](https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE) 라이선스가 적용됩니다. 호스트 소프트웨어에는 별도 라이선스가 적용됩니다.

[타사 소프트웨어 및 라이선스](../../THIRD-PARTY.md) · [Android 5.0.7 · ZIP](../../versions/5.0.7/flashnas-mobile-5.0.7-source.zip) · [Debian ARM64 (EN)](../../docs/debian-arm64.md)

[FlashNAS Mobile](https://github.com/flashnas-tech/flashnas-mobile) · [support@flashnas.tech](mailto:support@flashnas.tech)
