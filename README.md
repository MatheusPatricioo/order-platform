# order-platform

Order management platform in PHP/Laravel: REST API, orders and payments.

> Status: under active development. The `orders` service already has its domain layer (Product, Order, Tenant) and its Docker, CI and code-quality tooling in place; the public HTTP API is not exposed yet.

## What it is

A monorepo for an order management platform. It currently contains a single service, `services/orders`, a Laravel 13 application (PHP 8.3+) organized with a hexagonal structure:

- `app/Features/Order` — Order domain, including the order status enum with its transition rules
- `app/Features/Product` — Product entity and value objects, including `Money`
- `app/Features/Tenant` — Tenant domain
- `app/Http/Controllers` — HTTP controllers
- `app/Shared` — shared code

## Stack

- PHP 8.3+, Laravel 13
- MySQL 8.0, Redis 7
- Docker and Docker Compose, Nginx
- Mailpit (local mail)
- PHPUnit 12, PHPStan (Larastan), Laravel Pint
- GitHub Actions (CI on pull requests)

## Services

| Service | Description | Port |
| --- | --- | --- |
| `orders` | Laravel application (`services/orders`) | — |
| `nginx` | nginx:alpine, serves the app | 8080 → 80 |
| `mysql` | mysql:8.0.4 | 3307 → 3306 |
| `redis` | redis:7-alpine | 6380 → 6379 |
| `mailpit` | axllent/mailpit (web panel and SMTP) | 8025, 1025 |

## How to run

Prerequisites: Docker and Docker Compose.

```bash
make setup   # first run: builds the containers, installs dependencies, creates .env, runs migrations and activates the git hooks
make up      # start the stack
```

The app is served by Nginx at <http://localhost:8080>. The Mailpit panel is at <http://localhost:8025>.

Useful commands (see the `Makefile` for all of them):

```bash
make down      # stop the stack
make build     # rebuild and start the stack
make restart   # restart the stack
make shell     # open a shell inside the orders container
make migrate   # run the migrations
make logs      # follow the container logs
```

## Tests

```bash
make test   # docker compose exec orders php artisan test
```

## Code quality

```bash
make lint      # Laravel Pint in test mode
make format    # Laravel Pint
make analyse   # PHPStan (Larastan)
make hooks     # set .githooks as the git hooks path
```

## Repository structure

```text
.
├── docker/            # Nginx and MySQL configuration
├── scripts/           # helper scripts
├── services/
│   └── orders/        # Laravel 13 application (the orders service)
├── .githooks/         # git hooks
├── docker-compose.yml
└── Makefile
```
