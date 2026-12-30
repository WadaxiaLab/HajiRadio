# HajiRadio

![HajiRadio](docs/cover.webp)

> 把音乐还给桌面，把杂音留给过去。

**HajiRadio** 是一款面向 Windows 11 的轻量桌面悬浮音乐播放器，基于原生 WebView2 宿主与 Vue 3 构建，专注安静、克制的日常桌面听歌体验。

本项目为个人自用与兴趣驱动的开源作品，代码基本完全由 AI 工具生成，开发过程中借鉴了众多开源社区前辈的设计思路与工程成果。

---

## 一、快速概览

- **运行平台**：Windows 11（64 位，依赖系统内置 Microsoft Edge WebView2 Runtime）
- **当前版本**：`v1.0.2`
- **发布形式**：免费开源，提供 **安装版（Setup）** 与 **免安装便携版（Portable）**
- **主题模式**：支持「浮光暮黑（液态玻璃）」与「暗室剧场（纯黑磨砂，闲置自动退隐底栏）」双模式切换

> 演示视频与截图可前往 [Releases](https://github.com/WadaxiaLab/HajiRadio/releases) 页面或发布动态查看。

---

## 二、下载与安装

前往 [GitHub Releases](https://github.com/WadaxiaLab/HajiRadio/releases) 下载对应版本的安装包：

1. **安装版（`Setup`）**：双击运行安装向导，自动完成安装与快捷方式创建。
2. **便携版（`Portable`）**：解压后直接运行 `HajiRadio.exe`，无需安装。
3. **完整性校验**：每个正式版本均附带 `SHA256SUMS.txt`，可在 PowerShell 中运行 `Get-FileHash <文件名> -Algorithm SHA256` 核对哈希值。

---

## 三、基本使用

- **迷你条 / 主窗体切换**：点击迷你条与主窗体间可流畅形变切换；迷你条悬停时支持直接滚轮微调音量。
- **双主题切换**：顶部栏一键切换「浮光暮黑」与「暗室剧场」；暗室剧场下无操作一段时间后控制栏会自动下沉隐藏，鼠标移入即恢复。
- **曲库与搜索**：内置 3D 轮转盘歌单浏览、关键词瞬搜及快捷播放队列，满足日常听歌与切歌需求。

---

## 四、从源码构建（供参考）

如需在本地自行编译或二次开发，请先准备好以下环境：

- Windows 11（x64）
- Node.js（推荐 LTS 版本）
- Visual Studio / MSVC 构建工具（用于编译原生 WebView2 宿主壳）
- Inno Setup 6（仅在需要重新打包安装程序时使用）

构建前请先分别安装 `frontend/` 与 `backend/` 目录依赖，并参考仓库内脚本完成打包。

---

## 五、致谢（Acknowledgements）

HajiRadio 的诞生离不开开源社区与各位开发者的无私分享。以下仅如实列出本仓库依赖清单与源码中实际引入或参考的项目，向所有维护者与贡献者致以诚挚感谢：

### 1. 前端框架与构建工具

| 项目 | 仓库 / 官方链接 | 开源协议 | 用途 |
| --- | --- | --- | --- |
| [Vue](https://vuejs.org/) (`vue`) | https://github.com/vuejs/core | MIT | 前端视图框架 |
| [Pinia](https://pinia.vuejs.org) (`pinia`) | https://github.com/vuejs/pinia | MIT | 前端状态管理 |
| [Vite](https://vite.dev) (`vite`) | https://github.com/vitejs/vite | MIT | 前端开发服务器与打包工具（dev） |
| `@vitejs/plugin-vue` | https://github.com/vitejs/vite-plugin-vue | MIT | Vite Vue 单文件组件插件（dev） |
| [TypeScript](https://www.typescriptlang.org/) (`typescript`) | https://github.com/microsoft/TypeScript | Apache-2.0 | 类型系统与编译检查（dev） |
| `vue-tsc` | https://github.com/vuejs/language-tools | MIT | Vue SFC 类型检查（dev） |
| `@types/node` | https://github.com/DefinitelyTyped/DefinitelyTyped | MIT | Node.js 类型定义（dev） |

> **图标说明**：本项目未引入第三方图标库（如 Lucide / Heroicons / RemixIcon / FontAwesome 等），界面图标均在 `frontend/src/shell/components/HajiIcon.vue` 中以手写内联 SVG 实现。

### 2. 后端曲库接口与网络代理依赖

| 项目 | 仓库 / 官方链接 | 开源协议 | 说明 |
| --- | --- | --- | --- |
| `@neteasecloudmusicapienhanced/api` | https://github.com/NeteaseCloudMusicApiEnhanced/api-enhanced | MIT | 直接依赖，提供网易云音乐接口封装（仓库 `LICENSE` 保留上游 `Binaryify/NeteaseCloudMusicApi` 的 MIT 版权声明） |
| `http-proxy-agent` | https://github.com/TooTallNate/proxy-agents | MIT | 传递依赖，`backend/network_proxy.mjs` 直接 `require()` 用于 HTTP 代理 |
| `https-proxy-agent` | https://github.com/TooTallNate/node-https-proxy-agent | MIT | 传递依赖，`backend/network_proxy.mjs` 直接 `require()` 用于 HTTPS 代理 |
| `socks-proxy-agent` | https://github.com/TooTallNate/proxy-agents | MIT | 传递依赖，`backend/network_proxy.mjs` 直接 `require()` 用于 SOCKS 代理 |
| `@neteasecloudmusicapienhanced/unblockmusic-utils` | https://github.com/NeteaseCloudMusicApiEnhanced/UnblockNeteaseMusic-utils | MIT | `@neteasecloudmusicapienhanced/api` 引入的传递依赖 |
| `@unblockneteasemusic/server` | https://github.com/UnblockNeteaseMusic/server | LGPL-3.0-only | 由 `@neteasecloudmusicapienhanced/api` 间接引入的传递依赖（仓库未在 `package.json` 中直接声明；若打包分发请留意 LGPL-3.0 合规要求） |

> 注：以上传递依赖版本与协议均依据本机 `backend/package-lock.json` 与已安装的 `package.json` / `LICENSE` 核对得出（此外 `node-forge` 为 `BSD-3-Clause OR GPL-2.0` 双协议传递依赖）。

### 3. 原生宿主 SDK 与打包工具

| 项目 / 组件 | 官方链接 | 许可说明 | 用途 |
| --- | --- | --- | --- |
| Microsoft Edge WebView2 SDK | https://developer.microsoft.com/en-us/microsoft-edge/webview2/ | Microsoft 专有软件许可条款（非开源，允许免费随应用分发） | `third_party/webview2/`，原生壳内嵌 WebView2 宿主 |
| Inno Setup 6 | https://jrsoftware.org/isinfo.php | Inno Setup License（开源许可；非商用免费，商用用户按官方说明需购买许可） | 仅用于 `packaging/HajiRadio.iss` 构建 Windows 安装包，不链接进运行时 |

### 4. 视觉与交互参考

- **[Mineradio](https://github.com/XxHuberrr/Mineradio-paused)**（GPL-3.0-only，官网：https://mineradio.cn）—— 衷心感谢 Mineradio 作者 `XxHuberrr` 的创意与开源分享！本项目在纯 CSS 液态玻璃胶囊、黑曜石玻璃层次与高光描边等视觉与交互设计上深受其启发（详见 `frontend/src/shell/styles/tokens.css` 中的样式注释），特此致谢。本项目仅借鉴设计思路并独立实现，不包含其品牌标识或原创美术资源。

> 如在署名、引用或协议合规方面有任何疏漏，欢迎随时通过 Issue 告知，我会第一时间补充或调整。

---

## 六、开发说明

- 本项目为个人业余兴趣驱动的自用作品，**仓库代码基本完全由 AI 工具生成**，并经个人人工梳理、调校与真机验证后整理维护。
- 尽管已在本地进行了多轮功能与视觉测试，但由于本人精力与能力有限，项目中难免仍存在未及时发现的 Bug、边界情况或交互细节欠妥之处。如果你在使用过程中遇到问题，欢迎在 [Issues](https://github.com/WadaxiaLab/HajiRadio/issues) 中反馈交流，也请多多包涵。
- 如需二次开发或自定义构建，请遵守上述第三方依赖及参考项目的相应开源协议与许可条款。

---

## 七、免责声明（Disclaimer）

- **仅限个人学习交流**：本项目仅供个人学习、技术研究与日常交流使用，严禁用于任何商业用途、恶意抓取或再分发。
- **版权归属**：通过本播放器检索、展示与播放的音乐、歌词、封面及相关元数据，其版权均归原音乐平台、唱片公司及相应权利人所有；本项目与网易云音乐、腾讯 QQ 音乐及其他第三方平台均无任何隶属、合作或官方授权关系。
- **不提供付费或绕过限制功能**：本项目不提供任何付费服务，不破解加密音频，也不提供任何绕过平台会员权益、付费墙或版权限制的功能；所有内容均以原平台实际返回的可用状态为准。
- **风险自担**：软件按“现状（AS-IS）”提供，不作任何明示或默示担保。因第三方接口变动、网络环境差异、账号风控或平台政策调整所产生的一切后果与责任，均由使用者自行评估与承担。
