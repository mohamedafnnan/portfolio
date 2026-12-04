# Afnnan Portfolio

Personal portfolio for **Mohamed Afnnan Veettilayil**: practical engineering systems, robotics, creative work, field notes, and technical storytelling.

Live site: **<https://mohamedafnnan.github.io/portfolio/>**

## Architecture

This is a static GitHub Pages portfolio with no build step. **`index.html`** is the packed single-file application: it contains the page template, responsive CSS, component logic, Three.js/Rapier rover runtime, interactive controls, and the embedded `__bundler/manifest` assets. The page unpacks its runtime in the browser; source edits should preserve this packed format rather than introducing a framework build or decoded asset tree.

The current production architecture is represented by commit **`5540859`**, “Improve rover experience, METRON preview, and map UI.” `resume.pdf` remains at the repository root because the page downloads it directly.

Runtime media is grouped under `assets/` by type:

- `assets/book-covers/` — reading-library covers and source notes.
- `assets/certificates/` — certificate PDFs and the certificate sprite.
- `assets/illustrations/` — the ASCII hero portrait and source text.
- `assets/images/` — project photography and portfolio images.
- `assets/posters/` — poster artwork.
- `assets/videos/` — project and creative-work video assets.

The deployment workflow remains at `.github/workflows/pages.yml` and publishes the repository root to GitHub Pages.

## Interactive features

- IRC 2027 3D rover experience with eight checkpoints, bounded minimap labels, movable obstacles, and a practical Deploy / Grab / Release / Stow arm.
- METRON Vol. IX preview using the public PubHTML5 issue with a local fallback placard in the rover world.
- Responsive OPTIONS wheel on desktop and phone, with the traditional ten-button toolbar retained for tablets.
- Experience tree plus a plain accessible list; duplicate experience cards are intentionally not rendered.
- Table-tennis mini-game with direct mouse/touch press-and-drag vertical racquet control instead of a separate slider.
- Doc Archive image lightbox with close-button and Escape support.
- Controls-team experience covering URDF building, MATLAB simulation, CAD, sensor and motor interfacing testing and calibration, validation, research, and component documentation.

## Local preview

Clone the repository and serve it as a static site:

```bash
git clone https://github.com/mohamedafnnan/portfolio.git
cd portfolio
python3 -m http.server 8000
```

Open <http://localhost:8000> in a browser. No package installation or compilation is required.

## Deployment

The repository deploys automatically through GitHub Actions and GitHub Pages whenever changes are pushed to `main`. The workflow uploads the repository root as a static Pages artifact and publishes it at the live-site URL above.
