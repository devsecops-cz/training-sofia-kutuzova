# Provedení: minReadySeconds 10 for objednávky in prod

Iterace: prod-min-ready | Plán: plan.md | Stav: rozpracováno

Důkaz je výstup příkazu, který si kdokoli pustí znovu: zkopírovaný z terminálu, nebo odkaz na run CI. Věta „prošlo to“ důkaz není, ani když ji napsal asistent.

## Předpoklady (2026-11-30)

```
$ git status -sb
## iter/prod-min-ready
$ git rev-parse --short HEAD
8feadec
$ grep -n "Schválil" docs/iterations/prod-min-ready/plan.md
3:Iterace: prod-min-ready | Zadání: requirement.md | Stav: návrh | Schválil: Sofia Kutuzova 29.11.2026
```

Výchozí stav znovu ověřen:

```
$ grep -rn minReadySeconds infrastructure/kubernetes/apps/objednavky; echo "exit=$?"
exit=1
```

## Kroky

| Krok plánu | Stav | Poznámka |
|---|---|---|
| 1 | hotovo | `overlays/prod/min-ready.yaml` vytvořen |
| 2 | hotovo | patch přidán do `overlays/prod/kustomization.yaml` |
| 3 | hotovo | dev render bez `minReadySeconds` |
| 4 | hotovo | diff prod renderu: jen řádek `minReadySeconds: 10` |
| 5 | hotovo | 1. pokus zastaven (chyběl `yq`); po instalaci `yq` znovu, dry-run bez chyby |
| 6 | hotovo, opakuje se | 1. pokus: commit `0a6a106`, PR #15; nový PR z `iter/prod-min-ready-2` čeká na CI |
| 7 | čeká | #15 omylem sloučen před review, vrácen (#16); nový PR čeká na review v příští lekci |
| 8–11 | čeká | |

### Krok 1

```
$ git status -s
?? infrastructure/kubernetes/apps/objednavky/overlays/prod/min-ready.yaml
```

### Krok 2

```
$ kubectl kustomize infrastructure/kubernetes/apps/objednavky/overlays/prod | grep minReadySeconds
  minReadySeconds: 10
```

### Krok 3

```
$ kubectl kustomize infrastructure/kubernetes/apps/objednavky/overlays/dev | grep -c minReadySeconds
0
$ kubectl kustomize infrastructure/kubernetes/apps/objednavky/overlays/dev | grep -c "kind: Deployment"
1
```

Druhý příkaz ověřuje, že dev render funguje a Deployment obsahuje (nula výše tedy není rozbitá kontrola).

### Krok 4

`origin/main` (`943f2f8`) vyrenderován z dočasného `git worktree` (po kroku odstraněn).

```
$ wc -l out/prod-main.yaml out/prod-branch.yaml
     333 out/prod-main.yaml
     334 out/prod-branch.yaml
     667 total
$ diff out/prod-main.yaml out/prod-branch.yaml
183a184
>   minReadySeconds: 10
```

### Krok 5

Souhlas vlastníka: ano (2026-11-30).

```
$ kubectl config current-context
kind-onb
$ kubectl kustomize infrastructure/kubernetes/apps/objednavky/overlays/prod | yq 'select(.kind == "Deployment")' > out/deploy-prod.yaml
(eval):1: command not found: yq
exit 127
$ grep -E "^kind:|^  name:|^  namespace:|minReadySeconds" out/deploy-prod.yaml
(žádný výstup: soubor je prázdný, vytvořilo ho jen přesměrování `>`)
```

Zastaveno: plán počítá s `yq`, ale na stroji není. `kubectl apply --dry-run=server` nespuštěn.

2. pokus (vlastník nainstaloval `yq`, 2026-11-30):

```
$ yq --version
yq (https://github.com/mikefarah/yq/) version v4.54.3
$ kubectl config current-context
kind-onb
$ kubectl kustomize infrastructure/kubernetes/apps/objednavky/overlays/prod | yq 'select(.kind == "Deployment")' > out/deploy-prod.yaml
$ grep -E "^kind:|^  name:|^  namespace:|minReadySeconds" out/deploy-prod.yaml
kind: Deployment
  name: objednavky
  namespace: objednavky-prod
  minReadySeconds: 10
$ kubectl apply --dry-run=server -f out/deploy-prod.yaml
deployment.apps/objednavky configured (server dry run)
$ kubectl -n objednavky-prod get deploy objednavky -o jsonpath='{.spec.minReadySeconds}'; echo "[end]"
[end]
```

Poslední příkaz ověřuje, že dry-run nic neuložil: živý prod stále bez `minReadySeconds`.

### Krok 6 (1. pokus, PR #15)

```
$ gh pr view 15 --json number,state,headRefName,baseRefName,headRefOid,title
{"baseRefName":"main","headRefName":"iter/prod-min-ready","headRefOid":"8feadecc463474d664bdfe48f76f71afb491b57a","number":15,"state":"OPEN","title":"docs: requirement for minReadySeconds in prod"}
$ git commit -m "feat(prod): minReadySeconds 10 for objednavky"
[iter/prod-min-ready 0a6a106] feat(prod): minReadySeconds 10 for objednavky
 3 files changed, 147 insertions(+)
$ git push origin iter/prod-min-ready
   8feadec..0a6a106  iter/prod-min-ready -> iter/prod-min-ready
```

`ci-gate`: podle vlastníka zelený; asistent výsledek sám nečetl (`gh pr checks 15` nespuštěn).

