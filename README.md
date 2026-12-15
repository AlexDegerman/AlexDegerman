### Hi, I'm Alex Degerman

**Junior Full-Stack Developer. React, Next.js, TypeScript, Node.js, PostgreSQL**
Helsinki-based full-stack developer. I am the sole creator and architect of the **Arkalon ecosystem**, a multi-app platform where every application connects through a custom identity API, with five live production apps and shared infrastructure running on self-managed servers. I work AI-first: I design each system and direct LLMs that generate the code, then audit, test, deploy, and operate the result myself. The code is LLM generated.

**Portfolio:** [Arkalon Ecosystem Showcase](https://network.rpsleague.fi/showcase), every app in one page with short video walkthroughs.

**Live now:** [Arkalon Network](https://network.rpsleague.fi) (identity hub and API), [RPS League](https://rpsleague.fi) (real-time prediction platform, 17,000+ matches daily), [Arkalon Daily](https://daily.rpsleague.fi) (daily puzzle platform, five categories), [Arkalon Laboratories](https://labs.rpsleague.fi) (sci-fi idle simulator), and [Arkalon Nexus](https://nexus.rpsleague.fi) (public ecosystem stats dashboard).

**Shared infrastructure:** [Arkalon Engine](https://engine.rpsleague.fi) (2.5D game engine, live demo), Arkalon Sentinel (private error tracker), and Arkalon Friends (shared friend list and chat package).

**Currently building:** new 2.5D games on Arkalon Engine. RPS League, Arkalon Daily, and Arkalon Laboratories remain live in production, with future fixes, improvements, and features planned for later releases.

Eligible for Helsinki-lisä (covering 50% of employer hiring costs, up to 1,500 EUR/month for up to 12 months) for Finnish employers.

[alex.degerman.dev@gmail.com](mailto:alex.degerman.dev@gmail.com) | [LinkedIn](https://www.linkedin.com/in/alex-degerman) | Helsinki, Finland

---

## Arkalon Ecosystem

One identity platform, with every application built on top of it and running on the same self-hosted infrastructure.

### [Arkalon Network](https://github.com/AlexDegerman/arkalon-network): central identity platform and API hub

Sole architect and operator of the identity, AI, and infrastructure layer behind every Arkalon application, providing shared services and session state across the ecosystem.

- **Zero-Friction SSO**: Instant on-arrival account provisioning, deterministic 3-word nicknames, and dual-cookie root domain authentication (`.rpsleague.fi`) with HMAC-SHA256 signed sessions and constant-time verification.
- **Internal Identity APIs**: Secret-protected REST endpoints for identity provisioning and nickname rerolling consumed by every satellite app, keeping the Network as the single source of truth. Included a zero-downtime migration of 1,500+ legacy RPS League players to the unified identity.
- **Arkalon AI (RAG assistant)**: In-universe assistant that answers questions about every live Arkalon app from a curated knowledge base, with sub-2ms keyword and app-trigger retrieval, a three-model Mistral fallback chain, response caching, per-IP budgets, and a 3-turn consultation limit.
- **Shared Friends Backend**: One friend list, block list, moderation queue, and friends-only chat for every app, served through secret-protected internal APIs.
- **Feedback and Moderation**: Centralized feedback pipeline routing app-aware reports to Discord, with screenshot uploads and database-backed admin ban controls.
- **Production Security**: Layered rate limiting and ephemeral IP handling with zero PII storage.
- **Shared Infrastructure**: All ecosystem apps run on one Hetzner Cloud VPS with Docker Compose, Caddy with automatic TLS, isolated per-app PostgreSQL 17 databases, automated daily Backblaze B2 backups, and GitHub Actions CI/CD via SSH.

**Stack:** Next.js 16, React 19, TypeScript, Tailwind CSS v4, Zustand, PostgreSQL, Zod, Docker

[network.rpsleague.fi](https://network.rpsleague.fi/) | [Repo](https://github.com/AlexDegerman/arkalon-network)

<p align="center">
  <img src="./assets/network-short.gif" width="640" alt="Arkalon Network preview" />
  <br />
  <a href="https://network.rpsleague.fi/network-long.mp4">Watch the full walkthrough with sound</a>
</p>

---

### Applications running on the Network

Each app delegates identity to Arkalon Network and presents a different technical challenge.

#### [RPS League](https://github.com/AlexDegerman/rps-league-app): real-time live-service platform

The first and most mature application in the ecosystem: a Rock Paper Scissors prediction platform with virtual points, in continuous production since launch.

- Real-time SSE event pipeline with a 5-second match cycle, 17,000+ automated matches daily, and 4,000,000+ processed in total
- Native BigInt economy for precise values at vigintillion scale, with server-authoritative processing across matches, events, and persistent sessions
- Production reliability: self-hosted error tracking with Arkalon Sentinel, structured logging, and automated database cleanup

**Stack:** React (Next.js), TypeScript, Node.js (Express), PostgreSQL, SSE, Vitest

[rpsleague.fi](https://rpsleague.fi) | [Repo](https://github.com/AlexDegerman/rps-league-app)

<p align="center">
  <img src="./assets/rps-short.gif" width="280" alt="RPS League preview" />
  <br />
  <a href="https://network.rpsleague.fi/rps-long.mp4">Watch the full walkthrough with sound</a>
</p>

---

#### [Arkalon Daily](https://github.com/AlexDegerman/arkalon-daily): daily puzzle platform

A browser-based puzzle platform with five cognitive categories: working memory, rapid reflex, pattern reasoning, timing accuracy, and spatial deduction. Every player gets the identical seeded challenge each day, with one attempt per category.

- HMAC-SHA256 seeded deterministic engine generating identical, validated puzzles for all players
- Server-authoritative scoring with streak recomputation, multi-tier leaderboards, and rarity-based progression
- PWA with Web Audio polyphony, browser-native TTS, client-side share cards, and layouts from 320px to 1152px+

**Stack:** Next.js 16, React 19, TypeScript, Tailwind CSS v4, Zustand, PostgreSQL, Zod, Docker

[daily.rpsleague.fi](https://daily.rpsleague.fi) | [Repo](https://github.com/AlexDegerman/arkalon-daily)

<p align="center">
  <img src="./assets/daily-short.gif" width="280" alt="Arkalon Daily preview" />
  <br />
  <a href="https://network.rpsleague.fi/daily-long.mp4">Watch the full walkthrough with sound</a>
</p>

---

#### [Arkalon Laboratories](https://github.com/AlexDegerman/arkalon-labs): sci-fi incremental management game

A sci-fi incremental game where players build and optimize a research facility through active upgrades, research progression, nested prestige systems, and increasingly powerful automation, scaling Research Points toward an endless 10^1000 ceiling.

- Cached-PPS BigInt engine on a 100ms tick with log-space bulk pricing for purchases of up to 10,000,000 units
- 20 equipment tiers, 44 research nodes, 3 nested prestige layers, and 24 challenges with lossless run snapshotting
- 12 automation systems, milestone-based offline progression of up to 24 hours, and synchronized local/cloud saves with multi-tab protection

**Stack:** Next.js 16, React 19, TypeScript, Tailwind CSS v4, Zustand, PostgreSQL, Docker

[labs.rpsleague.fi](https://labs.rpsleague.fi/) | [Repo](https://github.com/AlexDegerman/arkalon-labs)

<p align="center">
  <img src="./assets/labs-short.gif" width="640" alt="Arkalon Laboratories preview" />
  <br />
  <a href="https://network.rpsleague.fi/labs-long.mp4">Watch the full walkthrough with sound</a>
</p>

---

### [Arkalon Nexus](https://github.com/AlexDegerman/arkalon-nexus): public ecosystem stats dashboard

An anonymous, read-only dashboard showing what the whole community has done across every live Arkalon application: players, hours played, per-app totals, trends and milestones.

- Versioned, zod-validated stats contract pulled from every app every 5 minutes over the private Docker network, with online, degraded and offline status and last-good-data fallback
- Hourly and daily snapshots driving 30-day trends, an hourly pulse feed and permanent milestones, with exact BigInt totals to 10^1000
- Privacy by aggregation: no per-player data leaves the apps, small groups are masked so they cannot be recovered by subtraction, and there are no leaderboards

**Stack:** Next.js 16, React 19, TypeScript, Tailwind CSS v4, PostgreSQL, Zod, Docker

[nexus.rpsleague.fi](https://nexus.rpsleague.fi) | [Repo](https://github.com/AlexDegerman/arkalon-nexus)

<p align="center">
  <img src="./assets/nexus-showcase.gif" width="640" alt="Arkalon Nexus dashboard" />
</p>

---

### Shared infrastructure

The engine, tools and packages that the apps run on.

#### [Arkalon Engine](https://github.com/AlexDegerman/arkalon-engine-showcase): reusable 2.5D game engine

The shared runtime for the upcoming Arkalon Farms, Tower Defense and Realms, published as a versioned private npm package with a tag-triggered release pipeline.

- Isometric and top-down projection, a fixed-step simulation clock with interpolation, camera, input, pooled effects and particles, and fog of war
- A renderer-free headless core (seeded RNG, hashing, grid, spatial hash) so the same simulation can replay deterministically on the server
- Automatic quality tiers, spatial-hash queries and static entities, stress-tested in a live demo with up to 500 enemies

**Stack:** TypeScript, PixiJS v8, React 19, Next.js 16, tsup, Vitest

[engine.rpsleague.fi](https://engine.rpsleague.fi) | [Showcase repo](https://github.com/AlexDegerman/arkalon-engine-showcase)

<p align="center">
  <img src="./assets/engine-short.gif" width="640" alt="Arkalon Engine demo: a swarm of enemies chasing the player across an isometric arena" />
  <br />
  <a href="https://network.rpsleague.fi/engine-long.mp4">Watch the full demo walkthrough</a>
</p>

---

#### [Arkalon Sentinel](https://github.com/AlexDegerman/arkalon-sentinel): private self-hosted error tracker

The ecosystem's own error tracker, replacing Sentry. Every app forwards its server errors to an internal endpoint, a host watcher reports crashed, unhealthy and out-of-memory containers, and failed backups and cron jobs report themselves.

- Deterministic fingerprinting groups repeats into one issue, and Discord alerts are claimed atomically in SQL on an escalating 1h, 4h, 12h, 24h cooldown
- Secrets, IPs, tokens and connection strings are scrubbed before anything is stored, shown or sent
- Fail-silent capture kit in every app, and a private server-rendered admin UI to resolve and ignore issues

**Stack:** Next.js 16, React 19, TypeScript, Tailwind CSS v4, PostgreSQL, Zod, Docker

Private tool, no public page | [Repo](https://github.com/AlexDegerman/arkalon-sentinel)

<p align="center">
  <img src="./assets/sentinel-showcase.gif" width="640" alt="Arkalon Sentinel admin UI with sample data" />
</p>

---

#### [Arkalon Friends](https://github.com/AlexDegerman/arkalon-friends): shared friend list and chat package

One friend system for every app, installed as `@alexdegerman/arkalonfriends` from GitHub Packages. The package renders the UI, while all friend data and rules live on the Network hub.

- Friend list with presence and mutual apps, requests, blocking, reports, private notes and friends-only chat
- Satellite apps pass Server Actions as props, so the package stays framework-portable and holds no secrets
- Container-driven layouts work as a full page or a slide-in drawer, themed by each host app's tokens

**Stack:** React 19, TypeScript, Tailwind CSS v4, tsup

[Repo](https://github.com/AlexDegerman/arkalon-friends)

<p align="center">
  <img src="./assets/friends-short.gif" width="640" alt="Two players chatting across two Arkalon apps" />
  <br />
  <a href="https://network.rpsleague.fi/friends-long.mp4">Watch the full flow: add, accept and chat</a>
</p>

---

## Other Projects

Standalone projects, separate from the Arkalon ecosystem.

- **[MovieCritic](https://github.com/AlexDegerman/MovieCritic)**: full-stack movie platform from my vocational capstone, 12,000+ titles, JWT authentication, bilingual UI. React, Node.js, MySQL. Source only, demo no longer hosted.
- **[E-commerce SPA](https://github.com/AlexDegerman/e-commerce-app-next)**: product catalog, filtering, cart. React, TypeScript, Zustand. [Demo](https://e-commerce-app-next-red.vercel.app)
- **[Weather App](https://github.com/AlexDegerman/weather-app-next)**: OAuth2 and forecast API. React, TypeScript, Redux Toolkit. [Demo](https://weather-app-next-rosy.vercel.app)
- **[Todo App](https://github.com/AlexDegerman/to-do-app-ts)**: task manager with filtering and sorting. React, TypeScript, Redux Toolkit. [Demo](https://alexdegerman.github.io/to-do-app-ts)

---

## Tech Stack

**Frontend:** React, Next.js, TypeScript, Zustand, Redux Toolkit, Tailwind CSS, PixiJS

**Backend:** Node.js, Express, REST APIs, PostgreSQL, MySQL, Sequelize, SSO, Cross-App Auth

**AI:** Mistral AI API, RAG retrieval, multi-model fallback, context grounding, AI-assisted development

**DevOps:** Git, GitHub Actions, Docker, Caddy, Hetzner VPS, GitHub Packages, self-hosted error tracking

**Testing:** Vitest, Jest, React Testing Library

**Also:** Angular, Spring Boot, Java (vocational training and Scrum team projects)