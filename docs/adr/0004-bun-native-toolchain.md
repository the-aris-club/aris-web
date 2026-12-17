# Bun is the toolchain: `bun install`, `bun fmt`, `bun lint`, `bun check`, `bun test`

pnpm and the Node-based scripts are replaced by Bun's native tooling. Bun installs the workspace, formats with oxfmt, lints with oxlint, type-checks like tsc and runs the tests. Next.js still runs on Node at build time and on Vercel; Bun is the package manager and the tool runner, not the runtime of the app.

## Considered Options

- **Stay on pnpm.** Supported for unmigrated repos, but the team baseline is Bun-first, and this repository has no pnpm-only feature: one workspace, no catalogs, no patched dependencies.
- **Run Next.js itself under Bun (`bun --bun next build`).** Rejected. Next.js is validated on Node, Vercel builds it on Node, and `engines.node` is what selects that runtime. Forcing Bun under it trades a supported runtime for an unsupported one to gain nothing the package manager does not already gain.
- **Vitest for the tests.** Rejected. `bun test` runs the existing `bun:test` files and type-checks them with `--check`; a DOM-shaped test is the signal to revisit, as ADR-0003 already says.
- **Keep `oxfmt.config.ts` and the `oxfmt` package.** Rejected. `bun fmt` reads a static `.oxfmtrc.json` natively; the TS config existed only because oxfmt was driven by a package binary.

## Consequences

- **`bun.lock` is committed**; `pnpm-lock.yaml` and `pnpm-workspace.yaml` are deleted. Workspaces live in `package.json#workspaces`, and native postinstall scripts (sharp, unrs-resolver) are allowed through `trustedDependencies`.
- **Formatting is `bun fmt`**, configured by the root `.oxfmtrc.json` (serialized from the old `oxfmt.config.ts` plus the Ultracite preset). The `oxfmt` package is gone and `bun fmt --doctor` reports every file formatted natively.
- **Linting is `oxlint`** reading the root `oxlint.config.ts` (Ultracite). Stable Bun (1.4.5) has no built-in `bun lint` - only canary builds do - and a script named `lint` that calls `bun lint` re-runs itself until it fails, so the script calls the installed oxlint directly. Move it to `bun lint --no-script` when stable Bun ships that command.
- **`tsc --noEmit` becomes `bun check`** and **`node --test` becomes `bun test --check`**, with the tests importing `bun:test`. `@types/bun` is a dev dependency and `"types"` in `tsconfig.json` lists it next to `node`.
- **CI installs Bun with `oven-sh/setup-bun`** (version read from `packageManager`), keeps `actions/setup-node` for the Next.js build runtime, and runs the format gate before lint.
- This supersedes ADR-0003's runner choice. The rest of that ADR's reasoning about when to add a DOM test framework still stands.
