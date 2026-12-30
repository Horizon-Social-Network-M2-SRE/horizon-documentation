# Sprint 3 demo script (live feed and measured delivery)

About 7 minutes. Rehearsed on 2026-12-24 (S3-14, documentation#12): see the log below.

## Before the demo

Set `COMPOSE_PROFILES=web` in `horizon-infrastructure/.env` (without it, no web app is started). The
measure needs Python 3.11 or later with `pip install websockets`, and infrastructure#23 on `main`.

```bash
cd horizon-infrastructure
bash scripts/stack.sh env             # creates .env if it does not exist yet
bash scripts/measure-delivery.sh 20 30 | tee /tmp/measure-delivery.txt   # keep the output for step 6
bash scripts/stack.sh up-local        # api, worker, web, mongo, redis, gateway, prometheus, grafana
bash scripts/stack.sh test            # smoke tests must pass
```

- Run the measure **before** the demo, never during it: it rebuilds the images, restarts the api and
  lifts the rate limits while it runs. It puts the default limits back when it ends; `up-local` does the
  same if it was interrupted.
- The worker must be running (`docker compose ps` shows `worker` healthy). If it is not, set
  `FANOUT_MODE=inline` and say so.
- Two browser windows, in two different profiles: Ada and Alan, already registered, already connected
  (Ada sent a request, Alan accepted).
- Open Grafana (http://127.0.0.1:3001) and Prometheus (http://127.0.0.1:9090).

## Steps

| # | Say / show | Command or page | Expected |
| --- | --- | --- | --- |
| 1 | Two connected users, each on the feed page | Both windows on `/feed` | Empty feed; Alan's window will show the new post without a reload |
| 2 | Ada publishes a post | Create-post form in Ada's window | The post appears at once for Ada |
| 3 | It reaches Alan without a refresh | Alan's window | The post appears live, no reload |
| 4 | Cut Alan's live link, Ada posts, Alan comes back | DevTools > Network > Offline in Alan's window only; Ada posts; Alan back online | Alan's window shows the missed post once, on reconnect (catch-up with `since`): nothing lost, no duplicate |
| 5 | How long it took | Prometheus: `histogram_quantile(0.95, sum by (le) (rate(feed_delivery_seconds_bucket[5m])))`; Grafana panels "Delivered < 2 s" and "Post-to-feed delivery p95 against 2 s" | Well under 2 s |
| 6 | Repeatable measure | Show the output saved before the demo: `tail -n 9 /tmp/measure-delivery.txt` (do not run the script now) | 600 of 600 deliveries, p95 reported |
| 7 | The SLO | `slo/feed.yml`, `feed-freshness` | 99 % of deliveries under 2 s |
| 8 | Protection (last step) | Send many logins quickly (see below) | `401`s, then `429` with a `Retry-After` header |

Likes and comments are not live: a live catch-up reads only newer posts, so a like made by Ada on a post
already on Alan's screen shows up after Alan reads the feed again (reload, or coming back to the window).

## Rate limit (step 8)

```bash
BASE=http://localhost:8080/api
for i in $(seq 1 15); do curl -s -o /dev/null -w '%{http_code} ' -X POST $BASE/auth/login -d 'username=nobody@example.com&password=x'; done; echo
```

Keep this step last: it uses up the login budget of this IP for up to a minute, so nobody can sign in
from this machine right after. Start the loop just after the minute turns (watch the clock): the 60 s
window is fixed, so a burst split over two windows can give only `401`s and never reach `429`.

Expected: `401` for the first 10 attempts, then `429`. The loop prints only the status codes; the `429`
answer carries `Retry-After`, 1 to 60 seconds (always `60` until backend#72 is merged). This needs the
default limits (the measure override `compose/measure.yml` lifts them).

## If something fails

| Problem | Fallback |
| --- | --- |
| Worker not running | `FANOUT_MODE=inline`, same demo |
| Step 8 gives only `401`s | The limits may still be lifted: `bash scripts/stack.sh up-local`, then run the loop again just after the minute turns |
| Step 4 with the api stopped | Do not stop the api: Ada could not post and the polling fallback could not reach it either. Use DevTools Offline on Alan's window only |
| WebSocket blocked | The polling fallback shows the post within a few seconds: say so |
| Prometheus has no data yet | Show the saved output of `scripts/measure-delivery.sh` and the table in `sprint-3-delivery-measure.md` |

## Rehearsal log

### 2026-12-24, Nesrine (local stack: web main, backend main + #67 + #68, infrastructure main + #23, worker in celery mode)

| Step | Result |
| --- | --- |
| 1-3 | OK. Ada's post appeared in Alan's window without a reload, twice, within about 2 s. |
| 4 | OK. Gateway stopped for about 1 min, Ada posted straight to the api meanwhile, gateway started again: Alan's window (never reloaded) showed the missed post once, no duplicates. Catch-up time not measured. For the live demo use DevTools "Offline" on Alan's window only. |
| 5 | OK. Max 0.235 s on 2 posts; `measure-delivery.sh` (step 6) gives a steadier number. |
| 6 | OK. 600 / 600 deliveries, client side p50 0.010 s, p95 0.014 s, max 0.058 s, server p95 0.049 s, 100 % within 2 s, against the 99 % objective of the `feed-freshness` SLO. Needs Python 3.11 or later and `pip install websockets`. |
| 7 | `slo/feed.yml` holds `feed-freshness`: 99 % of posts reach each online reader in under 2 s. |
| 8 | OK. 10 x 401, then 429 with `Retry-After: 60`. Start the loop at the beginning of a minute: a burst split over two 60 s windows gives only 401. |

Notes: the real `/feed` page has no "live" badge (only the landing-page demo has one). Grafana opens
without sign-in on purpose (anonymous Viewer in compose); since infrastructure#35 its dashboard has the
panels "Delivered < 2 s" and "Post-to-feed delivery p95 against 2 s". `measure-delivery.sh` restores the
default limits when it ends, also on a failure. Open item: the catch-up time after an outage (step 4) is
not measured yet. Whoever rehearses next can time it with DevTools "Offline" on Alan's window, from going
back online until the missed post appears.

Not rehearsed since: the run is from 24 Dec; the scripts and the dashboard changed after it.
