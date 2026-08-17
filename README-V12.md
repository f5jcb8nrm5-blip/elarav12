# Elara V12 Stable

This build consolidates the current Elara feature set and fixes two usability/deployment issues discovered during testing:

- A **visible Sign out button in the top header** on every signed-in screen.
- The owner **Company Join Key is visible in the header**, Team page, Settings, and sidebar. The sidebar now scrolls so lower navigation and Sign out cannot fall below the viewport.
- Includes a consolidated **fresh-install SQL** and a **non-destructive existing-database repair** to avoid the missing-table/schema-cache errors seen when incremental migrations were skipped.

## Existing Elara V11 database

Then replace the frontend files in GitHub (`index.html`, `package.json`, `src/main.jsx`, `src/styles.css`) and let Vercel redeploy.

## Brand-new Supabase project
Run only `supabase-fresh-install.sql`, then deploy the frontend. Do not run the existing-database repair on a blank project after the fresh install.

## Join flow
Owner creates company -> Elara generates join key -> owner copies the key -> employee signs in -> Workplaces -> Join company -> enters key.
