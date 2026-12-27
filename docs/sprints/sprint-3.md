# Sprint 3: Posts, feed and real time

## Goal

A user publishes a post and a connection sees it in their feed within 2 seconds, live, with the delay
measured. Excess requests on auth and post endpoints are refused.

## Exit gate

- [x] Create a post and read it by id (S3-01)
- [x] Fan-out on write through a Celery worker into Redis feeds (S3-02)
- [x] Feed read with cache-aside rebuild and a `since` cursor (S3-03)
- [x] WebSocket push across api replicas (S3-04)
- [x] Delivery time histogram, measured p95 under 2 s on the local stack (S3-05, S3-06); the measure script is still in review
- [x] Feed page and live update in the web app (S3-07, S3-08)
- [x] Rate limiting with 429 (S3-10)

## Backlog

Snapshot of the GitHub issues labelled `sprint-3` on 2026-12-27. Live status is on the
[GitHub Project](https://github.com/orgs/Horizon-Social-Network-M2-SRE/projects/1).

| # | Story | Repository | Owner | State |
| --- | --- | --- | --- | --- |
| S3-01 | Posts: create a post and read it by id | horizon-backend | Firas | Done |
| S3-02 | Fan-out of a new post into the author's and connections' feeds; retries and missed-feed counter | horizon-backend | Firas | Done |
| S3-02 | Celery worker service, scraped by Prometheus | horizon-infrastructure | Firas | Done (infrastructure#18) |
| S3-03 | Feed read with cache-aside rebuild and a `since` cursor | horizon-backend | Bouchiba | Done |
| S3-04 | WebSocket endpoint and Redis pub/sub across replicas | horizon-backend | Amine | Done |
| S3-05 | `feed_delivery_seconds` histogram; feed-freshness SLO | horizon-backend, horizon-infrastructure | Bouchiba (taken over by Kais) | Merged (backend#68); issue backend#48 still open |
| S3-06 | Measure post-to-feed delivery under 2 s locally | horizon-infrastructure, horizon-documentation | Bouchiba (script by Kais) | Result merged; script in review (infrastructure#23) |
| S3-07 | Posts carry the author's name and avatar; typed 422 | backend, web | Firas | Done |
| S3-08 | Web: live update over WebSocket, catch-up, polling fallback | horizon-web | Kais | Done |
| S3-09 | OpenAPI v2: WebSocket events and `/ws` in the contract; web uses the event types | horizon-backend, horizon-web | Firas | Done (backend#75, web#69) |
| S3-10 | Rate limiting on auth and post endpoints | horizon-backend | Kais | Done (backend#67) |
| S3-11 | Check the SLO specs with Sloth | horizon-infrastructure | Nesrine | In review (issue infrastructure#24, PR infrastructure#26) |
| S3-12 | `FORWARDED_ALLOW_IPS` for the Kubernetes api | horizon-infrastructure | Nesrine | In review (issue infrastructure#25, PR infrastructure#27) |
| S3-13 | Rate limit: do successful logins count? | horizon-backend | Nesrine | In review (backend#70, approved by Nesrine) |
| S3-14 | Rehearse the Sprint 3 demo | horizon-documentation | Nesrine | Rehearsed on 2026-12-24; documentation#12 open |

## Result

[Measured delivery on the local stack](sprint-3-delivery-measure.md): server-side p95 of 0.048 s, 1200 of 1200
deliveries within 2 s, one laptop. The demo cluster measurement is repeated in Sprint 5.

## Carried over

- The measure script (infrastructure#23) is not merged yet; the demo needs it.
- Sloth rules for the SLOs are not checked yet (S3-11).
- Demo cluster: the Floci test in progress for Sprint 4 is in the [Floci feasibility notes](sprint-4-floci-feasibility.md).
