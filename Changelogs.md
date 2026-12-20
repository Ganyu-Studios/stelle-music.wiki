## [v4.0](https://github.com/Ganyu-Studios/stelle-music/releases/tag/v4.0) - 2026-12-20
> [!IMPORTANT]
> Coming from v3.8? Read the [upgrade guide](https://github.com/Ganyu-Studios/stelle-music/wiki/Upgrading) first: the runtime, the config and the database schema changed.

### ✨ Highlights
* 🎧 **Music quiz**: guess the title and artist, with a live leaderboard (`/quiz`).
* 📂 **Playlists**: create, manage and load your own, public or private (`/playlist`).
* 📺 **Request channel**: a dedicated channel with a now-playing panel and controls (`/setrequest`).
* 🕒 **24/7 mode**: stay in voice with or without music, with auto-pause and auto-reconnect (`/247`).
* 📜 **Live lyrics** for the current track (`/lyrics`), and new `/join`, `/pause` and `/resume` commands.
* 🖼️ **Now-playing banner**: a custom image rendered for each track.
* ♻️ **Sturdier sessions**: the queue isn't duplicated on a node reconnect, and 24/7 players come back after a bot restart.
* 🗄️ **Configurable cache**: in-memory, Redis or your own adapter.
* 🐳 **Docker**: the bot, MongoDB and Redis with one command.

### ⚠️ Breaking changes
* Stelle runs on **Bun 1.4.4+**. Node.js, pnpm and the build step are gone.
* `hoshimi` replaces `lavalink-client`, so some config fields were renamed.
* Per-guild settings moved to a new database layout. Settings saved by v3.8 need a [one-time conversion](https://github.com/Ganyu-Studios/stelle-music/wiki/Upgrading#-4-database).

## What's Changed
* biome ahh by @MARCROCK22 in https://github.com/Ganyu-Studios/stelle-music/pull/47
* some new feats by @EvilG-MC in https://github.com/Ganyu-Studios/stelle-music/pull/49
* fumos bonitos by @ElFietulais in https://github.com/Ganyu-Studios/stelle-music/pull/53
* fix: adjust album image rendering for consistent dimensions by @ElFietulais in https://github.com/Ganyu-Studios/stelle-music/pull/54
* feat(hoshimi): use hoshimi instead. by @EvilG-MC in https://github.com/Ganyu-Studios/stelle-music/pull/56
* ⚡ feat (release 🤖): Stelle v4.0 🎉 by @EvilG-MC in https://github.com/Ganyu-Studios/stelle-music/pull/57
* merge test/sessions by @EvilG-MC in https://github.com/Ganyu-Studios/stelle-music/pull/58
* fix(MoveCommand): added player.setVoice to sync with the voiceState and connect correctly to voice channel by @Kenver123 in https://github.com/Ganyu-Studios/stelle-music/pull/59
* fix: update dependencies and improve middleware stop handling by @MARCROCK22 in https://github.com/Ganyu-Studios/stelle-music/pull/60
* feat(requestchannel): a new feature has arrived! by @EvilG-MC in https://github.com/Ganyu-Studios/stelle-music/pull/61
* feat(quiz): music guessing game 🎧 by @EvilG-MC in https://github.com/Ganyu-Studios/stelle-music/pull/62
* feat(247): work without an active player and autoreconnect on kick by @EvilG-MC in https://github.com/Ganyu-Studios/stelle-music/pull/63
* refactor: XxxOps grouping + drop non-essential ternaries by @EvilG-MC in https://github.com/Ganyu-Studios/stelle-music/pull/65
* refactor(locales): group flat sibling keys into nested objects by @EvilG-MC in https://github.com/Ganyu-Studios/stelle-music/pull/66
* refactor: replace relative imports with path aliases by @UnknownDxv in https://github.com/Ganyu-Studios/stelle-music/pull/67
* refactor(commands): DRY paginator embeds with a page() helper by @EvilG-MC in https://github.com/Ganyu-Studios/stelle-music/pull/68
* fix(seek): reject unparseable input instead of seeking to 0 by @knownasrazi in https://github.com/Ganyu-Studios/stelle-music/pull/69
* fix(handler): properly track lavalink event listeners by @UnknownDxv in https://github.com/Ganyu-Studios/stelle-music/pull/70
* fix(utils): gracefully close redis on cleanup by @UnknownDxv in https://github.com/Ganyu-Studios/stelle-music/pull/71
* chore: migrate from Node.js and pnpm to Bun by @MARCROCK22 in https://github.com/Ganyu-Studios/stelle-music/pull/72
* chore(tooling): replace Biome with oxlint/oxfmt and add eslintcf by @EvilG-MC in https://github.com/Ganyu-Studios/stelle-music/pull/73
* chore(eslint): align stylistic rules with oxfmt and modernize config by @EvilG-MC in https://github.com/Ganyu-Studios/stelle-music/pull/74
* chore(lint): replace oxlint and ESLint with veslint by @EvilG-MC in https://github.com/Ganyu-Studios/stelle-music/pull/75

## New Contributors
* @ElFietulais made their first contribution in https://github.com/Ganyu-Studios/stelle-music/pull/53
* @Kenver123 made their first contribution in https://github.com/Ganyu-Studios/stelle-music/pull/59
* @UnknownDxv made their first contribution in https://github.com/Ganyu-Studios/stelle-music/pull/67
* @knownasrazi made their first contribution in https://github.com/Ganyu-Studios/stelle-music/pull/69

**Full Changelog**: https://github.com/Ganyu-Studios/stelle-music/compare/v3.8...v4.0

## [v3.8](https://github.com/Ganyu-Studios/stelle-music/releases/tag/v3.8) - 2025-07-10
## What's Changed
* Config loader by @EvilG-MC in https://github.com/Ganyu-Studios/stelle-music/pull/44
* Relase by @EvilG-MC in https://github.com/Ganyu-Studios/stelle-music/pull/45


**Full Changelog**: https://github.com/Ganyu-Studios/stelle-music/compare/v3.5...v3.8

## [v3.5](https://github.com/Ganyu-Studios/stelle-music/releases/tag/v3.5) - 2025-05-31
## What's Changed
* refactor: streamline lyrics handling and cleanup unused code by @pryzmian in https://github.com/Ganyu-Studios/stelle-music/pull/39
* The refactor is here! by @EvilG-MC in https://github.com/Ganyu-Studios/stelle-music/pull/40
* nothing by @EvilG-MC in https://github.com/Ganyu-Studios/stelle-music/pull/41
* ⚡ feat (release 🤖): Stelle v3.5 🎉 by @EvilG-MC in https://github.com/Ganyu-Studios/stelle-music/pull/42
* Update package.json by @EvilG-MC in https://github.com/Ganyu-Studios/stelle-music/pull/43


**Full Changelog**: https://github.com/Ganyu-Studios/stelle-music/compare/v3.4.1...v3.5

## [v3.4.1](https://github.com/Ganyu-Studios/stelle-music/releases/tag/v3.4.1) - 2025-01-06
### What's changed
* Le pire c'est toi et moi by [@MARCROCK22](https://github.com/MARCROCK22) in [#36](https://github.com/Ganyu-Studios/stelle-music/pull/36)
* ⚡ Feat (release 🤖): Stelle v3.4.1 🎉 by [@EvilG-MC](https://github.com/EvilG-MC) in [#37](https://github.com/Ganyu-Studios/stelle-music/pull/37)

**Full Changelog**: https://github.com/Ganyu-Studios/stelle-music/compare/v3.3.0...v3.4.1

## [v3.3.0](https://github.com/Ganyu-Studios/stelle-music/releases/tag/v3.3.0) - 2024-12-26
### What's changed
* ⚡ Feat (release 🤖): Stelle v3.3.0 🎉 by [@EvilG-MC](https://github.com/EvilG-MC) in [#34](https://github.com/Ganyu-Studios/stelle-music/pull/34)

**Full Changelog**: https://github.com/Ganyu-Studios/stelle-music/compare/v3.2.5...v3.3.0

## [v3.2.5](https://github.com/Ganyu-Studios/stelle-music/releases/tag/v3.2.5) - 2024-12-24
### What's changed
* Fix: Filter developer commands and voice status method by [@pryzmian](https://github.com/pryzmian) in [#32](https://github.com/Ganyu-Studios/stelle-music/pull/32)

**Full Changelog**: https://github.com/Ganyu-Studios/stelle-music/compare/v3.2.1...v3.2.5

## [v3.2.1](https://github.com/Ganyu-Studios/stelle-music/releases/tag/v3.2.1) - 2024-12-12
### What's changed
* Added voice status function.
* Changes in markdown files.
* Small changes.

**Full Changelog**: https://github.com/Ganyu-Studios/stelle-music/compare/v3.1.1...v3.2.1

## [v3.1.1](https://github.com/Ganyu-Studios/stelle-music/releases/tag/v3.1.1) - 2024-12-10
### What's changed
* Updated dependencies.
* Added the function to resume players when a node is down.
* Updated markdown files.
    * Also updated the application.yml example.
    * Also added the `FAQ` section.
* Some code changes.

**Full Changelog**: https://github.com/Ganyu-Studios/stelle-music/compare/v3.0.1...v3.1.1

## [v3.0.1](https://github.com/Ganyu-Studios/stelle-music/releases/tag/v3.0.1) - 2024-12-02
### What's changed
* ⚡ Feat (release 🤖): Stelle v3.0.1 🎉 by [@EvilG-MC](https://github.com/EvilG-MC) in [#25](https://github.com/Ganyu-Studios/stelle-music/pull/25)

**Full Changelog**: https://github.com/Ganyu-Studios/stelle-music/compare/v3.0...v3.0.1

## [v3.0](https://github.com/Ganyu-Studios/stelle-music/releases/tag/v3.0) - 2024-12-02
### What's changed
* Updated markdown files by [@EvilG-MC](https://github.com/EvilG-MC) in [#22](https://github.com/Ganyu-Studios/stelle-music/pull/22)
* Feat: Node sessions by [@EvilG-MC](https://github.com/EvilG-MC) in [#23](https://github.com/Ganyu-Studios/stelle-music/pull/23)
* ⚡ Feat (release 🤖): Stelle v3.0 🎉 by [@EvilG-MC](https://github.com/EvilG-MC) in [#24](https://github.com/Ganyu-Studios/stelle-music/pull/24)

**Full Changelog**: https://github.com/Ganyu-Studios/stelle-music/compare/v2.9.5...v3.0

## [v2.9.5](https://github.com/Ganyu-Studios/stelle-music/releases/tag/v2.9.5) - 2024-11-11
### What's changed
* ⚡ Feat (release 🤖): Stelle v2.9.5 🎉 by [@EvilG-MC](https://github.com/EvilG-MC) in [#19](https://github.com/Ganyu-Studios/stelle-music/pull/19)
* I forgot to change the version :skull: by [@EvilG-MC](https://github.com/EvilG-MC) in [#21](https://github.com/Ganyu-Studios/stelle-music/pull/21)

**Full Changelog**: https://github.com/Ganyu-Studios/stelle-music/compare/v2.9...v2.9.5

## [v2.9](https://github.com/Ganyu-Studios/stelle-music/releases/tag/v2.9) - 2024-08-29
### What's changed
* Test by [@EvilG-MC](https://github.com/EvilG-MC) in [#12](https://github.com/Ganyu-Studios/stelle-music/pull/12)
* TimeFormat by [@SagiriIkeda](https://github.com/SagiriIkeda) in [#13](https://github.com/Ganyu-Studios/stelle-music/pull/13)

### New contributors
* [@SagiriIkeda](https://github.com/SagiriIkeda) made their first contribution in [#13](https://github.com/Ganyu-Studios/stelle-music/pull/13)

**Full Changelog**: https://github.com/Ganyu-Studios/stelle-music/compare/v2.8...v2.9

## [v2.8](https://github.com/Ganyu-Studios/stelle-music/releases/tag/v2.8) - 2024-08-14
### What's changed
* Update: Updated dependencies
* Fix: Attempting to address more issues.

_"Fixed"_ [#10](https://github.com/Ganyu-Studios/stelle-music/issues/10)

**Full Changelog**: https://github.com/Ganyu-Studios/stelle-music/compare/v2.7...v2.8

## [v2.7](https://github.com/Ganyu-Studios/stelle-music/releases/tag/v2.7) - 2024-07-28
### What's changed
* Fix: Some internal issues.
* Feat: Now autoplay works with one track.
* Updates: General updates

**Full Changelog**: https://github.com/Ganyu-Studios/stelle-music/compare/v2.6...v2.7