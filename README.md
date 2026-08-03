# molWhiz 🧪

**An original, in-browser molecular visualizer.** Look up a molecule by name and get a publication-ready 3D structure, load PDB files and highlight active sites, and color atoms or residues by your own data. Runs entirely in the browser from a single HTML file. No install, nothing to set up.

### ▶ **[Live demo](https://rnorlund.github.io/molWhiz/)**

molWhiz is the small-molecule sibling of **[brainWhiz](https://github.com/rnorlund/brainWhiz)**: it shares the same three.js rendering engine and "point it at your data, get a figure" philosophy, aimed at chemistry and structural biology instead of brains.

| | |
|:--:|:--:|
| **Name to 3D** (aspirin) | **Color by your CSV data** |
| ![name to 3D](docs/img/1_name_to_3D_aspirin.png) | ![color by data](docs/img/2_colour_by_CSV_data.png) |
| **Active-site view** (HIV protease, 1HSG) | **Editor & appearance controls** |
| ![active site](docs/img/3_active_site_1HSG.png) | ![editor](docs/img/editor_layout.png) |

## What it does

- **Name to structure:** type a molecule name (with autocomplete), fetch it, and render the 3D structure in ball-and-stick, spacefill, or licorice.
- **Load PDB structures:** drop in a protein/ligand PDB (e.g. `1HSG`) and isolate the active site, ligand, or a chain.
- **Color by data:** hand it a CSV of per-atom or per-residue values and it maps them onto the model with a choice of colormaps and thresholds.
- **Publication-quality rendering:** physically based materials, environment lighting, and dramatic-light presets, straight to a PNG.
- **One file, no build:** everything lives in `index.html`. The only dependency (three.js) loads from a CDN at runtime.

## Run it locally

```sh
git clone https://github.com/rnorlund/molWhiz.git
cd molWhiz
open index.html      # macOS (or double-click). Needs an internet connection for three.js.
```

## License

© 2026 Roger D. Newman-Norlund. Source-available for review and demonstration; not licensed for redistribution or reuse without permission. Rendering built on [three.js](https://threejs.org) (MIT).
