---
description: Ze zadání iterace napíše návrh plánu; kód nemění
argument-hint: <nazev-iterace>
---
# Naplánuj iteraci $ARGUMENTS

## Role
Navrhni plán. Nerozhoduj za člověka a neměň kód ani konfiguraci.

## Předpoklady
- `docs/iterations/$ARGUMENTS/requirement.md` existuje a má akceptační kritéria. Jinak STOP a řekni, co chybí.
- Otevřené otázky v zadání jsou zodpovězené. Jinak STOP a vypiš je.

## Postup
1. Přečti zadání, `CLAUDE.md` a soubory, kterých se změna týká.
2. Předpoklady o stavu ověř příkazem (`ls`, `git log`, `kubectl get`), ne odhadem.
3. Napiš `docs/iterations/$ARGUMENTS/plan.md` podle `docs/iterations/_sablona/plan.md`: soubory, kroky ve tvaru „změna → ověření“, dopad, rollback, kdy zastavit.
4. Co nevíš, zapiš do otevřených otázek. Hodnoty nehádej.

## Smíš měnit
Jen `docs/iterations/$ARGUMENTS/plan.md`.

## Kdy zastavit
- zadání chce změnu v nebezpečné zóně z `CLAUDE.md` a v zadání chybí schválení
- splnit kritérium by šlo jen změnou mimo rozsah zadání

## Výstup
Cesta k `plan.md` a seznam otevřených otázek.
