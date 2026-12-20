![speedrun banner, don´t judge me](https://i.imgur.com/wjLrEBU.png)

> Stelle is an open-source alternative to music bots, using [`seyfert`](https://seyfert.dev) as the heart.<br/>
> So, in this wiki, we will *try* to teach you **how** to run the bot.

TL;DR: Don't try to skip anything, it won't work buddy.

Stelle uses [`lavalink`](https://lavalink.dev) to play audio and [`hoshimi`](https://www.npmjs.com/package/hoshimi) as the client to interact with lavalink.

## ⚙️ Prerequisites

- [Bun v1.4.4+](https://bun.sh/docs/installation) (runtime and package manager)
- [MongoDB Database](https://www.mongodb.com/) (you can create a _free*_ cluster)
- [Redis](https://upstash.com) (you can create a _free*_ server)
- A [Lavalink node](https://github.com/Ganyu-Studios/stelle-music/wiki/Lavalink-Node) (self-hosted or public)
- [Visual Studio Code](https://code.visualstudio.com) (optional, but recommended)

> [!IMPORTANT]
> If you are trying to run the bot, **PLEASE** make sure you follow the `Installation` section.

> [!NOTE]
> This wiki covers **v4.0**, the stable release on `main`. Coming from v3.8? Follow the [upgrade guide](https://github.com/Ganyu-Studios/stelle-music/wiki/Upgrading).

## 📜 Table of Contents

**Getting started**
* 📦 [Installation](https://github.com/Ganyu-Studios/stelle-music/wiki/Installation)
* 🐳 [Docker](https://github.com/Ganyu-Studios/stelle-music/wiki/Docker)
* 📦 [Upgrading from v3.8](https://github.com/Ganyu-Studios/stelle-music/wiki/Upgrading)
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
| [`TypeScript`](https://www.typescriptlang.org) + [`Bun`](https://bun.sh) | The language, and the runtime that runs it directly (no build step). Bun also provides the Redis client and the test runner. |
| [`veslint`](https://www.npmjs.com/package/@marcrock22/veslint) + [`oxfmt`](https://www.npmjs.com/package/oxfmt) | Linter and formatter. |
