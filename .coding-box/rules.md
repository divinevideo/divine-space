# Coding-Box Rules for divinevideo/divine-space

## Repository Layout

`divine-space` is a React, TypeScript, and Vite web application (`mkstack`) with custom ESLint rules and a Fastly Compute directory under `compute-js/`.

- `src/`: React application components, hooks, Nostr integration, and Vitest unit tests.
- `eslint-rules/`: custom project ESLint rules wired through `eslint.config.js`.
- `compute-js/`: edge hosting configuration.
- `public/`: static assets.

## Toolchain and Offline Environment

- Node.js 24 with npm (`package-lock.json`).
- Phase-1 baseline seeding runs `npm ci --ignore-scripts` and freezes the dependency workspace for Phase-2 offline execution.
- Phase-2 coder turns and declared checks run completely offline (`enableInternet: false`) as unprivileged Linux users (`checker` UID 1002) over disposable hardlink workspaces so Vitest/Vite cache writes under `node_modules/.vite` succeed cleanly.
- Never invoke `npm test`, `npm run build`, or `npm run dev` inside Coding-Box checks because those scripts prepend `npm i --silent`, which requires network access.
- Run the individual offline commands directly from `node_modules/.bin` on `PATH`: `tsc --noEmit`, `eslint`, and `vitest run --reporter=dot`.

## Verification Order and Fail-Fast Expectations

Declared checks run in fastest-first order and stop at the first failure:

1. `typecheck`: `tsc --noEmit` verifies TypeScript types across the project.
2. `lint`: `eslint` enforces ESLint and custom `eslint-rules/` without mutating files.
3. `unit`: `vitest run --reporter=dot` executes the Vitest suite offline.

While iterating, narrow to the affected test file (`vitest run path/to/file.test.ts`), then run all three declared checks before finishing.

## Protected Files and Change Boundaries

- Never edit protected config or lockfile files (`package.json`, `package-lock.json`, `eslint.config.js`, `tsconfig.json`, `vite.config.ts`) to weaken or silence a check; explain any necessary edit in the pull request summary.
- `package.json` and `package-lock.json` are the install inputs. Without registry access, which is the default, a run that edits either one has every check skipped and stops without a pull request. `npm install <package>`, which `AGENTS.md` suggests for fonts, fails offline; describe the needed change in the summary instead.
- Adding new unit or regression test files under `src/` is encouraged and does not trigger the Oracle Wall modification warning.
