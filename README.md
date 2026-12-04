# Operit2 四端构建（第三方打包，非官方仓库）

本仓库**不是** Operit2 官方仓库，而是由个人（[@OMOX563](https://github.com/OMOX563)）对 **官方源码** 做的跨平台打包：把上游代码原样编成 Linux / Windows / Android 可直接安装的产物，并附带让这些产物流水线跑通的 CI 配置。

- **官方项目**：<https://github.com/AAswordman/Operit2>
- **官方 nightly（上游自动构建）**：<https://github.com/AAswordman/Operit2-nightly>
- **官方问题反馈 / 功能建议 / 文档**：请一律提到官方仓库，不要提到这里

本仓库不拥有 Operit2 的代码与设计，也不代表上游立场；这里只负责「编译 + 打包 + 发布安装包」。上游的作者、贡献者与 AGPL-3.0 许可证在本仓库同样适用。

---

## 为什么有这个仓库

上游只发布 **Android / Windows 的增量补丁**，Linux CLI 完全不发布，桌面版（GUI）也不提供完整安装包。想在自己的设备上用起来，就得自己从源码编。这个仓库就是把这套编译流程固化下来，四个平台的产物**同源同版本**：

| 产物 | 文件 | 说明 |
|---|---|---|
| Linux CLI | `operit2-cli-linux-x86_64-<版本>.tar.gz` | 解包 `install.sh`，装出 `operit2` / `operit` 两个命令 |
| Windows CLI | `operit2-cli-windows-x86_64-<版本>.zip` | 含 `operit2.exe`、本地 LLM 引擎、内置 bash/powershell 运行时，跑 `install.bat` |
| Windows 桌面版 | `operit2-app-windows-x86_64-<版本>.msi` | Flutter 桌面应用，WiX 打包 |
| Android | `operit2-app-android-arm64-v8a-<版本>.apk` | arm64-v8a，可直接覆盖安装同签名旧版 |

下载入口：**<https://github.com/OMOX563/operit2/releases>**

## 版本与基线

版本号**完全跟随上游**，不做自己的编号，一眼能对上是哪一版官方源码：

| Release | 上游基线 | 协议版本 | 备注 |
|---|---|---|---|
| `v2.0.0-preview.49-omo` | main `d2cdc24d` | v42 | 上游尚未正式发布的 main 分支版本 |
| `v2.0.0-preview.46-omo` | preview.46 | v29 | |
| `v2.0.0-preview.43-omo` | preview.43 | v28 | 起用本仓库完整源码镜像构建 |

> 版本号里的 `-omo` 只是区分「本仓库的构建」，不是功能差异。

## ⚠️ 设备通信协议：空间内必须同版本

Operit2 的多设备空间靠 peer 协议握手，**跨协议版本会被直接拒绝**，且对端拒绝后不会自动重试：

```
protocol.rejected phase="received hello" localProtocol=v42 remoteProtocol=Some(29)
code=PEER_PROTOCOL_MISMATCH
```

升级时**同一空间的所有设备要一起换**（手机、桌面、VPS）。只升一台，它会被其他节点挡在门外，看起来像「服务坏了」，其实是版本不齐。上面的表格里标了每一版的协议号。

## 安装

**Linux CLI**

```bash
tar xzf operit2-cli-linux-x86_64-<版本>.tar.gz
cd <解包目录> && ./install.sh
operit2 cli version      # 确认版本
```

包内二进制是动态链接，最高要求 **GLIBC_2.39**（Ubuntu 24.04 / Arch 等均可直接运行）。内存吃紧的机器建议用 `LD_PRELOAD=/usr/lib/libjemalloc.so.2` 启动，RSS 通常能降一半。

**Windows**

- 桌面版：双击 MSI 安装。未做代码签名，SmartScreen 会提示「更多信息 → 仍要运行」。
- CLI：解压后跑 `install.bat`。

**Android**

直接安装 `operit2-app-android-arm64-v8a-<版本>.apk`，覆盖安装同签名旧版即可，不需要卸载。

## 构建

四端都由本仓库的 GitHub Actions 产出，源码 = 上游 `main` 合并进本仓库后原样编译：

| 产物 | workflow | 触发 |
|---|---|---|
| Linux CLI | `.github/workflows/linux-release-build.yml` | `products=cli`, `cli_arches=host` |
| Windows CLI / GUI | `.github/workflows/windows-release-build.yml` | `products=cli` 或 `app` |
| Android | `.github/workflows/android-flutter-build.yml` | 默认参数 |

在本仓库做的改动**只涉及构建链**，没有功能改动，主要包括：

- 三平台安装 Emscripten（固定 4.0.14），解决 `character_cards` 插件 USearch WASM 的编译
- Linux/Android 补齐构建依赖（`nlohmann-json3-dev`、`libspa-0.2-dev`、`gstreamer1.0-plugins-bad`/`-pipewire`、`lld`）与 Android SDK CMake 3.22.1（BoringSSL 需要）
- 环境检查前 `npm ci --prefix plugins/tools`，让仓库内 corepack 解析 pin 的 pnpm 版本
- Linux 打包收集许可证时改为 dpkg 优先、rpm 兜底（Ubuntu runner 有 rpm 二进制但没有 rpm 数据库）
- Windows 打包前递归补齐 `operit_local_llm.dll`（VS 生成器落点与 CMake install 时序不一致，上游 CI 一直因此出不了包）
- Android 跳过国内 maven 镜像、放宽 job 超时（V8 aarch64 交叉编译在本机 runner 上要 2 小时以上）

细节都写在 `BUILDING.md` 与 workflow 注释里。

## 上游 README

仓库根目录的 `README-upstream.md` / `README-upstream-zh.md` 是上游原文（跟随合并进来源码），用于了解项目本身的定位与架构。**关于 Operit2 是什么、怎么用、插件怎么写，请看官方文档，不要以本仓库的说明为准。**

## 许可

AGPL-3.0，与上游一致（见 `LICENSE`）。本仓库的分发行为不改变原项目的授权条款；如上游作者对本打包仓库有异议，请联系后立即停止分发。
