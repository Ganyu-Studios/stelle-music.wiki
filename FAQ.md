* Something is missing? Please let me know.

---

### 🔎 Q: I'm getting: `Error: 401: Unauthorized 0`
![Q](https://i.imgur.com/QnpxyTb.png)
* a
A: Make sure you filled the `.env` file with a valid discord token.

---

### 🔎 Q: I'm getting: `Error: Missing Access 50001`
![Q](https://i.imgur.com/pxEf72k.png)
* A1: If you already changed the IDs in the config, please rebuild the code.
* A2. Please check [`this`](https://github.com/Ganyu-Studios/stelle-music/wiki/Installation#-configuration)
---

### 🔎 Q: I'm getting the prisma error: `Error: P1013`
![Q](https://i.imgur.com/LzVyd0y.png)
* A: Make sure you **followed** the example database url format. (or you can see it [here](https://www.prisma.io/docs/orm/overview/databases/mongodb#connection-details))

---

### 🔎 Q: I'm getting the MongoDB error: `Server selection timeout: No available servers.`
![Q](https://i.imgur.com/X0QsqbJ.png)
* A: You need to **WHITELIST** your IP in order to access your mongodb cluster.
