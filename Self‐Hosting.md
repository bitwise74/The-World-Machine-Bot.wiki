# Table of contents
1. [Prerequisites]()
2. [Guide]()
3. [Common errors]()
4. [Frequently asked questions]()

## Prerequisites
1. [Node.js]()
2. A running [Lavalink]() server
3. A [Discord bot token]()

## Guide

> [!NOTE]
> If you need help with self-hosting or configuration you can ask for help [here]() (or alternatively DM me @[])

> [!TIP]
> While installing the dependencies using your package manager you can use the `--production` flag to skip installing the developer dependencies to save some space

### Pre-setup
1. Install the required software
> You can install [node.js here]() and [lavalink here]()
2. Get a discord bot token from the [Discord Developer Portal]().
> This is like your email and password and should NOT be shared with anyone!
3. Fill out the [`config.yml`]() file with required information
> Be sure to check out the `player` portion of the `config.yml` file as it contains a lot of configuration options you may want to change.
4. Configure the lavalink server to accept connections from the bot.
> Fill out the `application.yml` file and the `config.yml` file with correct information on the port, password and ip of the lavalink server. You can find a guide on how to configure lavalink [here]()

### Running the bot
1. Clone or download the bot's source code
> You can view [this guide](https://github.com/git-guides/git-clone) to check how to clone code from github.
2. Install dependencies
> Depending on your package manager the command to install dependencies will be different.<br>In case of `npm` you can use the `--production` flag to save some space on development dependencies that you most likely won't need.
3. Add lavalink
> Put the [`lavalink`]() server `.jar` file into the root of the project
3. Run the bot
> If you have a lavalink server running use the `<npm> run test` script.<br> If you don't have lavalink running in the background use the `<npm> run start` script instead.