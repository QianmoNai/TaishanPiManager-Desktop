# Documentation

[English overview](../README.md) · [中文总览](../README.zh-CN.md)

GitHub shows [README.md](../README.md) by default. This directory keeps the existing Chinese guides. The English table is the map; open a file for the full text. Screenshot filenames stay as they are, including Chinese names under `promo/pictures/`.

The source tree on `master` is the same commit as GitHub tag [`v2.67-release`](https://github.com/QianmoNai/TaishanPiManager-Desktop/releases/tag/v2.67-release). Some guides were written when `v2.62-release` was the package they described, and a few verification notes still say later builds had not been published yet. Those sentences are the record from that writing. The Windows zip that matches this tree is the GitHub `v2.67-release` asset. The in-app update check reads Gitee only.

## English map

### Use the app

| Guide | What it covers |
| --- | --- |
| [使用说明.md](使用说明.md) | Install the portable zip, USB and LAN ADB, the `127.0.0.1:5038` server, the Gitee update check, everyday pages, hardware tools, and third-party ZIP import |
| [网络代理使用说明.md](网络代理使用说明.md) | Mihomo 1.19.31 ARM64: install, config import, LAN access, node tests, and uninstall |
| [串口高流量显示修复.md](串口高流量显示修复.md) | How the serial view bounds the text it shows, and what “save log” keeps |
| [plugins/ld06-radar/README.md](../plugins/ld06-radar/README.md) | Optional LD06 board helper: UART3, install path, and the view |

### Build and extend

| Guide | What it covers |
| --- | --- |
| [运行与构建.md](运行与构建.md) | Python 3.13 virtualenv, unit tests, and the PyInstaller portable zip |
| [第三方插件开发.md](第三方插件开发.md) | ZIP layout, `plugin.json`, shell scripts, polling, and the UI sample |
| [第三方组件说明.md](第三方组件说明.md) | Which third-party pieces are in the portable zip, and where their licenses and source archives are |

### Verification and history

[验证记录.md](验证记录.md) is the Chinese index of what was checked for each noted version. The files below stay in Chinese. A note applies to the version in its title. It is not a new hardware pass of the current tree.

| Guide | What it covers |
| --- | --- |
| [v2.67验证记录.md](v2.67验证记录.md) | Dedicated ADB port `5038` |
| [v2.66验证记录.md](v2.66验证记录.md) | Sidebar update text |
| [v2.65验证记录.md](v2.65验证记录.md) | Update failure detail and redirect limits |
| [v2.64验证记录.md](v2.64验证记录.md) | Gitee as the update source |
| [v2.63验证记录.md](v2.63验证记录.md) | First update-check implementation |
| [v2.48验证记录.md](v2.48验证记录.md) | Self-hosted public speed-test node |
| [v2.46验证记录.md](v2.46验证记录.md) | Camera preview |
| [RGB控制插件验证记录.md](RGB控制插件验证记录.md) | RGB plugin, recorded as v2.33 |
| [卸载验证记录.md](卸载验证记录.md) | Uninstall, recorded as v2.21 |
| [插件中心验证记录.md](插件中心验证记录.md) | Plugin center, recorded as v2.6 |
| [插件验证记录.md](插件验证记录.md) | Traffic plugin, recorded as v2.5 |
| [终端验证记录.md](终端验证记录.md) | Terminal, recorded as v2.4 |

Other per-version notes in this directory, named `v2.22验证记录.md` through `v2.31验证记录.md` and `v2.34验证记录.md` through `v2.45验证记录.md` and `v2.47验证记录.md`, are the same kind of Chinese record. Not every tag has a file.

Older write-ups live in [history/](history/):

| Guide | What it covers |
| --- | --- |
| [history/使用说明-v2.48及以前.md](history/使用说明-v2.48及以前.md) | User guide through v2.48 |
| [history/网络代理-v2.22至v2.30.md](history/网络代理-v2.22至v2.30.md) | Proxy notes from v2.22 to v2.30 |
| [history/桌面验证-v2.0至v2.3.md](history/桌面验证-v2.0至v2.3.md) | Early desktop checks |

### Images and recorded data

| Path | What it holds |
| --- | --- |
| [promo/pictures/](promo/pictures/) | Screenshots linked from the README. Several filenames are Chinese |
| [assets/](assets/) | Older interface shots used by past notes |
| [evidence/](evidence/) | JSON, text, and checksum files from recorded tests |

## 中文索引

本目录是现有中文说明。用户入门先看 [英文总览](../README.md) 或 [中文总览](../README.zh-CN.md)。`master` 与 GitHub 标签 [`v2.67-release`](https://github.com/QianmoNai/TaishanPiManager-Desktop/releases/tag/v2.67-release) 为同一提交。部分文档写成时，当时的发布包是 `v2.62-release`，个别验证记录仍写着后续版本尚未发布。那些句子保留为当时的记录。与当前源码对应的 Windows 压缩包是 GitHub 上的 `v2.67-release` 附件。应用内检查更新只查询 Gitee。

### 使用

| 文档 | 内容 |
| --- | --- |
| [使用说明.md](使用说明.md) | 便携包、USB / 局域网 ADB、`127.0.0.1:5038`、Gitee 检查更新、日常页面、硬件工具和第三方 ZIP |
| [网络代理使用说明.md](网络代理使用说明.md) | Mihomo 1.19.31 ARM64 的安装、导入、局域网访问、节点测试和卸载 |
| [串口高流量显示修复.md](串口高流量显示修复.md) | 串口显示缓存上限，以及“保存日志”保留的内容 |
| [plugins/ld06-radar/README.md](../plugins/ld06-radar/README.md) | 可选 LD06 板端助手：UART3、安装路径和视图 |

### 构建与扩展

| 文档 | 内容 |
| --- | --- |
| [运行与构建.md](运行与构建.md) | Python 3.13 虚拟环境、单元测试和 PyInstaller 便携包 |
| [第三方插件开发.md](第三方插件开发.md) | ZIP 结构、`plugin.json`、Shell 脚本、轮询和 UI 示例 |
| [第三方组件说明.md](第三方组件说明.md) | 便携包中的第三方组件，以及许可证和源码归档位置 |

### 验证与历史

[验证记录.md](验证记录.md) 汇总各版已经写下的检查。下面的文件仍是中文。每份记录只对应该标题里的版本，不是对当前源码重新做的硬件验收。

| 文档 | 内容 |
| --- | --- |
| [v2.67验证记录.md](v2.67验证记录.md) | 独立 ADB 端口 `5038` |
| [v2.66验证记录.md](v2.66验证记录.md) | 侧栏更新提示 |
| [v2.65验证记录.md](v2.65验证记录.md) | 更新失败详情和跳转限制 |
| [v2.64验证记录.md](v2.64验证记录.md) | 更新来源改为 Gitee |
| [v2.63验证记录.md](v2.63验证记录.md) | 最初的检查更新实现 |
| [v2.48验证记录.md](v2.48验证记录.md) | 自建公网测速节点 |
| [v2.46验证记录.md](v2.46验证记录.md) | 摄像头预览 |
| [RGB控制插件验证记录.md](RGB控制插件验证记录.md) | RGB 插件，记录为 v2.33 |
| [卸载验证记录.md](卸载验证记录.md) | 卸载，记录为 v2.21 |
| [插件中心验证记录.md](插件中心验证记录.md) | 插件中心，记录为 v2.6 |
| [插件验证记录.md](插件验证记录.md) | 流量插件，记录为 v2.5 |
| [终端验证记录.md](终端验证记录.md) | 终端，记录为 v2.4 |

同目录中 `v2.22验证记录.md` 至 `v2.31验证记录.md`、`v2.34验证记录.md` 至 `v2.45验证记录.md` 和 `v2.47验证记录.md` 也是同类中文记录。不是每个标签都有单独文件。

更早的说明在 [history/](history/)：

| 文档 | 内容 |
| --- | --- |
| [history/使用说明-v2.48及以前.md](history/使用说明-v2.48及以前.md) | 截至 v2.48 的使用说明 |
| [history/网络代理-v2.22至v2.30.md](history/网络代理-v2.22至v2.30.md) | v2.22 至 v2.30 的代理记录 |
| [history/桌面验证-v2.0至v2.3.md](history/桌面验证-v2.0至v2.3.md) | 早期桌面验证 |

### 图片与实测数据

| 路径 | 内容 |
| --- | --- |
| [promo/pictures/](promo/pictures/) | README 引用的截图，部分文件名为中文 |
| [assets/](assets/) | 旧版说明用过的界面图 |
| [evidence/](evidence/) | 实测留下的 JSON、文本和校验文件 |
