# Bun everywhere: `bun install`, `bun fmt`, `bun lint`, `bun check`, `bun test`, and the Bun runtime

pnpm and the Node-driven scripts are replaced by Bun's native tooling, and the app runs on Bun: `vercel.json` selects Vercel's Bun runtime with `bunVersion: 1.4.x`, and the app scripts force the Bun runtime with `bun --bun next ...`. Bun installs the workspace, formats with oxfmt, lints with oxlint, type-checks like tsc, runs the tests and runs Next.js.

## Considered Options

- **Stay on pnpm.** Supported for unmigrated repos, but the team baseline is Bun-first, and this repository has no pnpm-only feature: one workspace, no catalogs, no patched dependencies.
- **Keep Next.js on Node.** Rejected now that Vercel ships a Bun runtime for all frameworks including Next.js: keeping Node would leave two runtimes in a project small enough to have one, and `bun --bun next build` passes here.
- **Vitest for the tests.** Rejected. `bun test` runs the existing `bun:test` files and type-checks them with `--check`; a DOM-shaped test is the signal to revisit, as ADR-0003 already says.
- **Keep `oxfmt.config.ts` and the `oxfmt` package.** Rejected. `bun fmt` reads a static `.oxfmtrc.json` natively; the TS config existed only because oxfmt was driven by a package binary.

## Consequences

- **`bun.lock` is committed**; `pnpm-lock.yaml` and `pnpm-workspace.yaml` are deleted. Workspaces live in `package.json#workspaces`, and native postinstall scripts (sharp, unrs-resolver) are allowed through `trustedDependencies`.
- **Formatting is `bun fmt`**, configured by the root `.oxfmtrc.json` (serialized from the old `oxfmt.config.ts` plus the Ultracite preset). The `oxfmt` package is gone and `bun fmt --doctor` reports every file formatted natively.
- **Linting is `bun lint`** reading the root `oxlint.config.ts` (Ultracite). Stable Bun (1.4.5) does not ship `bun lint` yet - only canary builds do - so CI installs the canary build (`bun-version: canary`) until a stable release has it. Never run the `lint` script on a Bun without the command: it re-runs itself.
- **`tsc --noEmit` becomes `bun check`** and **`node --test` becomes `bun test --check`**, with the tests importing `bun:test`. `@types/bun` is a dev dependency and `"types"` in `tsconfig.json` lists it next to `node`.
- **The runtime is Bun where we control it**: `vercel.json` sets `bunVersion`, the app scripts use `bun --bun`, and CI installs Bun only (`oven-sh/setup-bun`). `engines.bun` records the floor; `engines.node` stays because Next.js itself still declares a Node engine.
- This supersedes ADR-0003's runner choice. The rest of that ADR's reasoning about when to add a DOM test framework still stands.
