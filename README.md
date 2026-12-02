# Battlesnake Go Starter Project

An official Battlesnake template written in Go. Get started at [play.battlesnake.com](https://play.battlesnake.com).

![Battlesnake Logo](https://media.battlesnake.com/social/StarterSnakeGitHubRepos_Go.png)

This project is a great starting point for anyone wanting to program their first Battlesnake in Go. It can be run locally or easily deployed to a cloud provider of your choosing. See the [Battlesnake API Docs](https://docs.battlesnake.com/api) for more detail. 

[![Run on Replit](https://repl.it/badge/github/BattlesnakeOfficial/starter-snake-go)](https://replit.com/@Battlesnake/starter-snake-go)

## Technologies Used

This project uses [Go](https://go.dev/). It also comes with an optional [Dockerfile](https://docs.docker.com/engine/reference/builder/) to help with deployment.

## Run Your Battlesnake

Start your Battlesnake

```sh
go run .
```

You should see the following output once it is running

```sh
Running your Battlesnake at http://0.0.0.0:8000
```

Open [localhost:8000](http://localhost:8000) in your browser and you should see

```json
{"apiversion":"1","author":"","color":"#888888","head":"default","tail":"default"}
```

## Play a Game Locally

Install the [Battlesnake CLI](https://github.com/BattlesnakeOfficial/arena/tree/main/cli)
* You can [download compiled binaries here](https://github.com/BattlesnakeOfficial/arena/releases)
* or [install with cargo](https://github.com/BattlesnakeOfficial/arena/tree/main/cli#install--cargo) (requires a Rust toolchain)

It runs the `standard`, `solo`, `royale`, `constrictor` and `snail_mode` game types on 7x7, 11x11 and 19x19 boards with 1 to 8 snakes; for wrapped rulesets, other maps, other board sizes or more than 8 snakes, use the [Battlesnake Rules CLI](https://github.com/BattlesnakeOfficial/rules/tree/main/cli).

Command to run a local game

```sh
battlesnake play -W 11 -H 11 --name 'Go Starter Project' --url http://localhost:8000 -g solo --browser
```

The first time you run a game with `--browser`, Chromium-based browsers will ask for permission: `board.battlesnake.com wants to: Access other apps and services on this device`. Choose **Allow** and the board will play your game.

## Next Steps

Continue with the [Battlesnake Quickstart Guide](https://docs.battlesnake.com/quickstart) to customize and improve your Battlesnake's behavior.

**Note:** To play games on [play.battlesnake.com](https://play.battlesnake.com) you'll need to deploy your Battlesnake to a live web server OR use a port forwarding tool like [ngrok](https://ngrok.com/) to access your server locally.
