# Sprint 3: measured post-to-feed delivery on the local stack (S3-06, #16)

Headline requirement: a post reaches a connection's feed in under 2 s (SLO `feed-freshness`,
[slo/feed.yml](https://github.com/Horizon-Social-Network-M2-SRE/horizon-infrastructure/blob/main/slo/feed.yml)).

## How it is measured

`bash scripts/measure-delivery.sh [readers] [posts]` in horizon-infrastructure:

1. starts the Compose stack from the local checkouts (api, **Celery worker in `celery` mode**,
   Redis, MongoDB, gateway, Prometheus), with the rate limits lifted by `compose/measure.yml`;
2. registers one author and N readers, connects every reader to the author, opens one `/ws` socket
   per reader through the gateway;
3. the author posts M times; every reader must receive every post;
4. prints the client-side delay and reads the server-side p95 of `feed_delivery_seconds` from Prometheus.

`feed_delivery_seconds` (S3-05) is the time from the post saved (`createdAt`) to its event written on a
reader's socket, one observation per socket.

## Result (2026-12-22, one laptop, Docker Desktop)

20 readers, 30 posts, run twice: 1200 deliveries expected, 1200 received, none missing.

| Measure | Value |
| --- | --- |
| Server side, p95 of `feed_delivery_seconds` (Prometheus) | 0.048 s |
| Server side, p99 | 0.07 s |
| Deliveries within 2 s | 100 % (1200 / 1200) |
| Client side (post saved to event received), run 2 | p50 0.014 s, p95 0.035 s, max 0.039 s |
| Fan-out worker (`feed_fanout_runs_total`) | 60 ok, 0 error, 0 gave_up |

The p95 is far under the 2 s target, with a large margin.

## What this does not show

- It is one laptop with 20 sockets on one api replica, not the demo cluster: S5 repeats it on Floci EKS
  with Istio in the path.
- The histogram interpolates inside its buckets (0.05, 0.1, ...), so 0.048 s is an estimate; the client-side
  figures are exact.
- It only counts readers with a socket open, which is what the SLO means (connected, online readers).
  Readers who are offline catch up with `GET /feed?since=` and are not measured here.
- The first run of this script had a client-side p95 of 2.1 s: that was the script, not the stack. The
  POST request itself took about 2 s because `localhost` resolves to IPv6 first on Windows. The script now
  uses `127.0.0.1` and times from the event's `createdAt`.
- The Sloth rules generated from `feed.yml` have not been checked yet.
