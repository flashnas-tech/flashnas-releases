# FlashNAS Server on Debian 13 (Trixie) · ARM64

These instructions cover a fresh installation of [FlashNAS 5.0.7](https://github.com/flashnas-tech/flashnas-releases/releases/tag/v5.0.7). FlashNAS runs directly on Debian.

A fresh installation downloads **54.01 MB** in total, plus any missing Debian packages. Both methods require an internet connection during setup.

## Before running a command as root

- Use an interactive terminal on [Debian 13 (Trixie)](https://www.debian.org/releases/trixie/index.en.html) with an ARM64 package database, systemd running and a trusted LAN interface with a private IPv4 address. Use `ip -brief address` to identify it.
- Allow more than 2 GiB free on the filesystem holding `/var/lib` and more than 31,070,311 bytes for staging under `/var/tmp`. Allow additional space for your programs and data.
- Have Bash, administrator access, Python 3 with its standard library and the system tools below available. Online verification also requires `/usr/bin/openssl` and a working HTTPS trust store.
- The script runs with root privileges. **A fresh setup that creates a new system folder runs FlashNAS Server as root.** Use a trusted network and review the service and firewall changes below.
- Check the [published SHA-256 values](../versions/5.0.7/SHA256SUMS-all.txt) for the files you download before running the script.

### Tools to provide on a minimal system

The script stops if required base tools are missing. On a minimal Debian installation, install the missing packages first. The automatic APT step below covers media tools only.

| Debian packages | Commands or capabilities |
| --- | --- |
| `bash`, `python3`, `sudo` | Shell, Python standard library and elevation for the commands below |
| `systemd`, `dpkg` | `systemctl`, `systemd-run`, `systemd-ask-password`, `dpkg` |
| `iproute2`, `nftables` | `ip`, `ss`, `nft` |
| `util-linux`, `passwd`, `libc-bin` | `runuser`, `useradd`, `groupadd`, `passwd`, `getent` |
| `coreutils` | `chown`, `sha256sum`, `tail`, `cut` |
| `openssl`, `ca-certificates` | Online signature and HTTPS verification |
| `apt`, `dpkg` | `apt-get` and `dpkg-query` for dependency installation or repair |

Boot with systemd. If base tools are missing, run these commands as root (`su -`). If you use sudo, prefix each command with `sudo`. Skip this step if the tools are installed.

```sh
apt-get update
apt-get install --no-upgrade --no-remove bash sudo python3 systemd iproute2 nftables util-linux passwd libc-bin coreutils openssl ca-certificates apt dpkg
```

If you used `su -`, return to the download folder before running the script. As root, omit `sudo` from the commands below. Installing sudo alone does not grant administrator privileges.

## Choose one method

Both methods use the script to install missing media tools such as FFmpeg through APT. Running the `.run` file alone stops if a required tool is missing.

### 1. Online · Script only (recommended)

Download the [Debian 13 (Trixie) ARM64 installation script for FlashNAS Server](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/install-5.0.7-16.sh). In the download directory, run:

```bash
sudo bash ./install-5.0.7-16.sh
```

The script contacts `download.flashnas.tech`, checks the Ed25519 signature on the current release manifest and matches the script and package to it. It downloads the `.run` file, verifies its size and SHA-256, checks dependencies and launches the installer. If the current manifest has moved to another version, use the matching local files below.

### 2. Local · Installer and script

Save [FlashNAS-5.0.7-debian13-arm64.run](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/FlashNAS-5.0.7-debian13-arm64.run) and [Debian 13 (Trixie) ARM64 installation script](https://github.com/flashnas-tech/flashnas-releases/releases/download/v5.0.7/install-5.0.7-16.sh) in the same directory. From that directory, run:

```bash
sudo bash ./install-5.0.7-16.sh --local ./FlashNAS-5.0.7-debian13-arm64.run
```

The script checks the local package against the size and SHA-256 embedded in the script. It skips downloading the installer. APT may still need network access.

## What the script installs through APT

Both methods check the following commands in `/usr/bin`. Working tools are reused.

| Checked tools | Debian package targets | Purpose |
| --- | --- | --- |
| `ffmpeg`, `ffprobe` | `ffmpeg` | Video processing and media inspection |
| `magick` | `imagemagick`, `imagemagick-7.q16` | Image conversion with ImageMagick 7 |
| `exiftool` | `libimage-exiftool-perl` | Photo and video metadata |

If a check fails, the script can install or repair the affected packages **without a separate APT prompt**. It uses configured Debian repositories and cached packages. It may refresh package indexes and add required dependencies. It skips recommended packages, pins installed targets for same-version repair and rejects plans that remove or upgrade packages. If repair fails, check the reported log under `/var/log/flashnas-apt-*.log` before retrying.

## What the installer changes

1. Confirm the trusted LAN interface and address. Avoid WAN and tunnel interfaces. Use the management URL printed in the terminal from a device on that LAN (HTTP port `39101`). Finish setup by choosing the system folder.
2. Setup uses `/etc/flashnas` for configuration, `/opt/flashnas` for maintenance tools and `/var/lib/.flashnas-maintenance` for installation state. The default program path is `/opt/flashnas-server`. The management command is `/usr/local/bin/flashnas`.
3. Setup registers systemd units for management, LAN access and the server: `flashnas-management.service`, `flashnas-local-access.service` and `flashnas.service`. Existing registrations can retain their service identity. A non-root configuration can create a dedicated `flashnas` system user and group.
4. The installer manages the nftables table `inet flashnas_local`. It restricts TCP 39090, 445 and 22001 and UDP 22001 to loopback and the selected LAN interface. TCP 39102–39104 are restricted to loopback. These rules do not open router ports or override other firewall restrictions.

## On-demand features

FlashNAS downloads [Syncthing](../components/syncthing/2.1.7/), [Gopeed](../components/gopeed/1.9.3/) and the [modified go2rtc bridge](../components/go2rtc/1.9.14.5/) separately for folder sync, downloads and camera streaming. The Debian ARM64 Syncthing executable comes from the official upstream binary archive and is distributed unchanged in a FlashNAS component ZIP. APT does not install these three components.

[Component sources, licenses and checksums](../components/README.md)
