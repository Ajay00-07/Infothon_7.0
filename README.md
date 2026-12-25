# Infothon 7.0

Official web application for **Infothon 7.0**, a 10-hour national-level hackathon organized by the Department of Information Science and Engineering (ISE) at Vidyavardhaka College of Engineering (VVCE), Mysuru.

![React](https://img.shields.io/badge/React-18.3-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5.4-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-06B6D4?logo=tailwindcss&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-12-0055FF?logo=framer&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-3.2-6E9F18?logo=vitest&logoColor=white)

---

## Key Features

- **Landing Page (`/`):** 3D scroll-animated hero cube (`HeroScene`), event overview (10-hour duration, ₹40,000 prize pool), milestone timeline, event flow breakdown, Infothon 1.0–7.0 journey timeline, VVCE/ISE profiles, and sponsors showcase.
- **Problem Statements (`/problems`):** Searchable and filterable catalog of problem statements across two tracks (**Agentic AI** and **SDG**), with modal detail views and a downloadable PPT reference template.
- **Shortlisted Teams (`/shortlisted-teams`, `/results`):** Track-based directory (`/shortlisted-teams/agentic-ai` and `/shortlisted-teams/sdg`) with real-time search filtering backed by `src/data/shortlistedTeams.ts`.
- **Registration Status (`/register`, `/registration-closed`):** Displays the official registration-closed notice and participant updates.
- **About & Contributors (`/about`, `/contributors`):** Event legacy, organizing committee details, past edition photo gallery, and coordinator credits from Infothon 1.0 through 6.0.
- **Sponsors & Contact (`/sponsors`, `/contact`):** Sponsorship tiers and inquiry UI, coordinator contact details, social links, and an embedded Google Map for VVCE, Mysuru.
- **Performance & SEO:** Route-level code splitting with `React.lazy`, `framer-motion` page transitions (respecting `prefers-reduced-motion`), Open Graph/Twitter meta tags, JSON-LD structured data, `robots.txt`, and `sitemap.xml`.

---

## Tech Stack

- **Languages:** TypeScript 5.8, JavaScript (ES6+), CSS
- **Frameworks & Libraries:** React 18, React Router DOM v6, TanStack React Query v5, Framer Motion 12, React Hook Form, Zod
- **UI & Styling:** Tailwind CSS 3.4, shadcn/ui, Radix UI primitives, Lucide React, Recharts, Embla Carousel, Sonner
- **Build & Tooling:** Vite 5 (`@vitejs/plugin-react-swc`), ESLint 9, Vitest 3, Testing Library, PostCSS, Autoprefixer
- **Deployment:** Vercel (`vercel.json` SPA rewrites) and GitHub Pages (`gh-pages`)

---

## Project Structure

```text
Infothon_7.0/
├── public/                     # Static assets served at root
│   ├── gallery/                # Past edition gallery photos (g1.jpg–g18.jpg)
│   ├── templates/              # Official PPT reference template (.pptx)
│   ├── favicon.png             # Site favicon
│   ├── logo.png                # Infothon 7.0 hero logo
│   ├── robots.txt              # Search engine crawler rules
│   └── sitemap.xml             # Sitemap for infothon.co.in
├── src/
│   ├── components/             # Layout, 3D hero, cards, and section components
│   │   ├── ui/                 # shadcn/ui + Radix UI primitives
│   │   ├── EventFlowSection.tsx
│   │   ├── HeroScene.tsx
│   │   ├── Navbar.tsx
│   │   └── ShortlistedTeamCard.tsx
│   ├── data/
│   │   └── shortlistedTeams.ts # Shortlisted teams dataset (Agentic AI & SDG)
│   ├── hooks/                  # Custom hooks (use-mobile, use-toast)
│   ├── lib/                    # Shared utilities (cn class helper)
│   ├── pages/                  # Route-level page components
│   ├── test/                   # Vitest setup and test files
│   ├── App.tsx                 # Router, providers, and animated route transitions
│   ├── index.css               # Tailwind layers, theme variables, glassmorphism styles
│   └── main.tsx                # Application entry point
├── index.html                  # HTML shell, SEO meta tags, and JSON-LD schema
├── package.json                # Dependencies and npm scripts
├── tailwind.config.ts          # Tailwind theme and font/animation extensions
├── tsconfig.json               # TypeScript project references and @/* path alias
├── vercel.json                 # Vercel rewrite rules for client-side routing
├── vite.config.ts              # Vite dev server (port 8080) and build config
└── vitest.config.ts            # Vitest jsdom test configuration
```

---

## Prerequisites

- **Node.js** (LTS recommended; compatible with Vite 5 and TypeScript 5.8)
- **npm** (bundled with Node.js) or **Bun** (`bun.lock` / `bun.lockb` are present)
- **Git**

---

## Installation & Setup

1. Clone the repository:

```bash
git clone https://github.com/Ajay00-07/Infothon_7.0.git
cd Infothon_7.0
```

2. Install dependencies:

```bash
npm install
```

3. Start the local development server:

```bash
npm run dev
```

No environment variables or `.env` files are required; all data and assets are bundled client-side.

---

## Usage / Running Locally

### Available Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Start the Vite dev server on `http://localhost:8080` |
| `npm run build` | Build the production bundle into `dist/` |
| `npm run build:dev` | Build the bundle in development mode |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint across the repository |
| `npm run test` | Run the Vitest test suite once |
| `npm run test:watch` | Run Vitest in watch mode |
| `npm run deploy` | Publish `dist/` to GitHub Pages via `gh-pages` |

### Application Routes

| Route | Page Component | Description |
| :--- | :--- | :--- |
| `/` | `Index` | Main hackathon landing page |
| `/problems` | `Problems` | Problem statements (Agentic AI & SDG) and PPT template |
| `/shortlisted-teams` | `ShortlistedTeams` | Shortlisted teams directory |
| `/shortlisted-teams/agentic-ai` | `ShortlistedTeams` | Agentic AI track shortlist |
| `/shortlisted-teams/sdg` | `ShortlistedTeams` | SDG track shortlist |
| `/results` | `ShortlistedTeams` | Alias for shortlisted teams |
| `/register`, `/registration-closed` | `Register` | Registration closed notice |
| `/about` | `About` | Event legacy, organizing team, and gallery |
| `/contributors` | `Contributors` | Past edition contributors (1.0–6.0) |
| `/sponsors` | `Sponsors` | Sponsorship tiers and inquiry form |
| `/contact` | `Contact` | Coordinator contacts, social links, and campus map |
| `*` | `NotFound` | 404 fallback page |

### Deployment

`vercel.json` rewrites all incoming paths (`/(.*)`) to `/index.html` so direct navigation to nested React Router routes works on Vercel. To deploy with Vercel, connect the repository using the default Vite build command (`npm run build`) and output directory (`dist`).

---

## Troubleshooting

- **Port `8080` already in use:** `vite.config.ts` binds the dev server to port `8080` (`host: "::"`). Stop the conflicting process or override the port with `npx vite --port 3000`.
- **404 on nested routes when self-hosting:** Ensure your static host rewrites unknown paths to `index.html` (already handled for Vercel via `vercel.json`).

---

## License & Author

- **Organizer:** Department of Information Science and Engineering, Vidyavardhaka College of Engineering (VVCE), Mysuru (`infothon@vvce.ac.in`).
- **License:** Marked `"private": true` in `package.json`; no `LICENSE` file is currently included in this repository.
