# lptools_builder

Builds the AOSP logical-partition tools (`lpmake`, `lpdump`, `lpunpack`, `lpadd`,
`lpflash`) and the libsparse tools (`simg2img`, `img2simg`) from a chosen AOSP ref.
Local builds and GitHub Actions use the same scripts.

English | [简体中文](README.zh-CN.md)

## Targets

| Platform | Bundle | |
| --- | --- | --- |
| linux-x86_64 | `lptools-linux-x86_64.tar.gz` | required |
| windows-x86_64 | `lptools-windows-x86_64.zip` | required |
| linux-arm64 | `lptools-linux-arm64.tar.gz` | experimental |
| darwin-arm64 / darwin-x86_64 | `lptools-darwin-*.tar.gz` | experimental |
| android-arm64 / android-arm / android-x86 / android-x86_64 | `lptools-android-<abi>.tar.gz` | experimental |

Tested baseline: `android-15.0.0_r1` (linux-x86_64, windows-x86_64).

## Bundle layout

```text
lptools-linux-x86_64/
  bin/              lpmake lpdump lpunpack lpadd lpflash simg2img img2simg
  lib64/            host shared libraries, if any
  manifest.json     ref, manifest revision, pinned project revisions, tool hashes
  SHA256SUMS
  aosp-manifest.xml
```

`manifest.json` records the requested ref, the resolved AOSP manifest revision and
commit, the pinned revision of every synced project, the builder commit, and a
SHA-256 for each file.

## Download a bundle

Bundles come from the `Build lptools` workflow: a workflow artifact, or a Release when
`publish` is enabled. Verify before use:

```bash
sha256sum -c lptools-linux-x86_64.tar.gz.sha256
tar xzf lptools-linux-x86_64.tar.gz
export PATH="$PWD/lptools-linux-x86_64/bin:$PATH"
lpdump -h
```

```powershell
Expand-Archive lptools-windows-x86_64.zip -DestinationPath .
.\lptools-windows-x86_64\bin\lpdump.exe -h
```

## GitHub Actions

Actions -> **Build lptools** -> Run workflow.

| Input | Default | |
| --- | --- | --- |
| `aosp_ref` | `android-15.0.0_r1` | branch or tag of `platform/manifest` |
| `product` | `lptools_host` | lunch product that bootstraps Soong |
| `android_abis` | `arm64,arm` | ABIs requested by the Android target |
| `check_patches` | false | only check the Windows patches, no build |
| `publish` | false | create or update a GitHub Release |
| `extra_targets` | empty | `linux-arm64`, `darwin`, `android` (comma separated) |

Pushes to `main` and default manual runs build linux-x86_64 and windows-x86_64 only.
Tag pushes and the monthly schedule attempt the full matrix.

## Build locally

```bash
# one-time: install the repo tool
mkdir -p ~/.local/bin
curl -sSL https://storage.googleapis.com/git-repo-downloads/repo -o ~/.local/bin/repo
chmod +x ~/.local/bin/repo && export PATH="$HOME/.local/bin:$PATH"

# sync + build host tools (Linux / macOS)
scripts/build-linux.sh --ref android-15.0.0_r1

# reuse the synced tree
scripts/build-linux.sh --skip-sync

# sync only, or check the Windows patches without building
scripts/build-linux.sh --ref android-15.0.0_r1 --sync-only
scripts/build-windows.sh --check-patches

# Windows binaries are cross-built on Linux
scripts/build-windows.sh --skip-sync
```

Disk, RAM and time depend on the ref. Keep at least 30 GB free for the tree and
outputs; the scripts warn below that.

## Notes

- `patches/` adds Windows targets and portability fixes to AOSP `partition_tools` and
  `liblp`. Patches are applied to the synced tree and reverted after a successful
  build. See `patches/README.md`.
- Experimental targets are best effort and do not block a release.

## License

AOSP binaries follow their upstream licenses (Apache-2.0, plus per-library licenses
such as Apache-2.0 for liblp and libsparse). Patches under `patches/` are Apache-2.0.
