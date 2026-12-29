<div align="left">

# Brackey Learn

**A baked lighting study in Unity — one room, one monkey, and two glowing panels with no Light components.**

![Unity](https://img.shields.io/badge/Unity_2022.3-fed001?style=for-the-badge&logo=unity&logoColor=1a1a00)
![Progressive Lightmapper](https://img.shields.io/badge/Progressive_Lightmapper-2d2d2d?style=for-the-badge&logo=unity&logoColor=fed001)
![Post Processing](https://img.shields.io/badge/Post_Processing-fed001?style=for-the-badge&logo=unity&logoColor=1a1a00)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2d2d2d?style=for-the-badge&logo=githubactions&logoColor=fed001)

</div>

## Preview

<p align="center">
  <img src="docs/preview.png" width="96%" alt="Monkey head between a yellow and a cyan glowing panel in a dark room">
</p>

> Follows the [Brackeys lighting tutorial](https://www.youtube.com/watch?v=VnG2gOKV9dw) from 2018, redone in Unity 2022.3 with the Built-in Render Pipeline.

## Features

- **Emissive light only:** a cyan panel and a yellow panel light the whole room — the scene has no Light components.
- **Baked bounce light:** the Progressive Lightmapper stores three bounces in one 1024×1024 directional lightmap.
- **Baked ambient occlusion:** corners and contact areas darken without a screen-space effect.
- **Post processing:** bloom, vignette, and ACES color grading, with temporal anti-aliasing on the camera.
- **Atmosphere:** exponential squared fog at low density, no skybox.

## Installation

Open the project with Unity 2022.3.62f3.

```bash
# 1. Get the project
git clone https://github.com/muhammadzaini213/Brackey-Learn.git

# 2. Open the folder in Unity Hub

# 3. Open the scene: Assets/Scenes/SampleScene.unity
```

> The baked lightmap is part of the repository — the scene looks right without baking again.

## Lighting setup

| Setting | Value |
|---|---|
| Lightmapper | Progressive CPU |
| Lightmap resolution | 20 texels per unit |
| Direct / indirect / environment samples | 32 / 1024 / 256 |
| Max bounces | 3 |
| Directional mode | Directional |
| Ambient occlusion | On, max distance 1 |
| Realtime global illumination | Off |
| Color space | Linear |

> To bake again, open Window > Rendering > Lighting and press Generate Lighting.

## Automated builds

`.github/workflows/build.yml` builds the scene for Windows and Linux on GitHub Actions.

| Trigger | Result |
|---|---|
| Push to `main`, pull request, manual run | Both builds as run artifacts |
| Push a `v*` tag | Both builds in a GitHub release |

| Secret | Content |
|---|---|
| `UNITY_EMAIL` | Unity account email |
| `UNITY_PASSWORD` | Unity account password |

> The build shows the scene from a fixed camera — close it with Alt+F4.

## Project structure

```
Brackey-Learn/
├── .github/workflows/          # Windows and Linux build
├── Assets/
│   ├── Material/               # Emissive materials and lighting settings
│   ├── Models/                 # Room and monkey
│   └── Scenes/
│       ├── SampleScene.unity   # The lit scene
│       ├── SampleScene/        # Baked lightmap and lighting data
│       └── SampleScene_Profiles/  # Post processing profile
└── docs/                       # README image
```

## License

No license file is included. The room and monkey models come from the tutorial download and belong to their owners.

## Connect

[![Portfolio](https://img.shields.io/badge/Portfolio-fed001?style=for-the-badge&logo=google-chrome&logoColor=1a1a00)](https://zaini.web.id/)
[![Itch.io](https://img.shields.io/badge/ITCH.IO-2d2d2d?style=for-the-badge&logo=itch.io&logoColor=fed001)](https://lordzaini.itch.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-fed001?style=for-the-badge&logoColor=1a1a00)](https://www.linkedin.com/in/muhammad-zaini-a8582b306)
