* Workers... something that what I think of as: pain in the ass.<br/>

> [!NOTE]
> Stelle is able to run *with some modifications (**and limitations**)* using `WorkerClient`.<br/>
> But **I do not promise** it has **full functionality** given the way **I** made it.

By default, Stelle uses the [Gateway Client](https://www.seyfert.dev/guide/getting-started/declare-module#clients) type to create the bot client.<br/>
This client type does the sharding automatically depending on the servers, but I guess that won't be enough for some people.

> [!IMPORTANT]
> If you are trying to change the client type, **PLEASE** make sure you follow the [`Guide`](https://www.seyfert.dev/guide/recipes/sharding#managing-shards) section.

### 📜 Usage
1. Go to the [`Stelle.ts`](https://github.com/Ganyu-Studios/stelle-music/blob/dev/src/structures/classes/client/Stelle.ts) class and change `Client` to `WorkerClient`.
2. Go to `/src/` and create a file named (for example) `manager.ts`.
<details><summary>Click to show.</summary>
<br/>

```ts
//
// IMPORTANT:
// THIS IS A EXAMPLE MANAGER, YOU NEED TO ADAPT IT TO WHATEVER YOUR NEEDS ARE!!!
// YOU CAN COPY AND PASTE IT, BUT THERE IS NO GUARANTEE THAT IT WILL WORK PROPERLY
//

import { WorkerManager } from "seyfert";

/**
 * The worker manager to be used.
 * @type {WorkerManager}
 */
const manager: WorkerManager = new WorkerManager({
    mode: "threads",
    path: "./dist/index.js"
});

// something fun now.
(async (): Promise<void> => await manager.start())();
```

</details>

3. The method `presence` will throw a type error because it no longer exists in the options.
<details><summary>Click to show.</summary>
<br/>

> Just remove the method and you should be fine.<br/>
![image](https://github.com/user-attachments/assets/af386208-aeab-4dd3-aa03-5857e94107e7)
> You can move it into the `WorkerManager` options.
</details>


4. Some `gateway` properties that were used previously must be replaced.
<details><summary>Click to show.</summary>
<br/>

> Replace mentions of `client.gateway` with this:<br/>

![image](https://github.com/user-attachments/assets/0c8e60d1-ec02-4e00-924a-c6912415fafd)<br/>
> Replace `shardId` with... whatever is your shard.

</details>

5. Locate the file [`presence.ts`](https://github.com/Ganyu-Studios/stelle-music/blob/dev/src/structures/utils/functions/internal/presence.ts) and delete it.
<details><summary>Click to show.</summary>
<br/>

> At the moment, I didn't find a way to make it work (that's your work, friend).<br/>
> The desire to execute workers has limitations.<br/>
![image](https://github.com/user-attachments/assets/b98c56ad-0ddf-4afa-970d-25bd61b4e96d)<br/>
> So... `¯\_(ツ)_/¯`

</details>

6. Environment variables
<details><summary>Click to show.</summary>
<br/>


> ## **Only follow this if you are getting one of this errors:**<br/>
![image](https://github.com/user-attachments/assets/18c4b9c4-af24-4d2c-a26a-f75a80189424)<br/>
![image](https://github.com/user-attachments/assets/76961bb0-624b-4f1c-9511-859843351f40)


> Cut this line:<br/>
![image](https://github.com/user-attachments/assets/3686c9fc-5d8a-4608-9dab-f9e7883f2d55)<br/>
> And paste it into the `seyfert.config.mjs` at the top of the file, like this:<br/>
![image](https://github.com/user-attachments/assets/6ddc98d4-44fb-41f8-be50-a60087100a19)

</details>

7. The start script (optional)
<details><summary>Click to show.</summary>
<br/>

> Add the "worker" script to your scripts object.
```json
{
    "scripts": {
        "worker": "node ./dist/index.js" 
    }
}
```

</details>

### 📜 The end?

And I think that should be all there is to it.
