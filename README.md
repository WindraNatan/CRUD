# Students CRUD

A small Laravel app for student records: list, add, edit, view, delete. Built for the Web Programming course at Universitas Tanjungpura.

## Running it

1. `composer install`
2. `cp .env.example .env` (on Windows: `copy .env.example .env`)
3. `php artisan key:generate`
4. `touch database/database.sqlite`
5. `php artisan migrate`
6. `npm install && npm run build`
7. `php artisan serve`

Then open http://localhost:8000. The root URL redirects to `/students`.

The default `.env.example` points at SQLite. To use MySQL instead, create a database, set `DB_CONNECTION=mysql` and fill in the `DB_*` fields, then migrate again.

## What's inside

`StudentsController` handles the five resource actions. Validation sits in the controller: name 2-255 chars, email unique, phone 10-13 digits and unique. The index paginates 5 rows. Views are Blade files under `resources/views/students`, styled with Bootstrap plus a few custom classes in `resources/sass/app.scss`.

Routes come from `Route::resource('students', ...)` behind a 60 request per minute throttle.
