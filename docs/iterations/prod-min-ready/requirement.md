# Zadání: minReadySeconds 10 for objednávky in prod

Iterace: prod-min-ready | Stav: hotovo | Úroveň: L2 | Autor: sofia-kutuzova | Datum: 2026-11-29

Zadání píšeš ty, ne asistent. Když nedokážeš napsat akceptační kritérium, zadání ještě není hotové.

## Kontext

A faulty version of objednávky passed readiness, crashed 5 s later, and the rollout had already replaced all three pods, because a new pod counts as available as soon as it is Ready. With `minReadySeconds: 10`, a new pod must stay Ready for 10 s before Kubernetes counts it as available and continues with the next one, so a pod that crashes shortly after start stops the rollout instead of taking down the service.

## Rozsah

### V rozsahu

- `minReadySeconds: 10` on the Deployment `objednavky` in `objednavky-prod`, set only in `infrastructure/kubernetes/apps/objednavky/overlays/prod/`.

### Mimo rozsah

- dev (`overlays/dev`, namespace `objednavky-dev`)
- `base/` (it would change dev too)
- the number of replicas (stays 3)
- the image and any other Deployment fields

## Akceptační kritéria

Každé kritérium je jedna podmínka, kterou ověří příkaz. „Funguje“ není kritérium.

- [ ] AC-1: `kubectl -n objednavky-prod get deploy objednavky -o jsonpath='{.spec.minReadySeconds}'` prints `10`
- [ ] AC-2: `kubectl -n argocd get application objednavky-prod` shows `Synced` and `Healthy`

Od L2 i negativní: co se stát nesmí.

- [ ] AC-3: `kubectl -n objednavky-dev get deploy objednavky -o jsonpath='{.spec.minReadySeconds}'` prints nothing (dev does not have it)

## Riziko

Level L2: the change runs in prod (`objednavky-prod`), which is a danger zone in `CLAUDE.md` (`overlays/prod/`), and ArgoCD auto-syncs it with `prune` and `selfHeal`. Blast radius: only the Deployment `objednavky` in `objednavky-prod`; every rollout in prod becomes slower (each new pod waits 10 s). A mistake in `base/` instead of the overlay would also reach dev.

## Brány

| Gate | Kde běží |
|---|---|
| `kubectl kustomize overlays/prod` shows `minReadySeconds: 10`, `overlays/dev` does not | lokálně |
| PR into `main`, `ci-gate` green (monitoring + security) | GitHub, `ci-gate` |
| push to `cluster`, ArgoCD sync of `objednavky-prod` | cluster `onb` |
| AC-1 to AC-3 | cluster `onb` |

## Rollback

`git revert <merge commit>` on `main` (a new commit that undoes the change), via a pull request, then push to `origin` and `cluster`; ArgoCD syncs prod back. It is rolled back when the AC-1 command prints nothing and AC-2 shows `Synced` and `Healthy`.

## Otevřené otázky

- none

## Schválení

Od L2: kdo schválil zadání a plán a kdy (odkaz na review pull requestu).

- Zadání: sofia-kutuzova, 2026-11-29, https://github.com/devsecops-cz/training-sofia-kutuzova/pull/15
- Plán: sofia-kutuzova, 2026-11-29, https://github.com/devsecops-cz/training-sofia-kutuzova/pull/15
