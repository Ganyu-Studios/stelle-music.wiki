* For contributors and the curious.
* Assumes you already did the [Installation](https://github.com/Ganyu-Studios/stelle-music/wiki/Installation).

## 📜 Scripts

| Script | What it does |
| :--- | :--- |
| `bun run start` | Run the bot. Bun runs `src/index.ts` directly: there is no build step or `dist/`. |
| `bun run dev` | Same, with `--debug --dev`. |
| `bun run typecheck` | `tsc --noEmit`, no output. |
| `bun run test` | Run the test suite in `tests/` with Bun's test runner. |
| `bun run lint` | Biome lint (with `--write`). |
| `bun run format` | Biome check + format (with `--write`). |
| `bun run db:generate` | Generate the Prisma client. |
| `bun run db:push` | Push the Prisma schema to the database. |
| `bun run db` | `db:push` then `db:generate`. |

> [!NOTE]
> The `husky` pre-commit hook runs `bun run typecheck`, then `bunx lint-staged` runs `bun run format` (Biome) when `*.ts` / `*.json` files are staged. A type error blocks the commit.

## 📦 Dependencies

- `bun install` respects a supply-chain cooldown from `bunfig.toml`: only versions published at least a day ago are installed. `hoshimi` and `seyfert` are excluded, so their dev builds install as soon as they're published.
- Only the packages listed in `trustedDependencies` (`package.json`, the Prisma packages) may run install scripts.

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
tests/                 # test files (bun test), shared helpers in tests/helpers/
bunfig.toml            # Bun install settings (supply-chain cooldown)
```

Directories are wired in `seyfert.config.ts` under `locations` (`commands`, `events`, `components`, `langs`, `config`, `lavalink`). Stelle uses **no manual handlers** — Seyfert loads everything from those folders.

## 🎛️ Lavalink events

Stelle wraps hoshimi's events with `createLavalinkEvent(...)` under `src/lavalink/`. Node resume is driven by hoshimi's `sessionOptions.resumeFn`; the rest (track start/end, queue, player, lyrics) are individual event files.

## 🗃️ Database

`Prisma` (client generated to `src/generated/prisma`) over `MongoDB`, accessed through controllers on `client.database.*` (e.g. `client.database.playlist`). `Redis` backs the queue store, through Bun's built-in `RedisClient` (`client.redis`). After editing `prisma/schema.prisma`, run `bun run db`.

Controllers read through a cache first (`src/structures/classes/modules/Cache.ts`): one collection per record type (`locales`, `prefixes`, `players`, `requests`, `playlists`), each backed by a `CacheAdapter`. The backend is picked by the `cache.adapter` config, built-in or custom (see [Configuration → cache](https://github.com/Ganyu-Studios/stelle-music/wiki/Configuration#%EF%B8%8F-cache)).

> [!IMPORTANT]
> Write cache entries only through the collection's `set`. Backends that serialize (Redis) return a fresh copy on every `get`, so mutating a cached value never reaches the store.

## ✅ Tests

Tests live in `tests/*.test.ts` and run on Bun's test runner with `bun run test`. They're written against the `node:test` and `node:assert` APIs, which Bun supports.

Shared helpers live in `tests/helpers/`. `cacheAdapterContract(name, factory)` (`tests/helpers/cache-adapter-contract.ts`) registers the `CacheAdapter` contract tests for a backend; the memory and Redis adapters run it, and a custom adapter should too.

## 🎨 Formatting

[Biome](https://biomejs.dev) is the linter/formatter (config in `biome.json`). Run `bun run format` before committing (the pre-commit hook also does this on staged files).

## 🌿 Branches

- `main` — stable.
- `dev` — latest features (this wiki tracks it). PRs target `dev`.
