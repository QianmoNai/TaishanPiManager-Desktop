[English](README.md) | [简体中文](README.zh-CN.md)

> **English:** [README.md](README.md) 是 GitHub 默认打开的项目总览。本文件是完整的中文总览。专题文档仍在 [docs/](docs/README.md)，索引用中英两种语言列出。

# 🏔️ 泰山派设备管理 · TaishanPi Manager Desktop

<p align="center">
  <img src="docs/promo/pictures/设备概览.png" alt="泰山派设备管理界面预览" width="860">
</p>

<p align="center">
  面向 LCSC TaishanPi RK3566 的 Windows 原生桌面管理工具
</p>

<p align="center">
  🪟 Windows · 🐍 Python · 🎨 PySide6 · 🔌 USB / 网络 ADB
</p>

<p align="center">
  <a href="#简介">项目简介</a> ·
  <a href="#功能">功能一览</a> ·
  <a href="#预览">界面预览</a> ·
  <a href="#快速开始">快速开始</a> ·
  <a href="#固件">烧录与固件</a> ·
  <a href="#连接">连接方式</a> ·
  <a href="README.md"><strong>English</strong></a>
</p>

<a id="简介"></a>

## ✨ 项目简介

泰山派设备管理是一款基于 PySide6 的 Windows 桌面应用，用于通过 USB ADB 或局域网连接、管理和调试 TaishanPi RK3566 设备。窗口标题为“泰山派 · 设备管理”。设备数据经 ADB 直连，这条路径不打开浏览器，也不在本机起 HTTP 服务。

它把设备概览、文件传输、日志查看、交互终端、网络设置和插件管理整合在一个界面中，并提供网络流量监控、测速、代理、串口、摄像头、LD06 雷达和 GPIO 等工具。

