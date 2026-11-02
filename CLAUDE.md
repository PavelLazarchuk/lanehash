# CLAUDE.md

lanehash implements LaneHash-64 v1, a fast non-cryptographic 64-bit hash that uses only 32-bit
JavaScript integer math. It is meant for hash tables, sharding, cache keys and dedupe. It is
**not** for security. The library has zero runtime dependencies and supports Node >=18. tsup
builds ESM and CJS from `src/index.ts` (see `tsup.config.ts`). The README is the user-facing
documentation and holds the algorithm spec; don't copy it here.

## Commands

- `npm run build` — tsup build into `dist/`
- `npm run typecheck` — `tsc --noEmit`
- `npm run lint` — eslint
- `npm run format` / `npm run format:check` — prettier write / check
- `npm run test` / `npm run test:coverage` — vitest. Coverage thresholds in `vitest.config.ts`:
  95% lines/statements/functions, 90% branches
- `npm run size` — size-limit against `.size-limit.json` (needs a build first)
- `npm run check-exports` — publint + attw on the packed package
- `npm run pack:verify` — `npm pack --dry-run`, review the tarball contents
- `npm run quality` — builds, then runs `scripts/quality.mjs` (avalanche/collision report vs SHA-256)
- `npm run bench` — builds, then runs `bench/run.mjs` (`bench/` is a separate package with its own
  dependencies)
- `npm run smoke` — runs `scripts/smoke.mjs` against the built `dist/`

CI (`.github/workflows/ci.yml`) runs, in order: format:check → lint → typecheck → test:coverage →
build → size → check-exports → pack:verify. It also has a `quality` job and a `runtimes` job that
builds on Node 24 and then runs `smoke` on Node 18. Before pushing, run at least
`npm run format:check`, `npm run lint`, `npm run typecheck`, `npm run test:coverage`, `npm run build` and
`npm run size`.

## Layout

- `src/index.ts` — public API entry point
- `src/core.ts` — one-shot hot path (`hashBytes`, `hashString`, lane/stripe helpers). Functions
  return the low 32 bits and set the module-level `resultHi` for the high 32 bits.
- `src/hasher.ts` — streaming `Hasher` / `createHasher`, built on the core stripe functions
- `src/input.ts` — input and seed validation. `readSeed` splits a seed into the module-level
  `seedLo` / `seedHi`.
- `src/output.ts` — conversions from (hi, lo) to bigint, 53-bit safe integer and hex
- `src/reference.ts` — plain, slow BigInt reference written from the spec (test-only)
- `src/testing.ts` — seeded PRNG helpers for tests
- `src/vectors.test.ts` — known-answer vectors (the frozen outputs)
- `src/equivalence.test.ts` — core vs hasher vs reference, strings vs UTF-16LE bytes
- `src/quality.test.ts` — statistical quality checks (avalanche, etc.)
- `src/api.test.ts` — public API behaviour and input/seed validation
- `scripts/quality.mjs`, `scripts/smoke.mjs`, `scripts/publish-if-new.mjs` (shared helpers in
  `scripts/shared.mjs`)

## Invariants

- **Outputs are frozen within a major version.** Never change the expected hashes in
  `src/vectors.test.ts` to make tests pass. If a change alters any output, it is a breaking
  algorithm change (new major version and spec revision), not a fix.
- The core one-shot functions, the streaming hasher and `src/reference.ts` must produce identical
  results for every input, seed and chunking. A string must hash the same as its UTF-16LE bytes.
- Hot path (`core.ts`, `hasher.ts`): no BigInt and no per-call allocation. Use only `Math.imul`,
  shifts, `| 0` and `>>> 0`. BigInt is allowed only at the output edge (`toBigInt`) and in the
  reference.
- Zero runtime dependencies and `"sideEffects": false`. Don't add either.
- Stay within the gzip budgets in `.size-limit.json`, including the tree-shaken `{ hash53 }`
  import.
- When the algorithm changes, update the README spec section. When performance changes, update the
  README benchmark tables.

## Conventions

- Prettier: 4-space indent, single quotes, print width 100, es5 trailing commas, `arrowParens: avoid` (see `.prettierrc.json`). Markdown is formatted too.
- The husky pre-commit hook runs lint-staged (prettier, `eslint --fix --max-warnings=0` and
  `vitest related --run` on staged `.ts` files; prettier on json/md/yml) and then
  `npm run typecheck`.
- Tests live next to the code as `src/**/*.test.ts`.

## Releases

- Changes worth publishing need a changeset: `npm run changeset`.
- After CI passes on `main`, `.github/workflows/release.yml` runs the changesets action. It either
  opens a "Version Packages" PR or publishes via `npm run release` (`scripts/publish-if-new.mjs`,
  which skips versions that are already on npm).
- Don't edit `CHANGELOG.md` or bump `version` in `package.json` by hand.
