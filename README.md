# horizon-documentation

Planning, process and design documentation for **Horizon Social Network**, the M2 integration
project (software development, DevOps and SRE).

Horizon is a small social network for the Horizon community (students, staff and teachers):
profiles, sign-in, search, connections, plain-text posts, a near-real-time news feed, likes,
shares and comments.

## Repositories

| Repository | Contents | Owners |
| --- | --- | --- |
| [horizon-backend](https://github.com/Horizon-Social-Network-M2-SRE/horizon-backend) | FastAPI modular backend and Celery worker | Firas, Bougui |
| [horizon-web](https://github.com/Horizon-Social-Network-M2-SRE/horizon-web) | Next.js web app (mobile-first, optional PWA) | Nessrine, Kais |
| [horizon-infrastructure](https://github.com/Horizon-Social-Network-M2-SRE/horizon-infrastructure) | Reusable CI, Compose, Helm, observability, SLOs, runbooks | Bouchiba |
| horizon-documentation (this repository) | Charter, process, ADRs, decisions, sprint notes | Kais |
| [.github](https://github.com/Horizon-Social-Network-M2-SRE/.github) | Organisation profile, shared issue and pull request templates, org setup script | Kais |

## Contents

| Path | What it holds |
| --- | --- |
| [docs/team-charter.md](docs/team-charter.md) | Team, roles, working agreements, communication, cadence |
| [docs/process/definition-of-ready-and-done.md](docs/process/definition-of-ready-and-done.md) | Definition of Ready and Definition of Done |
| [docs/process/commits-and-reviews.md](docs/process/commits-and-reviews.md) | Branches, Conventional Commits, pull requests, reviews |
| [docs/process/github-project.md](docs/process/github-project.md) | Organisation-level GitHub Project: fields, views, issue hierarchy |
| [docs/decisions-log.md](docs/decisions-log.md) | Closed decisions with fallbacks, answers from the professor |
| [docs/adr/](docs/adr/) | Architecture decision records (Floci EKS demo cluster, Istio) |
| [docs/questions-for-the-professor.md](docs/questions-for-the-professor.md) | Week 1 questions to the professor |

The full project plan lives in the shared Google Doc *Horizon Social Network — Project Planning
Document*. This repository holds the parts that change with the code and must stay versioned.

## Web app (horizon-web)

[horizon-web](https://github.com/Horizon-Social-Network-M2-SRE/horizon-web) is the browser client.
It uses Next.js 16.4, React 19.3, TypeScript 5.9 and Tailwind CSS 4.3, with Node.js 22 or later.

| Route | Page |
| --- | --- |
| `/` | Landing page with a join form |
| `/login` | Sign-in (email and password, or Google when the API has it configured) |
| `/register` | Account creation (student, staff or teacher); `/register/google` after Google |
| `/feed` | Signed-in feed (an empty placeholder for now) |

The app never calls the API directly. Every call goes to `/api` on the same origin. The gateway
sends `/api/*` to the API and `/` to the web app. The typed client is generated from the backend
OpenAPI contract (`npm run api:sync`, then `npm run api:generate`).

### Run it

Dev mode, in `horizon-web`:

```bash
npm install
npm run dev   # http://localhost:3000
```

The pages render, but sign-in and register fail: nothing answers `/api` on port 3000. For those,
run the full stack with Docker, from `horizon-infrastructure`, with `horizon-backend` and
`horizon-web` checked out next to it:

```bash
COMPOSE_PROFILES=web bash scripts/stack.sh up-local   # then http://localhost:8080
```

Options and other commands: see the
[horizon-infrastructure README](https://github.com/Horizon-Social-Network-M2-SRE/horizon-infrastructure).

### Sign-in

- The access token stays in memory only: never in localStorage, sessionStorage or a JS cookie.
- The refresh token is an httpOnly cookie on `/api/auth`, set by the API.
- Login posts a form-encoded body (OAuth2 password form): `username` is the email.
- After a reload, signed-in pages trade the refresh cookie for a new access token, or go to `/login`.

### Checks

- Locally: `npm run lint`, `npm run build`, `npm test` (Vitest).
- CI: `web-ci` (shared lint, test, build, gitleaks, image scan and push), `api-client` (client
  matches the backend contract), `docker` (image serves on port 3000 as non-root), `commitlint`.
- Commits: Conventional Commits with the issue number, checked by Husky and commitlint locally and
  in CI. See [docs/process/commits-and-reviews.md](docs/process/commits-and-reviews.md).

## Contributing

Same rules as every Horizon repository: one issue per branch, Conventional Commits with the
issue number, a pull request reviewed by someone outside your layer. See
[docs/process/commits-and-reviews.md](docs/process/commits-and-reviews.md).
