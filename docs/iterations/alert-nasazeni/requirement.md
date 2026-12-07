# Zadání: alert ObjednavkyNasazeniVisi na zaseklé nasazení objednávek

Iterace: alert-nasazeni | Stav: hotovo | Úroveň: L2 | Autor: sofia-kutuzova | Datum: 2026-12-07

Zadání píšeš ty, ne asistent. Když nedokážeš napsat akceptační kritérium, zadání ještě není hotové.

## Kontext

Incident 2026-12-07 ([postmortem](../../postmortems/objednavky-dev-oom.md)): patch s limitem paměti 8Mi poslal nový pod objednávek v dev do OOMKilled a CrashLoopBackOff. Rollout se zasekl na prvním novém podu (staré pody běžely dál), ale žádný alert nepřišel: `ObjednavkyNedostupne` hlídá jen úplný výpadek a ten nenastal. Problém se našel jen díky ručnímu sledování podů. Úkol z postmortemu byl „alert na pody v CrashLoopBackOff / OOMKilled“; tahle iterace řeší jeho část, která incident 2026-12-07 způsobila: zaseklé nasazení. Pády podů mimo nasazení (spec = updated) alert nezachytí; v postmortemu zůstávají jako samostatný otevřený úkol.

## Rozsah

### V rozsahu

- nový alert `ObjednavkyNasazeniVisi` v `infrastructure/kubernetes/apps/objednavky/base/prometheusrule.yaml`: spustí se, když se nasazení Deploymentu `objednavky` nedokončí; labely `severity: critical`, `team: objednavky`; `runbook_url` na `docs/runbooks/objednavky.md#objednavkynasazenivisi`
- výraz a label `namespace` pro nový alert v `overlays/dev/prometheusrule-patch.yaml` a `overlays/prod/prometheusrule-patch.yaml`
- nová sekce `## ObjednavkyNasazeniVisi` v `docs/runbooks/objednavky.md`
- unit test alertu pro `promtool test rules`
- odkaz z úkolu v `docs/postmortems/objednavky-dev-oom.md` na tuto iteraci

### Mimo rozsah

- stávající alerty a záznamová pravidla (beze změny výrazů, pořadí i labelů)
- `monitoring/values.yaml` (routing Alertmanageru: `team = "objednavky"` už jde na `pager`)
- `ci.yml` (spouštění unit testu v CI je samostatná změna)
- změny instalace kube-prometheus-stack (`helm`)
- `progressDeadlineSeconds` a další nastavení Deploymentu

## Akceptační kritéria

Každé kritérium je jedna podmínka, kterou ověří příkaz. „Funguje“ není kritérium.

- [ ] AC-1: `kubectl kustomize infrastructure/kubernetes/apps/objednavky/overlays/dev | yq 'select(.kind == "PrometheusRule") | .spec.groups[1].rules[3]'` ukáže `alert: ObjednavkyNasazeniVisi` s `namespace="objednavky-dev"` ve výrazu, labely `team: objednavky`, `namespace: objednavky-dev` a `runbook_url` končící `#objednavkynasazenivisi`; pro `overlays/prod` totéž s `objednavky-prod`
- [ ] AC-2: `promtool test rules` s unit testem ukáže `SUCCESS`: při zaseklém rolloutu (3 požadované, 1 aktualizovaná replika) alert po 5 minutách hoří, při rolloutu dokončeném do 5 minut nehoří
- [ ] AC-3: `amtool config routes test --config.file=alertmanager.yml team=objednavky alertname=ObjednavkyNasazeniVisi` ukáže `pager`
- [ ] AC-4: `grep -n "^## ObjednavkyNasazeniVisi" docs/runbooks/objednavky.md` najde sekci
- [ ] AC-5: job `monitoring` (promtool check rules) prošel v PR i v posledním runu CI po pushi do `main`; `main` stále vyžaduje `ci-gate`

Od L2 i negativní: co se stát nesmí.

- [ ] AC-6: `diff` vyrenderovaných pravidel dev a prod před změnou a po ní ukáže jen přidaný alert `ObjednavkyNasazeniVisi`, ostatní pravidla beze změny
- [ ] AC-7: po `git push cluster main` jsou `objednavky-dev` a `objednavky-prod` `Synced` a `Healthy` a pody objednávek se nerestartovaly (změna se týká jen objektu PrometheusRule)

## Riziko

Úroveň L2: mění se `base/` (dev i prod najednou) a `prometheusrule.yaml` s oběma `prometheusrule-patch.yaml`, což jsou nebezpečné zóny z `CLAUDE.md` (patche adresují pravidla podle indexu). Alert jde na pager. Blast radius: jen objekty PrometheusRule `objednavky` v `objednavky-dev` a `objednavky-prod`; špatný index v patchi by tiše přepsal výraz jiného alertu, chybný alert by budil pager zbytečně nebo vůbec. Deployment ani pody se nemění.

Monitoring byl po modulu 8 odinstalovaný; 2026-12-07 znovu nainstalován, takže alert se po nasazení začne vyhodnocovat. Zaseklý rollout se v clusteru úmyslně nevyvolává, chování alertu ověřuje unit test (AC-2).

## Brány

| Gate | Kde běží |
|---|---|
| `kubectl kustomize` dev i prod, diff pravidel (AC-1, AC-6) | lokálně |
| `promtool check rules`, `promtool test rules`, `amtool config routes test` (AC-2, AC-3) | lokálně, Docker |
| PR do `main`, `ci-gate` zelená (monitoring + security) | GitHub |
| push do `cluster`, sync ArgoCD (AC-7) | cluster `onb` |

## Rollback

`git revert <squash commit>` na `main` přes pull request, pak `git push cluster main`; ArgoCD vrátí PrometheusRule v obou prostředích. Vráceno, když `kubectl -n objednavky-prod get prometheusrule objednavky -o yaml | grep -c ObjednavkyNasazeniVisi` ukáže `0` a obě Application jsou `Synced` a `Healthy`.

## Otevřené otázky

- žádné

## Schválení

Od L2: kdo schválil zadání a plán a kdy (odkaz na review pull requestu).

- Zadání: sofia-kutuzova, 2026-12-07 11:31, v chatu s asistentem před změnou kódu (HEAD `9255a5b`, viz execution.md, Předpoklady); review a rozhodnutí o nálezech: https://github.com/devsecops-cz/training-sofia-kutuzova/pull/24#issuecomment-7482036833
- Plán: sofia-kutuzova, 2026-12-07 11:31, totéž
