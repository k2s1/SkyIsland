# Sky Islands

A small playable floating-islands world in one HTML file.

**[Play it live](https://skyisland-6lf.pages.dev/)**

Built with MiniMax M4 inside WorkBuddy in 1 hr 08 mins for the Tencent M4 Challenge.

## Features

Five islands float over a sea of clouds, joined by rope bridges that sway in the wind and under your steps. Five smaller islets sit nearby. Waterfalls run from ponds off the edges. A windmill spins faster as the wind rises.

You play a small explorer in a hat and pack, with a scarf that trails in the wind, and a pale paper glider.

Ten crystals are scattered around the islands. Collect all ten and a hidden island rises out of the clouds, a rope bridge grows across to it, and a shrine with a crystal monument marks the sanctuary.

- Walk up to the bell in the main island's ruins and the waterfalls glow. Reach the sanctuary and they stay lit.
- Stone ruins on the main island: columns, arches, broken walls, and a stepped wall you can climb. One island has a gate and a ruined tower. One has a stack of rocks.
- Grass, flowers, rocks, dirt paths, and trees, some of them in blossom. Wind moves the grass, the leaves, the bridges, and the scarf.
- Time of day cycles through sunrise, golden hour, and night. Night brings stars, a moon, an aurora, fireflies, and crickets. The world starts in golden hour.
- Weather cycles through clear, windy, and light rain. In the wind, petals blow past.
- Birds fly in flocks. Music and effects are synthesized in the browser, and footsteps change on grass, wood, stone, and water.
- Fall into the clouds and you return to the last safe spot.

## Controls

Taken from the start-screen help and the in-game hint (`H` shows or hides the hint):

| Input | Action |
| --- | --- |
| WASD / Arrow keys | Walk |
| Shift | Run |
| Space | Jump, again to double jump, hold to glide |
| Drag | Look |
| Q / E | Look around |
| N | Time of day |
| T | Weather |
| M | Sound |
| H | Help |
| Enter, Space, or click | Start |

The scroll wheel zooms the camera.

## Run locally

Open `sky-islands.html` in a browser. It loads three.js from a CDN, so it needs internet. Or serve the folder and open `sky-islands.html` from the URL it prints:

```bash
npx serve
```

## Tech

three.js r160, a single HTML file, no build step.

## Deployment

Hosted on Cloudflare Pages.

[@k2sbhai](https://x.com/k2sbhai)
