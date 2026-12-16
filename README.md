# Ocean Pulse — NASA Earth Data Visualization

An interactive React and Three.js web application for exploring Earth's interconnected ocean systems and NASA Earth observation missions (**SWOT**, **PACE**, and **GRACE-FO**), paired with four interactive 3D model viewers (**Great White Shark**, **Ocean Waves**, **Solar System**, and **Satellite**).

---

## Key Features

- **Mission Gateway & Solar System Map (`/`)**:
  - Parallax hero section (`HeroSection`) and animated telemetry ticker (`DataFeedTicker`) highlighting ocean mass anomaly, sea surface height accuracy, phytoplankton density, mean sea level rise, polar ice mass loss, and ocean salinity.
  - Interactive `SolarSystemMap` displaying six celestial bodies (**Earth**, **Mars**, **Jupiter**, **Saturn**, **Venus**, **Neptune**) with a highlighted **Earth** card that navigates to the Ocean Pulse deep dive.
  - Mission partner showcase (`MissionLogos`) for NASA, JPL, PACE, SWOT, and GRACE-FO.
- **Ocean Pulse Deep Dive (`/#/ocean-pulse`)**:
  - **Key Ocean Metrics (`StatsWidget`)**: Animated counter for polar/ocean mass loss (`279 Gt`), sea level rise (`+3.4 mm/yr`), and ocean temperature anomaly (`+0.8°C`).
  - **Interactive Data Layers (`DataLayerMap`)**: Switch between **Sea Surface Temperature** (PACE, `°C`), **Phytoplankton Density** (PACE, `mg/m³`), and **Sea Level Anomaly** (SWOT, `mm`) with animated map markers.
  - **Synchronized Audio Narration (`CustomAudioPlayer` & `NarrationPanel`)**: Four-chapter audio walkthrough with chapter markers on the progress slider, play/pause, ±10s skip, volume/mute controls, automatic chapter and data-layer syncing based on playback time, highlighted key terms, and a toggleable full transcript view.
  - **Mission Gallery (`MissionGallery`)**: Image carousel highlighting SWOT, PACE, and GRACE-FO milestones.
- **3D Model Hub & Interactive Viewers (`/#/models` & `/#/models/:model`)**:
  - Dedicated hub linking to embedded iframe viewers (with an **Open in new tab** option) for:
    - **Great White Shark** (`/models/shark` → `shark/index.html`, `great_white_shark.glb`)
    - **Ocean Waves** (`/models/ocean` → `ocean/index.html`, `wave_cold.fbx` with 2K/4K PBR textures)
    - **Solar System** (`/models/solar-system` → `Solar system/index.html`, `solar_system_custom.glb` + 10,000-star field)
    - **Satellite** (`/models/satellite` → `Satellite/index.html`, `satellite.glb`)
  - Each 3D viewer includes Three.js rendering, `OrbitControls`, wireframe toggle, and background audio playback (`sharks.mp3`, `oceans.mp3`, `solarsystem.mp3`, `satellite.mp3`), plus auto-rotation and speed controls on the Shark, Satellite, and Solar System viewers.
- **About the Data (`/#/about`)**:
  - Mission profiles (launch dates, organizations, and measurement focus) for **SWOT**, **PACE**, and **GRACE-FO**, along with data standards and accessibility notes (WCAG AA; CSV, JSON, and NetCDF references).

---

## Tech Stack & Architecture

### Core Technologies

| Layer | Technologies |
| --- | --- |
| **UI Framework** | React `18.2.0`, React DOM `18.2.0`, React Router DOM `6.8.1` (`HashRouter`) |
| **Build Tool** | Vite `4.4.5` (`@vitejs/plugin-react` `4.0.3`) |
| **Styling & UI** | Tailwind CSS `3.3.3`, PostCSS `8.4.27`, Autoprefixer `10.4.14`, `clsx`, `tailwind-merge`, `@radix-ui/react-slider` |
| **Animation & Icons** | Framer Motion `10.16.4`, Lucide React `0.263.1` |
| **3D Graphics** | Three.js `0.160.1` (`OrbitControls`, `GLTFLoader`, `FBXLoader`) |
| **Standalone Model Servers** | Node.js built-in `http`, `fs`, and `path` modules (`*/server.js`) |
| **Linting** | ESLint `8.45.0`, `eslint-plugin-react`, `eslint-plugin-react-hooks`, `eslint-plugin-react-refresh` |

### Architecture Overview

- **Single-Page Application (`src/`)**: Bootstrapped via `index.html` → `src/main.jsx` → `src/App.jsx`, wrapped in `src/Layout.jsx` (fixed top navigation bar, dark space theme `#0a0e1a` with cyan `#00d9ff` accents, `Orbitron` and `Inter` typography). Uses `HashRouter` so routes resolve cleanly in static hosting environments.
- **Data Layer (`src/Entities/`)**: `Planet`, `DataLayer`, `AudioChapter`, and `Mission` classes provide structured Promise-based `.list()` methods returning static/mock datasets for client-side rendering without a backend database.
- **External Media**: `HeroSection.jsx`, `DataLayerMap.jsx`, and `MissionGallery.jsx` load imagery from Unsplash; `EarthDeepDive.jsx` streams narration audio from SoundHelix; `index.html` and `src/Layout.jsx` load Google Fonts (`Orbitron`, `Inter`).
- **Standalone 3D Viewers (`ocean/`, `Satellite/`, `shark/`, `Solar system/`)**: Self-contained HTML/Three.js scenes with binary assets (`.glb`, `.fbx`, `.png`/`.jpg` textures, `.mp3` audio) and individual `server.js` HTTP servers.

