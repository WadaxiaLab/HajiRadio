<div align="center">

# HajiRadio

**为 Windows 11 打造的轻量高颜值桌面悬浮音乐播放器**

Win32 C++20 原生音频引擎 · 液态玻璃双主题 · 迷你悬浮条平滑变形 · 双核歌单与离线缓存

[[https://img.shields.io/github/v/release/WadaxiaLab/HajiRadio?label=Release&color=blue]](https://github.com/WadaxiaLab/HajiRadio/releases/latest)
[[https://img.shields.io/badge/Platform-Windows%2011%20x64-0078D6]](#下载与安装)
[[https://img.shields.io/badge/Audio-Win32%20C%2B%2B20%20%2F%20WASAPI-2ea44f]](#核心特性)

[立即下载最新版](https://github.com/WadaxiaLab/HajiRadio/releases/latest) · [核心特性](#核心特性) · [代理直连说明](#网络说明全局代理--tun-用户) · [常见问题](#常见问题)

</div>

## 简介

**HajiRadio** 是一款面向 Windows 11 的个人桌面音乐播放器，拒绝臃肿套壳与后台常驻吃内存。它采用 **Win32 C++20 + Media Foundation / WASAPI 原生音频管道 + WebView2** 架构，兼顾桌面美学与轻快流畅的日常听歌体验。

> 说明：本项目目前通过 GitHub Releases 发布 Windows 正式安装包与便携免安装版供免费体验。

## 核心特性

- **双主题液态玻璃美学**：内置「浮光暮黑」与「暗室剧场」双主题，支持基于专辑封面的动态氛围色提取；支持主面板与桌面迷你悬浮条平滑变形切换，待机与暂停零多余动画开销。
- **原生低占用音频引擎**：音频流拉取与解码完全在 Win32 C++20 / WASAPI 原生层完成，切歌响应快、缓冲防卡顿，长时间后台听歌依然轻巧稳定。
- **双核账号与混合歌单**：支持网易云音乐与 QQ 音乐双账号登录管理，支持跨平台创建本地混合歌单，并支持 WebDAV 云端备份歌单数据。
- **离线歌曲缓存与缓存优先**：后台静默缓存已播曲目（支持无损 / 极高 / 标准 / 跟随，0.2–100 GB 容量上限自定义与智能淘汰）；联网时优先命中本地缓存秒播，断网时歌单内原位灰显未缓存曲目，不打断听歌心流。
- **克制而顺手的系统细节**：
  - 支持网易云端真实听歌时长同步（Scrobble），在线流播与本地缓存播放均可正常计数；
  - Windows 锁屏时自动隐藏系统媒体控制条（SMTC），音乐后台照常播放，解锁后无缝恢复多媒体键与曲目显示；
  - 内置一键检查更新，直连 GitHub Releases 获取新版本。

## 下载与安装

前往 [**Releases 最新版本页面**](https://github.com/WadaxiaLab/HajiRadio/releases/latest) 下载：

| 版本 | 文件名 | 适用场景 |
| :--- | :--- | :--- |
| **安装包版** | `HajiRadio-Setup-1.0.1.exe` | 常规桌面安装，自动创建开始菜单快捷方式 |
| **便携免安装版** | `HajiRadio-Portable-1.0.1.zip` | 解压即用，内置运行环境，数据独立保存在同目录 `data/` |

> 如需核对文件完整性，可对照同页发布的 `SHA256SUMS.txt` 校验哈希值。
> 系统要求：Windows 11（x64），系统自带 Edge WebView2 运行时即可直接运行，无需单独安装 Node.js。

## 网络说明（全局代理 / TUN 用户）

HajiRadio 默认采用**直连模式**访问国内音乐接口，以获得最低延迟与最稳的音频流缓冲。

如果你开启了 Clash / Mihomo / v2rayN 等工具的**全局 TUN 模式**且出现加载慢或缓冲卡顿，建议切换为**规则模式（Rule）**，或将以下两个进程加入直连分流规则：

- `PROCESS-NAME,HajiRadio.exe,DIRECT`
- `PROCESS-NAME,HajiRadio-backend.exe,DIRECT`

## 常见问题

**Q：首次运行安装包时 Windows Defender SmartScreen 弹出“已保护你的电脑”？**  
A：个人独立发布的安装包暂未购买商业代码签名证书，属于正常提示。请确认下载来源为本仓库 Releases 并核对 `SHA256SUMS.txt` 一致后，点击「更多信息 → 仍要运行」即可。

**Q：缓存的歌曲占空间怎么管理？**  
A：打开软件右上角「设置 → 通用 → 离线歌曲缓存」，可随时开关缓存、切换缓存音质、自定义容量上限（默认 10 GB，最高 100 GB）或一键清空缓存。

**Q：如何获取后续版本更新？**  
A：打开软件右上角「设置 → 通用」，点击「检查更新」即可直连本仓库检查最新版本。

## 免责声明

1. 本软件仅供个人学习、桌面交互研究与日常自有账号听歌管理使用，完全免费。
2. 软件本身不存储、不分发任何受版权保护的音频文件，所有音乐内容与版权均归原音乐平台及版权方所有；请尊重音乐版权，支持正版服务。
