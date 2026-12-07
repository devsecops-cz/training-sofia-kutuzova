# Rozhodnutí: alert ObjednavkyNasazeniVisi na zaseklé nasazení objednávek

Iterace: alert-nasazeni

Rozhodnutí v rámci téhle iterace. Rozhodnutí, které platí i pro další změny, patří do ADR (`docs/adr/`) a sem jen odkaz.

| Rozhodnutí | Zvažované varianty | Proč tahle | Kdo, kdy |
|---|---|---|---|
| Výraz požadované ≠ aktualizované repliky, `for: 5m`, viz [ADR 0002](../../adr/0002-detekce-zasekleho-nasazeni.md) | podmínka `Progressing`, požadované ≠ dostupné, `for: 15m` | viz [ADR 0002](../../adr/0002-detekce-zasekleho-nasazeni.md) | sofia-kutuzova, 2026-12-07 |
| Alert na konec skupiny (`rules/3`) | doprostřed skupiny podle závažnosti | patche adresují pravidla podle indexu; na konci se indexy stávajících alertů neposunou | sofia-kutuzova, 2026-12-07 |
| `severity: critical` | `warning` | zaseklé nasazení vyžaduje zásah člověka (revert); konvence: critical má `runbook_url` | sofia-kutuzova, 2026-12-07 |
| Unit test v `apps/objednavky/tests/`, CI ho zatím nespouští | test jen v `out/` (necommitovaný); přidat do `ci.yml` hned | důkaz musí jít pustit znovu; změna `ci.yml` je nebezpečná zóna a mimo rozsah | sofia-kutuzova, 2026-12-07 |
