# Beer Stocking

A phone-friendly stocking tool: enter your name once, pick Backstock or Truck Day and a store, tap in counts, and get a pull list by brand. History shows totals by store, week, month and product.

Live: https://keeganbeckstrom-cu.github.io/Beer-Stocking/

## Files

- `index.html`: the app (screens, lists, pull math, history)
- `sync.js`: accounts and shared data (Supabase)
- `supabase.js`: the Supabase client library (bundled, see `supabase.LICENSE`)
- `beer-img.js`: product photos and logos
- `supabase/*.sql`: the database setup, run in order: `schema.sql`, `002_routes_schedule.sql`, `003_roles.sql`, `004_schedule_weeks.sql`
- `version.json`, `site.webmanifest`, icons: updates and Home Screen install

## Data

Everyone signs in, and stores, routes, the schedule, lists, shelf amounts, back stock and pulls are shared through Supabase. Each phone also keeps its own copy, so the app works with no signal and syncs when it's back. Roles: admin (Keegan) and managers set routes and the schedule; employees see the schedule. The database enforces the roles, not just the app.

## Copyright

Copyright (c) 2026 Keegan Beckstrom. All rights reserved.

This code is not open source. It is published here only so the app can be hosted. You may not copy, modify, redistribute or reuse it without written permission. See [LICENSE](LICENSE).

## Updating

When you change the app, bump the version in `version.json` and the matching `V` near the top of `index.html` (and the `sync.js?v=` tag). Phones check `version.json` when the app opens and reload into the new version automatically.
