# Verify local workspace startup and builds

## Confirm runtime selection

Run `node -v` and `pnpm -v` from the repository root.

Check the documented Node minimum of 22.12 before investigating package errors.

## Check workspace discovery

Run `pnpm -r list --depth -1` and locate the web, API, shared and database packages.

If a package is missing, inspect workspace globs and package names before rebuilding.

## Generate database types

Run `pnpm --filter @mixcraft/database db:generate` with local development settings.

Check generation completes before diagnosing unresolved client imports in the API.

## Verify build order

Run `pnpm build` in a clean local checkout and note the first failed package.

Check shared and database outputs before treating downstream import errors as independent failures.

## Separate type and lint failures

Run `pnpm typecheck` and `pnpm lint` separately.

Record the failing package and command. A passing type check does not cover lint rules.
