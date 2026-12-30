# CRYENGINE Community Directory

A directory of engine branches, feature patches, plugins, tools and documentation made by members of the CRYENGINE community, grouped by person.

## Members

<!-- Keep members in alphabetical order, here and below. -->

- [Sherefox](#sherefox)

---

### Sherefox

[GitHub](https://github.com/z060142)

**Engine branches**

| Name | Engine version | Description |
| --- | --- | --- |
| [ReC Sandbox](https://github.com/z060142/ReC-Sandbox) | 5.7.1 | Customized engine build for virtual film making, with a physical camera, scene-referred lighting and colour grading. |

**Feature patches**

| Name | Engine version | Description |
| --- | --- | --- |
| [Asset Browser Thumbnail Improvements](https://github.com/z060142/CE-assets-thumbnail-update) | 5.7.1 | Engine patch that fixes and improves the stock thumbnail generation. |
| [Better Motion Blur](https://github.com/z060142/CE-5.7.1-Better-Motion-Blur) | 5.7.1 | Engine patch that adds a second, depth-aware motion blur filter. |
| [CORTDO](https://github.com/z060142/CTDO) | 5.7.1 | Engine patch for more accurate directional occlusion than the stock SSDO, building on [CORTAO](https://github.com/theagentd/CORTAO) by Daniel Isheden. |
| [Meld Decal](https://github.com/z060142/Meld-Decal) | 5.7.1 | Engine patch version of the Meld Decal plugin. |
| [Terrain System Upgrade](https://github.com/z060142/CE-5.7.1-Terrain-system-upgrade) | 5.7.1 | Engine patches for blending meshes into terrain, placeable terrain plates and non-destructive baking. |

**Plugins**

| Name | Engine version | Description |
| --- | --- | --- |
| [AssetThumbnailStudio](https://github.com/z060142/CryAssetThumbnailStudio-Plugin) | 5.7.1 | Sandbox plugin that regenerates Asset Browser thumbnails on a lit studio stage. |
| [CEVPlayer](https://github.com/z060142/CEVPlayer) | 5.7.1 | Video playback full screen, on materials and in UI. Rewrite of the [original](https://github.com/afrostalin/CEVPlayer) by Ilya Chernetsov (afrostalin). |
| [CrythonNative](https://github.com/z060142/Crython-plugin) | 5.7 | Sandbox plugin that exposes the engine and editor C++ APIs to Sandbox Python. |
| [Meld Decal plugin](https://github.com/z060142/CRYENGINE-Meld-Decal-plugin) | 5.7.1 | Blends the seam between intersecting models, without rebuilding the engine. |
| [QuixelCEBridge](https://github.com/z060142/Quixel-CE-Bridge) | 5.7 | Sends Megascans assets from Quixel Bridge or Fab straight into Sandbox. |

**Tools**

| Name | Engine version | Description |
| --- | --- | --- |
| [CryEngine Texture Processor](https://github.com/z060142/Cryengine-Texture-Processor) | - | Turns PBR texture sets and FBX models into engine-ready textures and materials. |
| [ReC PhoneTracker](https://github.com/z060142/ReC-PhoneTracker) | 5.7 | Android app that turns a phone into a 6DoF camera tracker and lens controller for ReC Sandbox. |

**Documentation**

| Name | Engine version | Description |
| --- | --- | --- |
| [CRYENGINE 5.7 Documentation](https://github.com/z060142/CRYENGINE-5.7-Documents) | 5.7 | Unofficial Markdown conversion of Crytek's official documentation. |
| [CRYENGINE 5.7 Python Documentation](https://github.com/z060142/CRYENGINE-5.7-python-documents) | 5.7 | Unofficial guide and API reference for Python in Sandbox, in English and Chinese. |

---

## Entry format

Each member gets one section, with one table per category. Leave out the ones that would be empty, and sort entries by name.

- **Engine branches**: complete customized versions of the engine
- **Feature patches**: changes to apply to the engine source, each adding or fixing one feature
- **Plugins**: engine or Sandbox plugins, including Python ones
- **Tools**: standalone programs and apps that run outside the engine
- **Documentation**: manuals, references and tutorials

```markdown
### Member name

[GitHub](https://github.com/username)

**Tools**

| Name | Engine version | Description |
| --- | --- | --- |
| [Name](https://example.com) | 5.7 | One sentence on what it does. |
```

Use `-` when the engine version is not stated. Link to the original author's page rather than a re-upload. List a fork only if it has its own changes, and credit the original author in the description.
