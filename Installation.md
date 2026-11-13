* Trying to run Stelle? Here are a few brief steps.
* Also make sure you meet the [prerequisites](https://github.com/Ganyu-Studios/stelle-music/wiki/Home#%EF%B8%8F-prerequisites).

> [!TIP]
> Prefer containers? There's a one-command [Docker](https://github.com/Ganyu-Studios/stelle-music/wiki/Docker) setup that bundles MongoDB and Redis for you.

###  📋 Clone the repo
```bash
git clone https://github.com/Ganyu-Studios/stelle-music.git

# Or if you want to get the latest (and experimental) features, use the dev branch:

git clone https://github.com/Ganyu-Studios/stelle-music.git --branch dev
```

###  📋 Install Dependencies
```bash
cd stelle-music
bun install
```

> [!NOTE]
> `bunfig.toml` only installs versions published at least a day ago (a supply-chain cooldown), except for `hoshimi` and `seyfert` dev builds.

###  📋 Environment Variables
* Stelle needs some environment variables to work.

1. Copy the `.env.example` file. (located in the root of the project)
2. Rename the file to: `.env`.
3. Fill the required variables. ([available variables](https://github.com/Ganyu-Studios/stelle-music/wiki/Environments#-available-variables))

###  📋 Database
* Stelle uses Prisma ORM to manage the database (MongoDB).
* And also uses Redis as the queue store and an alternative cache.

When prisma is installed the first time (or updated), prisma needs to generate the types to work.

1. Run `bun run db:generate` to generate the types.

This also applies when you make changes in the [schema](https://github.com/Ganyu-Studios/stelle-music/blob/dev/prisma/schema.prisma) — you need to generate the new types.

> [!NOTE]
> You can also run `bun run db:push` to synchronize the database, or `bun run db` to do both (`push` + `generate`).<br/>
> Run it when you change the [schema](https://github.com/Ganyu-Studios/stelle-music/blob/dev/prisma/schema.prisma) (not mandatory, but recommended).

> [!IMPORTANT]
> You need to follow the `DATABASE_URL` example url format.<br/>
> You can learn more about the prisma url format [here](https://www.prisma.io/docs/orm/overview/databases/mongodb#connection-details)

###  📋 Configuration
* Stelle stores its (non-secret) settings in a config file. You can create multiple files to store them!

> [!NOTE]
> **Stelle** loads **two** config types: `local` & `default`.

|        Name        |                Usage               |
| :----------------: | :--------------------------------: |
|   `local.config`   | Your own config (git-ignored).     |
|  `default.config`  | The default config of the bot.     |

Stelle expects at least one of the two files. It first searches for `local.config`; if it isn't found, `default.config` is used.<br/>
So create a `local.config` if you want to add your own data without touching the tracked `default.config`.

1. Go to: `/src/config/`
2. Create a `local.config.ts` (or just edit `default.config.ts`).
3. Fill the required properties.

> [!TIP]
> Every field is documented in the [Configuration](https://github.com/Ganyu-Studios/stelle-music/wiki/Configuration) page.

**Example** (`local.config.ts`):

<details><summary>Click to show.</summary>
<br/>

```ts
//
// Imagine this is the local.config.ts file.
//
// NOTE: These are example values. If you copy and paste them verbatim you'll likely
//       get errors, so please be careful and fill in the required spaces.
//

import { SearchSources } from "hoshimi";
import { Locale, PermissionFlagsBits } from "seyfert/lib/types/index.js";
import { createConfig } from "#stelle/utils/data/configuration.js";
import { ms } from "#stelle/utils/functions/internal/time.js";
import { Sessions } from "#stelle/utils/manager/sessions.js";

//
// Exporting the config as default is important so the bot can obtain the properties.
//
export default createConfig({
    defaultLocale: Locale.EnglishUS,
    defaultPrefix: "stelle",
    prefixes: ["st!"],
    defaultSearchSource: SearchSources.Spotify,
    defaultVolume: 60,
    lyricsLines: 10,
    disconnectTime: ms("30s"),
    inviteLink:
        "https://discord.com/oauth2/authorize?client_id=1241085977544359968&permissions=36793408&integration_type=0&scope=bot+applications.commands", // <-- Replace with your bot invite
    githubLink: "https://github.com/Ganyu-Studios/stelle-music",
    developerIds: [], // <-- Replace with an array of user ids
    guildIds: [], // <-- Same here, replace with an array of guild ids
    presenceInterval: ms("25s"),
    nodes: Sessions.resolve(
        {
            id: "SN #1", // <--- AKA Stelle Node
            host: "localhost",
            port: 2333,
            password: "youshallnotpass",
            secure: false,
            retryAmount: 25,
            retryDelay: ms("30s"),
        },
        // <--- Add more nodes here if you want...
    ),
    color: {
        success: 0x8d86a8,
        extra: 0xece8f1,
    },
    channels: {
        guildsId: "the-id-was-here", // <-- Guild logs channel
        errorsId: "the-id-wasn't-here", // <-- Errors logs channel
    },
    permissions: {
        stagePermissions: [PermissionFlagsBits.MuteMembers],
        voicePermissions: [PermissionFlagsBits.ViewChannel, PermissionFlagsBits.Connect, PermissionFlagsBits.Speak],
        textPermissions: [PermissionFlagsBits.ViewChannel, PermissionFlagsBits.SendMessages, PermissionFlagsBits.EmbedLinks],
    },
    sessions: {
        enabled: true,
        resumeTime: 60,
        resumePlayers: true,
        maxResumeAge: ms("2d"),
    },
    cache: {
        adapter: "memory", // <-- "memory", "redis" or a custom adapter factory (see Configuration → cache)
        limit: 5,
        expire: ms("5mins"),
    },
    images: {
        enabled: true,
        ttl: ms("24h"),
        maxEntries: 100,
    },
    deleter: {
        onTrackEnd: false,
        onTrackSkip: false,
        onPlayerStop: false,
    },
    twentyfourseven: {
        autoPause: true,
        is247: false,
        autoReconnect: true,
    },
    playlists: {
        userLimit: 25,
        trackLimit: 100,
    },
    quiz: {
        // <-- Playlist/track URLs or plain search queries; replace with your own quiz pool.
        sources: ["https://open.spotify.com/playlist/37i9dQZF1DXcBWIGoYBM5M"],
        rounds: 10,
        snippet: ms("30s"),
    },
});
```

</details>

###  📋 Run
* Stelle is written in `typescript` and Bun runs it directly: there is no build step and no `dist/` folder.

```bash
bun run start # Starts the bot
bun run dev   # Starts the bot with --debug --dev
```

- `--debug` enables verbose logs. To add it to a plain start, run `bun src/index.ts --debug`.
- `--dev` is dev mode: the queues are stored under a separate `internal` namespace, and errors are logged instead of being sent to the error webhook.

> [!TIP]
> To keep it running with [PM2](https://pm2.keymetrics.io), use the bundled `ecosystem.config.json` (it runs `src/index.ts` with the `bun` interpreter): `pm2 start ecosystem.config.json`.

### 🔎 Looking for a lavalink node?
> Stelle needs a [`Lavalink node`](https://lavalink.dev) to play music.<br/>
> See [self-hosting a node](https://github.com/Ganyu-Studios/stelle-music/wiki/Lavalink-Node) for more.
