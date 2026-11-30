# Sprint 1 demo script (Milestone 2, Wednesday 2 December 2026)

About 7 minutes. Rehearsal on Tuesday 1 December: the script must work end to end on Docker Compose, with the
Wi-Fi of the room switched off. Build the images once with the network on (`up-local` downloads pip and npm
packages), and switch the Wi-Fi off only after the stack has started.

## Before the demo (10 minutes earlier)

```bash
cd horizon-infrastructure
COMPOSE_PROFILES=web bash scripts/stack.sh up-local   # builds api and web from ../horizon-backend and ../horizon-web
bash scripts/stack.sh test                             # 9 smoke tests must pass
```

- Repositories side by side (`horizon-backend`, `horizon-web`, `horizon-infrastructure`), all on `main`, pulled.
- Open in tabs: http://localhost:8080 (change the port if `GATEWAY_PORT` is set in `.env`), the GitHub Project board,
  a green Actions run, the `/api/docs` page.
- Have a terminal ready in `horizon-infrastructure`, and a second one for the `curl` commands.

## Steps

| # | Say / show | Command or page | Expected |
| --- | --- | --- | --- |
| 1 | One command starts the whole stack behind a gateway | `bash scripts/stack.sh ps` | 5 containers, all `healthy`: gateway, web, api, mongo, redis |
| 2 | Smoke tests through the gateway | `bash scripts/stack.sh test` | "All smoke tests passed" |
| 3 | The web app, mobile first | http://localhost:8080 | The landing page of the new Horizon design (web#19), then Join or Create an account; show the register page with the three roles |
| 4 | Register | Register page, or the fallback below | Account created |
| 5 | Sign in from the browser | Sign-in page | Lands on the authenticated layout |
| 6 | Same flow at the API level: login, refresh, logout | `curl` commands below | Access token in the body, refresh token only as an httpOnly cookie, old refresh token rejected after use |
| 7 | The API contract | http://localhost:8080/api/docs | Swagger UI behind `/api`, Authorize works |
| 8 | The pipeline | Green run of the shared workflow, required checks on `main` | `ci / lint`, `ci / test`, `ci / secrets`, `ci / image`, `container` |
| 9 | How we worked | GitHub Project board, one merged PR with its cross-layer review | Reviews outside each layer |

## API commands (step 6)

```bash
BASE=http://localhost:8080/api
curl -s -i -X POST $BASE/auth/login -d 'username=demo@horizon.example&password=Demo-pass-123' -c jar.txt | head -20
cp jar.txt old-jar.txt                                        # keep the first refresh token
curl -s -X POST $BASE/auth/refresh -b jar.txt -c jar.txt      # new access token, rotated refresh cookie
curl -s -o /dev/null -w '%{http_code}\n' -X POST $BASE/auth/refresh -b old-jar.txt   # expected 401: single-use token
curl -s -i -X POST $BASE/auth/logout -b jar.txt
```

Check at the rehearsal that `curl` sends the `Secure` cookie to `http://localhost` (recent versions do). If not,
show the same calls in the browser dev tools or in Swagger UI.

## Fallback: if register fails during the demo

Register and the web sign-in are merged (backend#16, web#17): step 4 uses the register page. This fallback is only a backup.

Create the demo user directly in MongoDB, hashed with the same argon2 function as login:

```bash
cd horizon-infrastructure
HASH=$(docker compose exec -T api python -c "from app.auth.security import hash_password; print(hash_password('Demo-pass-123'))")
docker compose exec -T mongo mongosh horizon --quiet --eval "db.users.insertOne({email:'demo@horizon.example', passwordHash:'$HASH', firstName:'Demo', lastName:'User', userType:'student', major:'Computer Science'})"
```

This fallback was run on 30 November (the user logs in, 200). If it is ever used, say it plainly: the account was
created by hand because register did not work. If the web pages fail, do steps 4 to 6 with the `curl` commands above
and show the screenshots of the pages.

## If something breaks

| Problem | Fix |
| --- | --- |
| Port 8080 already used | Set `GATEWAY_PORT=8088` in `.env`, then `bash scripts/stack.sh down` and `up-local` |
| `make up` gets a 403 from GHCR | Use `up-local` (images are built locally) |
| A container is unhealthy | `bash scripts/stack.sh logs`, then `down` and `up-local` again |
| Everything fails | Show the recorded rehearsal and the CI screenshots |

Record the rehearsal on Tuesday (screen recording): it is the last fallback.

## Rehearsal log

**Rehearsal 1, Sunday 30 November 2026** (Windows, Docker Desktop, `COMPOSE_PROFILES=web`, gateway on port 8088,
`main` of the three repositories after backend#16 and web#17).

| Step | Result |
| --- | --- |
| `up-local` then `ps` | 5 containers `healthy` |
| `stack.sh test` | 9 smoke tests passed |
| Register (API) | 201 with `UserMe` (no password, no hash); same email in capitals: 409 |
| Register from the web page (teacher with a speciality) | account created, signed in automatically, lands on `/feed` |
| Login | 200, refresh token only as a cookie: `HttpOnly; Secure; SameSite=strict; Path=/api/auth` |
| Refresh | 200; the old refresh token is then refused with 401 |
| Logout | 204; the Sign out button of the web app goes back to `/login` |
| `/api/docs` and `/api/openapi.json` | 200 |
| MongoDB | `users` has the `email_unique` index; documents have no plain password |
| Fallback user created in MongoDB | login 200 |

Rehearsal 2, 30 November, after web#19 (new design) and infrastructure#9: `up-local` and `stack.sh test` pass, 9 smoke tests including "web serves the landing page" (`/` answers 200 with the landing page, no longer a redirect). The earlier screenshots show the old design.

`curl` sends the `Secure` cookie to `http://localhost` without any option. Not yet done: the same run with
the Wi-Fi off, and the screen recording.

**Rehearsal 3, Monday 30 November 2026** (after web#19, #21, #23, #25, backend#18 and infrastructure#11: new design, header with a real Sign out, session restore, Google sign-in code, `main` of the three repositories, stack rebuilt from scratch).

| Step | Result |
| --- | --- |
| `up-local` then `ps` | 5 containers `healthy` |
| `stack.sh test` | 9 smoke tests passed |
| Pages `/`, `/login`, `/register`, `/feed` | 200; the landing page has "Meet your campus" and "Join Horizon" |
| Google sign-in off (no client configured) | `GET /api/auth/google` returns `{"enabled": false}` (the button is hidden); `/api/auth/google/start` redirects to `/login?error=google_unavailable` |
| Register teacher (API) and the same email in capitals | 201, then 409 |
| Login | 200, refresh cookie `HttpOnly; Secure; SameSite=strict; Path=/api/auth` |
| Refresh with the cookie only (what the session gate does after a reload) | 200; the old refresh token then gets 401 |
| Logout, then refresh | 204, then 401 |
| `/api/docs` | 200 |

Browser run (Chrome, 1440 px, with the browser extension): landing page, Join as Teacher, the register page opens with Teacher selected and no Google button, account created and signed in automatically on /feed (header with the logo and Sign out), reload of /feed keeps the session, Sign out goes to /login ("Welcome back." not clipped) and /feed then redirects to /login, sign-in with the same account lands on /feed. Screenshots: screenshots/new-design (57 to 60). Still to do: the screen recording and the phone width.
