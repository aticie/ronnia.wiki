## 2021-03-22
### Added
- Beatmap status (Ranked, Approved ...) to request text.
- Dockerfile support
- Added osu! and twitch user ids to the database along with usernames. (To combat username changes)
- Checks for if the username changed. (Daily)
- Basic tests for the database.

## 2021-03-04

### Added
- Basic settings [commands](https://github.com/aticie/ronnia/wiki/Commands):
  - `!echo` or `!feedback`
  - `!disable` and `!enable`
  - `!help`
- Beatmap request cooldown. The default cooldown is 30 seconds.

### Fixed
- Stop the bot taking requests from the streamer. (To prevent self-np bots making requests)
