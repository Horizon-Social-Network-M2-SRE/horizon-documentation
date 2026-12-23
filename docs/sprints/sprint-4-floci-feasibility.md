# Floci EKS feasibility test (for the Sprint 4 decision)

Decision 9 and ADR 0001: the demo cluster is an EKS cluster emulated by Floci (k3s). The fallback is minikube if
Floci is not stable by S4 day 3. This note records a test made early, on 2026-12-22 and 2026-12-23, on one laptop
(Windows 11, Docker Desktop, 4 CPUs, about 6 GB of memory for Docker). It is not a final decision.

## What worked

- Floci 2.4.0 (CLI 0.4.0) starts with `floci start`; an EKS cluster is `ACTIVE` in about 13 s once the
  `rancher/k3s` image is cached. The node is `Ready` (k3s v1.34.1) and a 2-replica nginx deployment rolls out.
- Istio 1.31.3 (`istioctl install --set profile=default`): `istiod` and the ingress gateway run; sidecar injection works
  (`istio-proxy` is a native sidecar, listed in `initContainers`); pod-to-pod traffic works inside the mesh; `STRICT`
  mTLS refuses a plaintext call from a pod without a sidecar.
- Memory: the node used about 0.9 GiB with `istiod`, about 1.2 GiB with the gateway and two meshed pods. Room is left
  in 6 GB for the Horizon services, to be confirmed with the full stack.

## What needs care

- **First cluster creation can fail.** Pulling `rancher/k3s` takes more than 60 s on the first run; the AWS CLI retries
  `CreateCluster`, Floci starts the container twice and the cluster ends `FAILED` (container name conflict). Use
  `--cli-read-timeout 0`, or pull `rancher/k3s:latest` first.
- **The `test/test` key is refused by kubectl.** Create an IAM user with an access key in Floci and use it for
  `aws eks update-kubeconfig` (already planned in ADR 0001). The kubeconfig calls `aws eks get-token`, so the key must
  be in the environment of every kubectl call.
- A VPC, a subnet and a security group must exist before `create-cluster`.
- k3s in Floci has no ingress controller installed: Traefik is installed with Helm, as planned.
- The Floci image is `floci/floci:latest`: pin it by digest (the tested one is
  `sha256:5ee85db604c4aa74ac76e07ea5cc83086f37bb472bf3dbb97e34019e48efae9c`).
- The Istio images are large; the first ingress gateway start took several minutes. Pre-pull them before a demo.

## Open problem

The Istio ingress gateway answers `503` (response flag `UC`, upstream connection termination) when it forwards to a
meshed service, in `STRICT` and in `PERMISSIVE` mode, with a named `http` port; traffic between meshed pods works. The
cause is not found. Next step: run the same Gateway and VirtualService on minikube as a control. If it works there, the
problem is in the Floci setup; if not, in the manifests.

## Recommendation (provisional)

Keep Floci for now. The cluster, the node and the mesh work, at no cost. Do not drop it before the control test on
minikube. The Sprint 4 day 3 rule of ADR 0001 stays: if the gateway problem is not solved by then, use minikube.
