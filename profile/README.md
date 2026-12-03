<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/try-auroraview/.github/main/profile/assets/auroraview-logo-horizontal-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/try-auroraview/.github/main/profile/assets/auroraview-logo-horizontal-light.svg">
    <img src="https://raw.githubusercontent.com/try-auroraview/.github/main/profile/assets/auroraview-logo-horizontal-light.svg" alt="AuroraView — Rust-Powered WebView for Python &amp; DCC" width="460">
  </picture>
</p>

<p align="center">
  <strong>Modern web UIs for Python desktop apps, DCC software, and AI agents — powered by Rust.</strong><br>
  Build React, Vue, or TypeScript interfaces that run natively as standalone apps or docked panels inside Maya, Houdini, 3ds Max, Blender, Nuke, Unreal Engine, and Unity.
</p>

<p align="center">
  <a href="https://try-auroraview.github.io/">Website</a> •
  <a href="https://try-auroraview.github.io/auroraview/">Documentation</a> •
  <a href="https://github.com/try-auroraview/auroraview">Core Repo</a> •
  <a href="https://try-auroraview.github.io/ecosystem/">Host Matrix</a> •
  <a href="https://github.com/try-auroraview/auroraview/releases">Releases</a> •
  <a href="README_zh.md">中文</a>
</p>

---

## Live Showcases

Real production-style tools built with AuroraView — no mockups, no heavy Electron bundles:

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/try-auroraview/auroraview-dcc-shelves">DCC Tool Shelves</a></h3>
      <p>Dynamic YAML-configured tool shelf for Maya, Houdini, and Nuke with instant search, custom icons, and native Python execution.</p>
      <img src="https://raw.githubusercontent.com/try-auroraview/auroraview-dcc-shelves/main/docs/images/preview.gif" alt="AuroraView DCC Tool Shelves live demo" width="100%">
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/try-auroraview/auroraview-maya-outliner">Maya Outliner (Vue 3 + TypeScript)</a></h3>
      <p>Real-time scene hierarchy outliner embedded natively into Maya via <code>QtWebView</code> with bidirectional Python ↔ JS sync.</p>
      <img src="https://raw.githubusercontent.com/try-auroraview/auroraview-maya-outliner/main/docs/preview.png" alt="AuroraView Maya Outliner running in Maya" width="100%">
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <h3><a href="https://github.com/try-auroraview/auroraview-gallery">AuroraView Gallery</a></h3>
      <p>Interactive React showcase of window effects, system tray, floating panels, IPC patterns, Chrome extension APIs, and standalone packaging — runnable out of the box.</p>
      <img src="https://raw.githubusercontent.com/try-auroraview/auroraview-gallery/main/gallery_screenshot.png" alt="AuroraView Interactive Gallery application" width="100%">
    </td>
  </tr>
</table>

---

## Why AuroraView?

- **~5 MB native footprint**: Reuses the OS WebView (`WebView2` on Windows, `WKWebView` on macOS, `WebKitGTK` on Linux) instead of bundling Chromium.
- **Zero Python runtime dependencies**: Ships as a single PyO3 `abi3` wheel supporting **Python 3.7–3.13** (including legacy studio DCC runtimes).
- **Desktop & DCC unified**: Launch standalone apps with one line (`run_desktop()`), dock into Qt hosts (`QtWebView` / `QDockWidget`), or attach via native HWND (`AuroraView`).
- **AI & MCP native**: Built-in MCP server (`auroraview-mcp`), AG-UI / A2UI agent runtime (`auroraview-ai`), and reusable React agent workspace components (`auroraview-agent-ui`).
- **Single-file distribution**: Bundle frontend + Python backend into an offline executable with `auroraview-cli pack`.

---

## Architecture

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/try-auroraview/.github/main/profile/assets/auroraview-architecture-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/try-auroraview/.github/main/profile/assets/auroraview-architecture-light.svg">
    <img src="https://raw.githubusercontent.com/try-auroraview/.github/main/profile/assets/auroraview-architecture-light.svg" alt="AuroraView Architecture — Desktop, DCC Hosts, Python Layer, Rust Core, System Native WebView, and Frontend UI" width="100%">
  </picture>
</p>

---

## Ecosystem Map

### Core & SDK
| Repository | Description |
| --- | --- |
| [auroraview](https://github.com/try-auroraview/auroraview) | Rust core, Python `abi3` package, CLI packager, plugins, and documentation |
| [auroraview-web-sdk](https://github.com/try-auroraview/auroraview-web-sdk) | TypeScript frontend SDK (`window.auroraview` typed IPC, React & Vue adapters) |
| [auroraview-offscreen](https://github.com/try-auroraview/auroraview-offscreen) | Process-isolated offscreen frame & input renderer transport |

### AI & Agent Stack
| Repository | Description |
| --- | --- |
| [auroraview-mcp](https://github.com/try-auroraview/auroraview-mcp) | Rust CDP-to-MCP adapter & server exposing live WebView tools to AI agents |
| [auroraview-ai](https://github.com/try-auroraview/auroraview-ai) | Python AI Agent runtime supporting AG-UI, A2UI, and multi-provider models |
| [auroraview-agent-ui](https://github.com/try-auroraview/auroraview-agent-ui) | Host-independent React components for AI agent conversations and sidebars |

### DCC & Engine Host Adapters
| Repository | Host / Engine |
| --- | --- |
| [auroraview-maya](https://github.com/try-auroraview/auroraview-maya) | Autodesk Maya (`QtWebView` docking & main-thread dispatch) |
| [auroraview-houdini](https://github.com/try-auroraview/auroraview-houdini) | SideFX Houdini (`QtWebView` integration) |
| [auroraview-nuke](https://github.com/try-auroraview/auroraview-nuke) | Foundry Nuke (Python dispatcher & Qt adapter) |
| [auroraview-blender](https://github.com/try-auroraview/auroraview-blender) | Blender native add-on & floating tool windows |
| [auroraview-unreal](https://github.com/try-auroraview/auroraview-unreal) | Unreal Engine HWND / Slate integration |
| [auroraview-unity](https://github.com/try-auroraview/auroraview-unity) | Unity Editor native WebView2 panel integration |

### Showcases & Examples
| Repository | Description |
| --- | --- |
| [auroraview-dcc-shelves](https://github.com/try-auroraview/auroraview-dcc-shelves) | Dynamic YAML-driven DCC tool shelf system |
| [auroraview-maya-outliner](https://github.com/try-auroraview/auroraview-maya-outliner) | Production-style Vue 3 + TypeScript Maya Outliner |
| [auroraview-gallery](https://github.com/try-auroraview/auroraview-gallery) | Interactive feature & component showcase app |

---

## Try It in 10 Seconds

```bash
# Launch instantly without installing (via uvx)
uvx auroraview --url https://try-auroraview.github.io/
```

```python
# Or install and run a standalone Python desktop app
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

## Contribute

Host adapters, showcase demos, bug reports, and documentation improvements are always welcome! Start with the [Contributing Guide](https://github.com/try-auroraview/auroraview/blob/main/CONTRIBUTING.md) or browse the [Brand Guidelines](https://github.com/try-auroraview/auroraview/blob/main/assets/brand/BRAND.md).
