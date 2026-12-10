# Coding-Box Rules for divinevideo/divine-space

## Repository Layout

`divine-space` is a React, TypeScript, and Vite web application (`mkstack`) with custom ESLint rules and a Fastly Compute directory under `compute-js/`.

- `src/`: React application components, hooks, Nostr integration, and Vitest unit tests.
- `eslint-rules/`: custom project ESLint rules wired through `eslint.config.js`.
- `compute-js/`: the Fastly Compute edge service that serves the app in production (`compute-js/src/index.js` handles SPA routing, subdomains, NIP-05, and name registration). It has its own `package.json`; `lint` parses its JavaScript, but no declared check type-checks or tests it.
- `public/`: static assets.

## Toolchain and Offline Environment

- Coding-Box runs Node.js 24 with npm (`package-lock.json`). CI and deploy run Node.js 22, so do not use runtime APIs newer than Node.js 22.
- Phase-1 baseline seeding runs `npm ci --ignore-scripts` and freezes the dependency workspace for Phase-2 offline execution.
- Phase-2 coder turns and declared checks run without direct network access (`enableInternet: false`) as unprivileged Linux users (coder turns as UID 1000, declared checks as `checker`, UID 1002) over disposable hardlink workspaces so Vitest/Vite cache writes under `node_modules/.vite` succeed cleanly.
- Never run `npm test`, `npm run build`, or `npm run dev`, even though `AGENTS.md` says to always run the test script. Each starts with `npm i --silent`, which succeeds offline and rewrites the tracked `package-lock.json`; a changed lockfile makes validation skip every check, and the run stops without a pull request.
- `node_modules/.bin` is on `PATH` only for declared checks. In your own shell, run the tools by path: `./node_modules/.bin/tsc --noEmit`, `./node_modules/.bin/eslint`, `./node_modules/.bin/vite build -l error`, and `./node_modules/.bin/vitest run --reporter=dot --silent`.

## Verification Order and Fail-Fast Expectations

Declared checks run in this order and stop at the first failure:

1. `typecheck`: `tsc --noEmit` type-checks `src/`, the only path `tsconfig.json` includes.
2. `lint`: `eslint --quiet && eslint` enforces ESLint and custom `eslint-rules/` without mutating files. The first pass prints errors without the existing warnings; the second, unchanged run decides pass or fail, and only it reports an unused `eslint-disable` directive for a warning-level rule.
3. `build`: `vite build -l error` builds the production bundle into the git-ignored `dist/`.
4. `unit`: `vitest run --reporter=dot --silent` executes the Vitest suite offline.

While iterating, narrow to the affected test file (`./node_modules/.bin/vitest run path/to/file.test.ts`), then run all four commands before finishing.

## Protected Files and Change Boundaries

- Never edit protected test, helper, or config files, or add a config file that Vite, Vitest, or PostCSS would load in place of an existing one, to weaken or silence a check; explain any necessary edit in the pull request summary.
- `package.json` and `package-lock.json` are the install inputs. Without registry access, which is the default, a run that edits either one has every check skipped and stops without a pull request. `npm install <package>`, which `AGENTS.md` suggests for fonts, fails offline; describe the needed change in the summary instead.
- Adding new unit or regression test files under `src/` is encouraged, despite the `AGENTS.md` rule against unrequested tests, and does not trigger the Oracle Wall modification warning. For a bug fix, write the test against the API the base commit already has, so it fails there because of the bug rather than a missing import.
