# lptools_builder

从指定的 AOSP ref 构建逻辑分区工具（`lpmake`、`lpdump`、`lpunpack`、`lpadd`、
`lpflash`）和 libsparse 工具（`simg2img`、`img2simg`）。本地构建与 GitHub Actions
共用同一套脚本。

[English](README.md) | 简体中文

## 目标平台

| 平台 | 产物 | |
| --- | --- | --- |
| linux-x86_64 | `lptools-linux-x86_64.tar.gz` | 必需 |
| windows-x86_64 | `lptools-windows-x86_64.zip` | 必需 |
| linux-arm64 | `lptools-linux-arm64.tar.gz` | 实验 |
| darwin-arm64 / darwin-x86_64 | `lptools-darwin-*.tar.gz` | 实验 |
| android-arm64 / android-arm / android-x86 / android-x86_64 | `lptools-android-<abi>.tar.gz` | 实验 |

已验证基线：`android-15.0.0_r1`（linux-x86_64、windows-x86_64）。

## 产物结构

```text
lptools-linux-x86_64/
  bin/              lpmake lpdump lpunpack lpadd lpflash simg2img img2simg
  lib64/            主机共享库（如有）
  manifest.json     ref、manifest 修订、各项目固化提交、工具哈希
  SHA256SUMS
  aosp-manifest.xml
```

`manifest.json` 记录请求的 ref、解析出的 AOSP manifest 修订与提交、每个已同步项目的
固化提交、构建脚本提交，以及每个文件的 SHA-256。

## 下载产物

产物由 `Build lptools` 工作流生成：workflow run 的 artifact，或在开启 `publish` 时
发布到 Release。使用前先校验：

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

Actions -> **Build lptools** -> Run workflow。

| 输入 | 默认值 | 说明 |
| --- | --- | --- |
| `aosp_ref` | `android-15.0.0_r1` | `platform/manifest` 的分支或 tag |
| `product` | `lptools_host` | 引导 Soong 的 lunch 产品 |
| `android_abis` | `arm64,arm` | Android 实验目标请求的 ABI |
| `check_patches` | false | 只检查 Windows 补丁，不构建 |
| `publish` | false | 创建或更新 GitHub Release |
| `extra_targets` | 空 | `linux-arm64`、`darwin`、`android`，逗号分隔 |

推送到 `main` 和默认手动运行只构建 linux-x86_64 与 windows-x86_64；tag push 和每月
定时任务尝试完整矩阵。

## 本地构建

```bash
# 首次：安装 repo 工具
mkdir -p ~/.local/bin
curl -sSL https://storage.googleapis.com/git-repo-downloads/repo -o ~/.local/bin/repo
chmod +x ~/.local/bin/repo && export PATH="$HOME/.local/bin:$PATH"

# 同步并构建主机工具（Linux / macOS）
scripts/build-linux.sh --ref android-15.0.0_r1

# 复用已同步的树
scripts/build-linux.sh --skip-sync

# 只同步，或不构建只检查 Windows 补丁
scripts/build-linux.sh --ref android-15.0.0_r1 --sync-only
scripts/build-windows.sh --check-patches

# Windows 二进制在 Linux 上交叉构建
scripts/build-windows.sh --skip-sync
```

磁盘、内存和耗时取决于所选 ref。请为源码树和输出留出至少 30 GB 空间，脚本低于该值会告警。

## 说明

- `patches/` 为 AOSP 的 `partition_tools` 和 `liblp` 增加 Windows 目标与可移植性修复。
  补丁在同步后的源码树上应用，构建成功后自动撤回；详见 `patches/README.md`。
- 实验目标为尽力而为，失败不阻塞发布。

## 许可证

AOSP 二进制遵循各自的上游许可证（Apache-2.0，liblp / libsparse 等为 Apache-2.0）；
`patches/` 下的补丁为 Apache-2.0。
