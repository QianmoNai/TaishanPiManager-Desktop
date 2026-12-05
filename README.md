[English](README.md) | [简体中文](README.zh-CN.md)

# 🏔️ TaishanPi Manager Desktop · 泰山派设备管理

<p align="center">
  <img src="docs/promo/pictures/设备概览.png" alt="TaishanPi Manager Desktop device overview" width="860">
</p>

<p align="center">
  Windows desktop manager for the LCSC TaishanPi RK3566 board
</p>

<p align="center">
  🪟 Windows · 🐍 Python · 🎨 PySide6 · 🔌 USB / network ADB
</p>

<p align="center">
  <a href="#what-it-is">What it is</a> ·
  <a href="#features">Features</a> ·
  <a href="#preview">Preview</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#firmware">Firmware</a> ·
  <a href="#connections">Connections</a> ·
  <a href="#documentation">Documentation</a> ·
  <a href="README.zh-CN.md"><strong>简体中文</strong></a>
</p>

GitHub shows this English page by default. The same overview in Chinese is [README.zh-CN.md](README.zh-CN.md). Topic guides under [docs/](docs/README.md) stay in Chinese and are indexed in both languages.

<a id="what-it-is"></a>

## What it is

TaishanPi Manager Desktop is a Windows-native PySide6 application. It connects to an LCSC TaishanPi RK3566 board over USB ADB or network ADB, then manages files, logs, a shell, network settings, and plugins from one window.