---

## Directory Structure

```text
.
├── index.html                        # Vite entry HTML (title, Google Fonts, #root mount)
├── package.json                      # Project metadata, scripts, and npm dependencies
├── package-lock.json                 # Locked dependency tree
├── vite.config.js                    # Vite config (@ alias, dev port 3000, Render preview hosts)
├── tailwind.config.js                # Tailwind theme (Orbitron/Inter fonts, custom animations)
├── postcss.config.js                 # PostCSS plugins (tailwindcss, autoprefixer)
├── render.yaml                       # Render static web service deployment specification
├── .gitignore                        # Ignores node_modules, dist, .vite, .env*, logs, *.zip
├── src/
│   ├── main.jsx                      # React root render
│   ├── App.jsx                       # HashRouter route definitions
│   ├── Layout.jsx                    # Shared navbar, global styles, and footer
│   ├── index.css                     # Tailwind directives and custom CSS utilities
│   ├── lib/
│   │   └── utils.js                  # cn() helper (clsx + tailwind-merge)
│   ├── utils/
│   │   └── index.js                  # createPageUrl() route mapper
│   ├── Entities/
│   │   ├── AudioChapter.js           # Narration chapter model & mock dataset
│   │   ├── DataLayer.js              # Ocean data layer model & mock dataset
│   │   ├── Mission.js                # NASA mission model & mock dataset
│   │   └── Planet.js                 # Planetary card model & mock dataset
│   ├── Pages/
│   │   ├── Landing.jsx               # Home page (hero, ticker, solar map, missions)
│   │   ├── EarthDeepDive.jsx         # Ocean Pulse interactive dashboard & audio player
│   │   ├── About.jsx                 # Mission details & data accessibility standards
│   │   ├── Models.jsx                # 3D Model Hub card grid
│   │   └── ModelViewer.jsx           # Dynamic iframe wrapper for /models/:model
│   └── Components/
│       ├── deepdive/
│       │   ├── CustomAudioPlayer.jsx # Audio controls, timeline slider, chapter markers
│       │   ├── DataLayerMap.jsx      # Layer selector & animated map visualization
│       │   ├── MissionGallery.jsx    # Mission image carousel
│       │   ├── NarrationPanel.jsx    # Active chapter text & full transcript drawer
│       │   └── StatsWidget.jsx       # Ocean/climate metric cards
│       ├── hero/
│       │   ├── DataFeedTicker.jsx    # Scrolling telemetry stream
│       │   ├── HeroSection.jsx       # Parallax landing hero
│       │   └── MissionLogos.jsx      # Space mission badge strip
│       ├── planets/
│       │   ├── PlanetCard.jsx        # Individual planet tile
│       │   └── SolarSystemMap.jsx    # Orbital ring layout for planets
│       └── ui/
│           ├── button.jsx            # Styled Button component
│           └── slider.jsx            # Styled range Slider component
├── ocean/                            # Ocean Waves 3D viewer (FBX + 2K/4K textures + audio)
│   ├── index.html
│   ├── server.js                     # Static server on port 8000
│   ├── oceans.mp3
│   ├── textures/
│   └── source/wave_cold_anim/wave_cold.fbx
├── shark/                            # Great White Shark 3D viewer (GLB + background + audio)
│   ├── index.html
│   ├── server.js                     # Static server on port 8001
│   ├── great_white_shark.glb
│   ├── beautiful-japanese-forest-scene.jpg
│   └── sharks.mp3
├── Satellite/                        # Satellite 3D viewer (GLB + background + audio)
│   ├── index.html
│   ├── server.js                     # Static server on port 8002
│   ├── satellite.glb
│   ├── bg1image.jpg
│   └── satellite.mp3
└── Solar system/                     # Solar System 3D viewer (GLB + starfield + audio)
    ├── index.html
    ├── server.js                     # Static server on port 8003
    ├── solar_system_custom.glb
    └── solarsystem.mp3
```

---

## Prerequisites

- **Node.js** (v18+ recommended for Vite 4 and ES modules) and **npm**
- A modern **WebGL-enabled browser** (for Three.js 3D scenes)
- **Internet access** when viewing pages that load Google Fonts, Unsplash background/gallery images, or the SoundHelix audio track
- No external API keys, databases, or cloud accounts are required to run the project locally.

---

## Installation & Setup

1. **Clone the repository:**

   ```bash
   git clone https://github.com/Amits-hub/OceanPulse.git
   cd OceanPulse
   ```

