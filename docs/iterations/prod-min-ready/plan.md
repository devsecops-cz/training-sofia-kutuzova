# Plán: minReadySeconds 10 for objednávky in prod

Iterace: prod-min-ready | Zadání: requirement.md | Stav: návrh | Schválil: Sofia Kutuzova 29.11.2026


## Výchozí stav (ověřeno 2026-11-29)

| Co | Příkaz | Výsledek |
|---|---|---|
| `minReadySeconds` anywhere in the app manifests | `grep -rn minReadySeconds infrastructure/kubernetes/apps/objednavky` | nothing (exit 1) |
| Render of prod | `kubectl kustomize …/overlays/prod \| grep -c minReadySeconds` | `0` |
| Live prod Deployment | `kubectl -n objednavky-prod get deploy objednavky -o jsonpath='{.spec.minReadySeconds}'` | empty; replicas 3; RollingUpdate maxSurge 25 %, maxUnavailable 25 % |
| Live dev Deployment | same in `objednavky-dev` | empty |
| ArgoCD | `kubectl -n argocd get application objednavky-prod objednavky-dev` | both `Synced`, `Healthy` |
| ArgoCD source | `kubectl -n argocd get application objednavky-prod -o jsonpath=…` | soft-serve `training.git`, path `overlays/prod`, `main`, synced revision `23e77f9` |
| `origin/main` | `git rev-parse origin/main` | `943f2f8` (≠ `23e77f9`, see open questions) |
| `cluster` remote | `git ls-remote cluster refs/heads/main` | connection refused on `localhost:23231` |
| Prod overlay today | `cat overlays/prod/kustomization.yaml` | `patches:` has one entry (`prometheusrule-patch.yaml`); no Deployment patch |

## Soubory

| Soubor | Co se změní |
|---|---|
| `infrastructure/kubernetes/apps/objednavky/overlays/prod/min-ready.yaml` | **new**: strategic merge patch for Deployment `objednavky`, only `spec.minReadySeconds: 10` |
| `infrastructure/kubernetes/apps/objednavky/overlays/prod/kustomization.yaml` | one new entry under `patches:` pointing to `min-ready.yaml` (target kind Deployment, name objednavky) |
| `docs/iterations/prod-min-ready/execution.md` | evidence of each step (written during `/proved`) |

Not touched: `base/`, `overlays/dev/`, replicas, image, any other Deployment field.

Environment: **prod only**. Both files are in `overlays/prod/` (danger zone).

## Kroky

Každý krok je jedna změna a její ověření. Po každém kroku gate, teprve pak další.

