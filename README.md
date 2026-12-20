# Single-Cell RNA-seq Interactive Learning Studio

Interactive educational web application covering the full Single-Cell RNA-seq (scRNA-seq) workflow from wet-lab hardware (10x Genomics Chromium X & Next GEM Chip G) through microfluidic GEM encapsulation, FASTQ/Count Matrix files, QC filtering, HVG selection, 3D PCA, k-NN/Leiden clustering, live UMAP gradient descent, and Wilcoxon vs Pseudobulk differential expression.

- **Bilingual UI:** Switch live between Thai (`ไทย`) and English (`EN`) from the top navigation bar (or via `?lang=en` / `?lang=th`).
- **Mobile & Desktop Ready:** Responsive layout for phones (`390px+`), tablets, and desktops with touch-drag 360-degree 3D inspection.
- **Zero-Backend Static App:** Runs directly on GitHub Pages without a build step or server.

## Required Files for GitHub Pages

To deploy on GitHub Pages, publish these files at the root of your repository (or `/docs` folder):

- `index.html` (the full interactive studio)
- `gem_turntable_sheet.webp` (16-angle HD Blender 3D GEM droplet sprite sheet)
- `chromium_turntable_sheet.webp` (20-angle HD Blender 3D Chromium X sprite sheet)
- `hero_chromium_front.webp` (HD Chromium X hero preview image)
- `.nojekyll` (ensures GitHub Pages serves static files directly without Jekyll processing)

Optional project source files in this workspace (`blender/`, `scripts/`, `qc/`) are only needed for regenerating 3D assets or running automated QC checks locally and do not need to be served publicly.

## Live Site (GitHub Pages)

- **Thai (Default):** https://jeremy4884.github.io/Single-Cell-Transcriptomics-Interactive-Simulation/
- **English:** https://jeremy4884.github.io/Single-Cell-Transcriptomics-Interactive-Simulation/?lang=en

## Quick Publish to GitHub Pages

1. Push the static web bundle (`index.html`, `gem_turntable_sheet.webp`, `chromium_turntable_sheet.webp`, `hero_chromium_front.webp`, `.nojekyll`, `README.md`) to `main`.
2. On GitHub, open **Settings > Pages**, set **Source** to **Deploy from a branch**, select `main` and `/ (root)`, then click **Save**.
