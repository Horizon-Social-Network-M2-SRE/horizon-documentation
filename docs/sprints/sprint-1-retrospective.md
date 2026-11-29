# Sprint 1 retrospective (draft for 2 December 2026)

Draft written by the scrum master from the GitHub history. The team confirms, corrects and adds items during
the retrospective after the Milestone 2 presentation. Two or three actions become Sprint 2 stories.

## Numbers (29 November 2026, totals)

- Stories planned and done: see the live GitHub Project (Sprint = S1). Done at the time of writing: S1-01, S1-02,
  S1-03, S1-04, S1-08, S1-09, S1-10, S1-11 and S1-05 (web). Open: S1-05 (backend), S1-06 (typed client), S1-07
  (register), S1-10b (sign-in wiring).
- Commits on `main`: 108 in total, across the five repositories.
- Pull requests opened or merged: 21 in total. Reviews on other members' pull requests: 21 in total.
- Three of five members have commits in at least two repositories (exit gate: every member). The two others are
  on one repository so far.
- The per-member figures are shown at the retrospective itself, not in this document.

## What went well

- Cross-layer reviews found real problems before they reached `main`: an empty password hash accepted at login,
  a JWT secret with an unsafe default, logout not revoking the session, a refresh cookie path that did not match
  the gateway (see backend#6, #7, #8 and their reviews).
- Rulesets, templates and the Definition of Done made every pull request look the same: small commits with the
  issue number, one approval, rebase merge, required checks.
- The shared CI (S1-02) is used by the backend and the web, and scans and publishes the images (Trivy findings: 6 to 0
  on the backend, 10 to 0 on the web).
- Docker Compose with a gateway gives a one-command stack, tested by nine smoke tests in CI.

## What did not go well

- Pipeline work blocked everyone on day 1, and part of the team started late: S1-05 (backend) and S1-07
  (register) were still open on 29 November.
- Ownership was unclear on cards shared between layers (S1-05, S1-06): Trello showed one owner, GitHub another.
- The CI was believed broken for a day because the repository had never registered a workflow; a protection
  change let an auto-merge go through on a pull request with requested changes.
- Pull requests of 800 lines or more are hard to review well.
- Several commits carry a `Co-Authored-By: Claude` line without the matching AI note in the pull request.

## Actions proposed for Sprint 2 (to confirm)

1. One owner per card in Trello and GitHub, set at planning, and cross-layer stories split into one issue per
   repository.
2. Review within 24 hours, at least one review outside your layer per member per sprint, checked at the weekly
   check-in.
3. A pull request over 400 lines is split, or announced beforehand with a reason.
4. A short daily stand-up message in Discord (yesterday, today, blocker), starting on day 1.
5. Check auto-merge settings and protections before changing a ruleset.
6. One AI policy: keep the co-author line and fill the AI note, or remove the line, consistently.
