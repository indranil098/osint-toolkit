# OSINT Toolkit (VeilTrace Workbench)

A private, browser-only OSINT workbench. Enter a domain, email, username, phone, name, or image and pivot across public sources on an infinite graph canvas, with deterministic correlation, evidence trails, exposure checks, timeline, and one-click reports. No backend, no accounts, no server logs.

[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)](https://react.dev)
[![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)](https://vitejs.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-4-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![Zustand](https://img.shields.io/badge/Zustand-5-443147)](https://zustand.docs.pmnd.rs)

Tags: `osint` `recon` `threat-intel` `graph` `react` `vite` `xyflow` `zustand` `indexeddb` `privacy` `pwa`

## Overview

Core flow: Discover, Correlate, Verify, Exposure, Pivot, Report.

The operator works a case file that never reaches any VeilTrace server. Queries go directly from the browser tab to public sources, every finding becomes a node with retained evidence (source, timestamp, TTL, resolver, raw-to-normalized trail, URL), and correlation runs deterministically on the client with an optional AI pass for fuzzy identity links.

## Features

- Recon modules: DNS, WHOIS/RDAP, certificates, Wayback Machine, username enumeration (18+ engines), Gravatar, dork generation, phone intelligence, image EXIF
- Key-free exposure checks for email, domain, username, phone, name, and image hash with an explicit status taxonomy
- Graph-first canvas with correlation, inspector, timeline, and mobile shell parity
- Evidence retention per node with verification trails
- Local password gate (PBKDF2, browser-only, no server)
- Report generation with exportable output
- Offline-tolerant static bundle deployable to Netlify, Vercel, or GitHub Pages
- Desktop and mobile UX with touch targets, safe-area insets, drawers, and dock

## Tech Stack

| Layer | Technology |
|-------|------------|
| UI | React 19, TypeScript |
| Build | Vite 8 |
| Graph | XYFlow React |
| State | Zustand, IndexedDB |
| Styling | Tailwind CSS 4, shadcn-style components, Lenis |
| Utilities | libphonenumber-js, exifr, marked, html-to-image, lucide-react |

## Repository Structure

```text
OSINT/
├── osint-workbench/         # Shipped static workbench application
│   ├── src/                 # Graph canvas, recon modules, inspector, timeline, reports
│   ├── docs/                # Canonical PRD, roadmap, gap analysis (see docs/PRD.md)
│   ├── scripts/             # Self-test tooling
│   ├── public/              # Static assets
│   └── dist/                # Build output (git-ignored)
├── IMPLEMENTATION-PLAN.md   # Delivery plan
├── OSINT-Toolkit-PRD.md     # Pointer to the canonical PRD
├── package.json             # Root wrappers delegating to osint-workbench/
└── skills-lock.json         # Tooling lockfile
```

The canonical product specification is `osint-workbench/docs/PRD.md`.

## Getting Started

### Prerequisites

- Node.js 18 or later and npm

### Development

```bash
npm run dev
```

or directly:

```bash
cd osint-workbench
npm install
npm run dev
```

### Production

```bash
npm run build
npm run preview
```

### Quality gates

```bash
npm run lint
npm run test
```

## Privacy and Security

- No backend calls except the public-source queries the operator explicitly runs.
- No account system and no server-side logging by design.
- Local gate only; credentials and case data stay in the browser profile.
- External providers receive only the queries run against them. See `osint-workbench/docs/PRD.md` section 6 for the exact data-flow model.

## Deployment

Any static host works. Build produces a `dist/` bundle for Netlify, Vercel, or GitHub Pages free tiers.

## License

MIT. See `osint-workbench/LICENSE`.
