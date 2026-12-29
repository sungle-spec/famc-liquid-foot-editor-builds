# LF+ Editor — packaging & OS builds

This repo produces the **standalone Windows / Linux / macOS bundles** of the
[LF+ Editor](https://github.com/sungle-spec/famc-liquid-foot-usb-editor) and the
**LF+ Firmware Loader (beta)**, and hosts their **Releases**. The application source
(and the web version, docs, tests) lives in the source repo; this one holds only
what packaging needs:

```
packaging/lfeditor.spec          PyInstaller spec for the editor (one-dir; .app on macOS)
packaging/entry.py               frozen editor entry point
packaging/lffirmware.spec        PyInstaller spec for the firmware loader
packaging/lffirmware_entry.py    frozen loader entry point (args → CLI, else GUI)
packaging/make_icons.py          generates app.png / app.ico / app.icns
packaging/icons/                 the generated icons
packaging/linux/                 AppRun + .desktop + make_appimage.sh (editor AppImage)
.github/workflows/build.yml      3-OS build + selftest + release workflow
```

Editor release tags match `lfeditor.__version__` in the source repo. Each editor
release also ships the firmware loader at its own `lffirmware.__version__`
(0.1.0b2 on the latest published release). The loader is beta and has not been
validated on hardware — read the source repo's
[FIRMWARE_LOADER.md](https://github.com/sungle-spec/famc-liquid-foot-usb-editor/blob/main/docs/FIRMWARE_LOADER.md)
before using it.

## Releases

Grab the bundle for your OS from this repo's
[Releases](https://github.com/sungle-spec/famc-liquid-foot-editor-builds/releases):

### LF+ Editor

| OS | Asset | First-launch note |
|----|-------|-------------------|
| Windows | `LFPlusEditor-<v>-windows-x64.zip` → run `LFPlusEditor.exe` | unsigned: SmartScreen → *More info → Run anyway*; needs the [FTDI VCP driver](https://ftdichip.com/drivers/vcp-drivers/) for USB-serial |
| Linux | `LFPlusEditor-<v>-x86_64.AppImage` → `chmod +x` and run | serial: `sudo usermod -aG dialout $USER`, then log out/in |
| macOS | `LFPlusEditor-<v>-macos-arm64.zip` → `LF+ Editor (native).app` | unsigned: right-click → **Open → Open**, or `xattr -dr com.apple.quarantine "LF+ Editor (native).app"`. Apple Silicon only |

### LF+ Firmware Loader (beta)

The loader talks to the LF+ over **MIDI DIN** (computer MIDI OUT → device MIDI IN),
not the USB-serial port. It ships as a zip on every OS, including Linux.

| OS | Asset | First-launch note |
|----|-------|-------------------|
| Windows | `LFFirmwareLoader-<v>-windows-x64.zip` → run `LFFirmwareLoader.exe` | unsigned: SmartScreen → *More info → Run anyway* |
| Linux | `LFFirmwareLoader-<v>-linux-x64.zip` → unzip and run `LFFirmwareLoader` | needs a working USB-MIDI interface |
| macOS | `LFFirmwareLoader-<v>-macos-arm64.zip` → `LF+ Firmware Loader.app` | unsigned: right-click → **Open → Open**. Apple Silicon only |

Verify a download with the release's `SHA256SUMS.txt`. Put the checksum file and
the assets in one folder, then run `sha256sum -c SHA256SUMS.txt` (macOS:
`shasum -a 256 -c SHA256SUMS.txt`).

macOS bundles are built on the `macos-15` runner (Apple Silicon). There is no
Intel macOS build. Linux editor builds are an x86_64 AppImage; the loader Linux
build is an x86_64 one-dir zip.

## Building

**CI (the normal path):** Actions → *build* → *Run workflow*. Inputs:

- `ref` — the source branch / tag / SHA to build (default `main`)
- `release_tag` — optional; when set (e.g. `v0.0.22`, must equal the source's
  `lfeditor.__version__`), the editor bundles, firmware-loader zips, and
  `SHA256SUMS.txt` are published as a Release here. Left empty, the bundles land
  as run artifacts only.

Each OS runner checks out the source, overlays `packaging/`, builds both apps
with PyInstaller, and runs each frozen binary's `--selftest` before packaging —
a broken bundle fails the job, not the user.

The source repo is public, so the workflow checks it out anonymously. No token
is required.

**Locally** (on the OS you're targeting — PyInstaller can't cross-compile):

```bash
git clone https://github.com/sungle-spec/famc-liquid-foot-usb-editor src
cp -R packaging src/packaging
cd src
pip install -r requirements-dev.txt pillow
python packaging/make_icons.py
pyinstaller --noconfirm packaging/lfeditor.spec
pyinstaller --noconfirm packaging/lffirmware.spec
./dist/LFPlusEditor/LFPlusEditor --selftest
./dist/LFFirmwareLoader/LFFirmwareLoader --selftest
```

On Linux, wrap the editor build as an AppImage with
`bash packaging/linux/make_appimage.sh`. Windows uses
`dist\LFPlusEditor\LFPlusEditor.exe --selftest` and
`dist\LFFirmwareLoader\LFFirmwareLoader.exe --selftest`.

`requirements-dev.txt` in the source repo already includes PyInstaller. Pillow is
needed so `make_icons.py` can write the Windows `.ico`.

Code signing (macOS notarization / Windows Authenticode) is not wired up — it
needs signing certificates; the unsigned-launch steps above are the documented
workaround.

Linux CI still builds on `ubuntu-22.04` so the AppImage keeps a glibc baseline
that older distros can run. That runner image is in deprecation and is scheduled
for retirement on 17 April 2027.

## License

The packaging files in this repository are MIT-licensed; see [LICENSE](LICENSE).
The editor and firmware loader themselves are licensed in the
[source repo](https://github.com/sungle-spec/famc-liquid-foot-usb-editor).
