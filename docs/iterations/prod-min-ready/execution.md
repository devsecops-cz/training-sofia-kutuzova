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
| 6–11 | čeká | |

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
| AC-1 | čeká | krok 10 |
| AC-2 | čeká | krok 9 |
| AC-3 | čeká | krok 11 |

## Odchylky od plánu

- `out/` není v `.gitignore` (`git check-ignore -v out/x` → exit 1), takže se zobrazuje jako nesledovaný adresář. Necommitovat.
- Krok 5: `yq` chyběl (exit 127), plán to nepředpokládal. Vlastník `yq` nainstaloval (v4.54.3), krok zopakován beze změny příkazů.

## Nálezy review

| Nález | Závažnost | Co s ním |
|---|---|---|
