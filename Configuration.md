Table of Contents: Configuration

1. [Bot configuration]()
2. [Lavalink configuration]()


***

## Bot configuration
You can find a exmple configuration file [here]()<br  />
| .env variable 	| function 	| Required? 	| Note 	|
|---	|---	|---	|---	|
| `botToken` 	| Discord bot token 	| ✅ 	| You can get one at the [Discord Developer Portal](https://discord.dev) 	|
| `tenorApiKey` 	| Fetches tenor gifs for the starboard 	| ✖️ 	| Recommended for the starboard to be able to fetch tenor gifs and display them 	|
| `steamApiKey` 	| Fetches user stats for tf2 	| ✖️ 	| The `/tf2` command **won't** work without it 	|
| `spotifyClient` 	| Used for the music player - allows playback of spotify songs 	| ✖️ 	| The `/music play` command will not work with spotify links 	|
| `spotifyClientSecret` 	| Same as the last one, used for the music player 	| 🔶 	| 🔶 -> Required if `spotifySecret` is present 	|
| `ownerId` 	| Allows usage of developer only commands 	| ✖️ 	| This is your discord ID. <br  /> You won't be able to use commands marked as `devOnly` if it's missing 	|
| `dev` 	| Enables more verbose console outputs 	| ✖️ 	| - 	|


* `botToken` -> This as the name suggests is a bot token aquired in the [Discord Developer Portal](https://discord.dev)
* `tenorApiKey` -> A tenor API key which is used to fetch gifs sent from tenor for them to be embedded in starboard's messages **This is optional, but recommended**
* `steamApiKey` -> This api key is used for the `tf2` command. It's used to lookup tf2 stats for a player via their profile url. **This is optional, but the command will straight up not work without it.**