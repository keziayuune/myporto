# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Artifacts

- **Reference Landing Page** (`artifacts/reference-landing`) — React + Vite single-page professional profile for Jian Kezia Tesalonica Yuune. It includes profile summary, experience, education, skills, publication/certifications, contact links, and a clickable research project section with extracted project diagrams and UI screenshots from the uploaded PDF. Preview path: `/`.
- **API Server** (`artifacts/api-server`) — shared Express API service at `/api`.
- **Canvas** (`artifacts/mockup-sandbox`) — design/mockup preview sandbox at `/__mockup`.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)
- **Frontend**: React + Vite + Tailwind CSS

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally
- `pnpm --filter @workspace/reference-landing run dev` — run the professional profile landing page locally

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.
