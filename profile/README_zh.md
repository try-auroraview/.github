<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/try-auroraview/.github/main/profile/assets/auroraview-logo-horizontal-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/try-auroraview/.github/main/profile/assets/auroraview-logo-horizontal-light.svg">
    <img src="https://raw.githubusercontent.com/try-auroraview/.github/main/profile/assets/auroraview-logo-horizontal-light.svg" alt="AuroraView — Rust-Powered WebView for Python &amp; DCC" width="460">
  </picture>
</p>

<p align="center">
  <strong>基于 Rust 的现代化 WebView 生态，面向 Python 桌面应用、DCC 软件与 AI Agent 界面。</strong><br>
  使用 React、Vue 或 TypeScript 构建现代界面，既可作为独立桌面应用运行，也能原生停靠嵌入 Maya、Houdini、3ds Max、Blender、Nuke、Unreal Engine 与 Unity。
</p>

<p align="center">
  <a href="https://try-auroraview.github.io/zh/">官网</a> •
  <a href="https://try-auroraview.github.io/auroraview/zh/">中文文档</a> •
  <a href="https://try-auroraview.github.io/zh/how-it-works/">工作原理</a> •
  <a href="https://try-auroraview.github.io/zh/ecosystem/">宿主支持矩阵</a> •
  <a href="https://try-auroraview.github.io/llms.txt">llms.txt</a> •
  <a href="https://github.com/try-auroraview/auroraview/releases">版本发布</a> •
  <a href="README.md">English</a>
</p>

---

## 一起决定未来的开发方向

欢迎为你常用的项目点 Star。你的支持会帮助我们决定在哪些项目上投入更多开发时间和资源。

欢迎在对应仓库提交 Issue，反馈问题、提出新功能建议，或分享真实的桌面应用与 DCC 界面开发流程。你的反馈能帮助我们不断完善 AuroraView 和 SDK。

