# Comic-Con Parking Layout

A small repository containing the parking layout diagram for a Comic‑Con event.

This project holds the source Mermaid diagram and generated image exports for the parking plan.

## Contents

- `parking.mmd` — Mermaid source file that describes the parking layout.
- `output.svg` — SVG export of the diagram (generated from `parking.mmd`).
- `parking.png` — PNG export of the diagram (generated from `parking.mmd`).
- `readme.md` — this file.

## Purpose

This diagram helps event staff and attendees visualize the parking arrangement for Comic‑Con. Use the Mermaid source (`parking.mmd`) to make edits to the layout, then export to a graphic for printing or sharing.

## View the diagram

- Open `output.svg` in a web browser or Preview on macOS for a scalable vector view.
- Open `parking.png` in Preview, an image viewer, or embed in documents.

## Edit or regenerate the diagram

You can regenerate the SVG/PNG from the Mermaid source using the Mermaid CLI (`mmdc`).

1. Install Mermaid CLI (requires Node.js):

```bash
# macOS / zsh
npm install -g @mermaid-js/mermaid-cli
```

2. Generate SVG and PNG from `parking.mmd`:

```bash
mmdc -i parking.mmd -o output.svg
mmdc -i parking.mmd -o parking.png
```

Notes:
- Use the `-w <width>` and `-H <height>` options if you need a specific size.
- If you prefer not to install Node.js, you can use the live Mermaid editor at https://mermaid.live/ to paste `parking.mmd` and export images.

## Suggested workflow

1. Edit `parking.mmd` in your text editor.
2. Regenerate `output.svg` and/or `parking.png` using `mmdc`.
3. Commit both the source and generated images so other collaborators can view them easily.

## Tips

- Keep `parking.mmd` as the single source of truth. Only regenerate the images when the source changes.
- For high-quality print, export an SVG and let your print pipeline rasterize at the needed DPI.

## Contact / Attribution

If you want changes or help editing the layout, reply in this repository or open an issue describing the requested edits.

---

If you'd like, I can:

- regenerate `output.svg`/`parking.png` here from `parking.mmd` (if you want me to run the commands), or
- propose layout improvements and create an updated `parking.mmd` draft.

Tell me which you'd prefer and I’ll proceed.