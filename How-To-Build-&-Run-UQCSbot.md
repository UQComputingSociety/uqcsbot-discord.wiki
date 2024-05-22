The following is a rough guide to building and running UQCSbot locally. For a more beginner-friendly guide or information on how to format & style code, check out [How To Contribute Code](https://github.com/UQComputingSociety/uqcsbot-discord/wiki/How-To-Contribute-Code).

## Running Via Poetry

[Python](https://www.python.org/downloads/), [pip](https://pip.pypa.io/en/stable/installation/) and [Poetry](https://python-poetry.org/docs/) are required for the following instructions.

1) To get the necessary packages, run
```
poetry install
```

2) Ensure that a `.env` file is set (see `example.env` and [Tokens and Environment Variables](https://github.com/UQComputingSociety/uqcsbot-discord/wiki/Tokens-and-Environment-Variables) for an example and more information on the currently implemented environment variables). The following variables are required for the bot to function properly:
- `DISCORD_BOT_TOKEN` for the Discord provided bot token. This should be your own token and ensure it has `Server Members Intent` and `Message Content Intent`. See [How To Contribute Code](https://github.com/UQComputingSociety/uqcsbot-discord/wiki/How-To-Contribute-Code) for more details.
- `POSTGRES_URI_BOT` for the PostgreSQL connection string.

3) Start the bot via:
```
poetry run botdev
```
You can terminate the bot with `CTRL+C`.

## Running Via Docker

In production, UQCSbot is deployed using [docker](https://docker.com/). If you're familiar with it or want to fully simulate the production environment, you can follow these instructions instead.

[Docker](https://docker.com/) and [Docker Compose](https://docs.docker.com/compose/install/) are required for the following instructions.

1) Build and start Docker by running:
```
docker-compose up -d --build
```
Note that you may need to prepend `sudo` depending on your install of docker.

2) Shut down the Docker environment by running:
```
docker-compose down
```