# Provedení: alert ObjednavkyNasazeniVisi na zaseklé nasazení objednávek

Iterace: alert-nasazeni | Plán: plan.md | Stav: rozpracováno

Důkaz je výstup příkazu, který si kdokoli pustí znovu: zkopírovaný z terminálu, nebo odkaz na run CI. Věta „prošlo to“ důkaz není, ani když ji napsal asistent.

## Předpoklady (2026-12-07 11:31)

```
$ git status -sb
## iter/alert-nasazeni
$ git rev-parse --short HEAD
9255a5b
$ grep -n "Schválil" docs/iterations/alert-nasazeni/plan.md
3:Iterace: alert-nasazeni | Zadání: requirement.md | Stav: schváleno | Schválil: Sofia Kutuzova 7.12.2026
$ kubectl config current-context
kind-onb
$ helm list -n monitoring
NAME        NAMESPACE   REVISION  UPDATED                               STATUS    CHART                          APP VERSION
monitoring  monitoring  1         2026-12-07 11:21:25.488897 +0100 CET  deployed  kube-prometheus-stack-92.13.1  v0.94.1
```

## Kroky

| Krok plánu | Stav | Poznámka |
|---|---|---|
| 1 | hotovo | pravidla dev a prod před změnou v `out/pred-*.yml` (45 řádků každé) |
| 2 | hotovo | alert v `base/prometheusrule.yaml` jako `rules/3` |
| 3 | hotovo | patche dev a prod: `replace` výrazu, `add` labelu `namespace` |
| 4 | hotovo | diff: jen přidaný alert |
| 5 | hotovo | `promtool check rules`, `amtool check-config`: SUCCESS |
| 6 | hotovo | unit test SUCCESS; s `for: 10m` test selže |
| 7 | hotovo | route test: `pager` |
| 8 | hotovo | runbook sekce `## ObjednavkyNasazeniVisi` |
| 9 | hotovo | úkol v postmortemu odkazuje na iteraci |
| 10 | hotovo | commit `bc9ab97`, PR #24, `ci-gate` pass |
| 10a | hotovo | review `/zkontroluj alert-nasazeni` v nové session: 2 nálezy, viz Nálezy review |
| 11 | čeká | merge, `git push cluster main` (na pokyn vlastníka) |

### Krok 1

```
$ for e in dev prod; do kubectl kustomize $R/overlays/$e | yq 'select(.kind == "PrometheusRule") | .spec' > out/pred-$e.yml; done
$ wc -l out/pred-*.yml
      45 out/pred-dev.yml
      45 out/pred-prod.yml
      90 total
```

### Krok 2 a 3 (AC-1)

```
$ yq '.spec.groups[1].rules[3].alert' infrastructure/kubernetes/apps/objednavky/base/prometheusrule.yaml
ObjednavkyNasazeniVisi
$ kubectl kustomize infrastructure/kubernetes/apps/objednavky/overlays/dev | yq 'select(.kind == "PrometheusRule") | .spec.groups[1].rules[3]'
alert: ObjednavkyNasazeniVisi
annotations:
  runbook_url: https://github.com/devsecops-cz/training-sofia-kutuzova/blob/main/docs/runbooks/objednavky.md#objednavkynasazenivisi
  summary: Nasazení objednávek v {{ $labels.namespace }} se 5 minut nedokončilo
expr: |
  kube_deployment_spec_replicas{namespace="objednavky-dev", deployment="objednavky"}
    != kube_deployment_status_replicas_updated{namespace="objednavky-dev", deployment="objednavky"}
for: 5m
labels:
  namespace: objednavky-dev
  severity: critical
  team: objednavky
```

Prod: stejný výstup s `objednavky-prod` ve výrazu i v labelu `namespace`.

### Krok 4 (AC-6)

```
$ diff out/pred-dev.yml out/rules-dev.yml
45a46,57
>       - alert: ObjednavkyNasazeniVisi
>         annotations:
>           runbook_url: https://github.com/devsecops-cz/training-sofia-kutuzova/blob/main/docs/runbooks/objednavky.md#objednavkynasazenivisi
>           summary: Nasazení objednávek v {{ $labels.namespace }} se 5 minut nedokončilo
>         expr: |
>           kube_deployment_spec_replicas{namespace="objednavky-dev", deployment="objednavky"}
>             != kube_deployment_status_replicas_updated{namespace="objednavky-dev", deployment="objednavky"}
>         for: 5m
>         labels:
>           namespace: objednavky-dev
>           severity: critical
>           team: objednavky
```

Prod: stejný diff (`45a46,57`) s `objednavky-prod`. Ostatní řádky beze změny.

### Krok 5

```
$ docker run … quay.io/prometheus/prometheus:v3.15.0 promtool check rules rules-base.yml rules-dev.yml rules-prod.yml
Checking rules-base.yml
  SUCCESS: 7 rules found

Checking rules-dev.yml
  SUCCESS: 7 rules found

Checking rules-prod.yml
  SUCCESS: 7 rules found
$ docker run … quay.io/prometheus/alertmanager:v0.34.1 amtool check-config alertmanager.yml
Checking 'alertmanager.yml'  SUCCESS
```

### Krok 6 (AC-2)

Unit test `infrastructure/kubernetes/apps/objednavky/tests/nasazeni-visi.test.yml` (labely řad zkopírované ze skutečné řady v Prometheus):

