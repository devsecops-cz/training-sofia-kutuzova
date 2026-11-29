# Postmortem: <co se stalo>

Datum, autor, stav (koncept, schváleno). Postmortem hledá, proč to systém dovolil, ne kdo za to může.

Údaj, který nemáš doložený (log, alert, příkaz, run CI), napiš jako [DOPLNIT]. Postmortem s [DOPLNIT] není hotový. Koncept smí napsat asistent; fakta dodáváš ty.

## Shrnutí

Dvě nebo tři věty: co zákazníci zažili, jak dlouho, co to vyřešilo.

## Dopad

Kdo a kolik: služby, requesty, doba.

## Časová osa

Časy ze skutečnosti (alert, logy, příkazy, Git), ne z paměti.

| Čas | Co se stalo |
|---|---|
| hh:mm | ... |

- TTD (time to detect): od začátku problému do alertu
- TTM (time to mitigate): od alertu do zmírnění
- TTR (time to resolve): od začátku do vyřešení

## Příčina

Pětkrát proč: od příznaku ke kořenové příčině. Bezprostřední příčina („limit byl malý“) ještě není kořenová („nic nekontroluje limity před nasazením“).

## Co fungovalo a co ne

## Asistent

Kde při incidentu pomohl asistent, co jsme mu poslali (bez secretů) a co z jeho odpovědi jsme ověřili a čím.

## Úkoly

| Úkol | Vlastník | Termín |
|---|---|---|
