# Plan

The current state, next steps and decisions for Adventure. Read this before starting a task.
When a task is done, update its status here in the same PR, and add any new decision.

Last updated: 2026-12-31

## Steps

Work on one step per chat and per PR.

| # | Step | Status |
|---|---|---|
| 0 | Audit | done |
| 1 | Fresh start: agent rules, plan, README, telemetry off, old links removed | done |
| 2 | Package manager: pin pnpm and Node, add install guards, decide on the `sharp` build script | next |
| 3 | Upgrades: minor and patch first, then each major. Working lint comes last | |
| 4 | GitHub check and Dependabot | |
| 5 | Cleanup: dead code, unused files, small bugs | |
| 6 | What comes next: choose improvements, go live | |

## Decisions

| Decision | Why |
|---|---|
| Mostly a portfolio project, may become a real blog | User's choice |
| No services besides hosting | Nothing needs one yet. The user adds them when needed |
| Keep `kyoto_monks/cover.jpeg`, but do not use it | The user's own photo |
| Leave the authors and their shared picture as they are | Placeholder data, not needed now |
| Nothing is live, and no old data or addresses need support | The old Vercel project is deleted |

## Notes for the next steps

**Phase 2**
- With pnpm 12, a clean `pnpm install` ends with `ERR_PNPM_IGNORED_BUILDS`, because the build script of `sharp@0.34.5` is blocked. The packages are still installed, and the types and build pass.
- `next` is set to `latest` in `package.json`. Set a real version.

**Phase 3**
- The audit found 78 known vulnerabilities, 6 of them critical: 5 in `next` 16.2.2 and 1 in `cross-spawn`.
- `next build` changes `tsconfig.json` by itself (`jsx` becomes `react-jsx`, `.next/dev/types` is added). Commit that with the Next.js upgrade.
- On 2026-12-31, `typescript-eslint` and `eslint-config-next` needed TypeScript below 6.1. `eslint-plugin-react`, `eslint-plugin-import` and `eslint-plugin-jsx-a11y` did not list ESLint 10. Check again before upgrading.
- `eslint.config.js` loads as an empty config, and the plugins it names are not installed.

**Phase 5**
- Unused: `alert.tsx`, `section-separator.tsx`, `EXAMPLE_PATH` (used only by `alert.tsx`), `authors/joe.jpeg`, `authors/tim.jpeg`.
- Starter names are left in the post page titles, the site title and description, and `site.webmanifest`.

## Known issues, not planned yet

Found by reading the code, not confirmed in a browser:

- A post address that does not exist causes an error instead of the 404 page.
- Every page links to `/feed.xml`, which does not exist.
- `site.webmanifest` and `browserconfig.xml` point to `/favicons/`, but the folder is `/favicon/`.
- The theme starts light on the first visit, even when the system is set to dark.
- `metadataBase` is not set, so shared links would get image addresses on `localhost`. Set it when going live.
