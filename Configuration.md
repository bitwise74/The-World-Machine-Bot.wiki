# Table of Contents: Configuration

1. [Bot configuration](https://github.com/Reishimanfr/TWM-bot/wiki/Configuration#bot-configuration)
2. [Lavalink configuration](https://github.com/Reishimanfr/TWM-bot/wiki/Configuration#lavalink-configuration)


***

## Bot configuration
You can find a exmple configuration file [here](https://github.com/Reishimanfr/TWM-bot/blob/main/EXAMPLE.env)<br>

✅ -> The variable is **required**<br>
⚠️ -> The variable is optional, **but some things may not work as expected, or at all**<br>
✖️ -> The variable is not required and nothing will break without it<br>
| .env variable 	| function 	| Required? 	| Note 	| Where to get? 	|
|---	|---	|---	|---	|---	|
| `botToken` 	| Acts as the password for the bot user 	| ✅ 	| The bot can't run without one 	| [Discord Developer Portal](https://discord.dev) 	|
| `tenorApiKey` 	| Fetches tenor gifs for the starboard 	| ⚠️ 	| Recommended for the starboard to be able to fetch tenor gifs and display them 	| [Tenor Developer Dashboard](https://tenor.com/developer/dashboard) 	|
| `steamApiKey` 	| Fetches user stats for tf2 	| ⚠️ 	| The `/tf2` command **won't** work without it 	| [Steam API](https://steamcommunity.com/dev) 	|
| `spotifyClient` 	| Used for the music player - allows playback of spotify songs 	| ⚠️ 	| The `/music play` command will not work with spotify links 	| [Spotify Developer Dashboard](https://developer.spotify.com/dashboard) 	|
| `spotifyClientSecret` 	| Same as the last one, used for the music player 	| ⚠️, ❗ 	| ❗ -> Required if `spotifySecret` is present 	| [Spotify Developer Dashboard](https://developer.spotify.com/dashboard) 	|
| `ownerId` 	| Allows usage of developer only commands 	| ✖️ 	| This is your discord ID. <br  /> You won't be able to use commands marked as `devOnly` if it's missing 	| [Tutorial](https://www.youtube.com/watch?v=ZPROrf4Fe3Q) 	|
| `dev` 	| Enables more verbose console outputs 	| ✖️ 	| - 	| - 	|


## Lavalink configuration
You can find a example configuration file [here]()<br>

### Variables in `plugins#lavasrc`
| Variable      | Function                                                               | Note                                                               |
|------------------------|------------------------------------------------------------------------|--------------------------------------------------------------------|
| `sources#spotify`      | Enables or disables spotify support for the music player               | -                                                                  |
| `spotify#clientId`     | Your spotify client ID                                                 | Get one [here](https://developer.spotify.com/dashboard)            |
| `spotify#clientSecret` | Your spotify client's secret                                           | Get one [here, too!](https://developer.spotify.com/dashboard)      |
| `countryCode`          | The country code you want to use for filtering the artists top tracks. | See codes [here](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) |

### Variables in `#server`
| Variable  | Function                                      | Note                                                                        |
|-----------|-----------------------------------------------|-----------------------------------------------------------------------------|
| `port`    | The port on which lavalink will be running on | You probably shouldn't change this if you don't know what you're doing      |
| `address` | The IP address lavalink will be running on    | Same as the last one, don't change that if you don't know what you're doing |

### Variables in `lavalink#server`
| Variable   | Function                                              | Note                                                                                              |
|------------|-------------------------------------------------------|---------------------------------------------------------------------------------------------------|
| `password` | The password to the lavalink server                   | Same as the port and address, don't change this if you don't know what you're doing               |
| `sources`  | Video/audio sources that will be accepted by lavalink | Finally, something you can edit! You can disable any source you don't want your users to use here |
## If you don't know what you're doing, don't touch anything else!