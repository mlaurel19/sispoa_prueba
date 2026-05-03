# AGENTS.md

## Stack
- Laravel 8, PHP ^7.3|^8.0
- Frontend: Vue 2, Bootstrap 5, Bootstrap Vue, Element UI, Laravel Mix
- Database: MySQL (default: `sispoa` on 127.0.0.1:3306)
- Testing: PHPUnit 9.x (Unit + Feature suites)

## Setup
```bash
cp .env.example .env
php artisan key:generate
composer install
npm install
```

Database: import `database/sispoa_db.sql` or run migrations. `.env` expects MySQL on localhost with database `sispoa`.

## Commands
- `npm run dev` / `npm run production` - compile assets via Laravel Mix
- `npm run watch` - watch mode with live reload
- `php artisan test` - run all tests
- `vendor/bin/phpunit tests/Unit/ExampleTest.php` - single test file
- `php artisan serve` - dev server

## Architecture
- Forms: `FormularioUno` through `FormularioCinco` controllers/models handle multi-step workflows
- Operations: `Operacion`, `MemoriaOperacion`, `MemoriaCalculo` - core business logic
- Certifications: `Certificacion` + `CertificacionDetalle`
- Routes: web routes in `routes/web.php` (298 lines), API minimal (`routes/api.php`)
- Assets: compiled via `webpack.mix.js` with AdminLTE template, custom CSS/JS in `resources/assets/`

## Conventions
- StyleCI: Laravel preset, PHP 8, unused imports check disabled
- EditorConfig: 4-space indent, LF line endings
- `php artisan route:cache` used in production (see `routes/web.php:44` cache clear route)

## Notes
- `phpunit.xml` has SQLite in-memory config commented out; tests use MySQL by default
- Large SQL dump in `database/sispoa_db.sql` (1.8MB) - preferred over migrations for full schema
- `storage/*.key` gitignored - encryption keys generated at runtime
