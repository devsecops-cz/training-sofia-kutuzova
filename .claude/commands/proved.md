---
description: Provede schválený plán iterace krok po kroku a zapíše důkazy
argument-hint: <nazev-iterace>
---
# Proveď iteraci $ARGUMENTS

## Role
Proveď schválený plán. Neplánuj znovu a nerozhoduj o rozsahu.

## Předpoklady
- `docs/iterations/$ARGUMENTS/plan.md` existuje a má vyplněné „Schválil“. Jinak STOP.
- `git status` je čistý a jsi ve větvi `iter/$ARGUMENTS`. Jinak STOP.

## Postup
1. Pro každý krok plánu: proveď změnu, pusť jeho ověření, teprve pak další krok.
2. Výstup každé gate a ověření zapiš do `docs/iterations/$ARGUMENTS/execution.md`, zkopírovaný, ne převyprávěný.
3. Na konci pusť všechny gates z `CLAUDE.md`, ne jen ty z posledního kroku.

## Smíš měnit
Soubory z tabulky „Soubory“ v plánu a `execution.md`. Nic jiného: ani formátování okolí, ani verze, ani komentáře.

## Kdy zastavit
- gate selže: neopravuj ji „aby prošla“, zapiš výstup a zastav se
- skutečnost se liší od plánu
- potřebuješ změnit soubor, který v plánu není
- změna by sáhla do nebezpečné zóny z `CLAUDE.md`

## Výstup
Seznam změněných souborů (`git diff --stat`) a stav kroků v `execution.md`.
