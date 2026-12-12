# Animated Colored ASCII Christmas

A self-contained, zero-dependency HTML5 Canvas experience that renders an animated, colored ASCII winter night scene at 60 FPS. Designed to run directly in any modern browser—even from `file://`—with embedded source data and zero external network requests.

## Features

- **Multi-Layered Colored ASCII Scene**: Renders a pastel-to-lavender night sky with bokeh, multi-tier depth-shaded Christmas trees with snow caps and ribbons, and a snowy ground layer.
- **Organic Wind & Sway Physics**: Powered by a built-in 2D Simplex Noise generator for non-periodic motion, featuring root-anchored tree sway and directional character morphing during wind gusts.
- **3-Tier Grid Snowfall**: Discrete cell-by-cell snow particle system with far, mid, and near depth tiers.
- **Twinkling Stars & Shooting Stars**: Fixed-grid star bulbs that morph through a twinkle sequence (`·` → `✧` → `✦` → `★`) alongside periodic and on-demand shooting stars in the sky layer.
- **Interactive Control Panel**: Click the gear icon (`⚙`) in the bottom-right corner to adjust:
  - **Character Density** (`64` – `156`, default `112`)
  - **Wind Intensity** (`0%` – `200%`, default `100%`)
  - **Snow Density** (`0%` – `200%`, default `100%`)
  - **Quick Actions**: Trigger a wind gust or a shooting star immediately
  - **Stealth Mode**: Hide the UI completely and press `H` to toggle it back

## Getting Started

### Run Locally

1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/<your-repo>.git
   cd <your-repo>
   ```
2. Open `index.html` directly in your browser (double-click it or drag it into a browser tab).

No build tools, package managers, or local server are required.

### Deploy to GitHub Pages

1. Push this repository to GitHub.
2. Go to **Settings → Pages** in your GitHub repository.
3. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, then click **Save**.

## Tech Stack

- **HTML5 / CSS3** (glassmorphic floating control panel, responsive viewport sizing)
- **Vanilla JavaScript** & **Canvas 2D API** (zero external libraries or dependencies)
