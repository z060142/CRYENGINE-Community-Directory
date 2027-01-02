# ReC Sandbox

Customized engine build for virtual film making, with a physical camera, scene-referred lighting, colour grading and film grain, plus extra global illumination, terrain and MikuMikuDance tools.

| | |
| --- | --- |
| **Link** | https://github.com/z060142/ReC-Sandbox |
| **Category** | Engine branches |
| **Engine version** | 5.7.1 |
| **Tags** | `rendering` `camera` `color-grading` `post-process` `lighting` `cinematics` `tracking` `film-grain` `depth-of-field` `motion-blur` `global-illumination` `ambient-occlusion` `exr` `terrain` `decals` `mmd` `python` |
| **Install** | Patch series or file overlay, then build |
| **Download** | Source |
| **Requires** | CRYENGINE 5.7.1 source and SDKs, Visual Studio 2022 |
| **Status** | Direct3D 11 only. Stock content has to be re-lit in physical units for the scene-referred path; the earlier pipeline is kept on the `stock-pipeline` branch |
| **Written in** | C++, HLSL, Python |
| **Docs language** | English |
| **License** | MIT (original work), CRYENGINE license (engine-derived parts) |
| **First published** | 2026-08-25 |
| **Last updated** | 2027-01-02 |
| **Related** | [ReC PhoneTracker](ReC-PhoneTracker.md) |

## What it changes

Based on the [README](https://github.com/z060142/ReC-Sandbox#readme), as of 2027-01-02.

**Camera and image**

- Physical camera with real lens, exposure and sensor settings, lens flaws, diffraction, ghosts, anamorphic and star filters, and viewfinder aids
- Scene-referred pipeline in ACEScg with an ACES 2.0 output, and OpenEXR export for DaVinci Resolve or Nuke
- Grading desk with every value animatable in TrackView
- Film grain based on film stock or on sensor noise
- Second depth of field method, and [Better Motion Blur](Better-Motion-Blur.md)
- Phone as a handheld camera controller, with [ReC PhoneTracker](ReC-PhoneTracker.md)

**Lighting**

- Light Propagation Volumes for dynamic global illumination (`r_LPV`)
- [CORTDO](CORTDO.md) occlusion, which can also improve SVOGI

**Scene and editor**

- Terrain plates and mesh blending from [Terrain System Upgrade](Terrain-System-Upgrade.md)
- [Meld Decal](Meld-Decal.md)
- MikuMikuDance characters and dances from [CryMMD Tool](CryMMD-Tool.md)
- Python access to the engine with [CrythonNative](CrythonNative.md)
- [Asset Browser thumbnail fixes](Asset-Browser-Thumbnail-Improvements.md)
