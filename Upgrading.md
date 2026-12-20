* Moving a self-hosted Stelle from **v3.8** to **v4.0**? Follow the steps in order.
* Setting Stelle up for the first time? You don't need this page, go to [Installation](https://github.com/Ganyu-Studios/stelle-music/wiki/Installation).

> [!IMPORTANT]
> Stop the bot and **back up your database** (e.g. with [`mongodump`](https://www.mongodb.com/docs/database-tools/mongodump/)) before you start.

## 📋 1. Runtime

Stelle runs on [Bun](https://bun.sh/docs/installation) 1.4.4 or newer. Node.js, pnpm and the build step are gone.

| v3.8 | v4.0 |
| :--- | :--- |
| `pnpm install` | `bun install` |
| `pnpm build` / `pnpm clean` | Not needed: Bun runs the TypeScript sources. |
| `pnpm start` | `bun run start` |
| `pnpm dev` | `bun run dev` |
| `pnpm generate` | `bun run db:generate` |
| `pnpm push` | `bun run db:push` |

Remove the old `node_modules` and `dist` folders before running `bun install`. If you use PM2, start the bot with the bundled `ecosystem.config.json` (it replaces `ecosystem.config.cjs`).

## 📋 2. Environment variables

- The existing variables keep their names.
- `REDIS_SECURE` is new and **defaults to `true`** (TLS). If your Redis server doesn't use TLS, e.g. a local one, set it to `false`, or the bot won't connect.
- Bun expands `$NAME` inside `.env` values, even quoted ones. If a password contains a literal `$`, write it as `\$`.

## 📋 3. Config

Start from the new `default.config.ts` and copy your values over. These fields changed:

| v3.8 | v4.0 |
| :--- | :--- |
| `defaultSearchPlatform: "spotify"` | `defaultSearchSource: SearchSources.Spotify` (imported from `hoshimi`) |
| `nodes[].authorization` | `nodes[].password` |
| `sessions.resumeTime: ms("1min")` | `sessions.resumeTime: 60` (now in seconds) |
| `cache.size` | `cache.limit`, plus `cache.adapter` and `cache.expire` |

The `ms` helper moved to `#stelle/utils/functions/internal/time.js`.

New fields: `presenceInterval`, `permissions.textPermissions`, `sessions.maxResumeAge`, `images`, `deleter`, `twentyfourseven`, `playlists` and `quiz`. All of them are documented in [Configuration](https://github.com/Ganyu-Studios/stelle-music/wiki/Configuration).

## 📋 4. Database

Per-guild settings (locale, prefix, default engine and volume) used to be stored with the guild id as the document `_id`. They now have their own `guildId` field, so **v4.0 doesn't see the settings saved by v3.8** until you convert them.

To keep them, open your database with [`mongosh`](https://www.mongodb.com/docs/mongodb-shell/) (`mongosh "<your DATABASE_URL>"`) and run:

```js
for (const name of ["guildLocale", "guildPrefix", "guildPlayer"]) {
    const collection = db.getCollection(name);

    for (const { _id, ...settings } of collection.find({ guildId: { $exists: false } }).toArray()) {
        // Doesn't touch the settings of a guild that already has a v4.0 document.
        collection.updateOne({ guildId: _id }, { $setOnInsert: settings }, { upsert: true });
        collection.deleteOne({ _id });
    }
}
```

Don't need them? Drop those three collections instead, and every guild goes back to the defaults.

Then create the indexes and generate the client:

```bash
bun run db
```

> [!NOTE]
> Convert or drop the old documents **before** `bun run db`. The new `guildId` indexes are unique, so they can't be created while several documents are missing that field.

## 📋 5. Start it

```bash
bun run start
```

## 🔎 Prefer Docker?

v4.0 ships a [Docker](https://github.com/Ganyu-Studios/stelle-music/wiki/Docker) setup with MongoDB and Redis included. It starts with an empty database, so your v3.8 settings stay in the old one.
