# News Portal with Admin Panel

A news portal built with **Laravel 9**: a public front end plus an administration area with its own authentication guard.

> Learning project from 2022, kept public as part of my Laravel history. For my current work, see [TaskEz](https://github.com/im-sqtch/taskez) and my [profile](https://github.com/im-sqtch).

## What it does

- Separate `admin` guard and middleware, so admins and site users never share a session
- Admin login, logout and password reset by email (Laravel Mail)
- Admin profile editing with validated photo upload and password change (hashed with `Hash::make`)
- Blade layouts split into `front` and `admin`

## Stack

Laravel 9 · PHP 8 · Blade · MySQL · Laravel Mail · Vite

## Run locally

```bash
composer install
cp .env.example .env && php artisan key:generate
# set DB_* and MAIL_* in .env
php artisan migrate
npm install && npm run dev
php artisan serve
```

## Author

**Gabriel Bomtempo**, Full Stack Developer (Laravel, PHP, React, Vue.js) · [LinkedIn](https://www.linkedin.com/in/gabriel-laraveldev/)
