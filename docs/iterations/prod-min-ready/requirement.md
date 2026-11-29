# minReadySeconds for objednávky in prod

## Level
L2

## What and why
A faulty version of objednávky passed readiness, crashed 5 s later, and
the rollout had already replaced all three pods, because a new pod counts
as available as soon as it is Ready. With `minReadySeconds: 10` in prod,
a pod must stay Ready for 10 s before the rollout continues, so a pod
that crashes shortly after start stops the rollout instead of taking
down the service.

## Scope
In scope: `minReadySeconds: 10` on Deployment `objednavky` in
`objednavky-prod` (overlays/prod only).
Out of scope: dev (`overlays/dev`), `base/`, the number of replicas,
the image.

## Acceptance criteria
1. `kubectl get deploy objednavky -n objednavky-prod -o jsonpath='{.spec.minReadySeconds}'` prints `10`.
2. `kubectl get application objednavky-prod -n argocd` shows `Synced` and `Healthy`.
3. Negative: the same command in `objednavky-dev` prints nothing (dev does not have it).

## Gates
- `kubectl kustomize` of overlays/prod shows `minReadySeconds: 10`; overlays/dev does not.
- PR into main with a green `ci-gate`.
- Push to `cluster`, ArgoCD syncs prod.

## Rollback
Revert the change on main, push to `origin` and `cluster`; ArgoCD syncs prod back.

## Open questions
None.
