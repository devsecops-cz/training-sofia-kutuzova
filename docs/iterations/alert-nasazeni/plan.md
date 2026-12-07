# Plán: alert ObjednavkyNasazeniVisi na zaseklé nasazení objednávek

Iterace: alert-nasazeni | Zadání: requirement.md | Stav: schváleno | Schválil: Sofia Kutuzova 7.12.2026

Návrh plánu smí napsat asistent (`/naplanuj <nazev-iterace>`). Schvaluješ ho ty, dřív než se začne měnit kód.

Výchozí stav (2026-12-07): větev `iter/alert-nasazeni` z `origin/main` `9255a5b`. Skupina `objednavky.alerty` (`groups/1`) má 3 alerty: `rules/0` ObjednavkyNedostupne, `rules/1` ObjednavkyDochaziPamet, `rules/2` ObjednavkyPomale. Nový alert bude `rules/3` (na konec, aby se indexy stávajících patchů neposunuly). Deployment má `progressDeadlineSeconds: 600`, strategii RollingUpdate 25 %/25 %. Monitoring (kube-prometheus-stack 92.13.1 s kube-state-metrics) znovu nainstalován vlastníkem 2026-12-07 11:21.

Výrazy vyzkoušené v Prometheus UI (vlastník, 2026-12-07, před plánem):

| Dotaz | Výsledek |
|---|---|
| `kube_deployment_spec_replicas{deployment="objednavky"}` | 2 řádky (dev, prod), hodnota 3 |
| `kube_deployment_status_replicas_updated{deployment="objednavky"}` | 2 řádky, hodnota 3 |
| `kube_deployment_status_condition{deployment="objednavky", condition="Progressing"}` | 6 řádků, hodnotu 1 má jen `status="true"` |
| `spec_replicas != status_replicas_updated` (obě s `deployment="objednavky"`) | prázdný výsledek (nic nevisí) |
| `spec_replicas == status_replicas_updated` | 2 řádky (metriky se spárují, prázdný `!=` tedy znamená „v pořádku“, ne rozbitý dotaz) |

Labely řady: `container, deployment, endpoint, instance, job="kube-state-metrics", namespace, pod, service`.

## Soubory

| Soubor | Co se změní |
|---|---|
| `infrastructure/kubernetes/apps/objednavky/base/prometheusrule.yaml` | nový alert `ObjednavkyNasazeniVisi` na konec skupiny `objednavky.alerty` |
| `infrastructure/kubernetes/apps/objednavky/overlays/dev/prometheusrule-patch.yaml` | `replace` výrazu `/spec/groups/1/rules/3/expr` na `objednavky-dev`, `add` labelu `namespace` |
| `infrastructure/kubernetes/apps/objednavky/overlays/prod/prometheusrule-patch.yaml` | totéž pro `objednavky-prod` |
| `infrastructure/kubernetes/apps/objednavky/tests/nasazeni-visi.test.yml` | nový unit test pro `promtool test rules` (není v `kustomization.yaml`, do clusteru nejde) |
| `docs/runbooks/objednavky.md` | nová sekce `## ObjednavkyNasazeniVisi` (Příznak, Diagnostika, Náprava, Ověření, Eskalace) |
| `docs/postmortems/objednavky-dev-oom.md` | úkol „Alert na pody…“ odkazuje na iteraci |
| `docs/adr/0002-detekce-zasekleho-nasazeni.md` | jak poznáme zaseklé nasazení (platí i pro další Deploymenty) |
| `docs/iterations/alert-nasazeni/*` | plan, execution, decisions |

## Kroky

Každý krok je jedna změna a její ověření. Po každém kroku gate, teprve pak další.

1. Uložit vyrenderovaná pravidla dev a prod před změnou → ověření: `kubectl kustomize … | yq 'select(.kind == "PrometheusRule") | .spec' > out/pred-dev.yml` (a prod), `test -s`
2. Alert do `base/prometheusrule.yaml` → ověření: `yq '.spec.groups[1].rules[3].alert' …` ukáže `ObjednavkyNasazeniVisi`
3. Patche dev a prod → ověření: AC-1 pro obě prostředí
4. Diff pravidel před/po → ověření: AC-6 (jen přidaný alert)
5. CI kontrola lokálně → ověření: `promtool check rules` nad base, dev, prod = `SUCCESS`; `amtool check-config` = `SUCCESS`
6. Unit test → ověření: AC-2 (`promtool test rules` = `SUCCESS`), pak kontrola, že test opravdu testuje: dočasně `for: 5m` → `for: 10m` musí test shodit
7. Routing → ověření: AC-3
8. Runbook sekce → ověření: AC-4
9. Odkaz v postmortemu → ověření: `grep -n alert-nasazeni docs/postmortems/objednavky-dev-oom.md`
10. Commit, push, PR, `ci-gate` → ověření: `gh pr checks`
11. Merge, `git push cluster main` (jen na pokyn vlastníka) → ověření: AC-5, AC-7, `kubectl -n objednavky-dev get prometheusrule objednavky -o yaml | grep ObjednavkyNasazeniVisi`

## Dopad

Při nasazení se v `objednavky-dev` a `objednavky-prod` změní jen objekt PrometheusRule `objednavky`. Deployment se nemění: žádný restart podů, žádný výpadek. Prometheus pravidlo načte (operator, label `release: monitoring`); protože teď nic nevisí (dotaz `!=` je prázdný), po nasazení nic nehoří.

## Rollback

1. `git switch main && git pull`
2. `git switch -c fix/revert-alert-nasazeni`
3. `git revert <squash commit>` (squash commit má jednoho rodiče, bez `-m`)
4. push, PR, `ci-gate`, merge
5. `git pull`, `git push cluster main`
6. Ověřit: `kubectl -n objednavky-prod get prometheusrule objednavky -o yaml | grep -c ObjednavkyNasazeniVisi` = `0`, obě Application `Synced`, `Healthy`

## Kdy zastavit

- gate selže
- skutečnost se liší od plánu (jiný stav, cizí změna)
- změna by sáhla mimo soubory v tabulce nebo do nebezpečné zóny bez schválení
- diff pravidel (krok 4) ukáže změnu jinde než v novém alertu

## Otevřené otázky

- [x] Kde v pořadí alert? Na konec (`rules/3`), stávající indexy zůstanou.
- [x] Jak poznat zaseklé nasazení a jak dlouho čekat? Viz ADR 0002 a decisions.md.
