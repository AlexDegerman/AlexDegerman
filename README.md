### Hi, I'm Alex Degerman

**Junior Full-Stack Developer. React, Next.js, TypeScript, Node.js, PostgreSQL**
Helsinki-based full-stack developer. I am the sole creator and architect of the **Arkalon ecosystem**, a multi-app platform where every application connects through a custom identity API, with five live production services running on self-managed infrastructure. I work AI-first: I design each system and direct LLMs that generate the code, then audit, test, deploy, and operate the result myself. The code is LLM generated.

**Live now:** [Arkalon Network](https://network.rpsleague.fi) (identity hub and API), [RPS League](https://rpsleague.fi) (real-time prediction platform, 17,000+ matches daily), [Arkalon Daily](https://daily.rpsleague.fi) (daily puzzle platform, five categories), [Arkalon Laboratories](https://labs.rpsleague.fi) (sci-fi idle simulator), and [Arkalon Nexus](https://nexus.rpsleague.fi) (public ecosystem stats dashboard).

**Currently building:** new applications in the ecosystem. RPS League, Arkalon Daily, and Arkalon Laboratories remain live in production, with future fixes, improvements, and features planned for later releases.

Eligible for Helsinki-lisä (covering 50% of employer hiring costs, up to 1,500 EUR/month for up to 12 months) for Finnish employers.

[alex.degerman.dev@gmail.com](mailto:alex.degerman.dev@gmail.com) | [LinkedIn](https://www.linkedin.com/in/alex-degerman) | Helsinki, Finland

---

## Arkalon Ecosystem

One identity platform, with every application built on top of it and running on the same self-hosted infrastructure.

### [Arkalon Network](https://github.com/AlexDegerman/arkalon-network): central identity platform and API hub

Sole architect and operator of the identity, AI, and infrastructure layer behind every Arkalon application, providing shared services and session state across the ecosystem.

- **Zero-Friction SSO**: Instant on-arrival account provisioning, deterministic 3-word nicknames, and dual-cookie root domain authentication (`.rpsleague.fi`) with HMAC-SHA256 signed sessions and constant-time verification.
- **Internal Identity APIs**: Secret-protected REST endpoints for identity provisioning and nickname rerolling consumed by every satellite app, keeping the Network as the single source of truth. Included a zero-downtime migration of 1,500+ legacy RPS League players to the unified identity.
- **AI Arkalon (RAG Engine)**: In-universe assistant with an indexed in-memory knowledge store, sub-2ms hybrid semantic and keyword retrieval, multi-model Gemini fallback, and a 3-turn consultation limit.
- **Feedback and Moderation**: Centralized feedback pipeline routing app-aware reports to Discord, with screenshot uploads and database-backed admin ban controls.
- **Production Security**: Layered rate limiting and ephemeral IP handling with zero PII storage.
- **Shared Infrastructure**: All ecosystem apps run on one Hetzner Cloud VPS with Docker Compose, Caddy with automatic TLS, isolated per-app PostgreSQL 17 databases, automated daily Backblaze B2 backups, and GitHub Actions CI/CD via SSH.

**Stack:** Next.js 16, React 19, TypeScript, Tailwind CSS v4, Zustand, PostgreSQL, Zod, Docker

[network.rpsleague.fi](https://network.rpsleague.fi/) | [Repo](https://github.com/AlexDegerman/arkalon-network)

![Arkalon Network preview](./assets/network-showcase.gif)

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

![RPS League preview](./assets/rpsleaguehalfanniv.gif)

---

#### [Arkalon Daily](https://github.com/AlexDegerman/arkalon-daily): daily puzzle platform

A browser-based puzzle platform with five cognitive categories: working memory, rapid reflex, pattern reasoning, timing accuracy, and spatial deduction. Every player gets the identical seeded challenge each day, with one attempt per category.

- HMAC-SHA256 seeded deterministic engine generating identical, validated puzzles for all players
- Server-authoritative scoring with streak recomputation, multi-tier leaderboards, and rarity-based progression
- PWA with Web Audio polyphony, browser-native TTS, client-side share cards, and layouts from 320px to 1152px+

**Stack:** Next.js 16, React 19, TypeScript, Tailwind CSS v4, Zustand, PostgreSQL, Zod, Docker

[daily.rpsleague.fi](https://daily.rpsleague.fi) | [Repo](https://github.com/AlexDegerman/arkalon-daily)

![Arkalon Daily preview](./assets/arkalon-daily-showcase.gif)

---

#### [Arkalon Laboratories](https://github.com/AlexDegerman/arkalon-labs): sci-fi incremental management game

A sci-fi incremental game where players build and optimize a research facility through active upgrades, research progression, nested prestige systems, and increasingly powerful automation, scaling Research Points toward an endless 10^1000 ceiling.

- Cached-PPS BigInt engine on a 100ms tick with log-space bulk pricing for purchases of up to 10,000,000 units
- 20 equipment tiers, 44 research nodes, 3 nested prestige layers, and 24 challenges with lossless run snapshotting
- 12 automation systems, milestone-based offline progression of up to 24 hours, and synchronized local/cloud saves with multi-tab protection

**Stack:** Next.js 16, React 19, TypeScript, Tailwind CSS v4, Zustand, PostgreSQL, Docker

[labs.rpsleague.fi](https://labs.rpsleague.fi/) | [Repository](https://github.com/AlexDegerman/arkalon-labs)

![Arkalon Labs preview](./assets/labs-showcase.gif)

---

### [Arkalon Nexus](https://github.com/AlexDegerman/arkalon-nexus): public ecosystem stats dashboard

An anonymous, read-only dashboard showing what the whole community has done across every live Arkalon application: players, hours played, per-app totals, trends and milestones.

- Versioned, zod-validated stats contract pulled from every app every 5 minutes over the private Docker network, with online, degraded and offline status and last-good-data fallback
- Hourly and daily snapshots driving 30-day trends, an hourly pulse feed and permanent milestones, with exact BigInt totals to 10^1000
- Privacy by aggregation: no per-player data leaves the apps, small groups are masked so they cannot be recovered by subtraction, and there are no leaderboards

**Stack:** Next.js 16, React 19, TypeScript, Tailwind CSS v4, PostgreSQL, Zod, Docker

[nexus.rpsleague.fi](https://nexus.rpsleague.fi) | [Repo](https://github.com/AlexDegerman/arkalon-nexus)

![Arkalon Nexus preview](./assets/nexus-showcase.gif)

---

### [Arkalon Sentinel](https://github.com/AlexDegerman/arkalon-sentinel): private self-hosted error tracker

The ecosystem's own error tracker, replacing Sentry. Every app forwards its server errors to an internal endpoint, a host watcher reports crashed, unhealthy and out-of-memory containers, and failed backups and cron jobs report themselves.

- Deterministic fingerprinting groups repeats into one issue, and Discord alerts are claimed atomically in SQL on an escalating 1h, 4h, 12h, 24h cooldown
- Secrets, IPs, tokens and connection strings are scrubbed before anything is stored, shown or sent
- Fail-silent capture kit in every app, and a private server-rendered admin UI to resolve and ignore issues

**Stack:** Next.js 16, React 19, TypeScript, Tailwind CSS v4, PostgreSQL, Zod, Docker

Private tool, no public page | [Repo](https://github.com/AlexDegerman/arkalon-sentinel)

![Arkalon Sentinel preview](./assets/sentinel-showcase.gif)

---

## Other Projects

Standalone projects, separate from the Arkalon ecosystem.

- **[MovieCritic](https://github.com/AlexDegerman/MovieCritic)**: full-stack movie platform from my vocational capstone, 12,000+ titles, JWT authentication, bilingual UI. React, Node.js, MySQL. Source only, demo no longer hosted.
- **[E-commerce SPA](https://github.com/AlexDegerman/e-commerce-app-next)**: product catalog, filtering, cart. React, TypeScript, Zustand. [Demo](https://e-commerce-app-next-red.vercel.app)
- **[Weather App](https://github.com/AlexDegerman/weather-app-next)**: OAuth2 and forecast API. React, TypeScript, Redux Toolkit. [Demo](https://weather-app-next-rosy.vercel.app)
- **[Todo App](https://github.com/AlexDegerman/to-do-app-ts)**: task manager with filtering and sorting. React, TypeScript, Redux Toolkit. [Demo](https://alexdegerman.github.io/to-do-app-ts)

---

## Tech Stack

**Frontend:** React, Next.js, TypeScript, Zustand, Redux Toolkit, Tailwind CSS

**Backend:** Node.js, Express, REST APIs, PostgreSQL, MySQL, Sequelize, SSO, Cross-App Auth

**AI:** Gemini API, RAG retrieval, multi-model fallback, context grounding, AI-assisted development

**DevOps:** Git, GitHub Actions, Docker, Caddy, Hetzner VPS, self-hosted error tracking

**Testing:** Vitest, Jest, React Testing Library

**Also:** Angular, Spring Boot, Java (vocational training and Scrum team projects)
