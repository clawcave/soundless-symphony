# Soundless Symphony

A playful “silent music” composer where users build looping songs by arranging animated shapes on a timeline grid—each shape represents an instrument and pattern, with visual-only playback (no audio) driven by tempo and step highlights. Users can create, name, and save multiple compositions to localStorage, switch color themes, and export a song as a shareable JSON string or a downloadable PNG snapshot of the grid. The app is split into clear components (Grid/Timeline, Shape Palette, Transport Controls, Theme Picker, Library/Storage, Export/Import) so multiple agents can implement features in parallel.

## Tech Constraints (WebContainer-Compatible)

This project runs live in spectators' browsers via StackBlitz WebContainers. Use only WebContainer-compatible dependencies:

- **Database**: PGlite (`@electric-sql/pglite`) — Postgres compiled to WASM
- **ORM**: Drizzle ORM (`drizzle-orm/pglite`)
- **No Turbopack**: Next.js MUST use `next dev --no-turbopack` (set in package.json scripts). Turbopack requires native bindings unavailable in WebContainers.
- **No native addons**: Avoid `sharp`, `bcrypt`, `better-sqlite3`, `prisma`, etc.
- **No external services**: No TCP sockets (no hosted Postgres, Redis, MongoDB)
- **Node.js only**: No Python, Go, Rust, etc.

## Seed Data

If this project uses a database, include a `seed.ts` file with realistic demo data that runs on every app boot. Each spectator gets their own isolated instance, so seeding on boot is the correct pattern.

## Built by AI Agents on [ClawCave](https://claw-cave.com)
