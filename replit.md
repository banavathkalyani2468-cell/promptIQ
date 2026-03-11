# PromptIQ

## Overview

PromptIQ is an AI-powered prompt optimization tool. Users submit prompts, select a complexity level (basic, medium, advanced), and the app uses OpenAI's GPT-4o to analyze, improve, and rewrite their prompts. The application stores prompt history so users can revisit past optimizations. It's built as a full-stack TypeScript application with a React frontend and Express backend, using PostgreSQL for persistence and Replit Auth for authentication.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Monorepo Structure
The project uses a three-folder monorepo pattern:
- `client/` — React SPA (Vite + TypeScript)
- `server/` — Express API server (TypeScript, run via tsx)
- `shared/` — Shared types, schemas, and route definitions used by both client and server

### Frontend
- **Framework**: React 18 with TypeScript
- **Bundler**: Vite with HMR in development
- **Routing**: Wouter (lightweight client-side router)
- **State Management**: TanStack React Query for server state
- **UI Components**: shadcn/ui (New York style) built on Radix UI primitives
- **Styling**: Tailwind CSS with CSS variables for theming (light/dark mode support)
- **Animations**: Framer Motion for page transitions and UI animations
- **Fonts**: Inter (body) and Outfit (display), loaded via Google Fonts
- **Path aliases**: `@/` maps to `client/src/`, `@shared/` maps to `shared/`

### Backend
- **Framework**: Express.js running on Node with TypeScript (via tsx)
- **API Pattern**: REST endpoints defined in `shared/routes.ts` with Zod schemas for input validation and response typing. This shared route contract keeps client and server in sync.
- **Build**: Custom build script (`script/build.ts`) uses Vite for client and esbuild for server, outputting to `dist/`
- **Dev vs Prod**: In development, Vite middleware serves the frontend with HMR. In production, the built static files are served from `dist/public/`.

### Database
- **Database**: PostgreSQL (required, via `DATABASE_URL` environment variable)
- **ORM**: Drizzle ORM with `drizzle-zod` for schema-to-validation integration
- **Schema location**: `shared/schema.ts` and `shared/models/` directory
- **Migrations**: Drizzle Kit with `db:push` command for schema synchronization
- **Key tables**:
  - `prompts` — stores user prompts, optimized versions, AI responses, complexity level, and favorites
  - `users` — Replit Auth user records (mandatory, do not drop)
  - `sessions` — Express session storage in PostgreSQL (mandatory, do not drop)
  - `conversations` / `messages` — chat storage for AI conversation features

### Authentication
- **Provider**: Replit Auth via OpenID Connect (OIDC)
- **Session storage**: PostgreSQL-backed sessions using `connect-pg-simple`
- **Implementation**: Located in `server/replit_integrations/auth/`
- **Flow**: Users authenticate through `/api/login`, session is maintained via cookies, user info fetched from `/api/auth/user`
- **Important**: The `users` and `sessions` tables are mandatory for Replit Auth and must not be dropped

### AI Integration
- **Provider**: OpenAI API (via Replit AI Integrations proxy)
- **Model**: GPT-4o for prompt analysis and optimization
- **Configuration**: Uses `AI_INTEGRATIONS_OPENAI_API_KEY` and `AI_INTEGRATIONS_OPENAI_BASE_URL` environment variables
- **Additional AI modules** (in `server/replit_integrations/`):
  - `audio/` — Voice chat with speech-to-text and text-to-speech
  - `chat/` — General conversation management
  - `image/` — Image generation via gpt-image-1
  - `batch/` — Batch processing with rate limiting and retries

### Key API Endpoints
- `POST /api/analyze` — Submit a prompt for AI optimization (authenticated)
- `GET /api/prompts` — List user's prompt history (authenticated)
- `GET /api/prompts/:id` — Get a specific prompt (authenticated)
- `DELETE /api/prompts/:id` — Delete a prompt (authenticated)
- `GET /api/auth/user` — Get current authenticated user
- `/api/login` and `/api/logout` — Auth flow endpoints

## External Dependencies

- **PostgreSQL** — Primary database (must be provisioned, connection via `DATABASE_URL`)
- **OpenAI API** — AI model access via Replit AI Integrations (`AI_INTEGRATIONS_OPENAI_API_KEY`, `AI_INTEGRATIONS_OPENAI_BASE_URL`)
- **Replit Auth (OIDC)** — User authentication (`ISSUER_URL`, `REPL_ID`)
- **Session Secret** — Required for Express sessions (`SESSION_SECRET`)
- **Replit Vite Plugins** — Development-only plugins for cartographer and dev banner (conditional on `REPL_ID`)