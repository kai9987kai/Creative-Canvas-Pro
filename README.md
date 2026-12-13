# Creative Canvas Pro

**Draw · Design · Map · Export**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![HTML5 Canvas](https://img.shields.io/badge/HTML5-Canvas-E34F26)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E)
![Dependencies](https://img.shields.io/badge/Runtime%20dependencies-None-success)

Creative Canvas Pro is a lightweight, dependency-free, browser-based 2D creative editor for drawing, map building, level-design blockouts, diagrams and visual planning. It combines freehand drawing with editable canvas objects, individual layer controls, geometric tools and project persistence in a single HTML application.

Originally developed as Map-Builder, the project has evolved into a functional object-based editor rather than a static UI prototype. No framework, package installation, account, API key or backend service is required.

[View application source](index.html) · [Report an issue](https://github.com/kai9987kai/Creative-Canvas-Pro/issues) · [License](LICENSE)

## Contents

- [Features](#features)
- [Getting started](#getting-started)
- [Editing workflow](#editing-workflow)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Saving, importing and exporting](#saving-importing-and-exporting)
- [Technical architecture](#technical-architecture)
- [Use cases](#use-cases)
- [Current limitations](#current-limitations)
- [Development and testing](#development-and-testing)
- [Contributing](#contributing)
- [License](#license)

## Features

| Area | Capabilities |
| --- | --- |
| Drawing | Free Draw, Contour, Rectangle, Circle, Line, Ruler, Road, Corner and Eraser |
| Annotation | Editable text labels, font-size and text-colour controls, map and transport emoji symbols |
| Object editing | Select, Move, Resize, Rotate, duplicate, copy, paste and delete |
| Styling | Stroke, fill, background and label colours; stroke width and selected-object opacity |
| Alignment | Left, centre, right, top, middle and bottom alignment relative to the visible canvas |
| Layers | Individual object selection, visibility, locking, deletion and front/back stacking |
| Navigation | Pan, zoom controls, pointer-centred zoom, reset and fit to content |
| Precision | Configurable grid, grid snapping, ruler and Shift-assisted drawing/transforms |
| History | Undo/redo using up to 80 stored state snapshots |
| Persistence | Browser local-storage autosave, JSON project downloads and JSON import |
| Image handling | Local image import via file picker or drag and drop; images become editable canvas objects |
| Export | High-DPI PNG and basic SVG output |
| Interface | Light/dark UI, tooltips, live coordinates, object count and first-run What's New popup |

### Drawing and map-building tools

| Tool | Purpose |
| --- | --- |
| Free Draw | Sketch freehand paths. |
| Contour | Create filled, freeform outlines for regions and terrain concepts. |
| Rectangle / Circle | Place geometric objects for layouts, buildings and symbols. |
| Line / Ruler | Draw straight segments and measure distances in canvas units. |
| Road | Draw stylised road paths for maps and transport layouts. |
| Corner | Create corner-shaped geometry. |
| Eraser | Erase using a composited drawing stroke. |
| Text | Add editable annotations to the canvas. |
| Pick Color | Sample a rendered pixel and use its colour as the stroke colour. |
| Select / Move / Resize / Rotate | Manipulate existing objects and their transform handles. |
| Pan | Navigate the workspace without changing object coordinates. |

### Object-based editing

Drawn elements are stored as individual objects rather than being permanently flattened into a single bitmap. Select objects directly on the canvas or through the Layers panel, change their appearance, reorder their stacking, and use visibility or locking to organise complex scenes.

The editor supports selection bounding boxes, eight resize handles and a rotation handle. Hold Shift during supported operations to constrain drawing or resizing, or snap rotation in 15-degree increments.

## Getting started

### Option A — run the HTML file directly

1. Download the repository using **Code → Download ZIP**, then extract it.
2. Open `index.html` in a modern browser.
3. Close the first-run information popup and begin creating.

### Option B — clone and serve locally

```bash
git clone https://github.com/kai9987kai/Creative-Canvas-Pro.git
cd Creative-Canvas-Pro
python -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000) in your browser.

Python is optional and is only used here to provide a local static HTTP server. The application itself is written entirely in HTML, CSS and JavaScript.

### Option C — deploy as a static website

The repository can be hosted on GitHub Pages or another static hosting service. For GitHub Pages, select the `main` branch and root directory in **Settings → Pages**. No build command is required.

## Editing workflow

1. **Prepare the workspace:** choose a background colour, grid spacing and whether to enable snapping.
2. **Create:** select a drawing tool and configure stroke, fill or text properties. Use roads, contours and geometric shapes to construct the scene.
3. **Annotate:** add labels, measurements and emoji symbols. Double-click an unlocked text label to edit its contents.
4. **Refine:** select objects, reposition them, use resize/rotation handles, duplicate elements and adjust opacity.
5. **Organise:** use the Layers panel to select, hide, lock or delete objects. Bring objects to the front or send them to the back.
6. **Save:** download a JSON project file for continued editing.
7. **Export:** frame the scene with Fit or the zoom/pan controls, then export a PNG or supported SVG elements.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| V | Select |
| M | Move |
| P | Free Draw |
| R | Rectangle |
| C | Circle |
| L | Line |
| T | Text |
| E | Eraser |
| H | Pan |
| Ctrl/Cmd + Z | Undo |
| Ctrl/Cmd + Shift + Z or Ctrl/Cmd + Y | Redo |
| Ctrl/Cmd + C | Copy selected object |
| Ctrl/Cmd + V | Paste copied object |
| Ctrl/Cmd + D | Duplicate selected object |
| Delete / Backspace | Delete selected object |
| Space + drag | Pan |
| Mouse wheel / trackpad scroll | Pan |
| Ctrl/Cmd + wheel | Zoom around pointer |
| Shift | Constrain supported drawing/resize operations; snap rotation |
| Double-click text | Edit an unlocked label |

Copy and paste operate on the editor's internal object clipboard, not a general-purpose system image clipboard. Some shortcuts are disabled while typing in form fields.

## Saving, importing and exporting

| Action | Output / behaviour |
| --- | --- |
| Save JSON | Downloads `creative-canvas-project.json` and stores a local copy. |
| Load Autosave | Restores the saved project from browser local storage. |
| Import JSON / Image | Opens a project JSON file or loads a browser-supported local image. |
| Drag and drop | Accepts JSON and image files in the workspace. |
| Export PNG | Downloads `creative-canvas.png`, rendered at the device pixel ratio with the current viewport and background. |
| Export SVG | Downloads `creative-canvas.svg` containing supported visible vector/text objects and the background. |

JSON is the recommended format for editable backups. Imported project JSON replaces the current scene. Save your existing project before importing another one.

Imported images are represented using data URLs and are initially scaled to at most 420 canvas units in width, preserving their aspect ratio. They can be edited as canvas objects after placement.

Autosave is local to the browser and origin; it does not synchronise across devices. Clearing site data or using another browser can make previous autosaves unavailable. Large image-heavy projects can exceed local-storage limits, so keep independent JSON backups.

### Export fidelity

PNG captures the rendered viewport without interactive editing overlays. Use **Fit** and adjust the viewport before exporting if the artwork extends beyond the visible area.

SVG currently supports rectangles, circles, lines/rulers as line primitives, labels, emoji text, freehand paths and contours. Roads, corners, raster image objects and eraser compositing are not represented in the current SVG exporter, and ruler measurement annotations are not reproduced. Use PNG where these features are important.

## Technical architecture

The application is implemented in a single self-contained file, [`index.html`](index.html), with embedded CSS and JavaScript.

| Subsystem | Implementation |
| --- | --- |
| Interface | HTML controls, responsive layout and CSS theme variables |
| Rendering | HTML Canvas 2D API with device-pixel-ratio-aware sizing |
| Editor engine | `AdvancedDrawingTool` class, exposed as `window.creativeCanvas` after initialization |
| Scene model | Ordered array of shape objects with geometry, appearance, visibility, locking and rotation |
| Interaction | Pointer events, keyboard events, hit testing and transform handles |
| Viewport | World-coordinate geometry with zoom and translation |
| History | Deep-cloned project snapshots, bounded to 80 entries |
| Persistence | JSON serialization, localStorage and FileReader |
| Export | Offscreen canvas/PNG blob and generated SVG markup |

The application uses browser-native APIs with no external runtime libraries or CDN assets. The principal workflow is:

```mermaid
flowchart LR
    A[User input] --> B[AdvancedDrawingTool]
    B --> C[Scene objects]
    C --> D[Canvas 2D renderer]
    D --> E[Interactive workspace]
    C --> F[History and local storage]
    C --> G[JSON and SVG export]
    D --> H[PNG export]
```

### Project format

The current serializer writes a version-2 JSON project containing:

- `version`: project format version.
- `shapes`: editable scene objects in drawing order.
- `backgroundColor`: scene background colour.
- `gridEnabled`, `snapEnabled`, `gridSize`: workspace grid settings.
- `dark`: interface theme preference.

The viewport, internal clipboard and undo/redo history are session state rather than part of the saved project format.

### Repository structure

```text
Creative-Canvas-Pro/
├── index.html          # Complete editor, styles and rendering engine
├── README.md           # Documentation
├── LICENSE             # MIT license
├── CODE_OF_CONDUCT.md  # Community guidelines
└── SECURITY.md         # Security reporting policy
```

## Use cases

- **Game design:** prototype top-down levels, encounter layouts, routes and environmental blockouts.
- **Map design:** sketch road networks, regions, transport routes and points of interest.
- **Creative illustration:** combine freehand marks, geometric shapes, images and annotations.
- **Visual planning:** create diagrams, layouts, concept boards and spatial explanations.
- **Education:** demonstrate geometric concepts or sketch annotated visual examples.
- **Rapid prototyping:** build early visual ideas without installing a dedicated graphics application.

## Current limitations

- This is a general-purpose creative canvas, not a GIS, CAD or survey-grade measurement system. The ruler measures canvas distances, not calibrated real-world units.
- Selection and alignment currently operate on an individual object, not a multi-object group.
- The Layers panel represents scene objects; it does not currently implement nested layer groups.
- SVG export is partial, as described above; PNG is the better choice for full rendered-scene fidelity.
- PNG export uses the current viewport rather than an automatically calculated full-document export boundary.
- Local storage is subject to browser quotas and storage policies; a portable JSON file is the safest project backup.
- The current implementation uses pointer events, but full mobile/stylus compatibility and accessibility have not been independently validated.
- The project does not currently ship a dedicated automated test suite.

## Development and testing

Edit `index.html` and reload the application. There is no compilation or dependency installation step.

When making changes, check the following in a modern desktop browser:

- [ ] Draw each supported shape and place text, emoji and imported images.
- [ ] Select, move, resize and rotate objects at different zoom levels.
- [ ] Check grid snapping, alignment, visibility, locking and front/back ordering.
- [ ] Exercise copy/paste, duplicate, delete, undo and redo.
- [ ] Save a JSON project, reload it and compare objects and settings.
- [ ] Refresh the page and check autosave restoration.
- [ ] Compare PNG output with the intended viewport and inspect supported SVG elements.
- [ ] Check light/dark themes, keyboard interactions and browser console errors.
- [ ] Confirm existing features continue working after any new feature is introduced.

This is a suggested manual regression checklist, not a report of completed tests.

### Possible future development

The following are potential extensions, not claims of implemented functionality:

- Multi-selection, object grouping, layer folders and distribution tools.
- Full-scene SVG export, configurable export bounds and resolution.
- More shape primitives, Bézier curves, editable path nodes and gradients.
- Asset libraries, map templates and reusable symbols.
- Spatial indexing and rendering optimisation for larger scenes.
- More robust project validation, storage recovery and automated browser regression tests.
- Improved touch, pen and keyboard accessibility.

## Contributing

Issues and pull requests are welcome. Please describe the proposed change, include reproducible steps for bugs, and provide screenshots or example project files when useful.

Changes should preserve existing editing functionality and project compatibility wherever possible. Document intentional changes to the project format or export behaviour.

See the [Code of Conduct](CODE_OF_CONDUCT.md) and [Security Policy](SECURITY.md).

## License

Creative Canvas Pro is released under the [MIT License](LICENSE).

Copyright © 2026 Kai Piper.

Developed by [Kai Piper](https://github.com/kai9987kai).
