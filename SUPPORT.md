# Support — DEMO E-Commerce Store

## Getting help

- **Read the docs first:** `README.md` (quick start, features, deployment),
  `docs/PROJECT_ARCHITECTURE.md` (how it fits together),
  `docs/API_DOCUMENTATION.md` (endpoints), `docs/DATABASE_SCHEMA.md`
  (tables), `docs/RENDER_DEPLOYMENT.md` (hosting).
- **Running it locally:** see the README's [Local setup](README.md#local-setup)
  — Node.js 22+, `npm install`, `npm start`, <http://localhost:3000>.
- **Known limitations:** see the README's
  [Limitations](README.md#limitations) — payments are simulated, demo
  credentials are public by design, and the database is a single SQLite
  file. Those are properties of this demo, not bugs.

## Reporting a problem

Open a GitHub issue and include: app version, Node version, OS, exact steps
to reproduce, expected vs actual behaviour, and relevant logs. Screenshots
help.

**Do not include** real customer data, real database files, credentials,
or secrets in any issue. Use the demo dataset for reproduction steps.

## Security issues

Do **not** open a public issue for a vulnerability. Follow `SECURITY.md`
(private GitHub security advisory, or email
roventistechnologies@gmail.com).

## Private inquiries

For anything that should not be public, email
roventistechnologies@gmail.com.

## What support does not cover

- GST or tax advice. GST is configurable data (`GST_RATE`); passing tests
  are not statutory GST compliance. Validate tax treatment with a tax
  professional.
- Recovery of deleted data. The app never silently deletes data, but it
  cannot restore data you deleted outside the app. Keep backups of your
  SQLite file.
- Real payment gateway integration. This demo simulates Razorpay in test
  mode; wiring a live gateway is out of scope for this repository.
