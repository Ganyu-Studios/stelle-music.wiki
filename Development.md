* For contributors and the curious.
* Assumes you already did the [Installation](https://github.com/Ganyu-Studios/stelle-music/wiki/Installation).

## 📜 Scripts

| Script | What it does |
| :--- | :--- |
| `bun run start` | Run the bot. Bun runs `src/index.ts` directly: there is no build step or `dist/`. |
| `bun run dev` | Same, with `--debug --dev`. |
| `bun run typecheck` | `tsc --noEmit`, no output. |
| `bun run test` | Run the test suite in `tests/` with Bun's test runner. |
| `bun run lint` | Lint `src` and `tests` with veslint. `bun run lint:fix` applies its fixes. |
| `bun run format` | Format the project with oxfmt. `bun run format:check` only reports. |
| `bun run db:generate` | Generate the Prisma client. |
| `bun run db:push` | Push the Prisma schema to the database. |
| `bun run db` | `db:push` then `db:generate`. |

> [!NOTE]
> The `husky` pre-commit hook runs `bun run typecheck`, then `bunx lint-staged` runs `veslint --fix` on the staged TypeScript files of `src` and `tests`, and `oxfmt` on the staged JS, TS and JSON files. A type error, or a lint error it can't fix, blocks the commit.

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

## 🎨 Lint & format

- [`veslint`](https://www.npmjs.com/package/@marcrock22/veslint) is the linter (config in `veslint.config.json`).
- [`oxfmt`](https://www.npmjs.com/package/oxfmt) is the formatter (config in `.oxfmtrc.json`): it owns the layout and the import order.

The pre-commit hook runs both on the staged files. See [CONTRIBUTING](https://github.com/Ganyu-Studios/stelle-music/blob/main/CONTRIBUTING.md) for more.

## 🌿 Branches

- `main` — stable (this wiki tracks it).
- `dev` — where the next features land. PRs target `dev`.
