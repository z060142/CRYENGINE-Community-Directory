# CryMMD Tool

MikuMikuDance import and playback for the Sandbox: models, dances, poses, cameras, lights and music, with toon shading and moving hair and clothes.

| | |
| --- | --- |
| **Link** | https://github.com/z060142/CryMMDTool |
| **Category** | Plugins |
| **Engine version** | 5.7.1 |
| **Tags** | `mmd` `importer` `animation` `characters` `shaders` `toon` `stylized` `physics` `camera` `audio` `editor` |
| **Credits** | The skeleton update follows [saba](https://github.com/benikabocha/saba) by benikabocha; also uses stb_image and squish-ccr |
| **Install** | Copy the new files and apply the patch, then build the engine and Sandbox |
| **Download** | Source |
| **Requires** | Windows 10 or later, CRYENGINE 5.7.1 source and SDKs, Visual Studio 2022 |
| **Status** | D3D11 only. Import, playback and looks were tested on a plain 5.7.1 build; game mode, music and video recording only inside ReC Sandbox ([known limits](https://github.com/z060142/CryMMDTool/blob/main/src/Code/CryPlugins/CryMMD/docs/known-limits.md)) |
| **Demo** | [Video](https://www.youtube.com/watch?v=dyHdV7Yq_7s) |
| **Written in** | C++, HLSL |
| **Docs language** | English ([user guide](https://github.com/z060142/CryMMDTool/blob/main/src/Code/CryPlugins/CryMMD/docs/user-guide.md)) |
| **License** | MIT (original work), CRYENGINE license (engine-derived parts) |
| **First published** | 2027-01-02 |
| **Last updated** | 2027-01-02 |
| **Related** | [ReC Sandbox](ReC-Sandbox.md) (includes it) |

## What it does

- **Models** (`.pmx`, `.pmd`) become engine characters, and stages become static objects, without the Resource Compiler
- **Motions**: dances (`.vmd`), poses (`.vpd`), camera and light motions, and music
- **Secondary motion** for hair, skirts, capes and ropes on the engine's own simulators
- **Look**: a flat shader that shows the texture colour, a toon shader, outlines and a toon light component
- **Editor panes** for playback, parts, props, group dances, video recording and materials
