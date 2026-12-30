# FlashNAS Releases

FlashNAS로 집에 있는 컴퓨터를 NAS로 사용할 수 있습니다. iPhone이나 Android 휴대폰에서 파일 관리, 앨범 탐색, 음악 및 동영상 재생, 사진과 동영상 백업을 할 수 있으며 네트워크 공유, 동기화, 카메라도 관리할 수 있습니다. 파일은 컴퓨터에서 지정한 폴더에 저장됩니다.

<a name="install"></a>

**[다운로드](https://flashnas.tech/ko/download/)** · [공식 웹사이트](https://flashnas.tech/ko/) · [▶ FlashNAS 소개 영상 보기](https://flashnas.tech/ko/#overview) · [동영상 튜토리얼](https://flashnas.tech/ko/tutorials/)

<p align="center"><a href="https://flashnas.tech/ko/#overview"><img src="https://flashnas.tech/media/overview-brand.webp" width="400" alt="FlashNAS — Small on purpose. Fast by design."></a></p>

<p align="center"><a href="../../README.md">English</a> · <a href="README.zh-Hans.md">简体中文</a> · <a href="README.zh-Hant.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <strong>한국어</strong> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.es.md">Español</a> · <a href="README.it.md">Italiano</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.sv.md">Svenska</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

<a name="map"></a>

## 다운로드 및 검증

**[GitHub Releases](https://github.com/flashnas-tech/flashnas-releases/releases)** · [`manifests/`](../../manifests/main/) · [`catalog/`](../../catalog/) · [`bootstrap/`](../../bootstrap/main/)

GitHub Releases에서 운영 체제와 프로세서 아키텍처에 맞는 파일을 선택하세요. 다운로드한 파일의 SHA-256 해시값을 같은 릴리스의 매니페스트에 기재된 값과 비교하세요. 값이 다르면 설치하지 마세요.

| 플랫폼 | 설치 파일 · 5.0.7 |
| --- | --- |
| Windows · x64 | [`FlashNAS-5.0.7-windows-x64.exe`](https://download.flashnas.tech/releases/FlashNAS-5.0.7-windows-x64.exe) |
| Debian 13 · ARM64 | [`FlashNAS-5.0.7-debian13-arm64.run`](https://download.flashnas.tech/releases/FlashNAS-5.0.7-debian13-arm64.run) + [`install-5.0.7-16.sh`](https://download.flashnas.tech/releases/install-5.0.7-16.sh) |

아래 명령에서 `FILE`을 다운로드한 파일 이름으로 바꾸세요.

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
<summary>이전 릴리스 · 2026-12-28</summary>

### 이전 릴리스 · [2026-12-28](https://github.com/flashnas-tech/flashnas-releases/tree/20261228)

- **macOS · Apple silicon · 5.0.0** `FlashNAS-5.0.0-macos-arm64.dmg` · [`macos-arm64.json`](https://github.com/flashnas-tech/flashnas-releases/blob/20261228/manifests/main/macos-arm64.json)<br>
  SHA-256 `3d5de34ebb4dca4818550481635b2b187c67c54d69336ef3a6da273aeeffcbdf`

- **Android · ARM64 · 5.0.1** `flashnas-5.0.1-android-arm64.apk` · [`android-arm64.json`](https://github.com/flashnas-tech/flashnas-releases/blob/20261228/manifests/main/android-arm64.json)<br>
  SHA-256 `e65f2b100ad27393e4404dfafdb73845407a609f1323f7fb53068ce48d59c4ab`

</details>

<a name="development"></a>
<a name="license"></a>

## 모바일 소스 코드 및 라이선스

모바일 소스 코드에는 AGPL-3.0-only 라이선스가 적용됩니다. 호스트 소프트웨어에는 별도 라이선스가 적용됩니다.

공식 모바일 설치 패키지와 로컬 빌드는 동일한 클라이언트 소스 코드 전체를 사용합니다. 특정 릴리스를 빌드하려면 해당 태그를 체크아웃한 뒤 태그에 포함된 안내를 따르세요.

**앱 서명** 저장소에는 공식 릴리스의 서명 키나 인증서가 포함되어 있지 않습니다. 본인의 서명 자격 증명으로 앱에 서명한 후 설치하세요. Android에서 기존 앱을 업데이트하려면 호환되는 서명이 필요합니다. iOS 실기기에 설치하려면 일치하는 프로비저닝 프로파일도 필요합니다.

[Android 5.0.1 · `android-v5.0.1`](https://github.com/flashnas-tech/flashnas-mobile/tree/android-v5.0.1) · [`android-release/README.md`](https://github.com/flashnas-tech/flashnas-mobile/blob/android-v5.0.1/android-release/README.md) · [AGPL-3.0-only](https://github.com/flashnas-tech/flashnas-mobile/blob/android-v5.0.1/LICENSE) · [`THIRD-PARTY.md`](https://github.com/flashnas-tech/flashnas-mobile/blob/android-v5.0.1/THIRD-PARTY.md)

[FlashNAS Mobile](https://github.com/flashnas-tech/flashnas-mobile) · [support@flashnas.tech](mailto:support@flashnas.tech)
