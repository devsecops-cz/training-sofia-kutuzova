# Postmortem: nový pod objednávek v dev padal na paměť (OOMKilled)

Datum 2026-12-07, autor sofia-kutuzova, stav koncept. Postmortem hledá, proč to systém dovolil, ne kdo za to může.

## Shrnutí

Patch od asistenta snížil v dev limit paměti objednávek na 8Mi. Nový pod se při startu hned ukončil s OOMKilled a skončil v CrashLoopBackOff; rollout se na něm zasekl, takže tři staré pody běžely celou dobu. Revert přes pull request vrátil stav: od startu vadného podu (09:43:22) do dokončení rolloutu revertu (09:53:35) uběhlo asi 10 minut.

## Dopad

- Služba: objednávky v dev (`objednavky-dev`). Prod nezasažen (patch byl jen v `overlays/dev`).
- Tři staré pody (ReplicaSet `objednavky-7b7d7b7449`, limit 256Mi) běžely celou dobu; nový pod (`objednavky-7bc55f9879-2g6c4`) nebyl nikdy Ready, takže nedostával provoz.
- Počet selhaných požadavků: neměřeno, během incidentu jsme chybovost v dev nesledovali. Viz úkoly.
- Doba: 09:43:22 až 09:53:35 (asi 10 minut).

## Časová osa

Časy z GitHubu, `git reflog`, historie ArgoCD a událostí Kubernetes (CET, 2026-12-07).

| Čas | Co se stalo |
|---|---|
| 09:39:44 | merge PR #20 „Memory patch to save resources“ (`7f49ab6`), ci-gate zelená |
| 09:40:11 | `git push cluster main` |
| 09:43:22 | ArgoCD synchronizuje `7f49ab6`; vzniká ReplicaSet `objednavky-7bc55f9879` (limit memory 8Mi) a pod `objednavky-7bc55f9879-2g6c4` |
| 09:43:59 | kontejner ukončen: Reason OOMKilled, Exit Code 137 (`kubectl describe pod`, Last State) |
| 09:43:22–09:49:12 | události: 7× start kontejneru, `Readiness probe failed … connection refused`, 19× `BackOff` |
| 09:48:52 | větev `fix/revert-pamet-dev`, 09:49:19 `git revert` (nejpozdější doložený čas, kdy byl problém zjištěn) |
| 09:51:32 | merge PR #21 `Revert "Memory patch to save resources (#20)"` (`ee87d63`) |
| 09:51:43 | `git push cluster main` |
| 09:53:35 | ArgoCD synchronizuje `ee87d63`; vadný pod smazán, rollout dokončen, `objednavky-dev` Synced, Healthy |

- TTD (time to detect): nejvýš 5,5 minuty (09:43:22 → 09:48:52). Alert nepřišel, problém jsem zjistila při sledování podů; přesný čas zjištění nebyl zapsán, 09:48:52 je první doložený krok reakce.
- TTM (time to mitigate): asi 5 minut (09:48:52 → 09:53:35, rollout revertu dokončen).
- TTR (time to resolve): asi 10 minut (09:43:22 → 09:53:35).

## Příčina

1. Proč nový pod padal? Kontejner byl ukončen s OOMKilled (Exit Code 137): překročil limit paměti hned po startu.
2. Proč překročil limit? Limit memory byl 8Mi; běžící pody objednávek používají kolem 20 MB.
3. Proč byl limit 8Mi? Patch `overlays/dev/pamet.yaml` od asistenta („dev má zbytečně velké limity“) prošel merge.
4. Proč ho nic nezastavilo? ci-gate kontroluje monitoring a bezpečnost (joby `monitoring`, `security`), ne limity paměti; před merge nikdo nespustil vyrenderovaný Deployment v clusteru.
5. Proč to stačilo k nasazení? Push do `cluster` nasadí každou změnu v `main` automaticky (ArgoCD auto-sync) a mezi merge a nasazením není žádná kontrola běhu.

Kořenová příčina: nic neověřuje, že nový limit paměti stačí aplikaci, než se změna nasadí.

## Co fungovalo a co ne

Fungovalo:

- Rolling update se zasekl na prvním novém podu (nikdy nebyl Ready), tři staré pody obsluhovaly celou dobu.
- `kubectl describe pod` ukázal příčinu přímo: OOMKilled, Exit Code 137.
- Revert přes pull request a push do `cluster` vrátil stav za 2 minuty od pushe (09:51:43 → 09:53:35).

Nefungovalo:

- Žádný alert: problém jsem našla jen proto, že jsem pody sledovala.
- Události (`kubectl get events`) OOMKilled neukazují, jen `Readiness probe failed` a `BackOff`; to svádí k hledání chyby v readiness sondě.
- Přesný čas zjištění jsem nezapsala.

## Asistent

- Patch `pamet.yaml` (limit 8Mi) navrhl asistent.
- Při incidentu jsem asistentovi poslala jen výstup `kubectl -n objednavky-dev get events`, bez secretů.
- Odpověď: z těch výstupů příčinu určit nedokáže.
- Co bylo správně: v událostech OOMKilled opravdu není, jen `Readiness probe failed` a `BackOff`, takže asistent správně nehádal. Příčinu jsem ověřila sama přes `kubectl describe pod` (Last State: Terminated, Reason OOMKilled, Exit Code 137).
- Po incidentu: asistent (Claude Code) z mých poznámek, Gitu, historie ArgoCD a událostí sepsal koncept tohoto postmortemu; časy a výstupy jsem zkontrolovala.

## Úkoly

| Úkol | Vlastník | Termín |
|---|---|---|
| Alert na zaseklé nasazení (rollout se nedokončí, jako 2026-12-07): řeší iterace [alert-nasazeni](../iterations/alert-nasazeni/requirement.md), alert `ObjednavkyNasazeniVisi` | sofia-kutuzova | 2026-12-14 |
| Alert na pody v CrashLoopBackOff / OOMKilled mimo nasazení (např. únik paměti po dokončeném rolloutu); `ObjednavkyNasazeniVisi` to nepokrývá | sofia-kutuzova | 2026-12-21 |
| Před merge změny `resources` nasadit vyrenderovaný Deployment na zkoušku a ověřit, že pod je Ready bez restartů; zapsat do `CLAUDE.md` | sofia-kutuzova | 2026-12-14 |
| Měřit chybovost objednávek v dev, aby byl dopad incidentu změřitelný | sofia-kutuzova | 2026-12-21 |
| Při incidentu zapisovat čas zjištění a každého kroku (`date` před příkazem) | sofia-kutuzova | průběžně, od příštího incidentu |
| Limit paměti objednávek 128Mi v dev i prod podle naměřené spotřeby (~20 MB) | sofia-kutuzova | hotovo, PR #22 |
