# Sprint 1 review: content plan for the new design

For Firas, who redoes the design of the deck. The content below is the current version (v9 of the deck, 30 November 2026): keep the words and the numbers, change the look. Presentation: Wednesday 2 December 2026. Freeze: Tuesday 1 December at noon, rehearsal in the afternoon.

## Rules for the new design

- English, 24 slides at most, 16:9. Speaker notes are separate (kept below as "Speaker notes"); the slide itself carries less text than the notes.
- One style for all screenshots: all light or all dark app (Nesrine's are dark, Bougui's are light: pick one and ask the author to redo the other, or use a frame that hides the difference). Thin border, caption under each screenshot, 24 px or larger text so it reads from the back of the room.
- Screenshots live in the `screenshots/` folder of the project (file names below). Fake data only. Never use the mail screenshots (26 to 29), they show team email addresses.
- The numbers in the table below were counted on GitHub on 30 November: recount them on Tuesday at noon.
- Open items to show honestly (do not hide them): S1-05 backend hook (Bouchiba), Nesrine on one repository, Bouchiba's reviews, GHCR images still private.

## Numbers to refresh on Tuesday

| Number | Value on 30 Nov | Where to count |
| --- | --- | --- |
| Commits on main | 135 (Kais 59, Bougui 28, Firas 23, Bouchiba 13, Nesrine 12) | contributor graphs, `git log` |
| Merged pull requests | 24 (backend 7, web 10, infrastructure 3, documentation 3, .github 1) | GitHub |
| Reviews on others' pull requests | 37 (Kais 13, Nesrine 13, Firas 7, Bougui 4, Bouchiba 0) | GitHub search `reviewed-by` |
| Stories done | 11 of 12, plus S2-01 | GitHub Project |
| Backend tests | 106 (with MongoDB and Redis) | CI |
| Smoke tests | 9 | `make test` |
| Trivy fixable HIGH | backend 6 to 0, web 10 to 0 | CI image job |

## Slide 1: Horizon Social Network

- Section label: M2 Integration Project · Milestone 2
- Slide id in the current deck: `cover`
- Screenshots: none (text, table or diagram)

Text on the slide:

> Sprint 1 review: Foundations, 21 November to 2 December 2026
> Kais (scrum master) · Bouchiba (SRE / platform) · Firas (backend) · Bougui (backend) · Nesrine (web)
> 2 December 2026

Speaker notes:

Welcome. This is our Sprint 1 review for Milestone 2. Sprint 1 was about foundations: the GitHub organisation and its rules, the planning board, the backend skeleton and authentication, the shared CI, the local stack, and the first pieces of the web app. I will show the goal and whether we met it, the history of the sprint day by day, what each member did, what is special in how we worked, and a live demo of register, sign-in and sign-out in the browser.

## Slide 2: A user signs in from the browser against the containerised backend

- Section label: Sprint 1 · Goal
- Slide id in the current deck: `goal`
- Screenshots: none (text, table or diagram)

Text on the slide:

> Exit criterion | Status on 30 November | 
> Sign-in works from the browser against the backend in Docker Compose | Done: register, sign in, refresh, sign out rehearsed | 
> Every code repository has a green pipeline | Done: shared CI, checks required on main | 
> Every repository: visible history of small commits | Done: 135 commits, 24 merged pull requests | 
> Every member has commits in at least two repositories | 4 of 5: Nesrine is on the web repository only | 
> Demo cluster decided | Done: Floci EKS, ADR 0001 (reachable by the team: later sprint) |

Speaker notes:

Our goal for Sprint 1 was one end-to-end path: a user signs in from the browser against the containerised backend, with a green pipeline in every code repository. We rehearsed it on 30 November: register, sign-in, refresh, sign-out through the gateway. Four of the five exit criteria are fully met. The one gap is honest: four of the five members have commits in at least two repositories; Nesrine works in the web repository, and her next stories touch the backend contract. One story is still open: the backend pre-commit hook, S1-05.

## Slide 3: 11 of 12 stories done, plus one from Sprint 2

- Section label: Sprint 1 · Planned against done
- Slide id in the current deck: `progress`
- Screenshots: 
  - 54-project-sprints-view-update.jpg (Sprint 1 table)
  - 05-project-board-s1.jpg (board, optional)

Text on the slide:

> 11
> Done: S1-01 to S1-04, S1-06 to S1-11, plus S1-10b
> 1
> Open: S1-05, the backend pre-commit hook (web part done)
> +1
> S2-01 profile model, done ahead of schedule
> [image: GitHub Project table of Sprint 1 stories with status]
> GitHub Project, Sprint 1 table (live status is on the board)

