* Something is missing? Please let me know.

## 📜 Common Questions:
### 🔎 Q: Will there be a JS version?
* A: **No.** I'm not even considering it.

### 🔎 Q: Why not discord.js?
* A: I stopped using it a long time ago and I don't plan to go back to it, as seyfert offers me more conveniences.

### 🔎 Q: Can you help me?
* A: Of course, just avoid being so heavy-handed when asking questions.

### 🔎 Q: Node.js? Deno?
* A: Stelle runs on [Bun](https://bun.sh) only since v4.0: it uses Bun's own Redis client and runs the TypeScript sources directly.

### 🔎 Q: Why?
* A: I like making bots... I don't do it as often anymore, but I still enjoy making them.

### 🔎 Q: How can I support you?
* A: The `README.md` file includes a short [section](https://github.com/Ganyu-Studios/stelle-music#%EF%B8%8F-show-your-support) on how you can support me


---

## 📜 Common Errors:

### 🔎 `Error: 401: Unauthorized 0`
![Q](https://i.imgur.com/QnpxyTb.png)
* A: Make sure you filled the `.env` file with a valid discord token.

### 🔎 `Error: Missing Access 50001`
![Q](https://i.imgur.com/pxEf72k.png)
* A1: If you already changed the IDs in the config, restart the bot so it loads them (there's no build step; on [Docker](https://github.com/Ganyu-Studios/stelle-music/wiki/Docker), rebuild the image with `docker compose up -d --build`).
* A2. Please check [`this`](https://github.com/Ganyu-Studios/stelle-music/wiki/Installation#-configuration)

### 🔎 `Prisma Error: P1013`
![Q](https://i.imgur.com/LzVyd0y.png)
* A: Make sure you **followed** the example database url format. (or you can see it [here](https://www.prisma.io/docs/orm/overview/databases/mongodb#connection-details))

### 🔎 `MongoDB Server selection timeout: No available servers.`
![Q](https://i.imgur.com/X0QsqbJ.png)
* A: You need to **WHITELIST** your IP in order to access your mongodb cluster.

### 🔎 `TypeError [ERR_UNKNOWN_FILE_EXTENSION]: Unknown file extension ".ts"`
![Q](https://i.imgur.com/Ri5iyNZ.png)
* A: You're running the `.ts` source with plain `node`. Stelle runs on [Bun](https://bun.sh), which runs TypeScript directly: start it with `bun run start` (or `bun run dev`), see [Installation → Run](https://github.com/Ganyu-Studios/stelle-music/wiki/Installation#-run).