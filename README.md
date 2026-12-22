# Dylan Win — Static Engineering Portfolio (GitHub Pages)

Zero-build-step, responsive static portfolio website built with pure semantic HTML5, modern CSS, and inline SVGs.

## 4-Step GitHub Pages Deployment

1. **Create a GitHub repository** named `<your-username>.github.io` (public repository).
2. **Upload or push the contents of this folder** (`index.html`, `assets/`, `projects/`, and `README.md`) directly into the root of the repository on the `main` branch.
3. **Enable GitHub Pages** in the repository: go to **Settings → Pages → Build and deployment**, set **Source** to *Deploy from a branch*, select **Branch: `main` / `/ (root)`**, and click **Save**.
4. **Visit your live site** at `https://<your-username>.github.io/` once GitHub finishes publishing (typically 30–60 seconds).

## Customizing Links

Open `index.html` and uncomment the placeholder GitHub and LinkedIn links in the header and hero button row, replacing `YOUR_USERNAME` with your real handles.

## Folder Structure

- `index.html` — Landing page with hero, resume link, 4 project cards, and technical skills strip.
- `assets/style.css` — Shared responsive stylesheet (zero external dependencies).
- `assets/Dylan_Win_Resume.pdf` — 1-page NDA-safe resume (Aug 2024 – Nov 2026).
- `assets/eneye_tech_public_nda_safe.pdf` — NDA-safe public overview PDF of Eneye Tech work.
- `assets/esp32_s3_dev_board_portfolio.pdf` — Custom ESP32-S3 development board PDF write-up.
- `assets/framework-dual-usb-c-expansion.pdf` — Framework Laptop dual USB-C expansion card PDF write-up.
- `assets/dylan_win_me218_portfolio.pdf` — Stanford ME 218A/B/C portfolio PDF.
- `projects/*.html` — Individual project write-up pages matching the site design.
