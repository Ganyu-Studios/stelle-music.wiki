* For contributors and the curious.
* Assumes you already did the [Installation](https://github.com/Ganyu-Studios/stelle-music/wiki/Installation).

## 📜 Scripts

| Script | What it does |
| :--- | :--- |
| `pnpm dev` | Run from source with `tsx` (includes `--debug --dev`). |
| `pnpm build` | Type-check + emit to `dist/` (`tsconfig.build.json`). |
| `pnpm run rebuild` | Wipe `dist/` and build again. Needs `run`: plain `pnpm rebuild` is pnpm's built-in command for native dependencies. |
| `pnpm start` | Run the built bot from `dist/`. |
| `pnpm typecheck` | `tsc --noEmit`, no output. |
| `pnpm test` | Run the `node:test` suite via `tsx`. |
| `pnpm lint` | Biome lint (with `--write`). |
| `pnpm format` | Biome check + format (with `--write`). |
| `pnpm db:generate` | Generate the Prisma client. |
| `pnpm db:push` | Push the Prisma schema to the database. |
| `pnpm db` | `db:push` then `db:generate`. |

> [!NOTE]
> The `husky` pre-commit hook runs `pnpm typecheck`, then `lint-staged` runs `pnpm format` (Biome) when `*.ts` / `*.json` files are staged. A type error blocks the commit.

## 🗂️ Project structure

```
src/
├─ commands/      # slash + prefix commands (by category: music, guild, user, developer)
├─ events/        # Discord gateway events
├─ components/    # component (button/menu/modal) handlers
├─ lavalink/      # hoshimi (Lavalink) events — node, player, track, queue, lyrics
├─ locales/       # translations (en-US, es-419)
├─ config/        # default.config.ts / local.config.ts
├─ middlewares/   # command middlewares (checks: nodes, voice, player, queue…)
├─ generated/     # Prisma client (generated, git-ignored)
├─ structures/
│  ├─ classes/    # Stelle client, database, manager, components, modules
│  ├─ controllers/# database controllers (playlist, locale, prefix, player, requests)
│  ├─ types/      # shared types
│  └─ utils/      # functions, data, listeners, decorators, manager helpers
├─ module.ts      # module augmentation (seyfert/hoshimi typings)
└─ index.ts       # entrypoint

prisma/schema.prisma   # database schema
assets/                # application.yml, start scripts, fonts, images
tests/                 # node:test test files
```

Directories are wired in `seyfert.config.mjs` under `locations` (`commands`, `events`, `components`, `langs`, `config`, `lavalink`). Stelle uses **no manual handlers** — Seyfert loads everything from those folders.

## 🎛️ Lavalink events

Stelle wraps hoshimi's events with `createLavalinkEvent(...)` under `src/lavalink/`. Node resume is driven by hoshimi's `sessionOptions.resumeFn`; the rest (track start/end, queue, player, lyrics) are individual event files.

## 🗃️ Database

`Prisma` (client generated to `src/generated/prisma`) over `MongoDB`, accessed through controllers on `client.database.*` (e.g. `client.database.playlist`). `Redis` backs the queue store. After editing `prisma/schema.prisma`, run `pnpm db`.

Controllers read through a cache first (`src/structures/classes/modules/Cache.ts`): one collection per record type (`locales`, `prefixes`, `players`, `requests`, `playlists`), each backed by a `CacheAdapter`. The backend is picked by the `cache.adapter` config, built-in or custom (see [Configuration → cache](https://github.com/Ganyu-Studios/stelle-music/wiki/Configuration#%EF%B8%8F-cache)).

> [!IMPORTANT]
> Write cache entries only through the collection's `set`. Backends that serialize (Redis) return a fresh copy on every `get`, so mutating a cached value never reaches the store.

## ✅ Tests

Tests use the built-in `node:test` runner through `tsx` and live in `tests/*.test.ts`. Run them with `pnpm test`.

Shared helpers live in `tests/helpers/`. `cacheAdapterContract(name, factory)` (`tests/helpers/cache-adapter-contract.ts`) registers the `CacheAdapter` contract tests for a backend; the memory and Redis adapters run it, and a custom adapter should too.

## 🎨 Formatting

[Biome](https://biomejs.dev) is the linter/formatter (config in `biome.json`). Run `pnpm format` before committing (the pre-commit hook also does this on staged files).

## 🌿 Branches

- `main` — stable.
- `dev` — latest features (this wiki tracks it). PRs target `dev`.
