<a id="top"></a>

<div align="center">

<img src="./assets/readme/banner.svg" alt="Science Festivity 25 — Interactive 3D Village" width="100%" />

<br/>

<p>
  <a href="https://science-festivity-25.vercel.app"><img src="./assets/readme/badges/live.svg" alt="Live Demo" /></a>
  <img src="./assets/readme/badges/react.svg" alt="React 19" />
  <img src="./assets/readme/badges/threejs.svg" alt="Three.js / R3F" />
  <img src="./assets/readme/badges/ts.svg" alt="TypeScript" />
  <img src="./assets/readme/badges/supabase.svg" alt="Supabase" />
  <img src="./assets/readme/badges/bilingual.svg" alt="Arabic and English" />
</p>

<p>
  <a href="#overview"><b>Overview</b></a> ·
  <a href="#features"><b>Features</b></a> ·
  <a href="#previews"><b>Previews</b></a> ·
  <a href="#quick-start"><b>Quick Start</b></a> ·
  <a href="#structure"><b>Structure</b></a>
</p>

<img src="./assets/readme/divider.svg" alt="" width="100%" />

</div>

<a id="overview"></a>

## ✨ Overview

**Science Festivity '25** delivers an interactive digital experience of the Science Festivity Village — spotlighting **Arab scientists of the Golden Age of Islam** through **3D WebGL village &amp; tent scenes**, an interactive campus map, daily schedules, educational booths, **an AI chat assistant**, and **full Arabic / English (`AR` / `EN`) switching**.

Built with **React 19**, **Vite 8**, **TypeScript**, **React Three Fiber / Drei (`three`)**, **Tailwind CSS 4**, and **Supabase** (database + Edge Function chat backend + embeddings).

<a id="features"></a>

## 🚀 Interactive Feature Tour

<details open>
<summary><b>🏛️ &nbsp;3D Village, Interactive Tents &amp; Campus Map</b></summary>
<br/>

- **3D Village &amp; Tent Views** (`VillageScene.tsx`, `VillageModel.tsx`, `TentScene.tsx`) built with `@react-three/fiber` and `@react-three/drei`
- **Interactive Hotspots &amp; Booth Info Panels** (`MapPage`, `TentPage`, `BoothPage`, `BoothInfoPanel`) for browsing each tent and exhibit
- **Dedicated Venue Pages** for the **Conference Hall** (`/conference`), **Outdoor Stage** (`/outdoor`), and **Small Theater** (`/small-theater`)
- **Cosmic Starfield Backdrop** (`StarfieldBackdrop.tsx`) tying the entire experience together
</details>

<details>
<summary><b>🤖 &nbsp;AI Assistant &amp; Vector Embeddings</b></summary>
<br/>

- **Floating Chat Widget** (`ChatWidget.tsx`) available across routes
- **Supabase Edge Function** (`supabase/functions/chat/index.ts`) answering visitor questions about the village, scientists, tents, and schedule
- **Embedding Generation Script** (`embeddings/generate-embeddings.js`) to prepare knowledge chunks for retrieval
</details>

<details>
<summary><b>🌍 &nbsp;Bilingual AR / EN Experience &amp; Live Schedule</b></summary>
<br/>

- **Instant `AR` / `EN` Toggle** (`LangToggle.tsx`, `langContext.tsx`, `translations.ts`) across every page
- **Events &amp; Today Views** (`EventsPage`, `TodayPage`, `scheduleData.ts`) for navigating sessions and timings
- **Database Schema &amp; Migrations** (`full_backup.sql`, `supabase/migrations/`) for tents, booths, and layout data
</details>

<a id="previews"></a>

## 🖼️ Project Visuals

<details open>
<summary><b>Click to expand / collapse built-in artwork</b></summary>
<br/>

<div align="center">
  <img src="./src/assets/fest-banner.png" alt="Science Festivity Banner" width="90%" />
  <br/><br/>
  <img src="./src/assets/tents/village-overview.jpg" alt="Science Festivity Village Overview" width="90%" />
</div>

</details>

<img src="./assets/readme/divider.svg" alt="" width="100%" />

<a id="quick-start"></a>

## 🛠️ Quick Start

<details open>
<summary><b>Run locally in 4 steps</b></summary>
<br/>

```bash
# 1. Clone the repository
git clone https://github.com/Y1522/Science_Festivity-25.git
cd Science_Festivity-25

# 2. Install dependencies
npm install

# 3. Configure environment variables (see .env.example)
cp .env.example .env

# 4. Start the Vite development server
npm run dev
```

**Available scripts (`package.json`):**

| Command | Description |
| :--- | :--- |
| `npm run dev` | Start Vite dev server with HMR |
| `npm run build` | Type-check (`tsc -b`) and create production bundle |
| `npm run lint` | Run `oxlint` across the codebase |
| `npm run preview` | Preview the production build locally |

</details>

<a id="structure"></a>

## 📁 Project Structure

<details>
<summary><b>Explore key directories</b></summary>
<br/>

```text
Science_Festivity-25/
├── src/
│   ├── App.tsx                  # Routes: /, /about, /map, /events, /today, /tent/:id, /booth/:id
│   ├── pages/                   # Landing, Map, Tent, Booth, Venue, Events, Today, About
│   ├── components/              # VillageScene, TentScene, ChatWidget, BoothInfoPanel, LangToggle
│   ├── lib/                     # Supabase client, queries, translations (AR/EN), map layouts
│   └── assets/                  # Banners, space backgrounds & tent visuals
├── supabase/
│   ├── functions/chat/          # AI assistant Edge Function
│   └── migrations/              # Village data & layout SQL migrations
├── embeddings/                  # Script for generating knowledge embeddings
├── full_backup.sql              # Full PostgreSQL / Supabase backup
├── .env.example                 # Required client env variable template
├── vercel.json                  # Vercel deployment configuration
└── package.json                 # React 19, Three.js, R3F, Tailwind 4, Vite 8
```

</details>

<img src="./assets/readme/divider.svg" alt="" width="100%" />

<div align="center">
  <sub>Built by <a href="https://github.com/Y1522">Youssef Sayed (@Y1522)</a> · Live at <a href="https://science-festivity-25.vercel.app">science-festivity-25.vercel.app</a> · <a href="#top">▲ Top</a></sub>
</div>
