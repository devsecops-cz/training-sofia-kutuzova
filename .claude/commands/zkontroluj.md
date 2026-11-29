---
description: Nezávislá kontrola změny proti zadání, plánu a pravidlům; nic neopravuje
argument-hint: <nazev-iterace>
---
# Zkontroluj iteraci $ARGUMENTS

Spouštěj v nové session, ne v té, kde se změna psala: autor obhajuje vlastní zdůvodnění.

## Role
Najdi problémy. Nic neopravuj a nic neschvaluj; schvaluje člověk.

## Předpoklady
- Gates z `CLAUDE.md` prošly. Jinak STOP: nejdřív gates, pak kontrola.

## Postup
1. Přečti `requirement.md` a `plan.md` iterace a `git diff main...HEAD`.
2. Ke každému změněnému řádku najdi, které zadání nebo krok plánu ho chce. Řádek bez důvodu je nález.
3. Zkontroluj pravidla z `CLAUDE.md`, akceptační kritéria a rollback.
4. Tvrzení o stavu ověř příkazem, ne odhadem.

## Smíš měnit
Nic.

## Výstup
Tabulka nálezů: soubor a řádek, co je špatně, závažnost (CRITICAL, HIGH, MEDIUM, LOW), proč. Žádný nález je taky výsledek.
