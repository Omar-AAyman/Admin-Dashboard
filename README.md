# Admin Dashboard

A Laravel 10 product dashboard with both a web panel and an API.

## Features

- Admin authentication with `laravel/ui`, including email verification and password reset
- Product CRUD on the web (`/dashboard/products`) behind the `verified` middleware
- API user registration with Laravel Sanctum (`POST /api/users/register`)
- Welcome email built as a Laravel Mailable

## Run locally

```bash
composer install && npm install
cp .env.example .env   # set DB and MAIL settings
php artisan key:generate
php artisan migrate
npm run dev
php artisan serve
```

## Stack

PHP 8.1 · Laravel 10 · laravel/ui · Sanctum · Bootstrap · MySQL
