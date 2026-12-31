# CRYENGINE Community Directory

A directory of engine branches, feature patches, plugins, tools and documentation made by members of the CRYENGINE community, grouped by person.

## Members

<!-- Keep members in alphabetical order, here and below. -->

- [BingLeon](#bingleon)
- [brickengineer](#brickengineer)
- [Dowon](#dowon)
- [LavenderCloud](#lavendercloud)
- [narassvetah](#narassvetah)
- [Sherefox](#sherefox)
- [Von Bismarck](#von-bismarck)

---

### BingLeon

[GitHub](https://github.com/randomperson189)

**Shaders**

| Name | Engine version | Description | Tags | Credits | Install | Download | Requires | Status | Demo | Written in | Docs language | License | First published | Last updated | Related |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [CE5-CelShader](https://github.com/randomperson189/CE5-CelShader) | 5.7.1 | Cel shader for CRYENGINE 5, made of shader files only. | `rendering` `shaders` `cel-shading` `stylized` | - | Copy the prebuilt pak into the engine folder | [Releases](https://github.com/randomperson189/CE5-CelShader/releases) | - | - | [Image in README](https://github.com/randomperson189/CE5-CelShader#readme) | HLSL | English | MIT | 2026-10-04 | 2026-10-04 | - |

**Plugins**

| Name | Engine version | Description | Tags | Credits | Install | Download | Requires | Status | Demo | Written in | Docs language | License | First published | Last updated | Related |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [ComponentsPlus](https://github.com/randomperson189/ComponentsPlus) | 5.7 | Adds helper components that expose more engine functions to Schematyc and C++, such as animation, physics, ragdoll, camera, network and behavior tree helpers. | `schematyc` `components` `animation` `physics` `ragdoll` `camera` `multiplayer` `ai` | CollisionMask component from Crytek's GalaxSys sample; logo by [PixelAZ](https://github.com/77pixelAZ) | Copy the prebuilt DLL folders and add it to the project file | Source, prebuilt DLLs in `bin` | - | - | - | C++ | English | MIT | 2026-04-12 | 2026-12-30 | GameSDK-New |
| [ECS-AreaTrigger](https://github.com/randomperson189/ECS-AreaTrigger) | 5.7 | AreaTrigger as an entity component, with a Flow Graph node. | `components` `triggers` `flowgraph` `gameplay` | - | Copy the prebuilt DLL folders and add it to the project file | Source, prebuilt DLLs in `bin` | - | - | [Image in README](https://github.com/randomperson189/ECS-AreaTrigger#readme) | C++ | English | MIT | 2026-04-14 | 2026-10-04 | GameSDK-New |

**Project templates**

| Name | Engine version | Description | Tags | Credits | Install | Download | Requires | Status | Demo | Written in | Docs language | License | First published | Last updated | Related |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [GameSDK-New](https://github.com/randomperson189/GameSDK-New) | 5.7 | Port of GameSDK to CRYENGINE 5's entity component system and Schematyc, with player, weapons, inventory, NPCs and game rules. | `gamesdk` `schematyc` `components` `gameplay` `weapons` `ai` `flowgraph` | Based on Crytek's GameSDK | Open as a project, prebuilt DLL included | Source | About 6 GB for the repository | In development; bugs and unfinished features expected | - | C++ | English | Not stated | 2026-05-16 | 2026-12-29 | ComponentsPlus, ECS-AreaTrigger |
| [Improved CE5 Project Templates](https://github.com/randomperson189/Improved-CE5-Project-Templates) | 5.7.1 | Improved versions of the default project templates, with movement fixes, jumping and added Schematyc variations. | `schematyc` `components` `gameplay` `multiplayer` | Based on Crytek's default templates | Copy over the engine's Templates folder, replacing files | Source | - | - | [Image in README](https://github.com/randomperson189/Improved-CE5-Project-Templates#readme) | C++, C# | English | Not stated | 2026-04-15 | 2026-10-08 | - |

---

### brickengineer

[GitHub](https://github.com/brickengineer)

**Tools**

| Name | Engine version | Description | Tags | Credits | Install | Download | Requires | Status | Demo | Written in | Docs language | License | First published | Last updated | Related |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [BCRYExporter](https://github.com/brickengineer/BCRYExporter) | - | Blender add-on that exports models, characters, animations, physics proxies and materials to CRYENGINE without going through FBX. | `blender` `exporter` `assets` `materials` `characters` `animation` `physics` `lod` | Started by [AFCStudio](https://github.com/AFCStudio/BCRYExporter), continued by [LeonidasWhite](https://github.com/LeonidasWhite/BCRYExporter) for Blender 2.79-2.8; full author list in the source | Copy folder, nothing to build | [Releases](https://github.com/brickengineer/BCRYExporter/releases) | Blender 4.5 LTS (tags for 4.2 to 4.4 available); Resource Compiler from CRYENGINE | Does not support Blender 5.0 or newer, which removed the COLLADA support it relies on; still maintained for 4.5 | - | Python | English ([PDF manual](https://github.com/brickengineer/BCRYExporter/blob/master/BCry_Exporter_Document.pdf)) | GPL-2.0-or-later (stated in the source files) | 2021-01-09 | 2026-11-16 | - |

---

### Dowon

[GitHub](https://github.com/cryenginecitadel-Dowon)

**Tools**

| Name | Engine version | Description | Tags | Credits | Install | Download | Requires | Status | Demo | Written in | Docs language | License | First published | Last updated | Related |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [Vertex Color Master Adv CE](https://github.com/cryenginecitadel-Dowon/blender_vertex_color_master_Adv_CE) | - | Blender add-on for vertex colors, updated for current Blender, with automatic setup of CRYENGINE vegetation bending. | `blender` `vertex-color` `vegetation` `ambient-occlusion` `baking` | Fork of [Vertex Color Master](https://github.com/andyp123/blender_vertex_color_master) by Andrew Palmer | Prebuilt, installed from disk as a Blender extension | [Releases](https://github.com/cryenginecitadel-Dowon/blender_vertex_color_master_Adv_CE/releases) | Blender 4.2 or newer (targets 5.3) | Detail Bending is in release 0.94.0; Grass Patch, Merged Mesh and Touch Bending are only in the source (0.95.0) so far; Boolean breakable is planned | [Images in README](https://github.com/cryenginecitadel-Dowon/blender_vertex_color_master_Adv_CE#readme) | Python | English | GPL-3.0-or-later | 2026-12-08 | 2026-12-12 | - |

---

### LavenderCloud

**Tools**

| Name | Engine version | Description | Tags | Credits | Install | Download | Requires | Status | Demo | Written in | Docs language | License | First published | Last updated | Related |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [CryTextureToolkit](https://discord.com/channels/281533815824973824/1573568253098328245) | - | PowerShell tool with a simple menu for packing and converting textures: gloss into normal map alpha, opacity into diffuse alpha, detail maps, metallic to specular and roughness to gloss. | `textures` `materials` `pbr` `channel-packing` `image-conversion` | - | Run the script with PowerShell, nothing to build | [Discord](https://discord.com/channels/281533815824973824/1573568253098328245) (server members only) | Windows, [ImageMagick](https://imagemagick.org/) 7 | - | - | PowerShell | English | Not stated | 2026-11-21 | - | - |

---

### narassvetah

[GitHub](https://github.com/narassvetah) · [Patreon](https://www.patreon.com/cw/narassvewtah) · [Boosty](https://boosty.to/narassvetah/donate?forPost=12779885)

**Engine branches**

| Name | Engine version | Description | Tags | Credits | Install | Download | Requires | Status | Demo | Written in | Docs language | License | First published | Last updated | Related |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [CRYENGINE-5.6.7](https://github.com/narassvetah/CRYENGINE-5.6.7) | 5.6.7 | Engine branch with Lumetri-style colour grading in the environment editor, lens rain effects, and added scope lens, glass liquid and metal flakes shaders. | `rendering` `color-grading` `post-process` `shaders` `time-of-day` `lens-effects` `editor` | Fork of [derplayer/CRYENGINE-5.6.7](https://github.com/derplayer/CRYENGINE-5.6.7) | Build from source | Source | Visual Studio and the CRYENGINE SDKs | No feature documentation; the description is based on the code changes | - | C++, HLSL | - | CRYENGINE license | 2026-10-22 | 2026-12-26 | - |

**Tools**

| Name | Engine version | Description | Tags | Credits | Install | Download | Requires | Status | Demo | Written in | Docs language | License | First published | Last updated | Related |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [CHERNOZEM FORGE](https://github.com/narassvetah/CHERNOZEM-FORGE) | - | Desktop toolkit for naming, batch renaming and converting textures and other game assets, with a CRYENGINE profile that includes `_ddna` packing. Also has profiles for Unreal Engine, Unity, Godot and UNIGINE. | `assets` `textures` `naming` `batch-rename` `image-conversion` `pbr` `channel-packing` | - | Installer, or run from source | [Releases](https://github.com/narassvetah/CHERNOZEM-FORGE/releases) | Windows 10/11; Python 3.11 or newer if running from source | DDNA textures are packed as PNG and still need the CRYENGINE Resource Compiler; interface in 33 language variants, only English and Russian complete | - | Python | English, Russian | MIT | 2026-11-29 | 2026-12-04 | - |

---

### Sherefox

[GitHub](https://github.com/z060142)

**Engine branches**

| Name | Engine version | Description | Tags | Credits | Install | Download | Requires | Status | Demo | Written in | Docs language | License | First published | Last updated | Related |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [ReC Sandbox](https://github.com/z060142/ReC-Sandbox) | 5.7.1 | Customized engine build for virtual film making, with a physical camera, scene-referred lighting and colour grading. | `rendering` `camera` `color-grading` `post-process` `lighting` `cinematics` `tracking` | - | Patch series or file overlay, then build | Source | CRYENGINE 5.7.1 source and SDKs, Visual Studio 2022 | Direct3D 11 only | - | C++, Python | English | MIT (original work), CRYENGINE license (engine-derived parts) | 2026-08-25 | 2026-12-30 | ReC PhoneTracker, Better Motion Blur, Terrain System Upgrade, Meld Decal, CrythonNative |

**Feature patches**

| Name | Engine version | Description | Tags | Credits | Install | Download | Requires | Status | Demo | Written in | Docs language | License | First published | Last updated | Related |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [Asset Browser Thumbnail Improvements](https://github.com/z060142/CE-assets-thumbnail-update) | 5.7.1 | Engine patch that fixes and improves the stock thumbnail generation. | `editor` `assets` `thumbnails` | - | Patch or file overlay, then build | Source | CRYENGINE 5.7.1 source | - | - | C++ | English | Not stated | 2026-07-22 | 2026-07-22 | AssetThumbnailStudio |
| [Better Motion Blur](https://github.com/z060142/CE-5.7.1-Better-Motion-Blur) | 5.7.1 | Engine patch that adds a second, depth-aware motion blur filter. | `rendering` `post-process` `motion-blur` | - | Patch, then build | Source | CRYENGINE 5.7.1 source | Tested on DX11 inside ReC Sandbox; the standalone patch was built but not run | - | C++, HLSL | English | MIT (original work), CRYENGINE license (engine-derived parts) | 2026-12-30 | 2026-12-30 | ReC Sandbox |
| [CORTDO](https://github.com/z060142/CTDO) | 5.7.1 | Engine patch for more accurate directional occlusion than the stock SSDO, building on [CORTAO](https://github.com/theagentd/CORTAO) by Daniel Isheden. | `rendering` `ambient-occlusion` `lighting` | [CORTAO](https://github.com/theagentd/CORTAO) by Daniel Isheden | Patch, then build | Source | CRYENGINE 5.7.1 source | Run on DX11 only; DX12 and Vulkan compile but are untested | - | C++, HLSL, Python | English, Traditional Chinese | CRYENGINE license (patch), MIT (CORTAO port) | 2026-12-02 | 2026-12-30 | - |
| [Meld Decal](https://github.com/z060142/Meld-Decal) | 5.7.1 | Engine patch version of the Meld Decal plugin. | `rendering` `decals` `materials` | - | Patch, then build | Source | CRYENGINE 5.7.1 source | - | [Video](https://www.youtube.com/watch?v=uLiv10fIpzY) | C++, HLSL | English | MIT (original work), CRYENGINE license (engine-derived parts) | 2026-12-11 | 2026-12-11 | Meld Decal plugin (use one or the other) |
| [Terrain System Upgrade](https://github.com/z060142/CE-5.7.1-Terrain-system-upgrade) | 5.7.1 | Engine patches for blending meshes into terrain, placeable terrain plates and non-destructive baking. | `terrain` `rendering` `materials` `editor` | - | Patch series, then build | Source | CRYENGINE 5.7.1 source | - | - | C++ | English | MIT (original work), CRYENGINE license (engine-derived parts) | 2026-09-02 | 2026-12-09 | ReC Sandbox |

**Plugins**

| Name | Engine version | Description | Tags | Credits | Install | Download | Requires | Status | Demo | Written in | Docs language | License | First published | Last updated | Related |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [AssetThumbnailStudio](https://github.com/z060142/CryAssetThumbnailStudio-Plugin) | 5.7.1 | Sandbox plugin that regenerates Asset Browser thumbnails on a lit studio stage. | `editor` `assets` `thumbnails` | - | Prebuilt or build from source | [Releases](https://github.com/z060142/CryAssetThumbnailStudio-Plugin/releases) | CRYENGINE source if building; CryAgentSDK optional | - | - | C++ | English | Not stated | 2026-07-17 | 2026-07-18 | Asset Browser Thumbnail Improvements |
| [CEVPlayer](https://github.com/z060142/CEVPlayer) | 5.7.1 | Video playback full screen, on materials and in UI. Rewrite of the [original](https://github.com/afrostalin/CEVPlayer) by Ilya Chernetsov (afrostalin). | `video` `ui` `audio` `flowgraph` `schematyc` | [Original](https://github.com/afrostalin/CEVPlayer) by Ilya Chernetsov (afrostalin) | Setup script that copies, patches and builds | Source ([Releases](https://github.com/z060142/CEVPlayer/releases)) | Windows 10/11 x64, CRYENGINE 5.7.1 source, Visual Studio 2022 | - | - | C++, C | English | BSL-1.0 | 2026-11-15 | 2026-11-27 | - |
| [CrythonNative](https://github.com/z060142/Crython-plugin) | 5.7 | Sandbox plugin that exposes the engine and editor C++ APIs to Sandbox Python. | `editor` `python` `scripting` `automation` | - | Prebuilt or build from source | [Releases](https://github.com/z060142/Crython-plugin/releases) | CRYENGINE source if building | - | - | C++ | English, Traditional Chinese | MIT | 2026-12-01 | 2026-12-01 | CRYENGINE 5.7 Python Documentation, QuixelCEBridge |
| [Meld Decal plugin](https://github.com/z060142/CRYENGINE-Meld-Decal-plugin) | 5.7.1 | Blends the seam between intersecting models, without rebuilding the engine. | `rendering` `decals` `materials` | - | Prebuilt or build from source | [Releases](https://github.com/z060142/CRYENGINE-Meld-Decal-plugin/releases) | Two shader files added to the engine folder; source and Visual Studio 2022 if building | - | [Video](https://www.youtube.com/watch?v=uLiv10fIpzY) | C++, HLSL | English | MIT (original work), CRYENGINE license (engine-derived parts) | 2026-12-11 | 2026-12-11 | Meld Decal (use one or the other) |
| [QuixelCEBridge](https://github.com/z060142/Quixel-CE-Bridge) | 5.7 | Sends Megascans assets from Quixel Bridge or Fab straight into Sandbox. | `assets` `materials` `textures` `megascans` `fbx` `python` | - | Copy folder, nothing to build | [Releases](https://github.com/z060142/Quixel-CE-Bridge/releases) | Quixel Bridge or Fab; PySide2 for the panel | - | - | Python | English | Not stated | 2026-11-09 | 2026-11-30 | CryEngine Texture Processor |

**Tools**

| Name | Engine version | Description | Tags | Credits | Install | Download | Requires | Status | Demo | Written in | Docs language | License | First published | Last updated | Related |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [CryEngine Texture Processor](https://github.com/z060142/Cryengine-Texture-Processor) | - | Turns PBR texture sets and FBX models into engine-ready textures and materials. | `assets` `materials` `textures` `fbx` | - | Prebuilt or build from source | [Releases](https://github.com/z060142/Cryengine-Texture-Processor/releases) | Windows; RC.exe from CRYENGINE for DDS output; Rust if building | - | - | Rust, Python | English, Chinese | Not stated | 2025-04-06 | 2026-12-09 | QuixelCEBridge |
| [ReC PhoneTracker](https://github.com/z060142/ReC-PhoneTracker) | 5.7 | Android app that turns a phone into a 6DoF camera tracker and lens controller for ReC Sandbox. | `camera` `tracking` `cinematics` `android` | - | Build from source | Source | Android phone with ARCore, ReC Sandbox; Android Studio or JDK 17 to build | Android only | - | Kotlin | English | Not stated | 2026-09-26 | 2026-09-26 | ReC Sandbox |

**Documentation**

| Name | Engine version | Description | Tags | Credits | Install | Download | Requires | Status | Demo | Written in | Docs language | License | First published | Last updated | Related |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [CRYENGINE 5.7 Documentation](https://github.com/z060142/CRYENGINE-5.7-Documents) | 5.7 | Unofficial Markdown conversion of Crytek's official documentation. | `reference` `manual` | Original text by Crytek GmbH | None, read online | Source | - | - | - | Markdown | English | Content is the property of Crytek GmbH | 2026-06-20 | 2026-06-21 | CRYENGINE 5.7 Python Documentation |
| [CRYENGINE 5.7 Python Documentation](https://github.com/z060142/CRYENGINE-5.7-python-documents) | 5.7 | Unofficial guide and API reference for Python in Sandbox, in English and Chinese. | `reference` `python` `scripting` `editor` `tutorial` | - | None, read online | Source | - | - | - | Markdown | English, Traditional Chinese, Simplified Chinese | Not stated | 2026-06-19 | 2026-06-21 | CrythonNative, CRYENGINE 5.7 Documentation |

---

### Von Bismarck

[GitHub](https://github.com/VonBismarck1986)

**Plugins**

| Name | Engine version | Description | Tags | Credits | Install | Download | Requires | Status | Demo | Written in | Docs language | License | First published | Last updated | Related |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [CryNoesis](https://github.com/VonBismarck1986/CryNoesis) | - | Noesis GUI integration for CRYENGINE. | `ui` `noesis-gui` `rendering` | Fork of [sunnlok/CryNoesis](https://github.com/sunnlok/CryNoesis) | Build from source, with engine changes | Source | [StageApiRework](https://github.com/sunnlok/CRYENGINE/tree/StageApiRework) engine changes by sunnlok; [Noesis SDK](https://www.noesisengine.com/developers/downloads.php) | Last updated in 2023 | - | C++ | English | Not stated | 2023-03-07 | 2023-03-12 | - |
| [CryOdin](https://github.com/VonBismarck1986/CryOdin) | 5.7 | In-game voice and text chat through 4Players ODIN, with 3D voices, HRTF, reverb, radio effects, push to talk and dedicated server support. Works without engine changes. | `voip` `voice-chat` `text-chat` `audio` `multiplayer` `networking` `dedicated-server` `schematyc` `components` | Uses the [ODIN SDK](https://github.com/4Players/odin-sdk) by 4Players and [miniaudio](https://miniaud.io/) | Prebuilt or build from source | [Releases](https://github.com/VonBismarck1986/CryOdin/releases) | ODIN SDK 2.x (`odin.dll` and `odin_crypto.dll`); ODIN is an online service, see 4Players for access and pricing; CRYENGINE source if building | Described by the author as a first attempt; plays voices through miniaudio, not CryAudio | - | C++ | English | Not stated | 2026-11-03 | 2026-11-03 | - |

---

## Entry format

Each member gets one section, with one table per category. Leave out the ones that would be empty, and sort entries by name.

- **Engine branches**: complete customized versions of the engine
- **Feature patches**: changes to apply to the engine source, each adding or fixing one feature
- **Shaders**: shader files only, no engine source changes
- **Plugins**: engine or Sandbox plugins, including Python ones
- **Project templates**: game projects and templates to build your own game on
- **Tools**: programs, apps and add-ons for other software (such as Blender) that run outside the engine
- **Documentation**: manuals, references and tutorials

```markdown
### Member name

[GitHub](https://github.com/username)

**Tools**

| Name | Engine version | Description | Tags | Credits | Install | Download | Requires | Status | Demo | Written in | Docs language | License | First published | Last updated | Related |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [Name](https://example.com) | 5.7 | One sentence on what it does. | `tag` | - | Prebuilt | [Releases](https://example.com) | Windows | - | - | C++ | English | MIT | 2026-01-01 | 2026-01-01 | - |
```

- **Credits**: original author or work it is based on
- **Status**: what has been tested or is known not to work, as stated by the author
- **Demo**: video, images or playable build
- **Docs language**: languages the documentation is written in
- **License**: `Not stated` when the repository has none, which means permission to reuse has not been given
- **First published / Last updated**: dates of the repository, as of when the entry was last edited
- **Related**: other entries it works with, replaces or is part of

Use `-` when something is not stated or does not apply. Link to the original author's page rather than a re-upload. List a fork only if it has its own changes, and credit the original author in the description.

## Tags

A tag says what an entry is about, not what kind of entry it is. Use as many as fit: add a tag if someone searching for it would want to find the entry. Pick from this list first, and add new ones here.

`ai` `ambient-occlusion` `android` `animation` `assets` `audio` `automation` `baking` `batch-rename` `blender` `camera` `cel-shading` `channel-packing` `characters` `cinematics` `color-grading` `components` `decals` `dedicated-server` `editor` `exporter` `fbx` `flowgraph` `gameplay` `gamesdk` `image-conversion` `lens-effects` `lighting` `lod` `manual` `materials` `megascans` `motion-blur` `multiplayer` `naming` `networking` `noesis-gui` `pbr` `physics` `post-process` `python` `ragdoll` `reference` `rendering` `schematyc` `scripting` `shaders` `stylized` `terrain` `text-chat` `textures` `thumbnails` `time-of-day` `tracking` `triggers` `tutorial` `ui` `vegetation` `vertex-color` `video` `voice-chat` `voip` `weapons`
