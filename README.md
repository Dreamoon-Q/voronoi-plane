# Voronoi Plane

[繁體中文](README.zh-TW.md) | **English**

Turn your photos into a Voronoi-style collage, right in the browser, and export it as a PNG.

**<https://dreamoon-q.github.io/voronoi-plane/>**

![Example collage made with Voronoi Plane](images/example.png)

*An example made with Voronoi Plane: one illustration per month, 12 cells.*

Your photos are processed locally and never uploaded. You need to be online, since the libraries and fonts load from a CDN. Chrome or Edge recommended. The interface is available in English and Chinese; you can switch inside the app.

## Basic workflow

1. Click **Add Images** and pick your photos. They are split into irregular cells automatically.
2. Drag the nodes on the canvas to reshape the cells.
3. Select an image to adjust its scale, rotation and position.
4. Open **Settings** to change the canvas size, background and margins.
5. Click **Export PNG** to save the result.

## Four modes

| Mode | What it does |
|---|---|
| Layout | Add, remove and drag nodes; adjust cell gap, corner radius and borders; toggle guides and seamless mode |
| Image | Scale, rotate and flip a single image; center it, replace it, or swap it with another cell |
| Text | Add text and stickers; set font, color, outline, vertical text, rotation, skew and layer order |
| Template | Auto-fill with a preset: Pizza / Flower, Nautilus, Log Tunnel, Film Strip, Fractal, Pyramid |

## Controls

| Action | Effect |
|---|---|
| Mouse wheel | Zoom the view |
| Middle-button drag | Pan the view |
| Right-button drag up/down on a cell | Scale that cell's image |
| Double-click | Text mode: edit the text. Layout mode: select the whole cell |
| `Ctrl/Cmd` + `Z` | Undo |
| `Ctrl/Cmd` + `Y` or `Ctrl/Cmd` + `Shift` + `Z` | Redo |
| `Delete` | Delete the selected node, image, text or sticker |
| `Ctrl/Cmd/Shift` + click | Multi-select |

On phones and tablets, use two fingers to zoom and pan.

## Canvas size

Settings has two options, both on by default:

- **Lock aspect ratio**: change the width and the height follows.
- **Scale content with canvas**: when you resize, nodes, images, text, stickers, gap, corner radius and margins all scale proportionally. Turn it off if you only want to extend or crop the canvas.

## Saving

- **Save Project** produces a PNG with the editing data embedded in it. Use **Load Project** to open it again (JSON is also supported).
- **Export PNG** gives you the clean final image, without the preview watermark.
- Project files do not contain the original photos. When you load a project, missing images are first matched against the image library by file name and size. For the rest, use **Relink** to point at a folder.

## Image library

Click 📚 to open it. You can add images or a whole folder, search by file name, and sort or filter by date taken (EXIF) or modified date.

- Library contents last only for the current session and are cleared when you close the tab.
- Folder access is read-only. Your files are never modified or deleted.
- Remembering a folder location needs a Chrome-based browser, and you have to grant access again the next time you open the app.

## Known limitations

- Very large canvas sizes may exceed what the browser can render.
- Lots of large photos use a lot of memory.

## Changelog

- 2026-12-07: Added "Lock aspect ratio" and "Scale content with canvas" to the canvas size settings.

## Built with

Vue 2, d3-delaunay and Canvas 2D. A single HTML file, hosted on GitHub Pages.
