# FFmpeg and FFprobe 7.1 · Windows x64

FlashNAS uses [Gyan’s 7.1 Essentials build](https://github.com/GyanD/codexffmpeg/releases/tag/7.1) under the [GNU GPL v3](COPYING.GPLv3.txt). Both executables match the files in [Gyan’s original ZIP](https://github.com/GyanD/codexffmpeg/releases/download/7.1/ffmpeg-7.1-essentials_build.zip) byte for byte.

## Source and build information

[Download the FFmpeg source archive](https://download.flashnas.tech/releases/ffmpeg-7.1-windows-x64-sources.zip) · 16,033,244 bytes

The archive contains [FFmpeg revision `b08d7969c5`](https://github.com/FFmpeg/FFmpeg/commit/b08d7969c550a804a59511c7b83f2dd8cc0499b8), the configuration for both programs, Gyan’s build report and the license notices.

[Browse upstream library sources by version](LIBRARIES.md) · [Request source materials](mailto:support@flashnas.tech?subject=FFmpeg%207.1%20Essentials%20Windows%20x64)

The archive and library index do not include every external dependency or the full build scripts and patch history for these binaries.

## SHA-256 checksums

| File | SHA-256 |
| --- | --- |
| `ffmpeg-7.1-essentials_build.zip` | `fa7d4d7e795db0e2503f49f105f46ed5852386f0cfdd819899be3b65ebde24fc` |
| `ffmpeg.exe` | `2ce797a0f88d7f067180338fb227f7b1928ea727bd9a4d7a1d022f7c52af71a3` |
| `ffprobe.exe` | `436bf02524d50135ed9965b90d1e0ad7f26c5c236132613a2edb87ef8b6873d0` |
| `ffmpeg-7.1-windows-x64.zip` | `c444b17e1385300cbc54999533877d970563e7179d8f2a9607b0b7bf4f3514b1` |
| `ffmpeg-7.1-windows-x64-sources.zip` | `2e1cb375082ebc9dcdfd55527bff7248798f144961a19079c23d980bbc158835` |

<details>
<summary>Configuration embedded in both executables</summary>

```text
--enable-gpl --enable-version3 --enable-static --disable-w32threads --disable-autodetect --enable-fontconfig --enable-iconv --enable-gnutls --enable-libxml2 --enable-gmp --enable-bzlib --enable-lzma --enable-zlib --enable-libsrt --enable-libssh --enable-libzmq --enable-avisynth --enable-sdl2 --enable-libwebp --enable-libx264 --enable-libx265 --enable-libxvid --enable-libaom --enable-libopenjpeg --enable-libvpx --enable-mediafoundation --enable-libass --enable-libfreetype --enable-libfribidi --enable-libharfbuzz --enable-libvidstab --enable-libvmaf --enable-libzimg --enable-amf --enable-cuda-llvm --enable-cuvid --enable-dxva2 --enable-d3d11va --enable-d3d12va --enable-ffnvcodec --enable-libvpl --enable-nvdec --enable-nvenc --enable-vaapi --enable-libgme --enable-libopenmpt --enable-libopencore-amrwb --enable-libmp3lame --enable-libtheora --enable-libvo-amrwbenc --enable-libgsm --enable-libopencore-amrnb --enable-libopus --enable-libspeex --enable-libvorbis --enable-librubberband
```

</details>
