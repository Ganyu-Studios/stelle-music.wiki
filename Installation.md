* Trying to run Stelle? Here are a few brief steps.
* Also make sure you have the minimum requirements.

###  📋 Clone the repo
```bash
git clone https://github.com/Ganyu-Studios/stelle-music.git

# Or if you want to get the latest (and experimental) features (not recommended), use:

git clone https://github.com/Ganyu-Studios/stelle-music.git --branch dev
```

###  📋 Install Dependencies
```bash
cd stelle-music
pnpm i
```

###  📋 Environment Variables
* Stelle needs some environment variables to work.

1. Copy the `.env.example` file. (located in the root of the project)
2. Rename the file to: `.env`.
3. Fill the required variables. ([available variables](https://github.com/Ganyu-Studios/stelle-music/wiki/Environments#-available-variables))

###  📋 Database
* Stelle uses Prisma ORM to manage the database.
* And also uses Redis as alternative cache.

When prisma is installed the first time (or update prisma) prisma needs to generate the types to work.

1. Run `pnpm db:generate` to generate the types

This also applies when you make changes in the [schema](https://github.com/Ganyu-Studios/stelle-music/blob/main/prisma/schema.prisma), you need to generate the new types.

> [!NOTE]
> You can execute also `pnpm db:push` to synchronize the database.<br/>
> This needs to be executed when you make changes in the [schema](https://github.com/Ganyu-Studios/stelle-music/blob/main/prisma/schema.prisma) (It's not mandatory, but I recommend it.)

> [!IMPORTANT]
> You need to follow the `DATABASE_URL` example url format.<br/>
> You can learn more about the prisma url format [here](https://www.prisma.io/docs/orm/overview/databases/mongodb#connection-details)

###  📋 Configuration
* Stelle has a configuration to save a specific data, now you can create multiple files to store them!

> [!NOTE]
> For now, **Stelle** only has **two** config types: `local` & `default` to load.

|        Name        |                Usage               |
| :----------------: | :--------------------------------: |
|   `local.config`   | Used as local config for the bot.  |
|  `default.config`  | Used as default config of the bot. |

Stelle expects at least one of the two files, first start searching for `local.config`, If it isn't found, then `default.config` is used.<br/>
So you need to create a local.config if you want to add your own data.<br/>

1. First, go to: `/src/config/`
2. Create a `local.config` or you can use the `default.config` by default. (ending with **.ts**)
3. Fill the required properties.

**Example**:

<details><summary>Click to show.</summary>
<br/>

```ts
//
// Imagine this is the local.config.ts file.
//

import { createConfig } from "#stelle/utils/data/configuration.js"; // Stelle now has a helper function to make the config creation easier.

//
// Exporting the config as default is important to ensure that the bot can obtain the properties.
//
// NOTE: These properties are example values, if you copy and pase it exactly, maybe you will get some erros.
//       so, please be careful, and fill the required spaces.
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
        {
            id: "SN #2",
            host: "localhost",
            port: 2334,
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
        guildsId: "the-id-was-here", // <-- Guild logs channel,
        errorsId: "the-id-wasn't-here", // <-- Errors logs channel.
    },
    permissions: {
        stagePermissions: [PermissionFlagsBits.MuteMembers],
        voicePermissions: [PermissionFlagsBits.ViewChannel, PermissionFlagsBits.Connect, PermissionFlagsBits.Speak],
    },
    sessions: {
        enabled: true,
        resumeTime: 60,
        resumePlayers: true,
    },
    cache: {
        size: 5,
        expire: ms("5mins"),
    },
    deleter: {
        onTrackEnd: false,
        onTrackSkip: false,
        onPlayerStop: false,
    },
    twentyfourseven: {
        autoPause: true,
        is247: false,
    },
    playlists: {
        userLimit: 25,
        trackLimit: 100,
    },
});
```

</details>

###  📋 Traspile and Run
* Stelle is made in `typescript` but she can runs in `javascript`.

Run the bot in `javascript`

```bash
pnpm clean # Will re-create the dist folder
pnpm start # Will start the bot
```

Run the bot in `typescript`

```bash
# Run it!
pnpm dev
``` 
This works thanks to the power of [tsx](npmjs.com/package/tsx)!

### 🔎 Looking for a lavalink node?
> Stelle needs a [`Lavalink node`](https://lavalink.dev) to play music.<br/>
> See [self-hosting a node](https://github.com/Ganyu-Studios/stelle-music/wiki/Lavalink-Node) for more.