如果我们尚未支持你需要的宿主软件或集成方式，欢迎随时[提交需求](https://github.com/try-auroraview/auroraview/issues)，告诉我们你的使用场景。

---

## 真实案例 Showcase

基于 AuroraView 构建的真实工具与应用，告别笨重 Electron 打包与过时原生控件：

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/try-auroraview/auroraview-dcc-shelves">DCC Tool Shelves（动态工具架）</a></h3>
      <p>基于 YAML 配置的跨 DCC 动态工具架，支持 Maya、Houdini、Nuke 实时搜索、自定义图标与原生 Python 执行。</p>
      <img src="https://raw.githubusercontent.com/try-auroraview/auroraview-dcc-shelves/main/docs/images/preview.gif" alt="AuroraView DCC Tool Shelves 实时运行演示" width="100%">
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/try-auroraview/auroraview-maya-outliner">Maya Outliner（Vue 3 + TypeScript）</a></h3>
      <p>通过 <code>QtWebView</code> 原生嵌入 Maya 的现代化场景大纲视图，支持 Python ↔ JS 双向实时同步。</p>
      <img src="https://raw.githubusercontent.com/try-auroraview/auroraview-maya-outliner/main/docs/preview.png" alt="AuroraView Maya Outliner 实机运行截图" width="100%">
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <h3><a href="https://github.com/try-auroraview/auroraview-gallery">AuroraView Gallery（交互式示例中心）</a></h3>
      <p>基于 React 构建的交互式功能展示应用，涵盖窗口特效、系统托盘、悬浮面板、双向 IPC、Chrome 扩展 API 兼容与独立应用打包。</p>
      <img src="https://raw.githubusercontent.com/try-auroraview/auroraview-gallery/main/gallery_screenshot.png" alt="AuroraView Gallery 交互式示例应用截图" width="100%">
    </td>
  </tr>
</table>

---

## 为什么选择 AuroraView？

- **约 5 MB 极致轻量**：直接复用系统原生 WebView（Windows `WebView2` / macOS `WKWebView` / Linux `WebKitGTK`），无需捆绑 Chromium。
- **零第三方 Python 依赖**：单个 PyO3 `abi3` 原生扩展，完整支持 **Python 3.7–3.13**（兼容老版本 DCC 生产环境）。
- **桌面与 DCC 统一开发**：一行代码启动独立桌面应用（`run_desktop()`）、原生 Qt 停靠控件（`QtWebView` / `QDockWidget`）或 HWND 句柄嵌入（`AuroraView`）。
- **原生面向 AI 与 MCP**：内置 MCP Server（`auroraview-mcp`）、支持 AG-UI / A2UI 的 Agent 运行时（`auroraview-ai`）以及可复用 React 对话工作区组件（`auroraview-agent-ui`）。
- **单文件离线打包**：使用 `auroraview-cli pack` 一键将前端与 Python 后端打包为独立可执行程序。

---

## 架构概览

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/try-auroraview/.github/main/profile/assets/auroraview-architecture-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/try-auroraview/.github/main/profile/assets/auroraview-architecture-light.svg">
    <img src="https://raw.githubusercontent.com/try-auroraview/.github/main/profile/assets/auroraview-architecture-light.svg" alt="AuroraView 架构图 — 独立桌面与 DCC 宿主、Python 适配层、Rust 核心、系统原生 WebView 与现代前端" width="100%">
  </picture>
</p>

---

## 生态项目地图

### 核心框架、SDK 与工具链
| 仓库 | 说明 |
| --- | --- |
| [auroraview](https://github.com/try-auroraview/auroraview) | Rust 核心、Python `abi3` 扩展包、Qt/HWND 集成、插件系统与 VitePress 文档 |
| [auroraview-web-sdk](https://github.com/try-auroraview/auroraview-web-sdk) | TypeScript 前端 SDK（`@auroraview/sdk` 强类型 IPC 桥、React / Vue 适配器与注入脚本） |
| [auroraview-cli](https://github.com/try-auroraview/auroraview-cli) | 独立客户端运行时与应用打包工具链（`auroraview-cli`、`auroraview-pack`、`auroraview-protect`） |
| [auroraview-offscreen](https://github.com/try-auroraview/auroraview-offscreen) | 面向自绘表面宿主的进程隔离离屏渲染与输入传输层 |
| [try-auroraview.github.io](https://github.com/try-auroraview/try-auroraview.github.io) | 组织官网、架构说明、宿主验证矩阵与 `llms.txt` 入口 |

### AI 与 Agent 技术栈
| 仓库 | 说明 |
| --- | --- |
| [auroraview-mcp](https://github.com/try-auroraview/auroraview-mcp) | 基于 `dcc-mcp-core` 的 Rust CDP-to-MCP `DccAdapter` 与 Python 工具/会话契约 |
| [auroraview-ai](https://github.com/try-auroraview/auroraview-ai) | 支持 AG-UI / A2UI 与多模型提供商的 Rust / Python AI Agent 运行时 |
| [auroraview-agent-ui](https://github.com/try-auroraview/auroraview-agent-ui) | 宿主无关的 React AI 对话与侧边栏工作区组件库（`@auroraview/agent-ui`） |

### DCC 与引擎宿主适配器
| 仓库 | 目标宿主 / 引擎 |
| --- | --- |
| [auroraview-maya](https://github.com/try-auroraview/auroraview-maya) | Autodesk Maya（`QtWebView` 停靠与主线程调度） |
| [auroraview-houdini](https://github.com/try-auroraview/auroraview-houdini) | SideFX Houdini（`QtWebView` 集成） |
| [auroraview-3dsmax](https://github.com/try-auroraview/auroraview-3dsmax) | Autodesk 3ds Max（原生 Qt 所有权、快捷键与主线程调度） |
| [auroraview-nuke](https://github.com/try-auroraview/auroraview-nuke) | Foundry Nuke（纯 Python 调度器与 Qt 适配器） |
| [auroraview-blender](https://github.com/try-auroraview/auroraview-blender) | Blender 原生插件与悬浮工具窗（实验性） |
| [auroraview-unreal](https://github.com/try-auroraview/auroraview-unreal) | Unreal Engine HWND / Slate 集成（实验性） |
| [auroraview-unity](https://github.com/try-auroraview/auroraview-unity) | Unity Editor 原生 WebView2 面板集成（预览版） |

### 示例、应用与 Showcase
| 仓库 | 说明 |
| --- | --- |
| [auroraview-dcc-shelves](https://github.com/try-auroraview/auroraview-dcc-shelves) | YAML 驱动的跨 DCC 动态工具架系统 |
| [auroraview-maya-outliner](https://github.com/try-auroraview/auroraview-maya-outliner) | Vue 3 + TypeScript Maya 场景大纲教学与参考应用 |
| [auroraview-gallery](https://github.com/try-auroraview/auroraview-gallery) | 交互式特性与组件展示应用 |
| [pyblish-auroraview](https://github.com/try-auroraview/pyblish-auroraview) | 支持原生 Qt 集成与可选 AI 辅助的 Pyblish Web 发布器 |

---

## 10 秒快速体验

```bash
# 无需安装直接体验（通过 uvx）
uvx auroraview --url https://try-auroraview.github.io/zh/
```

```python
# 或安装后一行代码启动独立 Python 桌面应用
# pip install auroraview
from auroraview import run_desktop

run_desktop(
    title="AuroraView Quick Start",
    html="<h1>Hello from AuroraView!</h1>",
    width=800,
    height=520,
)
```

---

## 参与贡献

欢迎提交宿主适配器、Showcase 演示、问题反馈与文档改进！请先阅读 [贡献指南](https://github.com/try-auroraview/auroraview/blob/main/CONTRIBUTING.md) 或查看 [品牌与 Logo 规范](https://github.com/try-auroraview/auroraview/blob/main/assets/brand/BRAND.md)。
