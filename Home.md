![speedrun banner, don´t judge me](https://i.imgur.com/wjLrEBU.png)

> Stelle is an open-source alternative to music bots, using [`seyfert`](https://seyfert.dev) as the heart.<br/>
> So, in this wiki, we will *try* to teach you **how** to run the bot.

TL;DR: Don't try to skip anything, it won't work buddy.

Stelle uses [`lavalink`](https://lavalink.dev) to play audio and [`hoshimi`](https://www.npmjs.com/package/hoshimi) as the client to interact with lavalink.

## ⚙️ Prerequisites

- [PNPM v10.7.0+](https://pnpm.io/installation) (the repo pins `pnpm@11`)
- [NodeJS v22.11.0+](https://nodejs.org/en/download/prebuilt-installer)
- [MongoDB Database](https://www.mongodb.com/) (you can create a _free*_ cluster)
- [Redis](https://upstash.com) (you can create a _free*_ server)
- A [Lavalink node](https://github.com/Ganyu-Studios/stelle-music/wiki/Lavalink-Node) (self-hosted or public)
- [Visual Studio Code](https://code.visualstudio.com) (optional, but recommended)

> [!IMPORTANT]
> If you are trying to run the bot, **PLEASE** make sure you follow the `Installation` section.

> [!NOTE]
> The `dev` branch is where the latest (and sometimes experimental) features live. This wiki tracks it.

## 📜 Table of Contents

**Getting started**
* 📦 [Installation](https://github.com/Ganyu-Studios/stelle-music/wiki/Installation)
* 🐳 [Docker](https://github.com/Ganyu-Studios/stelle-music/wiki/Docker)
* 📦 [Environment Variables](https://github.com/Ganyu-Studios/stelle-music/wiki/Environments)
* 📦 [Configuration](https://github.com/Ganyu-Studios/stelle-music/wiki/Configuration)
* 📦 [Lavalink node](https://github.com/Ganyu-Studios/stelle-music/wiki/Lavalink-Node)

**Using Stelle**
* 📦 [Features](https://github.com/Ganyu-Studios/stelle-music/wiki/Features)
* 📦 [Commands](https://github.com/Ganyu-Studios/stelle-music/wiki/Commands)

**Advanced**
* 📦 [Development](https://github.com/Ganyu-Studios/stelle-music/wiki/Development)
* 📦 [Workers](https://github.com/Ganyu-Studios/stelle-music/wiki/Workers)

**Reference**
* 📦 [Frequently Asked Questions](https://github.com/Ganyu-Studios/stelle-music/wiki/FAQ)
* 📦 [Changelogs](https://github.com/Ganyu-Studios/stelle-music/wiki/Changelogs)

## 🧩 The stack

| Piece | What it does |
| :---: | :--- |
| [`seyfert`](https://seyfert.dev) | The framework Stelle is built on (handlers, commands, cache). |
| [`hoshimi`](https://www.npmjs.com/package/hoshimi) | The Lavalink client that talks to the audio node(s). |
| [`Prisma`](https://www.prisma.io) + `MongoDB` | ORM and database (playlists, prefixes, locales, player settings). |
| `Redis` | Queue store and secondary cache. |
| [`TypeScript`](https://www.typescriptlang.org) + [`tsx`](https://www.npmjs.com/package/tsx) | Language and the runtime used for `pnpm dev`. |
| [`Biome`](https://biomejs.dev) | Linter and formatter. |