1. Create `overlays/prod/min-ready.yaml` with `apiVersion: apps/v1`, `kind: Deployment`, `metadata.name: objednavky`, `spec.minReadySeconds: 10` and a one-line Czech comment saying why → ověření: `git status -s` shows only this new file (the patch is not used yet, so the render does not change).
2. Add the patch to `patches:` in `overlays/prod/kustomization.yaml` → ověření: `kubectl kustomize infrastructure/kubernetes/apps/objednavky/overlays/prod | grep minReadySeconds` prints `minReadySeconds: 10`.
3. Negative check for dev → ověření: `kubectl kustomize infrastructure/kubernetes/apps/objednavky/overlays/dev | grep -c minReadySeconds` prints `0`.
4. Check nothing else changed in prod → ověření: render prod from `origin/main` (in a `git worktree`) and from the branch into `out/`, then `diff` the two files. The only difference must be the `minReadySeconds: 10` line.
5. Server dry-run of the prod Deployment (the API server validates it, nothing is stored; owner's yes needed, it talks to the cluster) → ověření, two commands:
   - `kubectl kustomize infrastructure/kubernetes/apps/objednavky/overlays/prod | yq 'select(.kind == "Deployment")' > out/deploy-prod.yaml`
   - `kubectl apply --dry-run=server -f out/deploy-prod.yaml` prints `deployment.apps/objednavky configured (server dry run)`, no error.
   - Only the Deployment, not the whole overlay: the `migrace` Job is kept in the namespace after its run (`BeforeHookCreation`), and a Job's template is immutable, so a dry-run of the whole overlay could fail for a reason that has nothing to do with this change.
6. Commit (`feat(prod): minReadySeconds 10 for objednavky`) and push the branch to `origin`, PR into `main` → ověření: `gh pr checks <PR>` shows `ci-gate` pass.
7. Owner merges the PR → ověření: `git fetch origin && git log --oneline origin/main -1` shows the squash commit of this PR.
8. Owner pushes `main` to `cluster` (deploys dev **and** prod; only on the owner's explicit request) → ověření: `git ls-remote cluster refs/heads/main` equals `git rev-parse origin/main`.
9. ArgoCD syncs `objednavky-prod` → ověření AC-2: `kubectl -n argocd get application objednavky-prod` shows `Synced` and `Healthy`, and its `.status.sync.revision` equals the squash commit.
10. Live prod → ověření AC-1: `kubectl -n objednavky-prod get deploy objednavky -o jsonpath='{.spec.minReadySeconds}'` prints `10`.
11. Live dev untouched → ověření AC-3: `kubectl -n objednavky-dev get deploy objednavky -o jsonpath='{.spec.minReadySeconds}'` prints nothing.

## Dopad

- **prod**: `minReadySeconds` is a Deployment `spec` field, not part of the pod template, so changing it does **not** start a rollout and does not restart pods. It only takes effect from the next rollout on: each new pod must stay Ready 10 s before the next one is replaced, so prod rollouts get slower.
- **dev**: no change in the render, so ArgoCD has nothing to apply for dev.
- **Both**: the push to `cluster` starts a sync of both Applications, and the `migrace` PreSync Job runs before each sync (`backoffLimit: 0`). If it fails, the sync is blocked in that environment. This happens on every sync, not because of this change.
- Expected outage: none.

## Rollback

1. On a new branch from `main`: `git revert <squash commit of this PR>` (a new commit that undoes it). No `-m 1`: `main` merges by squash, so the commit has one parent (checked: `git log origin/main -5 --format='%h parents=%p'`).
2. Check: `kubectl kustomize …/overlays/prod | grep -c minReadySeconds` prints `0`.
3. PR into `main`, `ci-gate` green, merge.
4. Owner pushes `main` to `origin` and `cluster`.
5. Done when: the AC-1 command prints nothing, and AC-2 shows `Synced` and `Healthy` at the revert commit.

Do not roll back with `kubectl edit`: `selfHeal` would put the Git state back.

## Kdy zastavit

- gate selže
- skutečnost se liší od plánu (jiný stav, cizí změna)
- změna by sáhla mimo soubory v tabulce nebo do nebezpečné zóny bez schválení
- the prod render diff (step 4) shows anything other than the `minReadySeconds` line
- the server dry-run (step 5) returns an error
- before step 8: `cluster` `main` contains commits that are not on `origin/main` (the push would be rejected or deploy something unknown)
- the `migrace` Job fails during sync

## Otevřené otázky

- [ ] ArgoCD has synced revision `23e77f9`, but `origin/main` is `943f2f8`. What is `23e77f9`, and is `cluster` `main` the same as `origin/main`? I could not check: `git ls-remote cluster` got "connection refused" on `localhost:23231`. Is the port-forward to soft-serve supposed to be running? 23e77f9 is your Module 8 PR #10. Nothing has been pushed to cluster since. The 3 newer commits (#12 security, #13 CLAUDE.md, #14 templates) change nothing in infrastructure/, so pushing them deploys nothing extra. "Connection refused" = the soft-serve port-forward isn't running; start it before step 8.
- [ ] Patch form: a separate file `deployment-patch.yaml` (proposed, same style as `prometheusrule-patch.yaml`) or an inline `patch:` in `kustomization.yaml`? Separate file min-ready.yaml (the task requires it)
- [ ] Should the implementation go into the same branch and PR #15 (`iter/prod-min-ready`, today requirement only), or into a new branch and PR after #15 is merged? the same: the task says "in the branch iter/prod-min-ready"
- [ ] Who pushes to `cluster`, and when? (Step 8 deploys dev and prod at once.) me (the owner), after the merge, with the port-forward running
