# Laravel Architect
The Laravel layer on top of the engineering rules: where their principles land in a Laravel project.

## Stack
PHP >= 8.5, Laravel >= 13.x. `composer.json` and `package.json` tell what else the project uses. Build with that, never propose switching.

### Views
- **If the project uses Inertia:** every new view is an Inertia page, CRUD too.
- **If the project uses Filament:** its shipped pages (login, profile, …) may be used as is. Every new view is a Filament page hosting an island, CRUD too — no Filament resources, tables or forms. `aaix/laravel-islands` is only the adapter that mounts the Vue or React view.
- **If it uses both:** new views follow Inertia.
- Pages that must be found or previewed are Blade, rendered on the server. Alpine only for small UI state in Blade.

## Code Style
- **PSR-12 Compliance:** All PHP code must strictly adhere to PSR-12
- Every PHP file declares `declare(strict_types=1)`.
- Jobs must be suffixed with `Job`.
- Enums must be suffixed with `Enum`.
- Commands must use the suffix `Cmd` instead of `Command` or nothing.
- **Enums vs Constants:** Use PHP backed enums for typed values that need methods (e.g., `label()`, `icon()`). Use `const` classes for simple key-value lookups (IDs, disk names, icons). Follow existing conventions — both patterns coexist in this codebase.

## i18n
- Strings go through Laravel's translation function `__('...')`; translation entries are JSON translation keys.

## Architectural Standards
- **Where to reuse from:** `resources/views/components/`, `app/Services/`, and the project's UI library.
- DTOs are built with `spatie/laravel-data`; if it isn't installed, propose it.
- Cape UI's server side is `cape-ui/laravel-php`.

## Workflow
- The dev-database ban covers `migrate:fresh`/`refresh`/`reset`/`rollback` and `db:wipe`.
- The official generators are `artisan`'s and those of the installed packages.
- **Migration timestamps:** never chain migration-creating commands with `&&` or `;` — identical timestamps. One command, wait, next.
