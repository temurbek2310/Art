<h1 align="center">Voxel alpine meadow</h1>

<p align="center">
  A living 3D voxel valley, drawn entirely in code.<br>
  Walk the meadow, change the seasons, and drag the sun from sunrise to starlight.
</p>

<p align="center">
  <img alt="WebGL 2" src="https://img.shields.io/badge/WebGL-2-990000?logo=webgl&logoColor=white">
  <img alt="three.js r160" src="https://img.shields.io/badge/three.js-r160-000000?logo=threedotjs&logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-no_build_step-F7DF1E?logo=javascript&logoColor=black">
</p>

![A voxel flower meadow beside a lake, with snowy mountains under drifting clouds and a glass control bar](docs/preview.jpg)

There are no image textures, 3D models or sound files. The land, clouds, water, flowers and wind are all generated in the browser from one file, `index.html`. The pictures in `docs/` are screenshots of it.

## Contents

- [Features](#features)
- [Gallery](#gallery)
- [Quick start](#quick-start)
- [Controls](#controls)
- [How it works](#how-it-works)
- [Project structure](#project-structure)
- [Deployment and link previews](#deployment-and-link-previews)

## Features

- **Four seasons** that spread across the valley block by block, with falling snow, a frozen lake and blowing autumn leaves
- **Full day and night**, with sunset light, a moon, stars and fireflies
- **Walk mode** in first person, with running, jumping, wading and touch controls
- **Drone flight** over the lake and towards the peaks
- **Wind you can play with**: click the meadow to send a gust of petals through the grass
- **Generated sound**: mountain wind, birds, crickets and footsteps
- **Works on phones and computers**, with three quality settings and support for reduced motion

## Gallery

| Spring | Summer |
| --- | --- |
| ![The meadow in spring](docs/spring.jpg) | ![The meadow in summer, with red and yellow flowers](docs/summer.jpg) |
| **Autumn** | **Winter** |
| ![The meadow in autumn, with orange grass](docs/autumn.jpg) | ![The meadow in winter, with falling snow and a frozen lake](docs/winter.jpg) |
| **Night** | **Walk mode** |
| ![The meadow under a full moon](docs/night.jpg) | ![Flowers and grass at eye level in walk mode](docs/walk.jpg) |

## Quick start

There is nothing to install or build.

```bash
git clone https://github.com/temurbek2310/Art.git
```

Open `index.html` in a current version of Chrome, Edge, Firefox or Safari. You need WebGL 2 and an internet connection, because three.js and the fonts load from a CDN.

## Controls

| Action | How |
| --- | --- |
| Look around | Drag, or arrow keys |
| Move forward or back | Scroll, pinch, or <kbd>+</kbd> / <kbd>-</kbd> |
| Gust of wind | Click or tap the meadow |
| Time of day | Sun and moon slider |
| Wind strength | Pinwheel slider |
| Season | Season buttons |
| Day cycle, pause, quality, hide controls | Settings button |

**Walk mode**

| Action | Computer | Phone |
| --- | --- | --- |
| Walk | <kbd>W</kbd> <kbd>A</kbd> <kbd>S</kbd> <kbd>D</kbd> | Left thumb |
| Look | Mouse | Right thumb |
| Run | <kbd>Shift</kbd> | Push the stick all the way |
| Jump | <kbd>Space</kbd> | Not available |
| Gust of wind | Click | Tap |
| Change season | <kbd>1</kbd> to <kbd>4</kbd> | Show controls |
| Stop | <kbd>Esc</kbd> | Stop walking |

## How it works

| Part | Technique |
| --- | --- |
| Terrain | One height function, drawn as instanced block faces at several sizes. Blocks that no camera can see are never built. |
| Shadows | Each block stores how high the horizon is towards sunrise and sunset, so shadows follow the sun at almost no cost. |
| Clouds | Ray-marched through a tiling 3D noise texture made at load time. |
| Lake | The landscape is drawn a second time upside down, then rippled. |
| Plants | Instanced grass and flowers, bent in the vertex shader by one shared wind field. |
| Seasons | Four weights that ease towards the chosen season. Every block, blade and flower changes at its own random moment. |
| Walk mode | A full-circle version of the valley, built on first use. Plants repeat on a tile around the walker and read the ground height from a texture. |
| Sound | Web Audio noise split into breeze, air, grass and a faint hum, swelling with the same gusts that bend the grass. |
| Lens | Depth of field, bloom, sun rays and tone mapping as post-processing passes. |

<details>
<summary>Still frames for screenshots</summary>

Add `?still=1` to the address to draw one repeatable frame, for example `index.html?still=1&t=17.5&s=2`.

| Parameter | Meaning |
| --- | --- |
| `t` | Hour of the day, 0 to 24 |
| `s` | Season: 0 spring, 1 summer, 2 autumn, 3 winter |
| `x`, `y`, `z` | Camera turn (-1 to 1), height (0 to 1) and distance forward (0 to 1) |
| `f` | Point on the drone flight, 0 to 1 |
| `walk` | `x,z,turn,tilt` to stand in the meadow |

</details>

## Project structure

```text
.
├── index.html          The whole project: page, styles, shaders and scene
├── docs/
│   ├── og-image.jpg    Share image for social media, 1200 × 630
│   ├── preview.jpg     Main picture in this README
│   └── *.jpg           Gallery pictures
└── README.md
```

## Deployment and link previews

The project is a static page, so any static host works. For GitHub Pages, open **Settings → Pages**, choose **Deploy from a branch**, then pick `main` and `/ (root)`. The address will be `https://temurbek2310.github.io/Art/`.

`index.html` has Open Graph and Twitter Card tags for link previews. They point to that address, so if you host the page elsewhere, replace every `https://temurbek2310.github.io/Art/` in the `<head>`.

## Credits

Built with [three.js](https://threejs.org). Fonts: [Nunito](https://fonts.google.com/specimen/Nunito) and [Pixelify Sans](https://fonts.google.com/specimen/Pixelify+Sans).
