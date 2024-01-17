Table of contents: Self-hosting 
1. [Dependencies](#dependencies)
2. [Step-by-step tutorial]()
3. [Video tutorial]()
4. [Common issues]()
5. [Useful resources]()


## Dependencies
This bot relies on a bunch of stuff to work. Here's a list of all required (and optional) things to install:

| Dependency | Why? | Optional |
| ---------- | ---- | :------: |
| **[Lavalink server]()** | This is required for the bot to be able to play music from different sources | ❌ |
| **[NodeJS]()** | Required to run the typescript code | ❌ |
| **[Postgres database]()** | This is only required if you want the bot to store statistics (like sessions count) | ✅ |


## Step-by-step tutorial
### Install the required stuff
1. Lavalink: 

> [!CAUTION]
> You __must__ use version 3.x.x of lavalink!

- If you don't have it yet install [Java JDK 17](https://www.azul.com/downloads/?package=jdk#zulu)
- Go [here](https://github.com/lavalink-devs/Lavalink) and download the lavalink `.jar` file 
- Make sure lavalink works by running it with the `java -jar path_to_lavalink.jar` command
