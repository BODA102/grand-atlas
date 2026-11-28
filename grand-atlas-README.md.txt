# Grand Atlas

A real-estate website for browsing property units, zones, projects and developers. Built with React 19, React Router 7, Tailwind CSS 4 and Vite.

**Live demo:** [https://grand-atlas-live-jfel.vercel.app/](https://grand-atlas-live-jfel.vercel.app/)

## Screenshots

<!-- SCREENSHOTS: add images to docs/screenshots/ and reference them here, for example: -->
<!-- ![Home page](docs/screenshots/home.png) -->
<!-- ![Units listing](docs/screenshots/units.png) -->
<!-- ![Unit detail](docs/screenshots/unit-detail.png) -->

## Features

- **Unit listings:** browse units with search and filters (bedrooms, developer, zone).
- **Unit detail pages:** a dedicated page for each unit at `/unit/:id`.
- **Zones:** explore the areas where properties are located and jump to the units in a zone.
- **Projects:** project listing at `/projects` with a detail page for each project at `/project/:id`.
- **Developers:** developer listing at `/developers` with a profile page for each developer at `/developer/:id`.
- **Contact page:** contact details, working hours and a message form at `/contact`.

## Tech stack

| Area | Tool | Version |
| --- | --- | --- |
| UI | React, React DOM | ^19.3 |
| Routing | React Router (`react-router-dom`) | ^7.18 |
| Styling | Tailwind CSS | ^4.3 |
| Build tool | Vite (with `@vitejs/plugin-react`) | ^8.3 |
| Linting | Oxlint | ^1.88 |

## Routes

| Path | Page |
| --- | --- |
| `/` | Home |
| `/units` | Unit listings |
| `/unit/:id` | Unit detail |
| `/zones` | Zones |
| `/projects` | Projects |
| `/project/:id` | Project detail |
| `/developers` | Developers |
| `/developer/:id` | Developer detail |
| `/contact` | Contact |

## Getting started

Requirements: Node.js 20 or newer and npm.

```bash
git clone https://github.com/BODA102/grand-atlas.git
cd grand-atlas
npm install
cp .env.example .env
npm run dev
```

Vite prints the local address (usually http://localhost:5173).

Other scripts:

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the dev server with hot reload |
| `npm run build` | Create a production build in `dist/` |
| `npm run preview` | Serve the production build locally |
| `npm run lint` | Run Oxlint |

## Mock data vs. real API

The data layer lives in `src/services/api.js`. A single flag, `VITE_USE_MOCK_DATA`, decides whether the app calls a backend.

| `VITE_USE_MOCK_DATA` | Behavior |
| --- | --- |
| unset or `false` (default) | `api.get` and `api.post` send requests to the backend REST API (`BASE_URL` in `src/services/api.js`, endpoints such as `/unit`, `/zone`). If a request fails, the API layer returns `{ data: null }` instead of throwing. |
| `true` | Offline mock mode. No network requests are made. The API layer returns `{ data: null }` and the pages render without backend data. Use this for working on the UI offline. |

The app talks to the real API by default. To work offline, set `VITE_USE_MOCK_DATA=true` in `.env` and restart the dev server. Vite reads env files at startup, and only variables prefixed with `VITE_` reach the browser. For a Vercel deployment no variable is needed, since the real API is the default.

The contact form is front-end only for now: submitting it shows a confirmation message and does not send data anywhere.

## Project structure

```
src/
  components/   Pages and shared UI (Navbar, Footer, Hero, Units, Zones, Projects, Developers, ...)
  services/     api.js, the data layer
  App.jsx       Routes
  main.jsx      Entry point
public/         Images and icons
```

## Author

Built by [BODA102](https://github.com/BODA102).
