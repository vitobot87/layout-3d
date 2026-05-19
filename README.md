# Layout 3D

Interactive 3D floorplan / room-layout prototype.

Live version:
https://layout-3d.theworstproductions.com

## How to edit the layout

Open `index.html` and edit the `walls` array near the top of the script.

Each wall looks like:

```js
{ id: 'AO', start: [359, 481.5], end: [309, 481.5], doorSize: 36, doorType: 'swing', label: 'entrance' }
```

Coordinates are in inches.

- `id` = wall label
- `start` / `end` = `[x, y]` points in inches
- `doorSize` = optional opening size in inches
- `doorType` = optional, e.g. `swing` or `sliding`
- `label` = optional human-readable note

Rooms are auto-detected from closed wall loops and assigned stable hashed names/colors.

## Run locally

No build step required. It uses Three.js from CDN.

From this folder:

```bash
python3 -m http.server 8080
```

Then open:

http://localhost:8080

## Controls

- **Plan**: top-down view
- **Iso**: 3D orbit view
- **FPS**: walkthrough mode
- **Labels**: toggle all labels
- Click/tap a wall or room to inspect it
