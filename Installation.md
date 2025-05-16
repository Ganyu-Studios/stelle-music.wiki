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

1. Run `pnpm generate` to generate the types

This also applies when you make changes in the [schema](https://github.com/Ganyu-Studios/stelle-music/blob/main/prisma/schema.prisma), you need to generate the new types.

> [!NOTE]
> You can execute also `pnpm prisma db push` to synchronize the database.<br/>
> This needs to be executed when you make changes in the [schema](https://github.com/Ganyu-Studios/stelle-music/blob/main/prisma/schema.prisma) (It's not mandatory, but I recommend it.)

> [!IMPORTANT]
> You need to follow the `DATABASE_URL` example url format.<br/>
> You can learn more about the prisma url format [here](https://www.prisma.io/docs/orm/overview/databases/mongodb#connection-details)

###  📋 Configuration
* Stelle has a configuration to save a specific data.

> 1. Go to [the configuration](https://github.com/Ganyu-Studios/stelle-music/blob/main/src/structures/utils/data/Configuration.ts#L18-L23)
> 2. Replace the IDs with your IDs.

> Example:
```js
guildIds: [
    "123", // Example guild id
    "456", // Another example guild id
    ...
];
```

---

* Don't forget to change the channel ids.
> 1. Go to [the configuration](https://github.com/Ganyu-Studios/stelle-music/blob/main/src/structures/utils/data/Configuration.ts#L39-L42)
> 2. Replace the IDs with your IDs.

```js
channels: {
    guildsId: "1234", // Example channel id
    errorsId: "45678", // Another example channel id
}
```

---

* Don't forget to change the user ids.
> 1. Go to [the configuration](https://github.com/Ganyu-Studios/stelle-music/blob/main/src/structures/utils/data/Configuration.ts#L18-L23)
> 2. Replace the IDs with your IDs.

```js
developerIds: [
    "1234", // Example user id
    "5678", // Another example user id
    ...
];
```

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

### 🔎 Looking for a lavalink node?
> Stelle needs a [`Lavalink node`](https://lavalink.dev) to play music.<br/>
> See [self-hosting a node](https://github.com/Ganyu-Studios/stelle-music/wiki/Lavalink-Node) for more.