```
$ cp infrastructure/kubernetes/apps/objednavky/tests/nasazeni-visi.test.yml out/
$ docker run --rm -v "$PWD/out":/c -w /c --entrypoint "" quay.io/prometheus/prometheus:v3.15.0 promtool test rules nasazeni-visi.test.yml
  SUCCESS
```

Kontrola, že test opravdu testuje: pravidla s `for: 10m` místo `for: 5m` (jen v `out/`, nic necommitováno):

```
$ promtool test rules test-10m.yml
  FAILED:
    name: zasekly rollout hori po 5 minutach,
    alertname: ObjednavkyNasazeniVisi, time: 7m,
        exp:[ 0: Labels:{alertname="ObjednavkyNasazeniVisi", … namespace="objednavky-dev", … severity="critical", team="objednavky"} … ],
        got:[]
```

### Krok 7 (AC-3)

```
$ docker run … quay.io/prometheus/alertmanager:v0.34.1 amtool config routes test --config.file=alertmanager.yml team=objednavky alertname=ObjednavkyNasazeniVisi
pager
```

### Krok 8 (AC-4)

```
$ grep -n "^## ObjednavkyNasazeniVisi" docs/runbooks/objednavky.md
174:## ObjednavkyNasazeniVisi
```

### Krok 9

```
$ grep -n "alert-nasazeni" docs/postmortems/objednavky-dev-oom.md
72:| Alert na pody v CrashLoopBackOff / OOMKilled v `objednavky-dev`: řeší iterace [alert-nasazeni](../iterations/alert-nasazeni/requirement.md) (alert `ObjednavkyNasazeniVisi`) | sofia-kutuzova | 2026-12-14 |
```

### Krok 10

```
$ git log --oneline -1
bc9ab97 feat(monitoring): alert ObjednavkyNasazeniVisi for stuck rollouts
$ gh pr checks 24
ci-gate	pass	3s	https://github.com/devsecops-cz/training-sofia-kutuzova/actions/runs/47801824607/job/146569799957
monitoring	pass	18s	https://github.com/devsecops-cz/training-sofia-kutuzova/actions/runs/47801824607/job/146569548811
security	pass	25s	https://github.com/devsecops-cz/training-sofia-kutuzova/actions/runs/47801824607/job/146569548339
```

## Brány

| Gate | Výsledek | Důkaz |
|---|---|---|
| Lokální render dev a prod, alert na `rules/3` | prošla | krok 2 a 3 |
| Diff pravidel: jen přidaný alert | prošla | krok 4 |
| `promtool check rules`, `amtool check-config` | prošla | krok 5 |
| `promtool test rules` | prošla | krok 6 |
| `amtool config routes test` | prošla | krok 7 |
| PR, `ci-gate` | prošla | krok 10 |
| push do `cluster`, sync ArgoCD | čeká | |

## Akceptační kritéria

| Kritérium | Výsledek | Důkaz |
|---|---|---|
| AC-1 | splněno | krok 2 a 3 |
| AC-2 | splněno | krok 6 |
| AC-3 | splněno | krok 7 |
| AC-4 | splněno | krok 8 |
| AC-5 | čeká | |
| AC-6 | splněno | krok 4 |
| AC-7 | čeká | |

## Odchylky od plánu

- Monitoring byl po modulu 8 odinstalovaný; vlastník ho 2026-12-07 11:21 znovu nainstaloval (příkaz z hlavičky `values.yaml`), aby šly výrazy vyzkoušet v Prometheus (výsledky v `plan.md`).
- Krok 2: první pokus o úpravu `base/prometheusrule.yaml` asistent neuložil (nástroj soubor odmítl), patche se přitom připsaly. Před renderem doplněno, render proběhl až nad oběma změnami.
- Krok 10a (review) v plánu chyběl: plán šel z `ci-gate` rovnou na merge. Doplněno před merge na dotaz vlastníka; review v nové session (`/zkontroluj` ji vyžaduje, autor nemá kontrolovat sám sebe).
- Commity na větvi a první popis PR #24 nesly řádky s atribucí AI; podle pravidla vlastníka (2026-12-07) z popisu PR odstraněny, squash commit v `main` je mít nebude.

## Nálezy review

Review: `/zkontroluj alert-nasazeni` v nové session, 2026-12-07. Rozhodnutí: vlastník.

| Nález | Závažnost | Co s ním |
|---|---|---|
| 1. `objednavky-dev-oom.md:72`, `requirement.md:9`: úkol z postmortemu je „alert na pody v CrashLoopBackOff / OOMKilled“, iterace řeší zaseklé nasazení a postmortem tvrdil, že úkol „řeší“; OOMKilled po dokončeném rolloutu alert nezachytí | MEDIUM | Opraveno (varianta A): úkol v postmortemu rozdělen na „zaseklé nasazení“ (řeší tahle iterace) a „pády podů mimo nasazení“ (otevřený úkol); Kontext v `requirement.md` to říká |
| 2. `requirement.md:3, 71-72`: schválení odkazuje na PR #24 bez review, PR vznikl až po commitu kódu; hlavička zadání `Stav: návrh` proti sekci Schválení | MEDIUM | Opraveno: `Stav: schváleno`; schválení zapsáno, jak proběhlo (v chatu 11:31 před změnou kódu, doloženo v Předpokladech); rozhodnutí o nálezech jako komentář vlastníka v PR #24 |
