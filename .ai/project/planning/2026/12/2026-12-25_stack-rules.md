# Goal

The rules fit projects on any interface stack: Inertia or Filament, with any UI library. Done when a project no longer has to overrule the package in its own rules to use its stack.

# Milestones

- [x] Make the stack in `laravel-architect` conditional on what the project uses.
- [x] Put the UI library rules and the Cape UI recommendation into `design-system`.
- [x] Dissolve `building-blocks`.
- [x] Release (1.7.0).
- [x] Drop the override from `laravel-playground-starter`.
- [ ] Drop the overrides against Filament and Islands from the project rules of `market-scraper-service` and `ims-auto-ai`.

# State

`laravel-architect` decides how a view is delivered, `design-system` which components it is built from. `building-blocks` and its flag are gone; `spatie/laravel-data` moved to `laravel-architect`.

# Decisions

- How a view is delivered and which UI library it uses are independent, so they are separate rules. Inertia with Bootstrap must work like Inertia with Cape UI.
- One section in `laravel-architect` instead of a file per stack: no detection logic, and the condition is stated once.
- The UI library rules sit in `design-system` because both build variants carry it. Only Cape UI's Laravel backend is named in `laravel-architect`.
- Cape UI is a recommendation for web projects without a library, never a requirement.
- `aaix/laravel-islands` stays as the adapter for Vue and React views on Filament pages. The datagrid, search, file manager and gallery packages are being discontinued and are no longer named.

# Open
