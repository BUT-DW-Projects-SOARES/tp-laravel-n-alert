# N-Alert server

N-Alert is a Laravel 13 dashboard and authenticated API for alerts and customer contacts. The [Livewire client](https://github.com/BUT-DW-Projects-SOARES/tp-laravel-n-alert-client) runs as a separate application.

## Local setup

Use PHP 8.3 or later with SQLite support, Composer, Node.js and npm. Start in a fresh checkout. Copy `.env.example` to `.env` and keep the default SQLite connection. Create an empty `database/database.sqlite` file if it does not exist.

```sh
composer install
php artisan key:generate
php artisan migrate
npm ci
npm run build
php artisan serve --host=127.0.0.1 --port=8000
```

## Try it

Open [the dashboard](http://127.0.0.1:8000/) and sign in with a local development account. For sample records, review [the seeders](database/seeders) before running `php artisan db:seed` against a fresh development database.

## API

Run `php artisan route:list --path=api` to inspect the available routes. [The API routes](routes/api.php) use Sanctum. With a valid development token, `GET /api/alert` returns the alert list and `GET /api/alert/{alert}` retrieves a single alert. Categories, tags and customer contacts have separate resource routes.

When using the companion client, keep this server running on port 8000 and point the client at `http://127.0.0.1:8000/api`.

## Tests

Use a separate test database and run `php artisan test` from the repository root.
