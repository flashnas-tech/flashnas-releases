# Upstream libraries · Gyan 7.1 Essentials for Windows x64

[FFmpeg source and configuration](README.md) · [Gyan’s original build](https://github.com/GyanD/codexffmpeg/releases/tag/7.1)

These links point to upstream source archives selected using Gyan’s version report. A version match alone cannot establish which patches or build options were applied. The checksums below identify the downloaded archives. Hosting services may regenerate archives with different checksums.

- **OpenCORE AMR** supplies both AMR-NB and AMR-WB from one source archive.
- **x264** reports revision `r3192 c24e06c` in the executable.
- **x265** is listed as `4.0-6-ga009ec077` in the report. The executable contains `4.0+6-a069836f3`. The link follows the report. The two revisions have not been verified as equivalent.
- **Xvid** uses Debian’s mirror of the original source archive.

The version report omits some libraries enabled in the configuration, including iconv, libxml2 and fontconfig. This index covers only the entries with reported versions.

| Library | Gyan version | Upstream source |
| --- | --- | --- |
| AMF | `v1.4.34-6-g3db6164` | [3db6164](https://codeload.github.com/GPUOpen-LibrariesAndSDKs/AMF/tar.gz/3db6164) |
| aom | `v3.10.0-110-g3817481261` | [3817481261](https://aomedia.googlesource.com/aom/+archive/3817481261.tar.gz) |
| AviSynthPlus | `v3.7.3-75-gc6649361` | [c6649361](https://codeload.github.com/AviSynth/AviSynthPlus/tar.gz/c6649361) |
| ffnvcodec | `n12.2.72.0-1-g9934f17` | [9934f17](https://codeload.github.com/FFmpeg/nv-codec-headers/tar.gz/9934f17) |
| freetype | `VER-2-13-3` | [VER-2-13-3](https://codeload.github.com/freetype/freetype/tar.gz/VER-2-13-3) |
| fribidi | `v1.0.16` | [v1.0.16](https://codeload.github.com/fribidi/fribidi/tar.gz/v1.0.16) |
| gsm | `1.0.22` | [1.0.22](https://www.quut.com/gsm/gsm-1.0.22.tar.gz) |
| harfbuzz | `10.0.1-1-gc7ef6a2e` | [c7ef6a2e](https://codeload.github.com/harfbuzz/harfbuzz/tar.gz/c7ef6a2e) |
| lame | `3.100` | [3.100](https://downloads.sourceforge.net/project/lame/lame/3.100/lame-3.100.tar.gz) |
| libass | `0.17.3-32-g5298859` | [5298859](https://codeload.github.com/libass/libass/tar.gz/5298859) |
| libgme | `0.6.3` | [0.6.3](https://codeload.github.com/libgme/game-music-emu/tar.gz/0.6.3) |
| OpenCORE AMR-NB and AMR-WB | `0.1.6` | [0.1.6](https://downloads.sourceforge.net/project/opencore-amr/opencore-amr/opencore-amr-0.1.6.tar.gz) |
| libssh | `0.11.1` | [0.11.1](https://www.libssh.org/files/0.11/libssh-0.11.1.tar.xz) |
| libtheora | `1.1.1` | [1.1.1](https://downloads.xiph.org/releases/theora/libtheora-1.1.1.tar.xz) |
| libwebp | `v1.4.0-97-g220ee529` | [220ee529](https://codeload.github.com/webmproject/libwebp/tar.gz/220ee529) |
| oneVPL | `2.13` | [v2.13.0](https://codeload.github.com/intel/libvpl/tar.gz/v2.13.0) |
| openmpt | `libopenmpt-0.6.19-9-g1a29ac622` | [1a29ac622](https://codeload.github.com/OpenMPT/openmpt/tar.gz/1a29ac622) |
| opus | `v1.5.2-21-gff6dea5e` | [ff6dea5e](https://codeload.github.com/xiph/opus/tar.gz/ff6dea5e) |
| rubberband | `v1.8.1` | [v1.8.1](https://codeload.github.com/breakfastquay/rubberband/tar.gz/v1.8.1) |
| SDL | `prerelease-2.29.2-377-g1edaad172` | [1edaad172](https://codeload.github.com/libsdl-org/SDL/tar.gz/1edaad172) |
| speex | `Speex-1.2.1-28-g1de1260` | [1de1260](https://codeload.github.com/xiph/speex/tar.gz/1de1260) |
| srt | `v1.5.4-rc.0-11-ga7b3711` | [a7b3711](https://codeload.github.com/Haivision/srt/tar.gz/a7b3711) |
| VAAPI | `2.23.0.` | [2.23.0](https://codeload.github.com/intel/libva/tar.gz/2.23.0) |
| vidstab | `v1.1.1-13-g8dff7ad` | [8dff7ad](https://codeload.github.com/georgmartius/vid.stab/tar.gz/8dff7ad) |
| vmaf | `v3.0.0-95-gd95b69e0` | [d95b69e0](https://codeload.github.com/Netflix/vmaf/tar.gz/d95b69e0) |
| vo-amrwbenc | `0.1.3` | [0.1.3](https://downloads.sourceforge.net/project/opencore-amr/vo-amrwbenc/vo-amrwbenc-0.1.3.tar.gz) |
| vorbis | `v1.3.7-10-g84c02369` | [84c02369](https://codeload.github.com/xiph/vorbis/tar.gz/84c02369) |
| vpx | `v1.14.1-371-g32de9c2be` | [32de9c2be](https://codeload.github.com/webmproject/libvpx/tar.gz/32de9c2be) |
| x264 | `v0.164.3192` | [c24e06c](https://codeload.github.com/mirror/x264/tar.gz/c24e06c) |
| x265 | `4.0-6-ga009ec077` | [a009ec077](https://bitbucket.org/multicoreware/x265_git/get/a009ec077.tar.gz) |
| xvid | `v1.3.7` | [1.3.7](https://deb.debian.org/debian/pool/main/x/xvidcore/xvidcore_1.3.7.orig.tar.bz2) |
| zeromq | `4.3.5` | [v4.3.5](https://codeload.github.com/zeromq/libzmq/tar.gz/v4.3.5) |
| zimg | `release-3.0.5-150-g7143181` | [7143181](https://codeload.github.com/sekrit-twc/zimg/tar.gz/7143181) |

<details>
<summary>SHA-256 of each downloaded archive, by library</summary>

```text
fcfc71d082ae17c9d963f049e1942c6986b3849f97a05bfdceb72fea451c093a  AMF
bdabc432dae6df243fa77df1a3ad377441f7006badc1cb2d288fe1cd76d10e5b  aom
c21db942e207b499861ceb83e27cb5ceb5f220f1d63336f8fa34ce994407d2fc  AviSynthPlus
44e9429c338d047a9baa325128459299e5fb85dc3909a955158347e42354291d  ffnvcodec
bc5c898e4756d373e0d991bab053036c5eb2aa7c0d5c67e8662ddc6da40c4103  freetype
5a1d187a33daa58fcee2ad77f0eb9d136dd6fa4096239199ba31e850d397e8a8  fribidi
f0072e91f6bb85a878b2f6dbf4a0b7c850c4deb8049d554c65340b3bf69df0ac  gsm
1fdf4ffbc45bb2451c8c20cc9a37141c76087be90f24d6030e0c465393f152ca  harfbuzz
ddfe36cab873794038ae2c1210557ad34857a4b6bdc515785d1da9e175b1da1e  lame
b5c0154b9c22c6fc3e8a084f851f5441cd902a53ab77e878efac2c74fa82b4df  libass
4c5a7614acaea44e5cb1423817d2889deb82674ddbc4e3e1291614304b86fca0  libgme
483eb4061088e2b34b358e47540b5d495a96cd468e361050fae615b1809dc4a1  OpenCORE AMR-NB and AMR-WB
14b7dcc72e91e08151c58b981a7b570ab2663f630e7d2837645d5a9c612c1b79  libssh
f36da409947aa2b3dcc6af0a8c2e3144bc19db2ed547d64e9171c59c66561c61  libtheora
e0a01f65ac7c8d3240cb7b52631ed7476c638622146335e6e52303c8395a38d2  libwebp
1c740e2b58f7853f56b618bdb7d4a7e5d37f8c1a9b30105a0b79ba80873e1cbd  oneVPL
612f250120424e350b76ef3eb286030dff1b85c094b02314a3d885bb96817bd2  openmpt
56e0fc7d33cf8b51b5bca99f732f516fe5aa8da672b672dd7cbb354d300583d0  opus
b69e99ef9458644285a80325403f9deef47515933017b16996d36110a277e2eb  rubberband
ceecd71d77e6542f30a1e582ee3ca633853a558a0b57fa4559df3c435d69a4fc  SDL
b71ee8327820ba579b046d9bd536cc98b6eb2bec190e5a87154a5aba9109ebf1  speex
586d05e9418437feb4f623bae5f1810d4d595f0733a4911cd96b227b36ffd07a  srt
b10aceb30e93ddf13b2030eb70079574ba437be9b3b76065caf28a72c07e23e7  VAAPI
775256c923a7d9ef0f53274ffa16204169fa8fbc00bf85f9acbebd6bf1bb42b9  vidstab
3bc471f5c520b97643ae0fea8fe1cacdd589eed76fc239075e42a751f1f3713a  vmaf
5652b391e0f0e296417b841b02987d3fd33e6c0af342c69542cbb016a71d9d4e  vo-amrwbenc
d3dc2b02893a79a6e8db97eeb96269b12390d793799f893dfc013676d7e711af  vorbis
641512acbcdbfab432d378a318846151e3958227bbddba8b5f9b1158d537e08c  vpx
d70af7b93229c7fd41853250ffe2d34fce844e273b07122ee6c31368d105c8f3  x264
ae89723203c0e6b1313749db4891f733aa089277394c64a4431c7547424d11bf  x265
aeeaae952d4db395249839a3bd03841d6844843f5a4f84c271ff88f7aa1acff7  xvid
6c972d1e6a91a0ecd79c3236f04cf0126f2f4dfbbad407d72b4606a7ba93f9c6  zeromq
dfc5f932bbb31163f24e90ba6874e365c007946fc247070a0adbf2f20b9dc696  zimg
```

</details>
