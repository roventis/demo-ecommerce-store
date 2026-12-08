# Contributing to DEMO E-Commerce Store

Thank you for considering a contribution. DEMO is a demonstration e-commerce
platform built by Roventis Technologies. The rules below keep it honest:
verified over claimed, demo data clearly labelled as demo, and no feature
called done because its UI exists.

## Development environment

- **Node.js 22+** (tested on Node.js v24.21.0) and npm.
- No native build tools needed — the database is Node's built-in
  `node:sqlite`; there are no native add-ons to compile.

```bash
git clone https://github.com/roventis/demo-ecommerce-store.git
cd demo-ecommerce-store
npm install
npm test
npm start
```

## Repository structure

```text
client/                 React 19 SPA (src/App.jsx, src/main.jsx, src/index.css)
server/index.js         Express 5 API + static serving of the built SPA
database/               node:sqlite layer (db.js, schema.sql, seed.js, demo.db)
tests/                  Vitest API suite (api.test.js) + Playwright screenshot runner
docs/                   Architecture, API, schema, deployment, design system
vite.config.js          Vite root: client/, dev port 5174, /api proxy
render.yaml             Render Blueprint (free plan, Node 22.14.0)
.github/workflows/      CI (Node 24: npm ci, npm test, npm run build)
```

The pre-built storefront in `client/dist/` is committed so `npm start`
works without a build step. Rebuild it with `npm run build` after changing
the client, and commit the rebuilt output with the change.

## Branch naming

- `feature/<short-topic>` — new functionality
- `fix/<short-topic>` — bug fixes
- `docs/<short-topic>` — documentation only
- `chore/<short-topic>` — tooling, CI, housekeeping

Work from `main`, keep branches short-lived, and open a pull request
against `main`.

## Commit message conventions

Use Conventional Commits, one logical change per commit:

```text
feat(checkout): validate PIN codes before order creation
fix(cart): merge guest cart on sign-in
docs(readme): add screenshot gallery
ci: add Node validation workflow
chore(github): configure dependabot
```

- `feat`, `fix`, `docs`, `ci`, `chore`, `test`, `refactor` are the usual types.
- The subject is imperative and specific. Explain the *why* in the body
  when it is not obvious.
- Never rewrite published history. Never force-push.

## Testing requirements

```bash
npm test            # vitest run tests --root .
npm run test:watch
```

- The suite must pass in a single run (currently 6 tests in
  `tests/api.test.js`).
- New behaviour needs a test. A regression fix needs a regression test
  that fails without the fix.
- Do not delete tests, skip tests, or weaken assertions to obtain a pass.
- `tests/e2e_runner.js` is a manual Playwright screenshot script, not part
  of `npm test`. If you change a user-facing flow, re-run it and refresh
  the screenshots in `docs/screenshots/` when they are out of date.

## Product rules (non-negotiable)

- **INR, English (India), integer paise only.** Money is never a float.
  GST is configurable data (`GST_RATE`), never hardcoded law; passing
  tests are not statutory GST compliance.
- **Payments stay simulated.** Razorpay is test/simulated mode in this
  demo. Do not wire a real payment gateway, and never store card numbers,
  CVV, or PINs.
- **No hardcoded secrets in production paths.** The demo fallback
  `JWT_SECRET` exists for local demo use only; production must set
  `JWT_SECRET` in the environment (see `SECURITY.md`).
- **Demo credentials stay demo.** The seeded logins
  (`admin@demo.com`, `priya@example.com`) are public by design. Never
  present them as secure, and never use them with real data.
- **Checkout stays atomic and idempotent.** Order creation, stock
  decrement and inventory logging happen in one transaction.
- **Existing data is never silently deleted, reset, or destructively
  migrated.**

## Pull request process

1. Open an issue first for anything larger than a typo, and link it.
2. Keep the PR focused: one feature or fix, no unrelated changes.
3. Make sure `npm test` and `npm run build` pass locally.
4. Add or update documentation for user-visible changes.
5. A maintainer reviews; address feedback in new commits on the same
   branch (do not rewrite the branch).

## Reporting bugs

Open a GitHub issue and include: app version, Node version, OS, exact
steps to reproduce, expected vs actual behaviour, and relevant logs.
Screenshots help. Never include real customer data, real database files,
or credentials in an issue — use the demo dataset for reproduction steps.