The window title is “泰山派 · 设备管理”. Device data goes through ADB. The app does not open a browser or an HTTP server for that path. The sidebar shows the running version from `APP_VERSION` in [`source/app_updates.py`](source/app_updates.py). This tree is **2.67**, and that commit is the GitHub tag [`v2.67-release`](https://github.com/QianmoNai/TaishanPiManager-Desktop/releases/tag/v2.67-release).

<a id="features"></a>

## Features

| Module | What it does |
| --- | --- |
| 🖥️ Device overview | Hostname, OS, CPU, memory, chip temperature, uptime, `/` and `/userdata` storage, serial, kernel, and IPv4 network. The device list shows the ADB model string. Samples refresh about every 5 seconds. |
| 📁 Files | Browse the board, upload, and download. The default directory is `/userdata`. |
| 💻 Terminal | One persistent ADB shell per tab, live output, history, Tab completion, copy and paste, and Ctrl+C. |
| 📋 Logs | Read kernel `dmesg`, `/var/log/messages`, the traffic-monitor log, and the monitor autostart log. Export the text on screen. |
| 🌐 Network | Wi-Fi scan, saved profiles, sync to the board, interfaces, and routes. After a USB device is selected, the app reads the board LAN address. |
| 🧩 Plugin center | Four installable board plugins, seven built-in tools, and imported third-party ZIP packages. |
| 📊 Traffic | Live rate, totals, trend, LAN speed test, and public speed test, after the on-board monitor is installed and started. |
| 🔀 Proxy | Mihomo **1.19.31** Linux ARM64: core install, config import, rule / global / direct mode, and node selection. |
| 🛠️ Hardware tools | Serial assistant, pin helper (GPIO / I²C / SPI / PWM), camera preview, LD06 lidar, and on-board RGB. |

The four installable plugins are network traffic, network proxy, camera assistant, and LD06 lidar. The seven built-in tools are the serial assistant, RGB control, pin helper, network settings, terminal, files, and logs. Filters in the plugin center are 全部 / 已安装 / 网络 / 系统 / 第三方.

<a id="preview"></a>

## Interface preview

### Plugin center

![Plugin center, first view](docs/promo/pictures/插件中心1.png)

![Plugin center, second view](docs/promo/pictures/插件中心2.png)

### Network and device management

![Network settings](docs/promo/pictures/网络设置.png)

![Network traffic plugin](docs/promo/pictures/网络流量插件.png)

<details>
<summary>Files, system logs, and the terminal</summary>

![File manager](docs/promo/pictures/文件管理.png)

![System logs](docs/promo/pictures/系统日志.png)

![Terminal](docs/promo/pictures/终端.png)

</details>

### Hardware plugins

![Pin helper](docs/promo/pictures/引脚助手插件.png)

<details>
<summary>Serial, camera, LD06 lidar, and RGB</summary>

![Serial assistant](docs/promo/pictures/串口助手插件.png)

![Camera assistant](docs/promo/pictures/摄像头助手插件.png)

![LD06 lidar](docs/promo/pictures/LD06雷达插件.png)

![RGB control](docs/promo/pictures/RGB灯控制插件.png)

</details>

<a id="quick-start"></a>

## Quick start

### Run the published package

Download [`TaishanPiManager-v2.67-Windows-x64.zip`](https://github.com/QianmoNai/TaishanPiManager-Desktop/releases/download/v2.67-release/TaishanPiManager-v2.67-Windows-x64.zip) from [GitHub Release v2.67-release](https://github.com/QianmoNai/TaishanPiManager-Desktop/releases/tag/v2.67-release). Unzip it and run `TaishanPiManager.exe`. This is a portable package. It does not need Python. The “Source code” asset GitHub generates is the source archive, not the program you run. [Gitee releases](https://gitee.com/qianmonai/TaishanPiManager-Desktop/releases) lists the attachments published on that site.

Keep the `adb`, `iperf3`, and `licenses` folders beside the EXE. The board-plugin resources the EXE needs are already packed inside it. You do not add a `source` or `plugins` directory next to the EXE. For a first connection, plug the TaishanPi in over USB, enable ADB on the board, and refresh the device list in the app.

### Run from source

The commands below are for Windows x64 and Python 3.13, which is the version this repository’s build notes use. The published build environment recorded in [Run and build](docs/运行与构建.md) is Python 3.13.12. Run them in PowerShell. Rebuild steps, PyInstaller, and the smoke check are in that same guide.

```powershell
git clone https://github.com/QianmoNai/TaishanPiManager-Desktop.git
cd TaishanPiManager-Desktop
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install PySide6==6.11.2 pyte==0.8.2 wcwidth==0.8.3 PyYAML==6.0.3
.\.venv\Scripts\python.exe source\desktop.py
```

The same tree is also on Gitee: `https://gitee.com/qianmonai/TaishanPiManager-Desktop.git`.

PySide6 is the UI, pyte and wcwidth parse the terminal, and PyYAML reads proxy configuration. The serial tool talks to the board serial port through ADB. Installing `pyserial` does not replace those packages.

The app looks for `adb.exe` in this order: `TAISHAN_ADB`, then `adb\adb.exe` beside the program (the repository `adb` folder when you run from source), then `adb` on `PATH`. Keep the project `adb` folder when you run from source.

### Check for updates (Gitee)

This tree, and the GitHub `v2.67-release` package, runs its ADB server on `127.0.0.1:5038`. It does not share the phone-assistant default port `5037`. The dedicated port covers device scan, file transfer, network connect, plugin commands, the interactive terminal (including size sync), and the serial, lidar, and camera streams. The app does not stop other programs. Port `5038` is the PC-side server. The board’s network ADB port stays `5555`. A separate PC port does not by itself remove USB contention with another phone assistant. Details are in the [user guide](docs/使用说明.md).

[v2.66-release](https://github.com/QianmoNai/TaishanPiManager-Desktop/releases/tag/v2.66-release) is the earlier GitHub package that put update results in the sidebar. It does not include the `5038` server. [v2.62-release](https://github.com/QianmoNai/TaishanPiManager-Desktop/releases/tag/v2.62-release) has neither the sidebar check nor that port.

The sidebar button “检查更新” asks Gitee for the latest formal release and prints a short line in the sidebar. It does not open a separate window. “前往发布页” opens the release page in the browser so you can read the notes and download a package yourself. The check does not need a board connected, does not upload device identity, and does not download or install anything. Ordinary Git tags are not update sources. A network failure, rate limit, or a repository the anonymous API cannot read is reported as a failure. That failure is not treated as “already up to date”.

The checker calls only `https://gitee.com/api/v5/repos/qianmonai/TaishanPiManager-Desktop/releases/latest`. It does not read GitHub releases. When Gitee’s latest formal tag is older than the running `APP_VERSION`, the sidebar reports no update. That result does not mean GitHub has no package. To get the build that matches this tree, download the GitHub `v2.67-release` zip above.

<a id="firmware"></a>

## Flashing tutorial and firmware downloads

For a first system image, a reflash, or a recovery, use the vendor material below. This repository is the device manager. It does not flash firmware. The plugin center can reboot a board that is already running; the on-screen note points firmware flashing at the Rockchip tools.

| Resource | Link |
| --- | --- |
| 📖 TaishanPi flash tutorial and download center | [LCSC TaishanPi RK3566 Wiki](https://wiki.lckfb.com/zh-hans/tspi-rk3566/download-center.html) |
| ☁️ Firmware share (Baidu Pan) | [Open the firmware share](https://pan.baidu.com/s/5esrmrCqZJGSMTMqvXbYOtA) |
| ⚡ Firmware download (unlimited-speed entry) | [download.qianmo.icu](https://download.qianmo.icu/files/) |

Check the board model, firmware version, and the matching notes before you download. Back up data before flashing. Tools, drivers, and steps are the ones in the wiki. Download speed depends on the network and the server.

<a id="connections"></a>

## Connections

- 🔌 USB ADB: first setup, recovery, and a board with no network.
- 🌐 LAN ADB: day-to-day debugging and the terminal. The address form is `host:port`. The usual board port is `5555`.
- 🔄 USB network adapter: the app can reach the board over USB networking and then read its LAN address.

The app runs actions with the permissions of the current ADB session. Confirm the target board before you install a plugin, change network settings, start a service, or reboot. Network ADB uses the board’s current access. Keep that port off networks you do not trust.

<a id="layout"></a>

## Repository layout

```text
docs/                User guide, verification notes, and project material
docs/promo/pictures/ Screenshots used by this README
docs/assets/         Older screenshots and test images
docs/history/        Older user and verification notes
docs/evidence/       Test data, checksums, and recorded results
source/              PySide6 desktop source and tests
plugins/             Board plugins shipped with the app
examples/            Sample third-party plugin sources
adb/                 Windows ADB binaries
iperf3/              LAN speed-test tool
server-speedtest/    Example self-hosted public speed-test service
licenses/            Third-party licenses
third-party-source/  Archived third-party source
dist/                Build output
```

<a id="versions"></a>

## Versions

The commit history starts at `v1.0`. `APP_VERSION` in `source/app_updates.py` is **2.67**. Tag `v2.67` is the baseline saved before the dedicated ADB port. Tag [`v2.67-release`](https://github.com/QianmoNai/TaishanPiManager-Desktop/releases/tag/v2.67-release) points at the same commit as `master` and is the GitHub release for this tree, with the Windows x64 portable zip. Tags are listed on [GitHub](https://github.com/QianmoNai/TaishanPiManager-Desktop/tags) and [Gitee](https://gitee.com/qianmonai/TaishanPiManager-Desktop/tags). Written verification notes live under [`docs/`](docs/). Not every tag has its own note.

Earlier GitHub packages that are still published:

| Tag | What that package added |
| --- | --- |
| [`v2.62-release`](https://github.com/QianmoNai/TaishanPiManager-Desktop/releases/tag/v2.62-release) | Third-party ZIP import and trust, separate pages, status cards, background polling, light/dark cards shared with the app, and a short fade when a card opens or its content changes |
| [`v2.66-release`](https://github.com/QianmoNai/TaishanPiManager-Desktop/releases/tag/v2.66-release) | Gitee update check shown in the sidebar, with failure text and a button that opens the release page |
| [`v2.67-release`](https://github.com/QianmoNai/TaishanPiManager-Desktop/releases/tag/v2.67-release) | ADB server pinned to `127.0.0.1:5038` |

The baseline tag `v2.62` is the tree from before the animation change. It is not the source tag for the v2.62 GitHub release. Download or inspect that release with `v2.62-release`. The same rule applies to `v2.67` and `v2.67-release`. A change that only touches documentation, images, or sample plugin packages does not create a new application version tag.

How to use the app: [user guide](docs/使用说明.md). Plugin packages: [third-party plugin guide](docs/第三方插件开发.md).

<a id="documentation"></a>

## Documentation

| | |
| --- | --- |
| This page | English overview, shown by GitHub by default |
| [README.zh-CN.md](README.zh-CN.md) | The same overview in Chinese |
| [docs/README.md](docs/README.md) | Index of the topic guides, in English and Chinese |

The files under `docs/` are the existing Chinese guides. They stay in place so their links keep working. Start at the index.

| Topic | Guide |
| --- | --- |
| 📖 Day-to-day use | [使用说明](docs/使用说明.md) |
| 🏗️ Run from source and rebuild the portable zip | [运行与构建](docs/运行与构建.md) |
| 🧩 Third-party plugin packages | [第三方插件开发](docs/第三方插件开发.md) |
| 🌐 Network proxy | [网络代理使用说明](docs/网络代理使用说明.md) |
| 📜 Third-party components and source | [第三方组件说明](docs/第三方组件说明.md) |
| ✅ Verification notes | [验证记录](docs/验证记录.md) |
| LD06 board plugin | [plugins/ld06-radar](plugins/ld06-radar/README.md) |

<a id="develop"></a>

## Develop and test

From the repository root, after the virtual environment above exists:

```powershell
.\.venv\Scripts\python.exe -m unittest discover -s source -p "test_*.py"
```

The package spec is `source/build_desktop.spec`. Dependency install, output directories, copying `adb`, `iperf3`, and `licenses`, and the `--smoke-test` check are in [Run and build](docs/运行与构建.md). The automated tests depend on the machine they run on. A full unit-test run is not a hardware pass of every USB, network, and peripheral setup.

<a id="contributing"></a>

## Contributing

Issues and suggestions are welcome. With a code change, please include:

1. The TaishanPi system version and how you connected.
2. Whether the related plugin is installed.
3. Steps, what you expected, and what happened.
4. Logs or screenshots, and whether USB ADB and LAN ADB are both affected.

Remove passwords, tokens, and private subscription URLs from logs.

<a id="license"></a>

## License

Third-party components in this tree keep their own licenses. See [`licenses/`](licenses/) and the [third-party component notes](docs/第三方组件说明.md).

---

<p align="center">
  <a href="README.md">English</a> |
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="docs/README.md">Doc index</a> ·
  <a href="https://github.com/QianmoNai/TaishanPiManager-Desktop/releases">GitHub Releases</a> ·
  <a href="https://gitee.com/qianmonai/TaishanPiManager-Desktop/releases">Gitee Releases</a>
</p>
