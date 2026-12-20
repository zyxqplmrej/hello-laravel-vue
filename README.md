# Laravel + Vue 3 Hello World

Minimal full-stack test project where a Vue 3 frontend fetches "Hello World from Laravel API!" from a Laravel controller via Vite.

## Stack
- Laravel 13 (PHP)
- Vue 3
- Vite 8

## Setup & Run Locally

~~~bash
composer install
cp .env.example .env   # Windows CMD: copy .env.example .env
php artisan key:generate
npm install
~~~

Start the backend and Vite dev server in separate terminals:

~~~bash
php artisan serve
~~~

~~~bash
npm run dev
~~~

Open `http://127.0.0.1:8000`. The JSON endpoint is available at `http://127.0.0.1:8000/api/hello`.