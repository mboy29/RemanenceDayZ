<div align="center">

# Rémanence

**Website of Rémanence, a role-play DayZ community server: lore, rules, factions and development blog, designed and built from the mockups to the code.**

![React](https://img.shields.io/badge/React-18-CCDBFD?style=for-the-badge&logo=react&logoColor=1f3b70)
![TypeScript](https://img.shields.io/badge/TypeScript-5-CCDBFD?style=for-the-badge&logo=typescript&logoColor=1f3b70)
![Vite](https://img.shields.io/badge/Vite-8-E2D1F9?style=for-the-badge&logo=vite&logoColor=1f3b70)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-4-CFE1B9?style=for-the-badge&logo=tailwindcss&logoColor=1f3b70)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-12-FFADC2?style=for-the-badge&logo=framer&logoColor=1f3b70)
![Client project](https://img.shields.io/badge/Client-project-2b2b2b?style=for-the-badge)

</div>

---

## Overview

Rémanence is a role-play server for DayZ, set in a post-apocalyptic world shared by rival factions. This website is its public face: it introduces the universe, explains the rules, presents the factions and links players to the community Discord.

I designed the interface (art direction and mockups) and developed the front-end: a **React** single-page application in **TypeScript**, built with **Vite** and styled with **Tailwind CSS**, with **Framer Motion** for the animations.

| Page | Content |
|---|---|
| **Home** | Hero with server status, project brief, key features, faction overview, lore teaser and gallery |
| **Lore** | The story of the world as a "classified report": section navigation, image carousel and scroll animations |
| **Rules** | Server rules grouped by category, each with its own icon and anchor link |
| **Factions** | Carousel of the 8 factions (Loners, Duty, Freedom, Bandits, Ecologists, S.B.U, Monolith, Clear Sky) with their emblem and identity |
| **Dev blog** | Placeholder for the upcoming development news |

> This repository is the public portfolio version of a collaborative project; the original repository is kept private.
>
> Faction names and emblems come from the universe the server is based on and belong to their respective owners.

<div align="center">
  <img src="docs/home.jpg" alt="Home page: hero with server status and Discord call to action" width="100%">
</div>

<table>
  <tr>
    <td width="50%"><img src="docs/lore-hero.jpg" alt="Lore page: classified report hero"></td>
    <td width="50%"><img src="docs/lore-report.jpg" alt="Lore page: report index and observation sheet"></td>
  </tr>
  <tr>
    <td align="center"><sub>Lore: the "classified report" entrance</sub></td>
    <td align="center"><sub>Lore: report index and observation sheet</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/factions.jpg" alt="Factions page: faction carousel"></td>
    <td width="50%"><img src="docs/footer.jpg" alt="Call to action and footer"></td>
  </tr>
  <tr>
    <td align="center"><sub>Factions: carousel with emblem navigation</sub></td>
    <td align="center"><sub>Call to action and footer</sub></td>
  </tr>
</table>

---

## Setup

You need **Node.js 20** or later.

```sh
git clone https://github.com/mboy29/RemanenceDayZ.git
cd RemanenceDayZ
cp .env.example .env    # server name, address and Discord invite
npm install
npm run dev             # http://localhost:5173
```

---

## Usage

| Command | Description |
|---|---|
| `npm run dev` | Start the Vite development server with hot reload |
| `npm run build` | Type-check with `tsc`, then build the production site in `dist/` |
| `npm run preview` | Serve the production build locally |
| `npm run lint` | Run ESLint |
| `npm run carousel:sync` | Rebuild the lore carousel manifest after adding images |

### Environment variables

| Variable | Description |
|---|---|
| `VITE_SERVER_NAME` | Server name shown in the navbar and pages (defaults to « Rémanence ») |
| `VITE_SERVER_STATE` | Status label shown in the home hero, e.g. BETA |
| `VITE_SERVER_IP`, `VITE_SERVER_PORT` | Game server address shown to players |
| `VITE_DISCORD_INVITE_URL` | Invitation link to the community Discord |

---

## How it works

```mermaid
flowchart LR
    A[routes.config.ts<br/>single list of pages] --> B[React Router]
    A --> C[Navbar]
    B --> D[Pages]
    D --> E[Section components<br/>Home, Lore, Rules, Factions]
    F[*.config.ts<br/>content: rules, factions, lore] --> E
    G[.env<br/>server info] --> E
```

1. **One source of truth for routing**: every page is declared once in `routes.config.ts`, which feeds both React Router and the navbar, so adding a page never means editing several files.
2. **Content separated from layout**: rules, factions, features and lore live in typed `*.config.ts` files. The components only render them, so the server team can update the content without touching the UI.
3. **Server info from the environment**: the server name, address and Discord link come from Vite environment variables, so the same build can be pointed at another server.
4. **Lore carousel**: a small Node script scans `public/images/lore/carroussel/` before each build and writes the image manifest, so new images appear without code changes.

---

## Project structure

```
RemanenceDayZ/
├── public/images/          # backgrounds, faction emblems, lore images
├── scripts/                # lore carousel manifest generator
└── src/
    ├── app/
    │   ├── routes/         # routes.config.ts and router
    │   ├── layouts/        # root layout (navbar, footer)
    │   ├── pages/          # Home, Lore, Rules, Factions, Dev blog
    │   └── components/     # home, lore, rules and factions sections
    ├── lib/                # server info, faction helpers, cn()
    └── styles/             # Tailwind theme
```

---

<div align="center">

UI/UX design and front-end by **Melody BOY** · [GitHub](https://github.com/mboy29)

</div>
