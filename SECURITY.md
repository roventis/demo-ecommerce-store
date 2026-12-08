# Security Policy — DEMO E-Commerce Store

## Supported versions

| Version | Supported |
|---|---|
| 1.0.0 (current) | Yes — security fixes accepted |
| Older | No — upgrade to the current release |

## Reporting a vulnerability

If you find a security issue, **do not open a public GitHub issue**.

Report it through a **private GitHub security advisory** on this
repository (Security → Advisories → Report a vulnerability), or email
roventistechnologies@gmail.com. Include:

- A description of the issue and its impact
- Steps to reproduce
- The affected version
- Any suggested fix, if you have one

We will acknowledge the report, investigate, and coordinate a fix and
disclosure with you. Please allow reasonable time for a fix before any
public disclosure.

## Security baseline (what the application already does)

- **JWT authentication** with bcrypt password hashing (cost factor 10).
- **Role-based access control** — admin routes enforce roles
  (`SUPER_ADMIN`, `STORE_ADMIN`, `PRODUCT_MANAGER`, `ORDER_MANAGER`,
  `CUSTOMER_SUPPORT`) via middleware.
- **Rate limiting** on auth and checkout endpoints (in-memory,
  50 requests / 60 seconds per IP + path).
- **Security headers** — `X-Frame-Options`, `X-Content-Type-Options`,
  `Referrer-Policy`.
- **Parameterised queries only** — all data access uses `node:sqlite`
  prepared statements; no string-built SQL with user input.
- **Audit logging** — critical admin actions are written to `audit_logs`.
- **Money integrity** — integer paise; no floating-point money.
- **No payment card data** — payments are simulated (Razorpay test mode);
  the app never sees or stores card numbers or CVV. This is a hard rule.

## Known limitations (honest, not yet implemented or demo-only)

- **Demo fallback JWT secret.** `server/index.js` falls back to a
  hard-coded demo secret when `JWT_SECRET` is unset. Anyone with the
  source can forge tokens against a deployment that relies on the
  fallback. **Always set `JWT_SECRET` in production** (Render generates
  one in the Blueprint).
- **Public demo credentials.** The seeded logins (`admin@demo.com` /
  `Admin@123456`, `priya@example.com` / `Customer@123`) are public by
  design. Never deploy the seeded database with real data behind them —
  re-seed with your own credentials first.
- **Test payment keys in the repo.** The Razorpay keys in `render.yaml`
  and `.env.example` are test/demo values. Payments are simulated; do not
  substitute real gateway keys without a proper secrets setup.
- **Single-file SQLite.** One database file, one instance. There is no
  encryption at rest; protect the database file like any credential.
- **No HTTPS enforcement in-app.** TLS is provided by the hosting
  platform (Render provisions it). Do not expose the app over plain HTTP
  in production.

## Dependency security

- Dependencies are reviewed when changed.
- Dependabot checks npm packages and GitHub Actions monthly
  (`.github/dependabot.yml`); major-version upgrades are not automatic.
- CI runs `npm test` and `npm run build` on every push and pull request
  to `main`.

## What not to do

- Do not post credentials, database files, or customer data in issues,
  pull requests, or discussions.
- Do not test vulnerabilities against anyone else's deployment.
