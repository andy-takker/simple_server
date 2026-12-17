# simple_server

A learning project in Go (February 2025): a REST CRUD service for users on Gin and PostgreSQL (pgx), with SQL migrations via golang-migrate.

## API

| Method | Path | Action |
|---|---|---|
| `POST` | `/api/v1/users` | Create a user |
| `GET` | `/api/v1/users` | List users |
| `GET` | `/api/v1/users/:id` | Get a user |
| `PUT` | `/api/v1/users/:id` | Update a user |
| `DELETE` | `/api/v1/users/:id` | Delete a user (soft delete) |
| `GET` | `/health` | Health check |

Layout: `cmd/app` (HTTP server), `cmd/migrations` (migration runner), `internal/domain` (entities, repository interface, service), `internal/adapters/database` (pgx repository), `internal/presentors/rest` (handlers and schemas).

## Run locally

Requires Go 1.23 and Docker.

```bash
make local   # PostgreSQL 15 on localhost:5432, in a separate terminal

export APP_DATABASE_USER=postgres APP_DATABASE_PASSWORD=postgres \
       APP_DATABASE_HOST=127.0.0.1 APP_DATABASE_PORT=5432 APP_DATABASE_NAME=simple_server
go run ./cmd/migrations
go run ./cmd/app     # http://127.0.0.1:8000
```

## Status

Learning project, no tests, not maintained.
