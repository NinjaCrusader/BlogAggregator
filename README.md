# BlogAggregator

BlogAggregator is a CLI-based RSS feed aggregator written in Go.
It lets you register users, add and follow RSS feeds, periodically scrape new posts into a PostgreSQL database, and browse posts for a given user.

## Features

- User registration and login stored in Postgres via sqlc-generated queries.
- Add RSS feeds and automatically follow them as the current user.
- Periodic aggregation of RSS feeds with robust RSS parsing and multiple date formats.
- Follow and unfollow feeds, and list what the current user is following.
- Browse recent posts for the current user with an adjustable limit.
- Simple configuration system for database URL and current username.

## Project Structure

- `main.go` – Application entrypoint; loads config, connects to Postgres, wires command handlers, and dispatches CLI commands.
- `commands.go` – Core command handling, state management, and all CLI handlers (`register`, `login`, `addfeed`, `agg`, `follow`, `unfollow`, `following`, `users`, `browse`, `reset`, etc.).
- `rss_feed.go` – RSS parsing helpers, including HTTP fetching, XML unmarshalling, HTML unescaping, and pubDate normalization.
- `sqlc.yaml` – sqlc configuration pointing at the schema and query folders and generating Go code into `internal/database` for a PostgreSQL backend.
- `internal/config` – Reads and writes the config file (`~/.gatorconfig.json`) that holds the database URL and the current username.
- `internal/database` – sqlc-generated query layer (types and methods such as `CreateUser`, `GetUsers`, `AddFeed`, `CreateFeedFollow`, `GetPostsForUser`, etc.).
- `sql/schema` and `sql/queries` – Database migrations and the SQL that sqlc turns into Go.

## Prerequisites

- Go 1.25 or later.
- A PostgreSQL database.
- sqlc, only if you need to regenerate the `internal/database` package.

## Configuration

Create a file called `.gatorconfig.json` in your home directory:

```json
{"connection_string": "postgres://USER:PASSWORD@localhost:5432/DBNAME?sslmode=disable", "current_user_name": ""}
```

Set `connection_string` to your PostgreSQL connection string. `current_user_name` is filled in for you when you run `register` or `login`.
