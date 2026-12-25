# Voxel alpine meadow

A 3D voxel valley drawn entirely by code: no images, models or sound files. Open `index.html` in a browser with WebGL 2 (three.js loads from a CDN, so you need to be online).

## Controls

| Action | How |
| --- | --- |
| Look around | Drag, or arrow keys |
| Move forward or back | Scroll, pinch, or `+` / `-` |
| Gust of wind with petals | Click the meadow |
| Sunrise to night | Sun and moon slider, or Day cycle |
| Wind strength | Pinwheel slider |
| Spring, summer, autumn, winter | Season buttons; Day cycle also moves to the next season at midnight |
| Drone flight over the lake | Fly |
| Wind, birds, crickets and footsteps | Sound |
| Walk in first person | Walk. WASD moves, Shift runs, Space jumps, mouse looks, click sends a gust, 1 to 4 change season, Esc stops. On a phone: left thumb walks, right thumb looks |
| Day cycle, Pause, Quality, Hide | More settings (the sliders icon) |
| Sharpness | Quality. Auto uses your screen's own pixels and eases down only if frames are slow; High never eases down; Max renders extra pixels |

## How it works

- **Terrain**: one height function, built from cubes at four sizes (0.25 to 1.5 units). Blocks no camera position can see are never built.
- **Shadows**: each block stores how high the horizon is towards sunrise and sunset, so shadows follow the sun at almost no cost.
- **Clouds**: ray-marched through a tiling 3D noise texture made at load time.
- **Lake**: the landscape is drawn a second time upside down and rippled.
- **Flowers and grass**: instanced, and bent in the vertex shader by one shared wind field.
- **Walking**: a second, full-circle version of the valley is built the first time you walk. Grass and flowers repeat on a tile around you and read the ground height from a texture.
- **Seasons**: four weights that ease towards the chosen season. Every block, blade and flower has its own random moment to change, so snow and autumn colour spread across the valley.
- **Sound**: one stereo noise loop is split into breeze, air, rustling grass and a faint hum, with a valley echo. It swells with the same gusts that bend the grass.
- **Lens**: depth of field, bloom, sun rays and tone mapping as post passes.

For a repeatable still frame, add `?still=1&t=17.5` (`t` is the hour; `s` is the season, 0 to 3; `x`, `y`, `z` move the camera; `f` from 0 to 1 is a point on the flight; `walk=x,z,turn,tilt` stands you in the meadow).