### Krok 7 (1. pokus): sloučeno před review, vráceno

```
$ git log --oneline origin/main -3
d71b8b7 docs: requirement for minReadySeconds in prod (#15)
$ git show --stat --format='%h parents=%p%n%s' d71b8b7
d71b8b7 parents=943f2f8
 5 files changed, 291 insertions(+)
```

Do `cluster` se nepushovalo, nic nenasazeno. Revert přes PR #16:

```
$ git diff --stat 943f2f8 HEAD; echo "[end]"      # na fix/revert-prod-min-ready
[end]
$ kubectl kustomize infrastructure/kubernetes/apps/objednavky/overlays/prod | grep -c minReadySeconds
0
$ git log --oneline origin/main -1               # po sloučení #16
de77dd4 revert: minReadySeconds 10 for prod (#15), merged before review (#16)
```

Změna vrácena revertem revertu na `iter/prod-min-ready-2`:

```
$ git diff --stat d71b8b7 HEAD; echo "[end]"
[end]
$ kubectl kustomize infrastructure/kubernetes/apps/objednavky/overlays/prod | grep minReadySeconds
  minReadySeconds: 10
$ kubectl kustomize infrastructure/kubernetes/apps/objednavky/overlays/dev | grep -c minReadySeconds
0
```

## Brány

| Gate | Výsledek | Důkaz |
|---|---|---|
| Local render prod: `minReadySeconds: 10` | prošla | krok 2 |
| Local render dev: bez `minReadySeconds` | prošla | krok 3 |
| Prod render se liší jen o `minReadySeconds` | prošla | krok 4 |
| Server dry-run prod Deploymentu | prošla | krok 5, 2. pokus |

## Akceptační kritéria

| Kritérium | Výsledek | Důkaz |
|---|---|---|
| AC-1 | splněno | `minReadySeconds` v `objednavky-prod` = `10` |
| AC-2 | splněno | `objednavky-prod` `Synced`, `Healthy` na revizi `64a14f2` |
| AC-3 | splněno | `objednavky-dev` bez `minReadySeconds` (prázdný výstup) |

Výstupy z 2026-12-04, po `git push cluster main` (`23e77f9..64a14f2`):

```
$ kubectl -n argocd get application objednavky-prod
NAME              SYNC STATUS   HEALTH STATUS
objednavky-prod   Synced        Healthy
$ kubectl -n argocd get application objednavky-prod -o jsonpath='{.status.sync.revision}'
64a14f2a7fa97a9aecfa2890f19d37c342066590
$ kubectl -n objednavky-prod get deploy objednavky -o jsonpath='{.spec.minReadySeconds}'
10
$ kubectl -n objednavky-prod get deploy objednavky
NAME         READY   UP-TO-DATE   AVAILABLE   AGE
objednavky   3/3     3            3           16d
$ kubectl -n objednavky-dev get deploy objednavky -o jsonpath='{.spec.minReadySeconds}'
(žádný výstup)
```

## Odchylky od plánu

- `out/` není v `.gitignore` (`git check-ignore -v out/x` → exit 1), takže se zobrazuje jako nesledovaný adresář. Necommitovat.
- Krok 5: `yq` chyběl (exit 127), plán to nepředpokládal. Vlastník `yq` nainstaloval (v4.54.3), krok zopakován beze změny příkazů.
- Krok 7: PR #15 sloučen před review a s titulkem `docs: …` místo `feat(prod): …` (squash commit `d71b8b7`). Tlačítkem Revert vznikla větev `revert-15-iter/prod-min-ready` bez PR; smazána. Změna vrácena PR #16 (`de77dd4`) a znovu otevřena v novém PR z `iter/prod-min-ready-2` (stará `iter/prod-min-ready` je na `0a6a106` a nešla by pushnout bez force-push).
- Krok 6: výsledek `ci-gate` u PR #15 asistent neověřil sám, jen podle vlastníka.

## Nálezy review

| Nález | Závažnost | Co s ním |
|---|---|---|
| 1. `requirement.md:60-61`: approval of requirement and plan links to PR #15, which was merged without review | MEDIUM | Fix: change the approval record to point to the review on PR #17 once it happens |
| 2. `.claude/commands/proved.md:12` requires branch `iter/prod-min-ready`, the work is on `iter/prod-min-ready-2` | MEDIUM | Accept as a deviation for this iteration (noted in Odchylky); fix the command in a separate PR, out of this iteration's scope |
| 3. `plan.md:63`, `requirement.md:50`: rollback says push `main` to `origin` and `cluster`; `origin` `main` only takes PRs | LOW | Fix: rollback step 4 = push `main` to `cluster` only |
| 4. `requirement.md:50` says `git revert <merge commit>`, `main` merges by squash | LOW | Fix: `git revert <squash commit>`, same as `plan.md:60` |
| 5. `plan.md:3`, `requirement.md:3`: `Stav: návrh` while the plan has `Schválil:` | LOW | Fix: set the status after the review on PR #17 |
| 6. `plan.md:16, 80`: starting state and open questions describe `origin/main` `943f2f8`; answered questions still `[ ]` | LOW | Keep the starting state as the record from 2026-11-29; tick the answered questions |
| 7. `execution.md` step 6: "čeká na CI" without evidence; `ci-gate` on #17 already passed | LOW | Fix: add the output of `gh pr checks 17` to step 6 |