侧栏版本来自 [`source/app_updates.py`](source/app_updates.py) 的 `APP_VERSION`。当前源码为 **2.67**，与 GitHub 标签 [`v2.67-release`](https://github.com/QianmoNai/TaishanPiManager-Desktop/releases/tag/v2.67-release) 为同一提交。

<a id="功能"></a>

## 🧰 功能一览

| 模块 | 能做什么 |
| --- | --- |
| 🖥️ 设备概览 | 主机名、系统、CPU、内存、芯片温度、运行时间、`/` 与 `/userdata` 存储、序列号、内核和 IPv4 网络。设备列表显示 ADB 型号字符串。状态大约每 5 秒刷新 |
| 📁 文件管理 | 在电脑与泰山派之间浏览、上传和下载文件。默认目录为 `/userdata` |
| 💻 交互终端 | 持续 ADB PTY 会话、多标签、实时输出、历史与补全、复制粘贴和中断命令 |
| 📋 系统日志 | 内核 `dmesg`、`/var/log/messages`、流量监控日志和监控启动日志，并可导出当前文本 |
| 🌐 网络设置 | 扫描 Wi-Fi、保存并同步配置、查看网卡与路由。选择 USB 设备后会读取局域网地址 |
| 🧩 插件中心 | 4 款可安装板端插件、7 项内置工具，以及导入的第三方 ZIP |
| 📊 网络流量 | 安装并启动板端监控后，查看实时速度、累计流量、趋势图、局域网测速和公网测速 |
| 🔀 网络代理 | 管理 Mihomo **1.19.31** ARM64 核心、配置、规则 / 全局 / 直连模式、节点和服务 |
| 🛠️ 硬件工具 | 串口助手、引脚助手（GPIO / I²C / SPI / PWM）、摄像头、LD06 雷达和板载 RGB |

4 款可安装插件是网络流量、网络代理、摄像头助手和 LD06 雷达。7 项内置工具是串口助手、RGB 灯控制、引脚助手、网络设置、交互终端、文件管理和系统日志。插件中心筛选为“全部 / 已安装 / 网络 / 系统 / 第三方”。

<a id="预览"></a>

## 🖼️ 界面预览

### 🧩 插件中心

![插件中心（一）](docs/promo/pictures/插件中心1.png)

![插件中心（二）](docs/promo/pictures/插件中心2.png)

### 🌐 网络与设备管理

![网络设置](docs/promo/pictures/网络设置.png)

![网络流量插件](docs/promo/pictures/网络流量插件.png)

<details>
<summary>📂 展开查看更多：文件管理、系统日志与终端</summary>

![文件管理](docs/promo/pictures/文件管理.png)

![系统日志](docs/promo/pictures/系统日志.png)

![终端](docs/promo/pictures/终端.png)

</details>

### 🛠️ 硬件插件

![引脚助手](docs/promo/pictures/引脚助手插件.png)

<details>
<summary>🔎 展开查看更多：串口、摄像头、LD06 雷达与 RGB 灯控制</summary>

![串口助手](docs/promo/pictures/串口助手插件.png)

![摄像头助手](docs/promo/pictures/摄像头助手插件.png)

![LD06 雷达](docs/promo/pictures/LD06雷达插件.png)

![RGB 灯控制](docs/promo/pictures/RGB灯控制插件.png)

</details>

<a id="快速开始"></a>

## 🚀 快速开始

### 📦 直接运行发布版

从 [GitHub Release · v2.67-release](https://github.com/QianmoNai/TaishanPiManager-Desktop/releases/tag/v2.67-release) 下载 [`TaishanPiManager-v2.67-Windows-x64.zip`](https://github.com/QianmoNai/TaishanPiManager-Desktop/releases/download/v2.67-release/TaishanPiManager-v2.67-Windows-x64.zip)，解压后运行 `TaishanPiManager.exe`。这是便携运行包，无需安装 Python；页面自动生成的 Source code 不是运行包。[Gitee 发行版入口](https://gitee.com/qianmonai/TaishanPiManager-Desktop/releases)用于查看该平台实际已发布的附件。

请保留 EXE 同目录的 `adb`、`iperf3` 和 `licenses` 文件夹。必要插件资源已内嵌，无需另附 `source` 或 `plugins` 目录。首次使用时，将泰山派通过 USB 连接到电脑并启用 ADB 调试，随后在应用中刷新设备列表。

### 💻 从源码运行

建议使用已验证的 Windows x64、Python 3.13 环境，以及可用的 ADB 工具。发布构建记录中的 Python 为 3.13.12。以下命令在 PowerShell 中执行；完整重建步骤见[运行与构建](docs/运行与构建.md)。

```powershell
git clone https://github.com/QianmoNai/TaishanPiManager-Desktop.git
cd TaishanPiManager-Desktop
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install PySide6==6.11.2 pyte==0.8.2 wcwidth==0.8.3 PyYAML==6.0.3
.\.venv\Scripts\python.exe source\desktop.py
```

同一仓库也可从 Gitee 克隆：`https://gitee.com/qianmonai/TaishanPiManager-Desktop.git`。

PySide6 提供界面，pyte / wcwidth 解析终端，PyYAML 解析代理配置。串口工具通过 ADB 操作板端串口，安装 `pyserial` 不能代替这些依赖。

查找 `adb.exe` 的顺序是：环境变量 `TAISHAN_ADB`，然后是程序旁边的 `adb\adb.exe`（从源码运行时即仓库里的 `adb` 目录），最后才是 `PATH` 中的 `adb`。从源码运行时请保留项目中的 `adb` 目录。

### 🔄 检查更新（Gitee）

当前源码与 GitHub [`v2.67-release`](https://github.com/QianmoNai/TaishanPiManager-Desktop/releases/tag/v2.67-release) 使用独立 ADB 服务端口 `127.0.0.1:5038`，不再共用手机助手默认的 `5037`。覆盖设备扫描、文件传输、网络连接、插件命令、交互终端（含尺寸同步）以及串口、雷达和摄像头数据流；不自动停止其他软件。`5038` 是电脑端服务端口，开发板网络 ADB 仍使用 `5555`。独立端口不能完全避免 USB 抢占，详见[使用说明](docs/使用说明.md)。

[v2.66-release](https://github.com/QianmoNai/TaishanPiManager-Desktop/releases/tag/v2.66-release) 是更早的 GitHub 包，已把检查结果放到侧栏，但不包含 `5038` 端口。[v2.62-release](https://github.com/QianmoNai/TaishanPiManager-Desktop/releases/tag/v2.62-release) 既没有侧栏检查更新，也没有该端口。

侧栏点击“检查更新”，后台查询 Gitee 最新正式 Release，直接显示简短文字，不弹出独立窗口。发现新版时点击“前往发布页”查看说明并自行下载。无需连接开发板，不上传设备信息，不自动安装。普通 Git 标签不是更新来源；网络失败、限流或仓库不可公开访问时会明确提示，不能视为“已经是最新版”。详见[使用说明](docs/使用说明.md)。

检查只请求 `https://gitee.com/api/v5/repos/qianmonai/TaishanPiManager-Desktop/releases/latest`，不读取 GitHub Release。Gitee 最新正式标签不比正在运行的 `APP_VERSION` 新时，侧栏显示暂无更新。这不表示 GitHub 上没有安装包。要获取与当前源码一致的 Windows 包，请下载上面的 GitHub `v2.67-release` 附件。

<a id="固件"></a>

## 💾 烧录教程与固件下载

首次使用泰山派、需要重新烧录系统或恢复设备时，可参考以下资源。本项目是设备管理工具，不提供固件烧录功能。插件中心里的“重启设备”只重启已经在运行的系统；界面说明指向瑞芯微烧录工具。

| 资源 | 链接 |
| --- | --- |
| 📖 泰山派烧录教程与下载中心 | [立创开发板 Wiki · TaishanPi RK3566](https://wiki.lckfb.com/zh-hans/tspi-rk3566/download-center.html) |
| ☁️ 泰山派固件发布（百度网盘） | [打开固件分享链接](https://pan.baidu.com/s/5esrmrCqZJGSMTMqvXbYOtA) |
| ⚡ 固件下载（不限速入口） | [download.qianmo.icu](https://download.qianmo.icu/files/) |

⚠️ 下载前请核对板型、固件版本和配套说明，烧录前备份重要数据。具体烧录工具、驱动及操作步骤以教程为准。实际下载速度取决于网络与服务器情况。

<a id="连接"></a>

## 🔗 连接方式

- 🔌 USB ADB：适合首次配置、救援和没有网络的设备。
- 🌐 局域网 ADB：适合日常调试和终端操作。地址格式为 `主机:端口`，开发板常用端口为 `5555`。
- 🔄 USB 网卡：可通过 USB 网络连接设备，再由应用读取设备的局域网地址。

⚠️ 应用使用当前 ADB 会话的设备权限执行操作。涉及安装插件、修改网络配置、启动服务和设备重启时，请确认目标设备和操作内容。网络 ADB 使用设备的当前权限，不应直接暴露到不可信网络。

## 🗂️ 项目结构

```text
docs/                使用说明、验证记录和项目资料
docs/promo/pictures/ README 展示图片
docs/assets/         历史截图与测试图片
docs/history/        历史使用和验证文档
docs/evidence/       测试数据、校验文件和实测结果
source/              PySide6 桌面端源码与测试
plugins/             随应用分发的板端插件
examples/            第三方插件示例源码
adb/                 Windows ADB 运行文件
iperf3/              局域网测速工具
server-speedtest/    自建公网测速服务示例
licenses/            第三方组件许可证
third-party-source/  第三方源码归档
dist/                构建产物
```

## 🕘 版本历史

项目保留了从 `v1.0` 起的迭代提交历史。`source/app_updates.py` 的 `APP_VERSION` 为 **2.67**。标签 `v2.67` 是独立 ADB 端口改动前的基线；[`v2.67-release`](https://github.com/QianmoNai/TaishanPiManager-Desktop/releases/tag/v2.67-release) 指向当前 `master`，并已在 GitHub 发布 Windows x64 便携包。查看标签可进入 [Gitee Tags](https://gitee.com/qianmonai/TaishanPiManager-Desktop/tags) 或 [GitHub Tags](https://github.com/QianmoNai/TaishanPiManager-Desktop/tags)。已编写的版本验证记录保存在 [`docs/`](docs/) 中，并非每个标签都有独立验证文档。

仍可下载的更早 GitHub 发布：

| 标签 | 该包增加的内容 |
| --- | --- |
| [`v2.62-release`](https://github.com/QianmoNai/TaishanPiManager-Desktop/releases/tag/v2.62-release) | 第三方 ZIP 插件导入与信任机制、独立页面和状态卡片、后台轮询、与本体一致的浅色/深色 UI，以及卡片淡入和内容变化时的轻量动画 |
| [`v2.66-release`](https://github.com/QianmoNai/TaishanPiManager-Desktop/releases/tag/v2.66-release) | 侧栏里的 Gitee 检查更新、失败说明，以及打开发布页的按钮 |
| [`v2.67-release`](https://github.com/QianmoNai/TaishanPiManager-Desktop/releases/tag/v2.67-release) | ADB 服务固定到 `127.0.0.1:5038` |

📌 版本标签沿用“源码改动前保存基线”的约定：旧 `v2.62` 指向动画改动前的代码，**不是** `v2.62-release` 的源码标签；`v2.67` 与 `v2.67-release` 同样是基线和发布标签的关系。仅修改文档、图片或示例插件包不创建新的主程序版本标签。使用方法见[使用说明](docs/使用说明.md)，开发与示例见[第三方插件包开发指南](docs/第三方插件开发.md)。

<a id="文档"></a>

## 📚 文档

| | |
| --- | --- |
| [README.md](README.md) | 英文总览，GitHub 默认显示 |
| 本文件 | 中文总览 |
| [docs/README.md](docs/README.md) | 专题文档索引（中英） |

`docs/` 中的专题说明仍是中文，路径保持不变。从索引进入即可。

- 🧩 [第三方插件包开发指南](docs/第三方插件开发.md)：插件包格式、独立页面、状态卡片、后台任务、板端 Shell 操作和开发示例。
- 📖 [使用说明](docs/使用说明.md)
- 🏗️ [运行与构建](docs/运行与构建.md)
- 🌐 [网络代理使用说明](docs/网络代理使用说明.md)
- 📜 [第三方组件说明](docs/第三方组件说明.md)
- ✅ [验证记录与历史索引](docs/验证记录.md)
- LD06 板端插件：[plugins/ld06-radar](plugins/ld06-radar/README.md)

## 🧪 开发与验证

运行源码测试：

```powershell
.\.venv\Scripts\python.exe -m unittest discover -s source -p "test_*.py"
```

构建使用 `source/build_desktop.spec`。依赖安装、输出目录、运行文件复制和成品自检步骤见[运行与构建](docs/运行与构建.md)；测试依赖实际环境，完整测试不等于全部硬件已经实机验证。

## 🤝 贡献

欢迎提交 Issue 报告问题或提出功能建议。提交代码时请说明：

1. 使用的泰山派系统版本和连接方式；
2. 是否安装了相关插件；
3. 复现步骤、预期行为和实际行为；
4. 相关日志或截图，以及是否影响 USB ADB 和局域网 ADB。

请从日志中去掉密码、令牌和私人订阅链接。

## ⚖️ 许可证

项目中包含的第三方组件分别遵循其原始许可证，详见 [`licenses/`](licenses/) 和 [第三方组件说明](docs/第三方组件说明.md)。

---

<p align="center">
  <a href="README.md">English</a> |
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="docs/README.md">文档索引</a> ·
  <a href="https://github.com/QianmoNai/TaishanPiManager-Desktop/releases">GitHub Releases</a> ·
  <a href="https://gitee.com/qianmonai/TaishanPiManager-Desktop/releases">Gitee Releases</a>
</p>
