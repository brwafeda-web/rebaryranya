# Replit MD

## Overview

This is **Rebary Ranya** (MyRanya / ڕانیەی من) — a city guide web application for the city of Ranya in Kurdistan Region, Iraq. It provides information about local services, mosques, government offices, educational institutions, healthcare facilities, shops, and other points of interest across multiple areas/neighborhoods. The app supports multiple languages (Kurdish Sorani, Kurdish Badini, Arabic, English) and RTL layout. It includes a feedback system where users can submit comments, and an advertising/contact page for local businesses.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend
- **Framework**: React 18 with TypeScript
- **Routing**: Wouter (lightweight client-side router) with pages: Home (`/`), About (`/about`), Ads (`/ads`), and a 404 catch-all
- **Styling**: Tailwind CSS with CSS variables for theming (light/dark mode support), shadcn/ui component library (new-york style)
- **Animations**: Framer Motion for page transitions and micro-interactions
- **State Management**: TanStack React Query for server state; React useState/useEffect for local state
- **UI Components**: Full shadcn/ui component library installed in `client/src/components/ui/`
- **Internationalization**: Manual translation objects in components (not a library); supports `ku_sorani`, `ku_badini`, `ar`, `en` with language stored in localStorage
- **RTL Support**: Applied via `dir="rtl"` on page containers based on selected language
- **Build**: Vite with React plugin, outputs to `dist/public`

### Backend
- **Runtime**: Node.js with Express 5
- **Language**: TypeScript, compiled with tsx (dev) and esbuild (production)
- **API Pattern**: REST endpoints under `/api/` prefix, defined in a shared route contract (`shared/routes.ts`) with Zod validation
- **Current Endpoints**:
  - `POST /api/feedback` — Submit feedback (validates content with Zod)
  - `GET /api/feedback` — List all feedback ordered by timestamp descending
- **Dev Server**: Vite dev server integrated as Express middleware with HMR
- **Production**: Static files served from `dist/public` with SPA fallback to `index.html`

### Shared Layer (`shared/`)
- **Schema** (`shared/schema.ts`): Drizzle ORM table definitions and Zod schemas generated via `drizzle-zod`
- **Routes** (`shared/routes.ts`): API contract definitions with method, path, input schema, and response schemas — used by both client and server for type safety

### Database
- **ORM**: Drizzle ORM with PostgreSQL dialect
- **Driver**: `pg` (node-postgres) Pool
- **Schema**: Single `feedback` table with `id` (varchar PK), `content` (text), `timestamp` (timestamp with default now)
- **Migrations**: Drizzle Kit with `drizzle-kit push` command, migrations output to `./migrations/`
- **Connection**: `DATABASE_URL` environment variable required
- **Note**: The `id` field uses varchar as primary key — the storage layer should generate UUIDs when inserting

### Storage Pattern
- `server/storage.ts` defines an `IStorage` interface and `DatabaseStorage` class implementing it
- Single exported `storage` instance used by routes
- This pattern allows for easy swapping of storage implementations

### Build System
- `script/build.ts` handles production builds: Vite for client, esbuild for server
- Server bundle externalizes most dependencies except an allowlist of commonly used packages to reduce cold start times
- Output: `dist/index.cjs` (server) and `dist/public/` (client assets)

### Key Design Decisions
1. **Shared route contracts**: API paths, methods, and schemas defined once in `shared/routes.ts` and consumed by both frontend and backend — ensures type safety across the stack
2. **Static data approach**: Most city guide data (areas, services, mosques, locations with Google Maps links) is hardcoded in the frontend components rather than stored in the database — only feedback is dynamic
3. **Mobile-first design**: Bottom navigation bar, responsive layouts, rounded cards — optimized for mobile city guide usage
4. **Attached assets**: Reference data and HTML mockups stored in `client/public/assets/` as text files; actual images for area cards referenced from `/assets/` path

## External Dependencies

### Database
- **PostgreSQL** — Required, connected via `DATABASE_URL` environment variable

### Third-Party Services
- **Google Maps** — Used for location links (Google Maps short URLs for mosques and points of interest)
- **Google Fonts** — Inter, Noto Sans Arabic, DM Sans, Geist Mono, Fira Code, Architects Daughter fonts loaded via CDN
- **Font Awesome** — Icon library loaded via CDN (v6.5.0)

### Key NPM Dependencies
- `express` v5 — HTTP server
- `drizzle-orm` + `drizzle-zod` + `drizzle-kit` — Database ORM and schema management
- `pg` — PostgreSQL client
- `zod` — Runtime schema validation
- `@tanstack/react-query` — Data fetching and caching
- `wouter` — Client-side routing
- `framer-motion` — Animations
- `react-day-picker` — Calendar component
- `recharts` — Charts (available but may not be actively used)
- `vaul` — Drawer component
- `embla-carousel-react` — Carousel
- `tailwindcss` + `class-variance-authority` + `clsx` + `tailwind-merge` — Styling utilities
- Full shadcn/ui Radix primitive components suite