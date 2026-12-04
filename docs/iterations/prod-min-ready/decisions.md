# Rozhodnutí: minReadySeconds 10 for objednávky in prod

Iterace: prod-min-ready

Rozhodnutí v rámci téhle iterace. Rozhodnutí, které platí i pro další změny, patří do ADR (`docs/adr/`) a sem jen odkaz.

| Rozhodnutí | Zvažované varianty | Proč tahle | Kdo, kdy |
|---|---|---|---|
| `minReadySeconds: 10` in prod only, see [ADR 0001](../../adr/0001-min-ready-v-prod.md) | 10 s, 30 s, stricter readiness probe | see [ADR 0001-min-ready-v-prod](../../adr/0001-min-ready-v-prod.md) | sofia-kutuzova, 2026-12-04 |
