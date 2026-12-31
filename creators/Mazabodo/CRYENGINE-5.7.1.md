# CRYENGINE 5.7.1 Custom

Collection of rendering features, Sandbox tools and fixes on top of stock CRYENGINE 5.7.1, with one commit per feature so they can be picked individually.

| | |
| --- | --- |
| **Link** | https://github.com/Mazabodo-Games/CRYENGINE-5.7.1 |
| **Category** | Engine branches |
| **Engine version** | 5.7.1 |
| **Tags** | `rendering` `ray-tracing` `dxr` `dx12` `global-illumination` `reflections` `ambient-occlusion` `shadows` `dlss` `upscaling` `water` `hair` `shaders` `stylized` `pom` `editor` `lod` `packaging` `shader-cache` `bug-fixes` |
| **Install** | Build from source with the included batch files, or take single commits |
| **Download** | Source |
| **Requires** | Windows, Visual Studio 2022; FBX SDK 2016.1 for Sandbox; meshoptimizer and xatlas for the LOD Generator |
| **Status** | Stock behaviour can be selected for diffuse GI, reflections and sun shadows; ray-traced sun shadows need DX12 |
| **Written in** | C++, HLSL |
| **Docs language** | English |
| **License** | CRYENGINE license |
| **First published** | 2026-11-28 |
| **Last updated** | 2026-12-29 |
| **Related** | [CRYENGINE SWF UI from HTML](CRYENGINE-SWF-UI-from-HTML.md) |

## What it changes

Based on the README and commit history, as of 2026-12-29. Each link is the commit for that feature.

**Global illumination and reflections**

- [Ray-traced reflections](https://github.com/Mazabodo-Games/CRYENGINE-5.7.1/commit/c5096072) with software BVH or DXR
- [SVOGI and voxel-traced reflections update](https://github.com/Mazabodo-Games/CRYENGINE-5.7.1/commit/9088c363)
- [Probe GI](https://github.com/Mazabodo-Games/CRYENGINE-5.7.1/commit/dfb24a54), [Surfel GI](https://github.com/Mazabodo-Games/CRYENGINE-5.7.1/commit/365b91f4) and [Split Radiance Cascades](https://github.com/Mazabodo-Games/CRYENGINE-5.7.1/commit/2d7e0ee9), selected with `r_GI`
- [Planar reflections](https://github.com/Mazabodo-Games/CRYENGINE-5.7.1/commit/6325b500), [water and ocean](https://github.com/Mazabodo-Games/CRYENGINE-5.7.1/commit/d15310bf)

**Shadows and occlusion**

- [Soft (PCSS) and ray-traced sun shadows](https://github.com/Mazabodo-Games/CRYENGINE-5.7.1/commit/d69ea745)
- [Ground-truth directional occlusion](https://github.com/Mazabodo-Games/CRYENGINE-5.7.1/commit/5407f127), [ray-traced ambient occlusion](https://github.com/Mazabodo-Games/CRYENGINE-5.7.1/commit/c9998f83)
- [First-person shadow fix](https://github.com/Mazabodo-Games/CRYENGINE-5.7.1/commit/87b9a07d), [local light shadows on first-person models](https://github.com/Mazabodo-Games/CRYENGINE-5.7.1/commit/8bd168da), [real-time sun shadow resolution](https://github.com/Mazabodo-Games/CRYENGINE-5.7.1/commit/58f37f20)

**Materials and characters**

- [Eye](https://github.com/Mazabodo-Games/CRYENGINE-5.7.1/commit/75d97c6c), [hair](https://github.com/Mazabodo-Games/CRYENGINE-5.7.1/commit/d7d863a0) and [skin](https://github.com/Mazabodo-Games/CRYENGINE-5.7.1/commit/d2770788) shader fixes, [strand hair](https://github.com/Mazabodo-Games/CRYENGINE-5.7.1/commit/2bb64d35)
- [Anime and stylized shaders with outline](https://github.com/Mazabodo-Games/CRYENGINE-5.7.1/commit/0256b094)
- [POM self-shadowing for terrain, roads and decals](https://github.com/Mazabodo-Games/CRYENGINE-5.7.1/commit/e971713b)

**Performance and resolution**

- [DLSS and Streamline](https://github.com/Mazabodo-Games/CRYENGINE-5.7.1/commit/7f2030bb), [internal resolution scaling](https://github.com/Mazabodo-Games/CRYENGINE-5.7.1/commit/e0aabbb2), [lower frame cost](https://github.com/Mazabodo-Games/CRYENGINE-5.7.1/commit/440efbc5)

**Sandbox tools**

- [LOD Generator](https://github.com/Mazabodo-Games/CRYENGINE-5.7.1/commit/f9db1a56), [Shader Cache Builder](https://github.com/Mazabodo-Games/CRYENGINE-5.7.1/commit/5506720b), [Project Packager](https://github.com/Mazabodo-Games/CRYENGINE-5.7.1/commit/ad69a1e3)
- [Texture Toolkit](https://github.com/Mazabodo-Games/CRYENGINE-5.7.1/commit/2353dd30), [Flow Graph scripting control](https://github.com/Mazabodo-Games/CRYENGINE-5.7.1/commit/159a6af4), [Bridge export](https://github.com/Mazabodo-Games/CRYENGINE-5.7.1/commit/da3d6389)
- [Classic menus and docking](https://github.com/Mazabodo-Games/CRYENGINE-5.7.1/commit/7e001788), [background launch](https://github.com/Mazabodo-Games/CRYENGINE-5.7.1/commit/db693f14), [Environment Editor update](https://github.com/Mazabodo-Games/CRYENGINE-5.7.1/commit/735e9175), [Launcher project picker](https://github.com/Mazabodo-Games/CRYENGINE-5.7.1/commit/ba81ace4)

**Fixes**

- [DX12 resource lifetime](https://github.com/Mazabodo-Games/CRYENGINE-5.7.1/commit/e46e78ea), [VCloth skin mapping and pinning](https://github.com/Mazabodo-Games/CRYENGINE-5.7.1/commit/f43c2917), [auto-merged vegetation physics and shadows](https://github.com/Mazabodo-Games/CRYENGINE-5.7.1/commit/15058bc5)
- [Console batch file heap overrun](https://github.com/Mazabodo-Games/CRYENGINE-5.7.1/commit/714745d8), [GameSDK weapon sensor shutdown](https://github.com/Mazabodo-Games/CRYENGINE-5.7.1/commit/c477d66c)
