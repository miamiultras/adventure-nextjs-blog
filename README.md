# Adventure

A travel blog with photos and short posts about places. Built with Next.js, TypeScript and Tailwind CSS. Every page is static.

Posts are Markdown files in `_posts`, and photos are in `public/assets/blog`.

## Run it

You need Node.js and pnpm.

```bash
pnpm install
pnpm dev
```

Then open http://localhost:3000.

## Checks

```bash
pnpm run typecheck
pnpm run build
```

There are no automated tests. [docs/pages.md](docs/pages.md) lists what to check by hand, and [docs/plan.md](docs/plan.md) has the current state and next steps.