Speaker notes:

Twelve story cards were planned for Sprint 1. Eleven are done and merged: the organisation, the charter, the shared CI, the backend skeleton, the OpenAPI contract and the typed client, register, login and logout, the Compose stack, the web shell and the sign-in and register wiring, and the questions to the professor. One is open: the pre-commit hook for the backend, whose web part is merged. We also finished S2-01, the profile model, ahead of schedule. Unfinished stories carry over first into Sprint 2.

## Slide 4: How the sprint unfolded

- Section label: History · Day by day
- Slide id in the current deck: `timeline`
- Screenshots: none (text, table or diagram)

Text on the slide:

> Date | What happened (pull requests in brackets) | 
> Sat 21 Nov | Planning. Organisation, 5 repositories, 3 teams, rulesets and templates created by script; 15 issues on the board | 
> Sun 22 – Mon 23 | Backend skeleton, profile model and authentication merged after cross-layer reviews (backend #6, #7, #8). First green CI. Professor’s answers: Floci EKS, Istio, PWA | 
> Tue 24 – Wed 25 | Web: commit checks and typed client (web #4, #5), Next.js shell with sign-in and register pages (web #6), Docker image on port 3000 (web #7). Team charter merged (docs #2) | 
> Thu 26 – Fri 27 | Docker Compose stack with gateway and 9 smoke tests (infra #3, #4). Web CI job (web #10). Required checks on main in backend and web | 
> Sat 28 | Shared Python and Node CI with image scan and GHCR (infra #7, backend #11, web #12) | 
> Sun 29 – Mon 30 | Swagger behind /api and OpenAPI v0 (backend #14, #15), register (backend #16), typed client (web #15), sign-in and register pages wired (web #14, #17). First rehearsal of the demo | 
> Tue 1 Dec · Wed 2 | Rehearsal on Compose · Sprint review and retrospective |

Speaker notes:

Here is the sprint day by day. We planned on Saturday 21 November and created the organisation by script. Over the first weekend the backend skeleton, the profile model and authentication were merged after reviews that found real security bugs, and the first CI run went green. The professor answered our questions the same days. In the middle of the week the web shell and its Docker image arrived, then the Compose stack with the gateway. On Saturday 28 Bouchiba’s shared CI landed. On the last weekend the OpenAPI contract, register, the typed client and the wired pages all merged, and we did a first rehearsal of the demo on Monday 30 November.

## Slide 5: One repository per deployable, one set of rules

- Section label: Engineering practice · Organisation (S1-03, Kais)
- Slide id in the current deck: `org`
- Screenshots: 
  - 01-github-org-repositories.jpg
  - 02-github-teams.jpg (optional)

Text on the slide:

> [image: GitHub organisation page listing five public repositories]
> github.com/Horizon-Social-Network-M2-SRE
> 5 public repositories
> backend, web, infrastructure, documentation, .github
> 3 teams + CODEOWNERS
> backend, web, platform request reviews automatically
> Created by script
> Teams, rulesets, labels, merge settings and templates: reproducible, reviewed like code

Speaker notes:

The code lives in one repository per deployable, plus infrastructure, documentation and the organisation’s .github repository. Repositories are public so rulesets work on the free plan, which the professor accepted. Three teams and CODEOWNERS mean every pull request automatically asks the right reviewers. The issue and pull request templates are inherited by every repository. The whole setup is a script in the .github repository, so it is reproducible and was reviewed like any other code.

## Slide 6: Nothing reaches main without a review and a green CI

- Section label: Engineering practice · Protected main
- Slide id in the current deck: `ruleset`
- Screenshots: 
  - 52-web-ruleset-required-checks.jpg
  - 03-github-ruleset-protect-main.jpg and 04-github-ruleset-pr-approval-rebase.jpg (optional)

Text on the slide:

> Pull request and 1 code-owner approval
> Stale approvals dismissed on every push
> Conversations resolved before merge
> Rebase merge only: every small commit stays visible
> No force push, no branch deletion
> Required checks: ci / test, container (backend); ci / lint, image build (web)
> [image: Web protect-main ruleset with the required status checks]
> Web ruleset: required status checks on main

Speaker notes:

Main is protected the same way in every repository. A pull request needs one approval from a code owner, and a new push dismisses earlier approvals, so a reviewer always approves the code that merges. Conversations must be resolved. We merge with rebase only, so each small commit stays visible. Force pushes and deletions are blocked. Backend and web also require their CI checks; after the shared CI arrived on 28 November we renamed the required checks in the same window. Commit messages are checked by commitlint: Conventional Commits with the issue number.

## Slide 7: One GitHub Project across all repositories

- Section label: Engineering practice · Planning
- Slide id in the current deck: `planning`
- Screenshots: 
  - 08-project-per-person.jpg
  - 22-trello-board.jpg
  - 42-trello-board-update.jpg (newer Trello)

Text on the slide:

> [image: GitHub Project view grouped by assignee]
> “Per person” view: who owns which story
> [image: Trello board with Sprint 1 to Sprint 5 lists]
> Trello mirror, with a progress comment per card
> Fields: Status, Sprint, Epic, Size · Views: Sprints, Board S1, Needs review, Per person, My items · Every story: acceptance criteria, owner, Trello link · Sprints 2 to 5 already planned, Sprint 2 and 3 assigned

Speaker notes:

Planning is one GitHub Project for all five repositories. Every story is an issue in the repository whose code it changes, with acceptance criteria, an owner, a sprint and an epic. The views answer the weekly questions: what is in review, who owns what, what is left. The Trello board mirrors it, and each card gets a dated comment when its story moves. Sprints 2 to 5 are planned, and every Sprint 2 and Sprint 3 card has its owners.

## Slide 8: One command starts the whole system

- Section label: Engineering practice · Local stack (S1-09, Kais)
- Slide id in the current deck: `stack`
- Screenshots: 
  - bougui-flow/1-stack-healthy-and-smoke-tests.png (5 containers healthy + 9 smoke tests)
  - nesrine-web/web-11-stack-tests.png (Windows run)
  - 34-demo-stack-api-ready.jpg (optional)

Text on the slide:

> Browser
> localhost:8080
> Gateway
> Traefik: same routes as the K8s Ingress
> web · Next.js
> / · image on port 3000
> api · FastAPI
> /api (prefix stripped), /ws
> MongoDB 7
> Redis 7
> make up-local · make test → 9/9 smoke tests pass, locally (Windows, Docker Desktop) and in CI · 5 containers healthy

Speaker notes:

The local stack mirrors production. The browser only talks to a Traefik gateway with the same routes as our future Kubernetes Ingress: slash goes to the web app, slash api to the FastAPI backend with the prefix stripped, and slash ws for the WebSocket. MongoDB and Redis have healthchecks and no host ports; only the gateway publishes a port, and it is configurable. make up-local builds and starts the five containers; make test runs nine smoke tests through the gateway, locally and in CI. Nesrine tested it on Windows and found a bug in the down command with the web profile, which is fixed.

## Slide 9: Skeleton, authentication, register and the API contract are on main

- Section label: Backend · Bougui and Firas (S1-04, S1-06, S1-07, S1-08)
- Slide id in the current deck: `backend`
- Screenshots: 
  - 37-backend-ci-green-on-main.jpg
  - 40-backend-prs-merged.jpg
  - 12-pr-backend7-skeleton.jpg (optional)

Text on the slide:

> Modular FastAPI skeleton
> Modules auth, users, connections, posts, feed, interactions · /health and /health/ready (MongoDB + Redis) · /metrics with route-template labels · non-root multi-stage image
> Authentication and register
> 15-minute JWT · single-use refresh token in an httpOnly cookie · logout ends the whole session · argon2 off the event loop · register with a unique lowercase email index (409 on duplicate)
> OpenAPI v0 and Swagger behind /api
> openapi.json is the contract the web client is generated from, checked by a test and by the web CI
> [image: First green backend CI run on main]
> First green CI run on main, 23 Nov
> 106
> tests with real MongoDB and Redis; they fail in CI if a service is down

Speaker notes:

The backend skeleton, authentication, register and the API contract are merged into main. Bougui wrote the skeleton, the auth flow and register; Firas, co-owner of the skeleton, reviewed it, fixed the bugs he found, and wrote the OpenAPI contract and the Swagger fix behind the gateway. The CI runs pytest against real MongoDB and Redis containers, and a container job checks the image starts, answers health, refuses to start without a JWT secret and runs as non-root. There are 106 tests, and integration tests fail instead of skipping when a service is down. The OpenAPI file is a contract: a test fails if it is stale, and the web repository checks its generated client against it.

## Slide 10: Reviews caught real security bugs before main

- Section label: Engineering practice · Cross-layer reviews
- Slide id in the current deck: `reviews`
- Screenshots: 
  - 15-review-backend8-changes-requested.jpg
  - 17-backend8-bougui-fixes.jpg
  - 18-review-backend8-approved.jpg
  - 16-review-backend8-points.jpg (optional)

Text on the slide:

> [image: Review requesting changes on the auth pull request]
> 1. Changes requested: default JWT secret in a public repo, logout left the session alive
> [image: Author reply listing the fixes, with five new commits]
> 2. Fixed: one commit per point, each with a test
> [image: Approval after local verification]
> 3. Approved after re-running the tests locally
> Firas’s second review then found 6 more: an empty password hash could log in, a refresh racing logout revived the session, 500s were missing from metrics… All fixed, each with a test.

Speaker notes:

Our review loop on the authentication pull request. First review: changes requested, including a default JWT secret in a public repository, which would let anyone forge tokens. The author fixed every point in its own commit with a test, and the approval came after re-running the tests locally. Then Firas reviewed the whole branch and found six more bugs, the worst being that an empty password hash could log in with the dummy password. That is what cross-layer review is for.

## Slide 11: A second review found six more bugs

- Section label: Engineering practice · Firas’s review of the skeleton
- Slide id in the current deck: `reviews2`
- Screenshots: 
  - 49-review-firas-backend7-changes-requested.jpg
  - 50-review-firas-backend7-security-findings.jpg
  - 51-firas-fixes-one-commit-per-point.jpg
  - 41-review-nesrine-web7-approved.jpg and 55-review-nesrine-infra3-approved.jpg (reviews that ran the code)

Text on the slide:

> [image: Firas requests changes on the backend skeleton]
> 1. Changes requested by the co-owner
> [image: Security findings listed in the review]
> 2. Findings: an empty password hash could log in; a refresh racing a logout revived the session
> [image: Fix commits, one per review point]
> 3. Fixed: one commit per point, each with a test
> The same habit on every layer: Nesrine tested the Docker image and the Compose stack on Windows before approving, and Firas ran the register page against the real stack before approving it.

Speaker notes:

Firas, who co-owns the backend skeleton, reviewed it after it was written and found six more problems. The worst one: a user with an empty password hash could log in with the dummy password. Another: a refresh request racing a logout could bring the session back to life. Each point was fixed in its own commit with a test. This habit, review by running the code and not only reading it, is shared by the whole team: Nesrine tested the image and the stack on Windows, and Firas ran the register page against the real stack.

## Slide 12: Web shell: sign-in and register, mobile first

- Section label: Web app · Nesrine (S1-10) with Kais (S1-05, S1-06)
- Slide id in the current deck: `web`
- Screenshots: 
  - nesrine-web/web-01-signin.png
  - nesrine-web/web-02-register.png
  - nesrine-web/web-03-signin-phone.png
  - nesrine-web/web-04-register-phone.png
  - nesrine-web/web-06-register-staff.png (and web-05, web-07 for the other user types)
  - nesrine-web/web-08-validation-email.png

Text on the slide:

> [image: Sign-in page, desktop]
> [image: Register page, desktop]
> [image: Sign-in page at phone width]
> [image: Register page at phone width]
> [image: Register form for a staff member with the role field]
> [image: Validation error on the email field]
> Desktop and phone layouts · a field per user type (Major, Role, Speciality) · validation errors
> Done by Nesrine
> Next.js App Router shell, sign-in and register pages, authenticated layout (web #6) · CI lint and type-check job (web #10) · sign-in wired to the API with TanStack Query and Vitest (web #14) · tested the image and the stack on Windows, found the down bug (infra #6)
> Ready around it
> Commit checks with Husky + commitlint (web #4) · typed API client from OpenAPI (web #15) · web image on port 3000 (web #7)

Speaker notes:

The web shell is Nesrine’s S1-10: sign-in and register pages with a field per user type, an authenticated layout, mobile first. She also added the lint and type-check job, wired the sign-in to the real API with TanStack Query and a first Vitest test, and tested our Docker image and the Compose stack on Windows, which found a bug in the stack script that is now fixed. Around it, Kais set up the commit checks, the typed API client and the Dockerfile. The access token stays in memory and the refresh token is an httpOnly cookie.

## Slide 13: Register and sign in from the browser

- Section label: Web app · Wired to the real API
- Slide id in the current deck: `web2`
- Screenshots: 
  - nesrine-web/web-12-signin-wrong-password.png
  - nesrine-web/web-13-feed-signed-in.png
  - bougui-flow/2-register-page-filled.png
  - bougui-flow/3-register-success-signed-in.png
  - bougui-flow/6-register-duplicate-email-409.png

Text on the slide:

> [image: Sign-in page showing the real 401 message after a wrong password]
> Wrong password: one message, never says which field
> [image: Feed page after a real sign-in with the header and Sign out]
> After a real sign-in: authenticated layout
> The flow
> register (201) → automatic sign-in → feed → sign out. 409 if the email exists, 422 with the server’s message
> Tokens
> Access token in memory only · refresh token httpOnly cookie on /api/auth
> Typed end to end
> Client generated from openapi.json; CI fails if it drifts
> Sign-in: Nesrine (web #14) · typed client: Kais (web #15) · register page: Firas (web #17) · register endpoint: Bougui (backend #16)

Speaker notes:

This is the part the demo shows. Nesrine wired the sign-in page: form-encoded login, the access token kept in memory only, one error message whether the password or the email is wrong. Kais generated the typed client from the OpenAPI file, and a CI check fails if it drifts from the backend. Firas wired the register page to Bougui’s endpoint: register, automatic sign-in, then the feed, with clear messages for a duplicate email or a refused field. Three people on two layers, four small pull requests, all reviewed by someone else.

## Slide 14: Reusable CI for every repository

- Section label: Platform and SRE · Bouchiba (S1-02, S1-05)
- Slide id in the current deck: `platform`
- Screenshots: 
  - bouchiba-platform/platform-01-workflow-run.png
  - bouchiba-platform/platform-02-pr.png (full page: crop the top)
  - bouchiba-platform/platform-03-ghcr-packages.png
  - Do NOT use platform-04 (it is Kais's review, not Bouchiba's)
  - More to come from Bouchiba: hook rejecting a bad commit message, his review of infrastructure#6

Text on the slide:

> Python and Node workflows (infrastructure #7, merged)
> Python: ruff, pytest with MongoDB and Redis, gitleaks. Node: lint, test, build, gitleaks. Then the image is built, scanned with Trivy and pushed to GHCR (sha-<commit> and main) only after every job passed
> Used by backend and web (#11, #12, merged)
> Required checks renamed to ci / test and ci / lint. Trivy fixable HIGH findings: backend 6 to 0, web 10 to 0 (pip and npm removed from the runtime images)
> Tested before merging
> actionlint, fixture apps, and two probe runs against the unmerged branch: every check passed on real runners
> Still to do
> Backend commit checks, S1-05 (backend #2) · images still private in GHCR · review of a teammate’s PR
> [image: Green run of the reusable CI workflow on main]
> [image: horizon-web and horizon-backend images published in GHCR]
> Green run of the reusable workflow on main (1 min 31 s) · images published in GHCR by the workflow

Speaker notes:

Bouchiba built S1-02: two reusable workflows in horizon-infrastructure, one for Python and one for Node, that every code repository now calls instead of copying a pipeline. They run the linters, the tests, a secret scan and an image build with a vulnerability scan, and push the scanned image to GHCR. He tested them on fixture apps and on two probe runs before we merged, and the backend and web repositories now use them, with their required checks renamed. The workflow run shown was triggered by the merge push. Still open: the backend pre-commit hook (S1-05), making the images public, and his first review of a teammate’s pull request. Next for platform: local Prometheus in Compose, SLO drafts, then Helm, Istio and dashboards.

## Slide 15: Five members, five layers, one flow

- Section label: Team · Who did what
- Slide id in the current deck: `members`
- Screenshots: none (text, table or diagram)

Text on the slide:

> Kais
> Scrum master, web, docs, platform
> Organisation, rulesets and templates (S1-03) · charter and Definition of Done · Compose stack and gateway (S1-09) · web Dockerfile, commit checks, typed client · 13 reviews, 11 merged PRs
> Bougui
> Backend
> Skeleton (S1-04) · login, refresh, logout (S1-08) · profile model (S2-01) · register (S1-07) · metrics · 4 merged PRs, 28 commits
> Firas
> Backend
> Co-owner of the skeleton: second review with 6 findings and their fixes · OpenAPI v0 (S1-06) · Swagger behind the gateway · register page in the web · 3 merged PRs, 7 reviews
> Nesrine
> Web
> Next.js shell, sign-in and register pages (S1-10) · sign-in wired with TanStack Query and Vitest · CI lint job · tested image and stack on Windows · 13 reviews
> Bouchiba
> SRE / platform
> Reusable Python and Node CI with Trivy, gitleaks and GHCR (S1-02) · used by backend and web · Trivy findings 6 to 0 and 10 to 0 · 3 merged PRs · backend hook (S1-05) in progress
> Counts from GitHub on 30 November: commits on main and pull requests merged. Every merged pull request has an approval from another member.

Speaker notes:

Here is who did what, from the GitHub history. Kais organised the sprint and built the organisation, the rules, the Compose stack and the glue on the web side. Bougui built the backend core: the skeleton, authentication, the profile model and register. Firas co-owns the skeleton, found six more bugs in a second review, wrote the OpenAPI contract and the Swagger fix, and wired the register page. Nesrine built the web shell and the sign-in, and tested everything on Windows. Bouchiba built the shared CI that every repository now uses. Every merged pull request has an approval from a member other than the author.

## Slide 16: Commits, pull requests and reviews per member

- Section label: Team · Contributions
- Slide id in the current deck: `contrib`
- Screenshots: none (text, table or diagram)

Text on the slide:

> Member | Role | Commits | Repositories | PRs merged | Reviews given | 
> Kais | Scrum master, web, docs, platform | 59 | 5 | 11 | 13 | 
> Bougui | Backend | 28 | 2 | 4 | 4 | 
> Firas | Backend | 23 | 2 | 3 | 7 | 
> Nesrine | Web | 12 | 1 | 3 | 13 | 
> Bouchiba | SRE / platform | 13 | 3 | 3 | 0 | 
> GitHub on 30 November: commits on main, merged pull requests (24 in total), reviews on other members’ pull requests · Target: every member commits under their own account in at least two repositories and reviews outside their layer. Gaps: Nesrine is on one repository; Bouchiba has not reviewed yet.

Speaker notes:

These numbers come straight from GitHub on 30 November: commits on the main branches, merged pull requests and reviews given on other members’ pull requests. The professor checks authors, frequency and size of commits per repository. Four of five members commit in at least two repositories. Two gaps we know about and will fix in Sprint 2: Nesrine works only in the web repository, and Bouchiba has built the CI but has not reviewed a teammate’s pull request yet. Refresh these numbers on the day.

## Slide 17: Small commits, visible in every repository

- Section label: History · Commits per author and repository
- Slide id in the current deck: `history`
- Screenshots: 
  - 47-contributors-backend.jpg
  - 48-contributors-web.jpg
  - 44-contributors-infrastructure.jpg

Text on the slide:

> [image: Contributor graph of the backend repository]
> horizon-backend
> [image: Contributor graph of the web repository]
> horizon-web
> [image: Contributor graph of the infrastructure repository]
> horizon-infrastructure
> Rules we follow
> One branch per issue · Conventional Commits with the issue number · small commits, rebase merge · --force-with-lease only
> A note on the graph
> A contributor named “claude” appears in some graphs: the commit authors are the members; the name comes from a Co-Authored-By line added by the AI tool (next slides)

Speaker notes:

These are GitHub’s own contributor graphs, so they show commits per author and per repository, not our summary. Each member works on a branch per issue, with small Conventional Commits that carry the issue number, and we merge with rebase so every commit stays visible. One thing you may notice: a contributor called claude appears in some graphs. All those commits are authored by team members; GitHub counts the Co-Authored-By line that the AI tool adds to a commit message as a second contributor. We explain our AI use on the next slides.

## Slide 18: Six things we are proud of

- Section label: What is special · Our own choices
- Slide id in the current deck: `special`
- Screenshots: none (text, table or diagram)

Text on the slide:

> Reviews that run the code
> Reviewers run the stack and the tests before approving. They found a default JWT secret, an empty hash that could log in, and a session revived by a race
> One CI for every repository
> Reusable workflows: lint, tests, secret scan, image build, vulnerability scan, then push. Trivy findings 6 to 0 and 10 to 0
> A contract that cannot drift
> openapi.json checked by a backend test; the web client is generated from it and a CI check fails if they differ
> Local stack = production routes
> Traefik gateway with the Ingress routes, one port, nine smoke tests; the refresh cookie path is the same as in the cluster
> Secure by default
> argon2, single-use rotating refresh token, access token only in memory, non-root images, no secret in the repository
> The organisation is code
> Teams, rulesets and templates created by a reviewed script; ADRs and a decisions log record every choice

Speaker notes:

Six things that are ours. First, our reviews run the code, and that found real security bugs. Second, Bouchiba’s shared CI gives every repository the same pipeline, including a vulnerability scan; the scan took our images from six and ten fixable high findings to zero. Third, the OpenAPI file is a contract: a backend test and a web CI check keep both sides in step. Fourth, the local stack uses the same routes as the future Kubernetes Ingress, so what we demo is what we will deploy. Fifth, security choices from the start: argon2, a single-use refresh token, the access token only in memory. Sixth, even the GitHub organisation is created by a script that we review like code, and every decision is an ADR or a log entry.

## Slide 19: We use AI and every member can explain their code

- Section label: Responsible AI use
- Slide id in the current deck: `ai`
- Screenshots: none (text, table or diagram)

Text on the slide:

> AI tools (Claude Code) help draft code, tests and documentation
> Every pull request has an AI note and the Definition of Done line “I can explain every line of this change”
> Nothing merges without a review by another member who runs it
> Tests and CI decide, not the tool: 106 backend tests, linters, scans
> Co-Authored-By lines appear in some commits; the author is always a member
> Our rule for Sprint 2
> One policy for everybody: keep the co-author line and fill the AI note, or remove the line, consistently
> What we check
> Reviews found AI-written and human-written bugs alike: the review process is what protects quality

Speaker notes:

The project brief allows AI tools as long as each member can explain what they submit. We use Claude Code to draft code, tests and documentation. Every pull request carries an AI note, and the Definition of Done includes the line “I can explain every line of this change”. Nothing merges without another member reviewing it, ideally by running it, and the tests and CI decide, not the tool. Some commits carry a Co-Authored-By line, which explains the contributor called claude in the graphs; the author is always a member. For Sprint 2 we agreed to apply one policy everywhere.

## Slide 20: What we decided in week 1

- Section label: Decisions · With the professor’s answers
- Slide id in the current deck: `decisions`
- Screenshots: 
  - 30-gdoc-decisions-9.jpg
  - 31-gdoc-decisions-11-14.jpg

Text on the slide:

> Demo cluster: Floci EKS (k3s)
> Emulated EKS on a team laptop; live or recorded demo accepted · ADR 0001
> Istio is required
> Minimal profile, sidecars on web, api and worker; Traefik stays the ingress · ADR 0002
> The PWA is the mobile app
> Required now, no longer an optional extra
> Modular monolith accepted
> One FastAPI service with modules, plus a Celery worker
> [image: Planning document decisions table updated for Istio and the Floci EKS demo cluster]
> Plan updated: decisions log, ADRs and the shared planning document

Speaker notes:

We asked the professor our week-1 questions and recorded the answers. The demo cluster is an EKS cluster emulated by Floci, with k3s underneath, and a live or recorded demo is fine. Istio is required, so it moves from the cut list into Sprint 4 with a minimal profile. The PWA counts as the mobile app, so it is required. The modular monolith with a separate Celery worker is accepted. Each decision is an ADR or an entry in the decisions log, and the planning document was updated.

## Slide 21: Seven problems, and what we changed

- Section label: Challenges · What we learned
- Slide id in the current deck: `challenges`
- Screenshots: none (text, table or diagram)

Text on the slide:

> Problem | What we did | 
> Backend CI never ran: no workflow was registered in the repository | Merging the workflow into main registered it; first run green; jobs now required | 
> Security bugs in auth (default JWT secret, empty hash login) | Caught in review, one commit and one test per bug before main | 
> An auto-merge fired while protection was off for a test | Required checks on main; check auto-merges before touching protection | 
> Stacked pull requests: after a rebase merge their commits had new hashes and conflicted | Rebase with --onto and --force-with-lease; we now merge the base first and retarget | 
> Renaming required checks would block every pull request | Renamed in the same window as the shared CI merge; callers re-run first | 
> Some members started late; two stories had no pull request until the last days | Daily nudges, a clear list per person, work pulled forward; actions for Sprint 2 | 
> Ports 27017 and 8080 taken; Windows down left the web container | Only the gateway publishes a port, configurable; --profile "*" on down, clean and logs |

Speaker notes:

Seven problems we hit and what we changed. The backend CI never ran because GitHub had never registered a workflow in that repository. Reviews caught security bugs before they reached main. While testing the CI problem, protection was briefly turned off and a pending auto-merge fired; we now check auto-merges first. With stacked pull requests, a rebase merge gives the commits new hashes, so the next pull request conflicts; we rebase onto main and merge the base first. Renaming the required checks had to be done in the same window as the shared CI. Some members started late, so we nudged daily and pulled work forward. And a port conflict and a Windows bug in the stack script led to two small fixes.

## Slide 22: From one command to a signed-in user

- Section label: Live demo
- Slide id in the current deck: `demo`
- Screenshots: 
  - bougui-flow/1 to 6 (the flow in six steps)
  - nesrine-web/web-13-feed-signed-in.png
  - Recording of the rehearsal (to be made on Tuesday 1 December)

Text on the slide:

> # 1. start the stack (gateway, api, MongoDB, Redis, web)
> COMPOSE_PROFILES=web make up-local
> # 2. smoke tests through the gateway
> make test
> # 3. in the browser: http://localhost:8080
> register → feed → sign out → sign in
> # 4. the same flow with curl: login, refresh, logout
> Rehearsed on 30 November
> 5 containers healthy · 9/9 smoke tests · register 201, duplicate 409 · login 200 with an httpOnly cookie · refresh 200, old token 401 · logout 204 · /api/docs 200
> If something breaks
> Demo user created in MongoDB (tested), curl commands, then a recorded run

Speaker notes:

The demo runs the real stack. One command starts the gateway, the api, MongoDB, Redis and the web app; make test runs the nine smoke tests. Then in the browser we register a user, land on the feed, sign out and sign in again. We repeat the flow with curl to show the tokens: the access token in the body, the refresh token only as an httpOnly cookie, rotation on refresh, and the old refresh token refused. We rehearsed all of it on 30 November, including the fallback user created in MongoDB. If anything fails live, we play the recording.

## Slide 23: What went well, what did not, what we change

- Section label: Retrospective
- Slide id in the current deck: `retro`
- Screenshots: none (text, table or diagram)

Text on the slide:

> Went well
> Reviews that run the code
> Rulesets and the Definition of Done
> Shared CI with image scan
> One-command stack
> Did not go well
> Pipeline work blocked everyone on day 1
> Late starts; pull requests in the last days
> One owner in Trello, another in GitHub
> Pull requests of 800 lines
> Actions for Sprint 2
> One owner per card, one issue per repository
> Review within 24 hours; one review outside your layer each
> Split pull requests over 400 lines
> Daily stand-up message from day 1
> One AI policy for everybody
> Draft from the GitHub history; the team confirms the actions in the retrospective after this review (documentation repository, docs/sprints).

Speaker notes:

The retrospective draft, written from the GitHub history. It went well: reviews that run the code, the rulesets and the Definition of Done, the shared CI, and the one-command stack. It did not go well: the pipeline blocked everyone on day one, some members started late so pull requests arrived in the last days, ownership differed between Trello and GitHub, and a few pull requests were too big to review well. The actions for Sprint 2: one owner per card and one issue per repository, a review within 24 hours with at least one review outside your layer per member, split pull requests over 400 lines, a daily stand-up message, and one AI policy. The team confirms these in the retrospective that follows.

## Slide 24: Carry over, then profiles and connections

- Section label: Next
- Slide id in the current deck: `next`
- Screenshots: none (text, table or diagram)

Text on the slide:

> Carry over first
> S1-05 backend pre-commit hook · Bouchiba
> Refresh at startup and route guard in the web · Nesrine
> Replace the hand-made auth types · Nesrine
> Document the 401 errors in the contract · Firas
> Make the GHCR images public · Kais, Bouchiba
> Sprint 2: profiles and connections
> Profile view and edit, user search · Bougui, Firas, Bouchiba
> Connections: send, accept, reject · Bougui, Kais
> Web: profile, search and connection pages · Nesrine, Kais
> OpenAPI v1 · Firas, Nesrine
> Local Prometheus and first SLO drafts · Bouchiba
> Sprint 3: posts and feed
> A post reaches a connection’s feed in under 2 seconds
> Celery worker, Redis feed, WebSocket · Firas, Bougui
> Delivery-time metric and measurement · Bouchiba
> Live feed in the web · Nesrine, Kais
> Sprints 2 and 3 are assigned on the board. Thank you, questions welcome.

Speaker notes:

Next: the few unfinished Sprint 1 items carry over first: the backend pre-commit hook, the refresh call and route guard in the web, replacing the hand-made auth types with the generated ones, documenting the 401 errors in the contract, and making the images public. Sprint 2 delivers profiles for the three user types, search, connection requests, local Prometheus with the first SLO drafts and the mobile-first layout. Sprint 3 aims at the headline requirement: a post reaching a connection’s feed in under two seconds. Sprints 2 and 3 are already assigned on the board. Thank you, questions welcome.

## Design asks

- The stack slide has a diagram (browser, gateway, web, api, MongoDB, Redis): redraw it in the new style, with the routes "/" to web, "/api" to api (prefix stripped), "/ws" to api.
- The timeline slide (4) is a table of dates: a horizontal timeline with the seven dates would be better.
- Members slide (15): one card per member with a photo or initials, three keywords and the numbers.
- Keep the demo slide (22) dark and very light on text: it stays on screen while we use the terminal and the browser.

## What is still missing (content)

- Firas: pytest 106 passed, /api/docs with Authorize, the register route in the OpenAPI (his own screenshots).
- Bougui: the /metrics counters, pytest, his backend#16 page, one review he wrote; the refresh cookie in the browser dev tools.
- Bouchiba: the pre-commit hook rejecting a bad commit message (backend#2), his review of infrastructure#6, the stack on his machine.
- Nesrine: a clean Vitest screenshot (no local path), the feed at phone width, a review outside the web.
