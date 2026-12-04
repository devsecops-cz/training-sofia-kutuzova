# ADR 0001: objednávky in prod use minReadySeconds 10

- Stav: navrženo
- Datum: 2026-12-04
- Souvisí: iterace [prod-min-ready](../iterations/prod-min-ready/requirement.md), PR #17

Stav je navrženo, přijato, nebo nahrazeno ADR NNNN. Přijaté ADR se nepřepisuje: změnu rozhodnutí zapíše nové ADR, které staré nahradí.

## Kontext

A faulty version of objednávky passed readiness, crashed about 5 s later, and by then the rollout had already replaced all three replicas. A new pod counts as available as soon as it is Ready (`minReadySeconds` defaults to 0), so the rollout does not wait to see whether the pod stays up. A readiness probe only answers "is the pod OK right now", not "will it still be OK in a few seconds".

Constraints: prod runs 3 replicas, deployed by ArgoCD from `overlays/prod/`. Dev is used for trying things out, where fast rollouts matter more than protection.

## Rozhodnutí

We set `minReadySeconds: 10` on the Deployment `objednavky` in prod only, as a patch in `overlays/prod/min-ready.yaml`. A new pod must stay Ready for 10 s without crashing before Kubernetes counts it as available and replaces the next one. Dev and `base/` stay unchanged.

## Zvažované varianty

| Varianta | Pro | Proti |
|---|---|---|
| **10 s (chosen)** | covers the observed failure (crash ~5 s after Ready) with margin; rollout of 3 replicas stays around half a minute | a pod that crashes later than 10 s after Ready still gets through |
| 30 s | catches later crashes too | prod rollout of 3 replicas takes about 1.5 min; slower fixes and rollbacks in prod, for a failure we have not seen |
| stricter readiness probe | no slowdown; fixes the probe itself | the faulty version passed readiness and crashed afterwards; a probe checks the moment, not the next seconds, so it would not have stopped this rollout |

## Důsledky

- Better: a version that crashes within 10 s of becoming Ready stops the prod rollout while the old replicas keep serving.
- Worse: prod rollouts are slower. Each of the 3 replicas waits 10 s; the author measured 32 s instead of a few seconds. Rollbacks in prod are slowed the same way.
- To watch: crashes that come later than 10 s after Ready are not caught. If one happens, decide in a new ADR whether to raise the value or change the probe.
- Dev and prod now differ in rollout behaviour; a fast rollout in dev does not mean the same speed in prod.
