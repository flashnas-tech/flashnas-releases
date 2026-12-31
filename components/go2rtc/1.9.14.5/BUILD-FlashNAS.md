# go2rtc 1.9.14.5 for FlashNAS

This archive contains the go2rtc camera bridge, based on
[AlexxIT/go2rtc v1.9.14](https://github.com/AlexxIT/go2rtc/tree/b5948cfb25404cc5cb37b166ecaa2dca20b11d4b).
The MIT copyright and permission notice is in [LICENSE](LICENSE).

The source already includes the changes. Do not apply the files in
`patches/` a second time. See [SOURCE.json](SOURCE.json) for the upstream
archive digest, changed files and patch notes. Changes cover Tuya camera
compatibility, connection timeouts, stream recovery and recording timing.

## Build the standalone camera bridge

Run the command for your target in this folder using a POSIX shell and Go.
The first build may download the specified toolchain and Go modules.
These commands reproduce the executables in FlashNAS 5.0.7.

```sh
# macOS on Apple silicon
GOTOOLCHAIN=go1.25.6 GOOS=darwin GOARCH=arm64 CGO_ENABLED=0 go build -buildvcs=false -trimpath -ldflags="-s -w" -o go2rtc-macos .

# Windows x64
GOTOOLCHAIN=go1.25.6 GOOS=windows GOARCH=amd64 CGO_ENABLED=0 go build -buildvcs=false -trimpath -ldflags="-s -w" -o go2rtc.exe .

# Debian ARM64
GOTOOLCHAIN=go1.24.4 GOOS=linux GOARCH=arm64 CGO_ENABLED=0 go build -buildvcs=false -trimpath -o go2rtc-linux .
```

## Executable SHA-256

```text
040613ccf8a25adea4f200bbdd3e53f77ef80e03d019fa356b721ad655751aad  go2rtc-macos
686b5377e464b980397cd410012159f361f37dc2ea45187f436f4c7be430c7dd  go2rtc.exe
795f86bc6d80542cfa63667ed0a80706fd71e2b0fee19dad7a2a07d8300c2412  go2rtc-linux
```
