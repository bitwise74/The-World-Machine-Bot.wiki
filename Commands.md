> [!WARNING]
> This page will not show you how to use all the command listed, for that please use the `/help` command in the bot instead

> [!CAUTION]
> This page is still work in progress. Some stuff may be outdated or missing


## Current commands
| Command   | Description |
| -------   | --------- |
| `/avatar` | Returns the avatar of a selected user in either the .png or .gif format (if their avatar is animated) |
| `/config` | Allows you to configure a lot of aspects of the bot, like the music player |
| `/picture` | Sends a cute picture of a animal selected from the list |
| `/ping` | Checks the current delay of the bot |
| `/starboard` | Allows you to configure the [starboard]() feature |
| `/welcome` | Re-sends the bot's welcome message in a channel or for the user only |
<br>

## Music related commands
| Command | Description | Notes |
| ------- | ----------- | ----- |
| `/play` | Plays a song in a channel by it's url or search query | By default supports Youtube, Soundcloud and [Spotify]() links |
| `/pause` | Toggles player's playback (resumes if already paused and pauses if currently playing | - |
| `/skip` | Skips the currently playing song or invokes a vote to skip the song | This feature can be configured with `/config` |
| `/skipto` | Skips to a specified song in the queue (by it's position in the queue) | The bot will suggest songs to skip to |
| `/disconnect` | Disconnects the bot from the channel and clears the queue | - |
| `/loop` | Toggles looping to, in order `NONE`, `TRACK` and `QUEUE` | The now playing message has a button for this |
| `/nowplaying` | Resends the now playing message and deletes the old one | - |
| `/queue` | Shows the current queue | - |
| `/seek` | Seeks to a specified timestamp (in HH:MM:SS format) or by X seconds | - |
| `
