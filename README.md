# BNCC Knowledge Management Center Demo

A premium frontend-only demonstration of the BNCC Knowledge Operating System for Kemanggisan, built with Next.js 16, React 19, strict TypeScript, Tailwind CSS 4, and pnpm.

```bash
pnpm install
pnpm dev
```

Open `http://localhost:3000` and use any credential in [docs/demo-accounts.md](docs/demo-accounts.md). The shared password is `DemoKMC2026!`.

Validation:

```bash
pnpm format:check
pnpm lint
pnpm typecheck
pnpm test
pnpm build
pnpm test:e2e
```

`pnpm test:e2e` expects a completed production build and runs five Playwright browser workflows through the environment-stable harness, including a five-width responsive sweep. The canonical Playwright Test specs remain available through `pnpm test:e2e:spec`.

Demo environment — all data is fictional and stored locally. Client-side capability checks are not production security.
