# CRYENGINE Community Edition

Community version of CRYENGINE 5.7 with full screen HLSL shaders, extra image controls, better rain, editor styles and rendering fixes.

| | |
| --- | --- |
| **Link** | https://github.com/Pterosoft/-CRYENGINE-Community-Edition- |
| **Category** | Engine branches |
| **Engine version** | 5.7.1 |
| **Tags** | `rendering` `shaders` `hlsl` `post-process` `sharpening` `dx12` `rain` `decals` `vegetation` `editor` `bug-fixes` |
| **Credits** | Contributors include Aulipe, HPirani, JosefFStraka and Shad0wrend |
| **Install** | Copy the changed files over the engine source, then build |
| **Download** | Source; built binaries through the project's Discord after they verify your access to the CRYENGINE source ([details](https://engine.pterosoftstudio.com/download/)) |
| **Requires** | CRYENGINE 5.7.1 source and SDKs |
| **Status** | **This is the older version (1.0).** Later versions are led by HPirani and have not been published yet |
| **Docs language** | English ([website](https://engine.pterosoftstudio.com/), [guides](https://engine.pterosoftstudio.com/learn/)) |
| **Written in** | C++, HLSL |
| **License** | MIT (original work), CRYENGINE license (engine) |
| **First published** | 2025-10-02 |
| **Last updated** | 2026-06-13 |
| **Related** | [CRYENGINE HLSL Shader Loading](CRYENGINE-HLSL-Shader-Loading.md), [CRYENGINE DXC Shader Compiler](CRYENGINE-DXC-Shader-Compiler.md), [CRYENGINE Comics Shader](CRYENGINE-Comics-Shader.md), [CRYENGINE Texture Sharpening Shader](CRYENGINE-Texture-Sharpening-Shader.md) |

## What it changes

Based on the [1.0 release notes](https://engine.pterosoftstudio.com/2025/10/03/1-0-release/).

**New**

- Full screen shaders written in HLSL, with a comic book style example
- Vibrance control (`r_Vibrance` or the Environment Editor)
- Texture sharpening (`r_TextureSharpening`)
- Improved rain, with 4K rain and puddle textures
- Custom Sandbox styles from `.qss` files

**Fixed**

- Shadows freezing on DX12
- Normals on glass shaders
- Shadows of merged vegetation
- Angle based fading of decals
- Dynamic textures in Flash/Scaleform UI

Plans for later versions are on the [roadmap](https://engine.pterosoftstudio.com/roadmap/).
