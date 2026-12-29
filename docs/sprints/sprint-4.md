# Sprint 4: Interactions and Kubernetes (weeks 7-8)

## Goal

Like, comment and share work in the web app, and the whole system runs on Kubernetes from tagged images with
live dashboards. Expected outcome: a tagged release deploys to the demo cluster on merge, and a service health
dashboard is live.

## Backlog

From the project plan (v5), 40 points. State on 2026-12-29.

| ID | Story | Owner | Pts | Acceptance criteria | State |
| --- | --- | --- | --- | --- | --- |
| S4-01 | Like and unlike | Firas | 3 | Duplicate like impossible, counter consistent | backend#73, done |
| S4-02 | Flat comments with count | Firas | 3 | Comments listed by date, count consistent | backend#73, done |
| S4-03 | Share as a simple repost (`sharedFromPostId`) | Firas | 3 | Repost reaches connections' feeds | backend#76, done |
| S4-04 | Web: like and comment UI | Nesrine | 5 | Works at desktop and phone width | web#70, web#71 in review |
| S4-05 | Web: share UI and repost display | Kais | 3 | A repost shows its original author in the feed | web#72, web#73 in draft |
| S4-06 | Helm chart: web, api, worker, MongoDB and Redis StatefulSets, Traefik Ingress | Bouchiba | 5 | `helm upgrade` deploys the whole system on minikube | infrastructure#28 |
| S4-07 | Deploy to kind in CI from tagged images, with a sign-in and feed smoke test | Amine, Kais | 5 | Ephemeral cluster test job green | infrastructure#29; needs S4-06 |
| S4-08 | Release flows: a release opens an image-tag pull request in infrastructure | Nesrine, Kais | 3 | A tagged release deploys to the demo cluster on merge | infrastructure#30; needs S4-06 |
| S4-09 | kube-prometheus-stack and Grafana dashboards as code | Bouchiba, Amine | 5 | Service health dashboard provisioned from JSON | infrastructure#31 |
| S4-10 | Probes, requests and limits, graceful shutdown for Uvicorn and Celery | Amine, Firas | 3 | No dropped requests on rollout | infrastructure#32 |
| S4-11 | Rehearse the failure drill on kind: load plus pod kill | Bouchiba, Firas | 2 | Drill steps written down and run once | infrastructure#33 |
| S4-12 | Istio service mesh: mTLS between web, api and worker (added to the plan, ADR 0002) | Bouchiba | - | mTLS STRICT, mesh metrics in Grafana | infrastructure#39, infrastructure#40 in review |

## Order

1. S4-06, the Helm chart. S4-07, S4-08, S4-10 and S4-11 wait for it.
2. S4-01 and S4-02 (backend#73), then S4-04.
3. S4-03, then S4-05. Sharing is the first thing to cut if the sprint is late.

## Already in place

- `main` of horizon-backend and horizon-web publishes `ghcr.io` images tagged `sha-<commit>` and `main`.
  No version tag is published on a release yet (needed by S4-08).
- [Kubernetes settings the chart must carry](https://github.com/Horizon-Social-Network-M2-SRE/horizon-infrastructure/pull/27).
- [Floci feasibility notes](sprint-4-floci-feasibility.md). Fall back to minikube if the gateway problem is not
  solved by day 3 (ADR 0001).
