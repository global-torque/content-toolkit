# Repository guide

## Ownership

This package owns generic content records, frontmatter normalization, paths, trees, sorting, and image source sets. Product content policy, application rendering, site builds, and deployment belong to consuming sites.

## Applicable skills

Before planning, implementation, testing, or review of relevant work, load and apply `open-source-quality-steward` in your own session for reusable package or public API work.

## Source map and contracts

`src/index.ts` is the package-root entry and maps to `dist/index.js`; `src/pageData.ts` is the feature module exposed through the `./pageData` subpath. `src/`, `docs/`, and `scripts/` contain the implementation, package documentation, and validation scripts. Keep the public API generic and preserve frontmatter and path behavior consumed by sites.

## Verification

The assigned check role is `ts_vue_check`. Use `pnpm@10.33.0` from the package metadata. Existing checks include `pnpm run format:check`, `pnpm run lint`, `pnpm run typecheck`, `pnpm run test:run`, `pnpm run build`, `pnpm run api:check`, `pnpm run package:lint`, and `pnpm run content:check`. Do not run `format:write` or install dependencies.
