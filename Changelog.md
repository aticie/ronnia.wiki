## 2021-03-22
- Added Dockerfile
- Added osu! and twitch user ids to database along with usernames. (To combat username changes)
- Added checks for if the username changed. (On a daily basis)
- Added basic tests for database.

## 2021-03-04

### Added
- Basic settings [commands](https://github.com/aticie/ronnia/wiki/Commands):
  - `!echo` or `!feedback`
  - `!disable` and `!enable`
  - `!help`
- Beatmap request cooldown. The default cooldown is 30 seconds.

### Fixed
- Stop the bot taking requests from the streamer. (To prevent self-np bots making requests)
