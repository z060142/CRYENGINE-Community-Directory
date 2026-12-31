# CryEngineCE

Engine branch that brings CRYENGINE to web browsers (WebGPU) and macOS (Metal), adds static DDGI and a new UI system, and removes much of the legacy code.

| | |
| --- | --- |
| **Link** | https://github.com/yunnibbd/CryEngineCE |
| **Category** | Engine branches |
| **Engine version** | 5.7.1 |
| **Tags** | `web` `webgpu` `wasm` `macos` `metal` `linux` `android` `rendering` `global-illumination` `ddgi` `path-tracing` `ui` `cloth` `characters` `cross-platform` |
| **Credits** | Made with [yuyueplus](https://github.com/yuyueplus), who has most of the commits |
| **Install** | Build from source with CMake |
| **Download** | Source ([Releases](https://github.com/yunnibbd/CryEngineCE/releases) hold the SDKs, web shader tools and a GameSDK sample project) |
| **Requires** | Visual Studio 2022 or 2026 on Windows; FBX SDK 2016.1 for Sandbox; Emscripten and a browser with WebGPU for web builds |
| **Status** | Static DDGI is DX11 only and off by default; Android and path tracing are in separate branches; Scaleform, C# and WAF are removed, so projects that need them will not work as is |
| **Written in** | C++ |
| **Docs language** | English, Simplified Chinese |
| **License** | CRYENGINE license; the repository also has an MIT license file |
| **First published** | 2026-01-15 |
| **Last updated** | 2026-12-22 |
| **Related** | [CryUltralight](CryUltralight.md) (included) |

## What it changes

Based on the commit history and documents of the repository, as of 2026-12-22. The history starts from a complete engine, so changes made before that are not visible.

**Platforms**

- **Web**: runs the engine in the browser through WebAssembly and a WebGPU renderer, with packaging from Sandbox ([guide](https://github.com/yunnibbd/CryEngineCE/blob/main/Documentation/WebLauncher.md))
- **macOS**: native Metal renderer for arm64, including GameSDK
- **Linux**: launcher build with Clang
- Shader caches for WebGPU and Metal are generated from the regular CryFX shaders

**Rendering**

- Static DDGI for DX11, with baking, probe volumes and viewport editing in Sandbox

**UI**

- CryGameUI, a canvas UI system with its own Sandbox editor ([guide](https://github.com/yunnibbd/CryEngineCE/blob/main/Documentation/CryGameUI.md), in Chinese)
- FairyGUI runtime in C++, used to move GameSDK away from Scaleform
- CryUltralight and CEVPlayer are included as plugins

**Removed or modernized**

- Scaleform, the embedded C# runtime and the WAF build system are removed
- Sandbox no longer depends on MFC and ATL, and starts without the Launcher
- Builds with Visual Studio 2026

**Not merged into main yet**

- [`codex/character-runtime`](https://github.com/yunnibbd/CryEngineCE/tree/codex/character-runtime): real-time path tracing on Vulkan and DXR with ReSTIR GI and NVIDIA denoisers, layered cloth, character IK, OpenXR and an MCP bridge for Sandbox
- [`codex/android-launcher`](https://github.com/yunnibbd/CryEngineCE/tree/codex/android-launcher): Android launcher using Vulkan
