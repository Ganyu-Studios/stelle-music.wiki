* Something is missing? Please let me know.

## 📜 Common Questions:
### 🔎 Q: Will there be a JS version?
* A: **No.** I'm not even considering it.

### 🔎 Q: Why not discord.js?
* A: I stopped using it a long time ago and I don't plan to go back to it, as seyfert offers me more conveniences.

### 🔎 Q: Can you help me?
* A: Of course, just avoid being so heavy-handed when asking questions.

### 🔎 Q: Bun? Deno?
* A: I think you can use it, but don't expect zero errors, I will help you, but as far I can.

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
* A1: If you already changed the IDs in the config, please rebuild the code.
* A2. Please check [`this`](https://github.com/Ganyu-Studios/stelle-music/wiki/Installation#-configuration)

### 🔎 `Prisma Error: P1013`
![Q](https://i.imgur.com/LzVyd0y.png)
* A: Make sure you **followed** the example database url format. (or you can see it [here](https://www.prisma.io/docs/orm/overview/databases/mongodb#connection-details))

### 🔎 `MongoDB Server selection timeout: No available servers.`
![Q](https://i.imgur.com/X0QsqbJ.png)
* A: You need to **WHITELIST** your IP in order to access your mongodb cluster.

### 🔎 `TypeError [ERR_UNKNOWN_FILE_EXTENSION]: Unknown file extension ".ts"`
![Q](https://i.imgur.com/Ri5iyNZ.png)
> Or if you can fix it... go ahead, but in my case, I couldn't fix it. <br/>
* A: There is no current fix (as far I know) for this, so you need to [build](https://github.com/Ganyu-Studios/stelle-music/wiki/Installation#-traspile-and-run) the code into javascript files.