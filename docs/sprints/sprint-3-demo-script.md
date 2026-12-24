# Sprint 3 demo script (live feed and measured delivery)

About 7 minutes. Not rehearsed yet: the rehearsal is S3-14 (documentation#12); log it below.

## Before the demo

```bash
cd horizon-infrastructure
bash scripts/stack.sh up-local        # api, worker, web, mongo, redis, gateway, prometheus, grafana
bash scripts/stack.sh test            # smoke tests must pass
```

- The worker must be running (`docker compose ps` shows `worker` healthy): it needs infrastructure#18 on `main`.
  Without it, set `FANOUT_MODE=inline` and say so.
- Two browser windows, in two different profiles: Ada and Alan, already registered, already connected
  (Ada sent a request, Alan accepted).
- Open Grafana (http://127.0.0.1:3001) and Prometheus (http://127.0.0.1:9090).

## Steps

| # | Say / show | Command or page | Expected |
| --- | --- | --- | --- |
| 1 | Two connected users, each on the feed page | Both windows on `/feed` | Empty feed, a "live" state |
| 2 | Ada publishes a post | Create-post form in Ada's window | The post appears at once for Ada |
| 3 | It reaches Alan without a refresh | Alan's window | The post appears live, no reload |
| 4 | Cut Alan's live link, Ada posts, Alan comes back | DevTools > Network > Offline in Alan's window only; Ada posts; Alan back online | Alan's window shows the missed post once, on reconnect (catch-up with `since`): nothing lost, no duplicate |
| 5 | How long it took | Prometheus: `histogram_quantile(0.95, sum by (le) (rate(feed_delivery_seconds_bucket[5m])))` | Well under 2 s |
| 6 | Repeatable measure | `bash scripts/measure-delivery.sh 20 30` | 600 of 600 deliveries, p95 reported |
| 7 | The SLO | `slo/feed.yml`, `feed-freshness` | 99 % of deliveries under 2 s |
| 8 | Protection (last step) | Send many logins quickly (see below) | `401`s, then `429` with `Retry-After: 60` |

## Rate limit (step 8)

```bash
BASE=http://localhost:8080/api
for i in $(seq 1 15); do curl -s -o /dev/null -w '%{http_code} ' -X POST $BASE/auth/login -d 'username=nobody@example.com&password=x'; done; echo
```

Keep this step last: it uses up the login budget of this IP for up to a minute, so nobody can sign in
from this machine right after. Start the loop just after the minute turns (watch the clock): the 60 s
window is fixed, so a burst split over two windows can give only `401`s and never reach `429`.

Expected: `401` for the first 10 attempts, then `429` with `Retry-After: 60`. This needs backend#67 in the image, and the default limits
(the measure override `compose/measure.yml` lifts them: do not use it for this step).

## If something fails

| Problem | Fallback |
| --- | --- |
| Worker not running | `FANOUT_MODE=inline`, same demo |
| Step 4 with the api stopped | Do not stop the api: Ada could not post and the polling fallback could not reach it either. Use DevTools Offline on Alan's window only |
| WebSocket blocked | The polling fallback shows the post within a few seconds: say so |
| Prometheus has no data yet | Show the output of `scripts/measure-delivery.sh` and the table in `sprint-3-delivery-measure.md` |

## Rehearsal log

(to fill in during S3-14)
