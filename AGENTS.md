# Agent instructions

Adventure is a travel blog with photos and short posts. It is mostly a portfolio project and may become a real blog later.
Stack: Next.js (App Router, all pages static), React, TypeScript, Tailwind CSS. Posts are Markdown files in `_posts`, photos are in `public/assets`. No database, login or API. Not hosted anywhere right now.

Before starting a task, read `docs/plan.md` for the current state, next steps and decisions. Update it in the same PR when a step is done or a decision changes.

## Working style

- If a requirement is unclear, ask. Do not assume.
- When in doubt, verify against the code or the official docs before acting. Say what you could not verify.
- Stay within the request. Mention other problems you notice instead of fixing them.
- Do not change app behaviour during dependency or tooling work, beyond what an upgrade requires.
- Posts and photos are the user's own content. Ask before changing or deleting them.
- Search with `rg`, not `grep`. Use `rg --files` to list files.

## Commits

- One logical chunk of work is one commit. Do not mix refactors, upgrades and features.
- Short imperative subject in lowercase, for example `upgrade next to 16`.
- Work on a branch and open a PR into `main`. Never push to `main` directly.
- Only the user pushes. Commit locally, then give them the push command.
- Never rewrite pushed history: no force push. The user may squash when merging a PR.
- Never commit secrets or `.env` files.
- Do not add `Co-Authored-By` or any other AI attribution to commit messages.

## Privacy and secrets

- Never read `.env` files or ask for secret values. If something needs a real secret, give the user the command to run.
- Keep telemetry turned off in every tool and library, and check for it when adding one.

## Checks

Let the tools find problems instead of checking types, lint or formatting by reading code.
Run these before every commit that touches code or dependencies, and fix what they report:

- `pnpm run typecheck`
- `pnpm run build` after dependency or config changes

There is no working lint yet: `eslint.config.js` loads as an empty config. See `docs/plan.md`.
There are no automated tests. After an upgrade, go through `docs/pages.md` by hand.
If you cannot run a command, give it to the user and wait for the output.

## Dependencies

- Use pnpm only.
- Use the latest stable version that is at least 7 days old. No betas unless there is no stable option; ask first.
- Upgrade each major version of a library, or group of related libraries, in its own commit. Read its migration guide first.
- Do not weaken install checks, such as blocked build scripts, to make an install pass. Ask first.
- Before adding a dependency, check whether existing code or the platform already covers the need.
