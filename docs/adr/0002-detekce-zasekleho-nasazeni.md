# ADR 0002: zaseklé nasazení poznáme podle aktualizovaných replik, alert po 5 minutách

- Stav: navrženo
- Datum: 2026-12-07
- Souvisí: iterace [alert-nasazeni](../iterations/alert-nasazeni/requirement.md), [postmortem objednavky-dev-oom](../postmortems/objednavky-dev-oom.md)

Stav je navrženo, přijato, nebo nahrazeno ADR NNNN. Přijaté ADR se nepřepisuje: změnu rozhodnutí zapíše nové ADR, které staré nahradí.

## Kontext

Při incidentu 2026-12-07 se rollout objednávek v dev zasekl na prvním novém podu (OOMKilled, CrashLoopBackOff) a 10 minut nic neupozornilo. Staré pody běžely dál, takže alert na úplný výpadek (`ObjednavkyNedostupne`) nehořel a nemá hořet.

Prometheus nevidí `kubectl rollout status`; o Deploymentech ví jen z metrik kube-state-metrics. Deploymenty mají `progressDeadlineSeconds: 600` (výchozí) a RollingUpdate 25 %/25 %: se 3 replikami je `maxUnavailable` 0 a `maxSurge` 1, takže starý pod zmizí, až když je nový dostupný. Zaseklý rollout proto vždy znamená, že aktualizovaných replik je méně, než kolik jich Deployment chce. Normální rollout objednávek trvá desítky sekund (v prod s `minReadySeconds: 10` asi půl minuty).

Metriky `kube_deployment_spec_replicas`, `kube_deployment_status_replicas_updated` a `kube_deployment_status_condition` jsou v clusteru `onb` k dispozici; výrazy byly vyzkoušeny v Prometheus UI 2026-12-07 (viz `plan.md` iterace).

Totéž rozhodnutí bude potřeba pro každý další Deployment, který dostane alert na nasazení.

## Rozhodnutí

Zaseklé nasazení poznáme tak, že `kube_deployment_spec_replicas` se nerovná `kube_deployment_status_replicas_updated`, a alert spustíme, když to trvá 5 minut (`for: 5m`). Alert má `severity: critical` a `team: objednavky`, jde tedy na pager.

## Zvažované varianty

| Varianta | Pro | Proti |
|---|---|---|
| **požadované ≠ aktualizované repliky, `for: 5m` (zvoleno)** | hoří i když staré pody běží (dnešní incident by zachytil v 09:48, 5 min po startu); nezávisí na `progressDeadlineSeconds`; jednoduchý výraz | vlastní práh 5 min je odhad; nechytí rollout, kde jsou všechny repliky aktualizované, ale nedostupné (u 3 replik a 25 %/25 % nenastane) |
| podmínka `Progressing` = false (`ProgressDeadlineExceeded`) | přesně to, co Kubernetes sám považuje za zaseklé; standard v kubernetes-mixin | hoří až po `progressDeadlineSeconds` (600 s) plus `for`; dnešní incident by zachytil nejdřív v 09:53, kdy už byl revert hotový |
| požadované ≠ dostupné repliky | hlídá i nedostupné pody mimo rollout | při dnešním incidentu byly dostupné všechny 3 staré repliky, alert by nehořel |
| `for: 15m` (jako kubernetes-mixin) | méně falešných poplachů u pomalých rolloutů | 15 minut zaseklého nasazení bez upozornění; delší než celý dnešní incident |

## Důsledky

- Lepší: zaseklé nasazení v dev i prod budí pager do 5 minut, i když služba ještě běží na starých podech.
- Horší: rollout, který legitimně trvá déle než 5 minut (víc replik, pomalý start), spustí falešný alert. Kdo zvedne repliky nebo `minReadySeconds`, musí práh přepočítat.
- Hlídat: alert potřebuje kube-state-metrics; bez monitoringu v clusteru nehoří nic.
- V 5. minutě alert hoří, ale `kubectl rollout status` a ArgoCD ještě ukazují Progressing (Kubernetes to vzdá až po 600 s). Runbook to musí říct.
- Alert hoří i u záměrně pozastaveného rolloutu (`kubectl rollout pause`).
- Hlídat: změna strategie (`maxUnavailable` > 0) by umožnila zaseklý rollout s aktualizovanými, ale nedostupnými replikami; pak výraz rozšířit v novém ADR.
