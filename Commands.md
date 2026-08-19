* Every command Stelle ships with.
* What each system *does* is covered in [Features](https://github.com/Ganyu-Studios/stelle-music/wiki/Features).

> [!NOTE]
> Every command works as both a **slash** command (`/play`) and a **prefix** command (`st! play`). Descriptions below are the default English strings — the actual text is localized.

## 🎵 Music

| Command | Aliases | Description | Options |
| :--- | :--- | :--- | :--- |
| `play` | `p` | Play music with Stelle. | `query` — track name or URL (autocompleted). |
| `join` | `connect` | Join a voice channel. | `voice` — channel to join (defaults to yours). |
| `247` | `twentyfourseven`, `alwaysonline`, `alwayson` | Toggle 24/7 mode. | `autopause` — pause when the channel empties. |
| `autoplay` | `auto`, `ap` | Toggle autoplay. | — |
| `nowplaying` | `np` | Show the current track. | — |
| `queue` | — | See the queue. | — |
| `lyrics` | `lyric`, `ly` | Show lyrics for the current track. | — |
| `loop` | `l` | Toggle loop mode. | `mode` — Off / Track / Queue. |
| `pause` | `suspend`, `hold` | Pause the player. | — |
| `resume` | `unpause` | Resume the player. | — |
| `skip` | `sk` | Skip the current track. | `to` — skip to a track number. |
| `seek` | `se` | Seek within the current track. | `time` — e.g. `2min`. |
| `move` | `mov`, `m` | Move the player. | `voice` (required), `text` (optional). |
| `shuffle` | `shu`, `sh`, `shuf` | Shuffle the queue. | — |
| `stop` | `destroy`, `leave` | Stop the player and leave. | — |
| `volume` | `v`, `vol` | Modify the volume. | `volume` — 1–100. |

### 📂 `playlist`

| Subcommand | Description | Options |
| :--- | :--- | :--- |
| `playlist create` | Create a new playlist. | `name` (required), `public` (optional). |
| `playlist load` | Load a playlist into the queue. | `id` (autocompleted). |
| `playlist manage` | Open the interactive manage panel. | `id` (autocompleted). |
| `playlist info` | Show information about a playlist. | `id` (autocompleted). |
| `playlist list` | Display available playlists. | `user` — show a user's public playlists. |
| `playlist rename` | Rename a playlist. | `id` (autocompleted), `name`. |
| `playlist delete` | Delete a playlist. | `id` (autocompleted). |

### 🎧 `quiz`

| Subcommand | Description | Options |
| :--- | :--- | :--- |
| `quiz start` | Start a music quiz. | `rounds` — 1–50 (optional). |
| `quiz stop` | Stop the running quiz. | — |
| `quiz leaderboard` | Show the current standings. | — |

## 🛠️ Guild

Require the **Manage Server** permission and only work inside a server.

| Command | Aliases | Description | Options |
| :--- | :--- | :--- | :--- |
| `setlocale` | `locale`, `lang`, `language` | Set Stelle's locale. | `locale` (autocompleted). |
| `setprefix` | — | Set Stelle's prefix. | `prefix`. |

### ⚙️ `default`

| Subcommand | Description | Options |
| :--- | :--- | :--- |
| `default engine` | Change the default search engine. | `engine` — Spotify / YouTube / YouTube Music / SoundCloud. |
| `default volume` | Change the default volume. | `volume` — 0–100. |

### 📺 `setrequest`

| Subcommand | Description | Options |
| :--- | :--- | :--- |
| `setrequest setup` | Set up (or create) the song request channel. | `channel` — text channel (optional; created if omitted). |
| `setrequest disable` | Disable the song request channel. | — |

## 👤 User

| Command | Description | Options |
| :--- | :--- | :--- |
| `ping` | Get Stelle's ping. | — |
| `help` | The most useful command in the world! | `command` — get help for a specific command (autocompleted). |
| `info bot` | Get info about the bot. | — |
| `info nodes` | Get the status of all Stelle nodes. | — |

> [!TIP]
> `ping` also works as a **User Install** command and in DMs / private channels. The rest are server-only.

## 🧑‍💻 Developer

Only usable by ids listed in `developerIds`, and pushed only to `guildIds`.

| Command | Aliases | Description | Options |
| :--- | :--- | :--- | :--- |
| `eval` | `code` | Eval code with Stelle. | `code` (required), `depth` (optional). |
| `reload` | — | Reload Stelle (commands, events, langs, nodes, config). | — |
| `emit` | — | Emit an event. | `event` — `guildCreate` / `guildDelete`. |