2. **Install dependencies:**

   ```bash
   npm install
   ```

   *(Or run `npm ci` to install exact versions from `package-lock.json`.)*

3. **Environment & Configuration Reference:**

   This repository does not use a `.env` or `.env.example` file and requires no custom environment variables. The only configuration/environment values referenced in the codebase are listed below:

   | Name / Setting | Source File | Default / Value | Description |
   | --- | --- | --- | --- |
   | `import.meta.env.BASE_URL` | `src/Pages/ModelViewer.jsx` | `"/"` | Vite base URL prefix used to build iframe paths (`${base}${folder}/index.html`). |
   | `server.port` | `vite.config.js` | `3000` | Port for the Vite development server (`open: true`). |
   | `preview.allowedHosts` | `vite.config.js` | `[/\.onrender\.com$/]` | Allowed hostnames when running `vite preview` on Render. |
   | `PORT` (`ocean/server.js`) | `ocean/server.js` | `8000` | HTTP port for the standalone Ocean Waves 3D viewer server. |
   | `PORT` (`shark/server.js`) | `shark/server.js` | `8001` | HTTP port for the standalone Great White Shark 3D viewer server. |
   | `PORT` (`Satellite/server.js`) | `Satellite/server.js` | `8002` | HTTP port for the standalone Satellite 3D viewer server. |
   | `PORT` (`Solar system/server.js`) | `Solar system/server.js` | `8003` | HTTP port for the standalone Solar System 3D viewer server. |

---

## Usage & How to Run

### 1. Run the Main Web Application (Development Mode)

Start the Vite development server:

```bash
npm run dev
```

Vite serves the application at `http://localhost:3000` and automatically opens it in your default browser (`server.open: true` in `vite.config.js`).

### 2. Build & Run in Production Mode

Create an optimized production bundle in `dist/`:

```bash
npm run build
```

Preview the built `dist/` bundle locally:

```bash
npm run preview
```

### 3. Application Routes

Because the app uses `HashRouter` (`src/App.jsx`), routes are accessed under `#`:

| Route | Component | Description |
| --- | --- | --- |
| `/#/` | `Landing` | Hero banner, live telemetry ticker, orbital planet map, mission logos |
| `/#/ocean-pulse` | `EarthDeepDive` | Ocean data layers, stats cards, synced audio narration, mission gallery |
| `/#/about` | `About` | SWOT, PACE, and GRACE-FO mission summaries & data standards |
| `/#/models` | `Models` | 3D Model Hub linking to all four 3D viewers |
| `/#/models/:model` | `ModelViewer` | Embedded viewer for `shark`, `ocean`, `solar-system`, or `satellite` |

### 4. Run Standalone 3D Viewer Servers (Optional)

Each 3D model directory contains an independent Node.js static server (`server.js`). Run any of them from its directory:

```bash
# Ocean Waves viewer -> http://localhost:8000/
cd ocean
node server.js
```

```bash
# Great White Shark viewer -> http://localhost:8001
cd shark
node server.js
```

```bash
# Satellite viewer -> http://localhost:8002
cd Satellite
node server.js
```

```bash
# Solar System viewer -> http://localhost:8003
cd "Solar system"
node server.js
```

> **Note:** The standalone `*/index.html` files import bare module specifiers (`'three'` and `'three/examples/jsm/...'`) directly in `<script type="module">` without an import map or bundler. When opening them directly via `server.js` outside Vite's module resolver, ensure your browser or local setup resolves those module paths (or serve/bundle them through a tool that maps `three`).

---

## Testing & Linting

- **Linting:** Run ESLint across all `.js` and `.jsx` files with zero-warning enforcement:

  ```bash
  npm run lint
  ```

  *(Defined in `package.json` as `eslint . --ext js,jsx --report-unused-disable-directives --max-warnings 0`. Note: no `.eslintrc.*` configuration file is currently committed in the repository root, so ESLint will prompt for or require a local config if none is present.)*

- **Automated Tests:** No unit or integration test runner is currently configured in `package.json`.

---

## Deployment

The repository includes `render.yaml` for static site deployment on **Render**:

```yaml
services:
  - type: web
    name: ocean-pulse
    env: static
    buildCommand: npm ci && npm run build
    staticPublishPath: dist
    autoDeploy: true
```

To deploy on Render:
1. Connect the GitHub repository to Render as a Blueprint or Static Site.
2. Render runs `npm ci && npm run build` and publishes the generated `dist/` directory.
3. Large `.zip` source archives (such as `ocean/free-ocean-wave-animation.zip` and `ocean/source/wave_cold_anim.zip`) are excluded from git tracking via `.gitignore`.

---

## Contributing & License

### Contributing

1. Fork the repository and create a new branch from `main` (`git checkout -b feature/your-feature`).
2. Make your changes and verify the production build (`npm run build`) and linter (`npm run lint`).
3. Commit your changes with a clear message and open a Pull Request.

### License

No `LICENSE` file or `"license"` field in `package.json` is currently present in this repository (`"private": true` is set in `package.json`). Contact the repository owner before redistributing or reusing project assets.
