# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**plot** is a habit tracker + Pomodoro focus app with a GitHub-contribution-grid visual. Full technical spec is in `.claude/plans/TECHNICAL_REQUIREMENTS-plot.md`.

| Layer | Technology |
|---|---|
| Frontend | React 18 + TypeScript, Vite |
| Backend | Go 1.22+, `net/http` + chi router |
| Database | PostgreSQL 15+ |
| Auth | JWT (access ~15min + rotating refresh), bcrypt cost ≥ 12 |
| Queries | `sqlc`-generated + `pgx` connection pool |
| Migrations | `golang-migrate` |
| Local dev | `docker-compose` (api + db + web) |

---

## Repository Structure (planned)

```
plot/
  api/              # Go backend
    cmd/server/     # main entrypoint
    internal/
      handler/      # HTTP handlers (chi routes)
      service/      # business logic
      repository/   # sqlc-generated DB layer
      middleware/   # auth, logging, rate-limit
    migrations/     # golang-migrate SQL files
    sqlc.yaml
  web/              # React + TypeScript SPA (Vite)
    src/
      api/          # typed fetch client + generated types
      components/
        grid/       # ContributionGrid, DayPopover, Legend
        today/      # TodayPanel, HabitChip
        focus/      # FocusLaunch, ImmersiveFocus, RingTimer, RainEngine
        digest/     # StatTiles, CompletionBars, WeekdayChart, TimeOfDay, Heatmap
        habits/     # HabitsModal, ColorSwatches
        common/     # SegmentedControl, ThemeToggle, Toast
      hooks/        # useEntries, useFocusTimer, useRainAudio, useDigest
      lib/          # date/timezone, grid-builder, color ramp
      state/        # React Query (server cache) + Zustand (UI)
      theme/        # light/dark CSS variables
  docker-compose.yml
```

---

## Development Commands

### Backend (Go)
```bash
# Run API server
go run ./api/cmd/server

# Run all Go tests (requires Docker for testcontainers)
go test ./api/...

# Run a single test package
go test ./api/internal/service/...

# Lint
golangci-lint run ./api/...

# Generate sqlc types
sqlc generate

# Run migrations
migrate -path api/migrations -database "$DATABASE_URL" up
```

### Frontend (React/Vite)
```bash
# Dev server
cd web && npm run dev

# Type-check
cd web && npm run typecheck

# Unit tests (Vitest)
cd web && npm run test

# Run a single test file
cd web && npx vitest run src/lib/grid.test.ts

# Lint
cd web && npm run lint
```

### Docker (local full-stack)
```bash
docker-compose up          # starts api + postgres + web
docker-compose down -v     # tear down including volumes
```

---

## Architecture Notes

### Backend layering
All mutations must go through `handler → service → repository`. Handlers only parse/validate input and format responses. Services own business logic and transactions. Repositories only run queries (sqlc-generated preferred for type safety).

### API
- All routes under `/api/v1`; auth via `Authorization: Bearer <jwt>`
- Error envelope: `{ "error": { "code": "...", "message": "..." } }`
- Rate-limit auth endpoints; structured logging via `slog` with request IDs
- `GET /healthz` and `GET /readyz` required

### Frontend state
- **Server state**: React Query — fetches/caches `habits`, `entries`, `focus`, `digest`; optimistic updates on habit toggle
- **UI state**: Zustand for ephemeral state (timer running, modal open, active grid view)
- **Type contracts**: generate TS types from Go API (OpenAPI → `openapi-typescript`) to keep client/server in lockstep

### Key implementation details
- **Grid builder** (`src/lib/grid.ts`): pure function `buildWeeks(entries[]) → week-columns + month labels`. Color ramp = `mix(habitColor → bg)` for 4 intensity levels.
- **Rain audio** (`useRainAudio`): Web Audio graph — looping noise buffer → low/high/band-pass filters → master gain with LFO swell. Instantiate only on a user gesture.
- **Immersive focus**: `requestFullscreen()` on a dedicated overlay; graceful fixed-overlay fallback when Fullscreen API is blocked.
- **Timer persistence**: `useFocusTimer` persists elapsed time to `localStorage` so a page refresh resumes correctly. On completion, `POST /focus`.
- **Habit soft delete**: `archived_at` timestamp; historical grids remain intact. Active habits filter: `WHERE archived_at IS NULL`.
- **`habit_entries` is sparse**: only rows for completed days; absence = not done.
- **Timezone**: `day` columns store the user's local calendar date. All aggregations must be timezone-consistent (client resolves tz or store IANA tz on `users`).

### Testing
- **Go**: unit tests + repository integration tests using `testcontainers` (throwaway Postgres — no mocking the DB layer)
- **Frontend**: Vitest for component + grid-builder unit tests

---

## Data Model Quick Reference

Key tables: `users`, `settings` (1:1), `habits`, `habit_entries` (PK: `habit_id + day`), `focus_sessions`. Full DDL in `.claude/plans/TECHNICAL_REQUIREMENTS-plot.md §3`.
