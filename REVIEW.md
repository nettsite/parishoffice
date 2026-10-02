# Review guidelines — Matthew (parish office)

Laravel + Filament admin and household API for a parish, with push messaging via `nettsite/messenger-api`. Review correctness, authorization and data scoping first.

## Always flag (treat as blocking)
- API endpoints that return or modify data outside the authenticated household's scope. Only households authenticate through the API, not individual members.
- Authorization via `hasRole()`; new abilities without a policy or GroupType permission. Remember `Gate::before` grants the Developer role everything, so a passing `can()` for that role proves nothing.
- Adding members to groups with raw pivot syncs instead of `Group::enrolMember()` (it must write both `messenger_group_users` and `group_member`).
- The Group form's `group_type_id` select using `->relationship()` (must be `->options()`).
- `enforceMorphMap()` or morph-map changes without a data migration: the map is deliberately non-enforcing because the live DB holds full class names.
- Treating admin `User`s as messenger participants; participants are `Member`s.
- Password-reset or login changes that weaken the rate limit (1 reset request per 5 minutes) or the mobile-number normalisation.

## Check
- `composer test` passes. Failures that trace to migration `2025_10_11_111740` (`REGEXP_REPLACE`, MariaDB-only) on SQLite are known and separate from new failures.
- `vendor/bin/pint --dirty --test` clean; `npm run build` for frontend or Filament theme changes.

## Skip
- Lockfile churn, Pint-enforced formatting, vendor-published assets.
