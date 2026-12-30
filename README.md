# Quartermaster

A small construction assistant for Hearts of Iron IV 1.20. It queues logistics, air defence and
industry projects in the normal construction queue. Nothing is finished instantly.

**Status: not yet tested in game.** Static checks against the 1.20 game files pass. Expect bugs.

## What it does

Switch each part on separately in the Quartermaster decisions. Active parts run once a month.

| Part | Builds |
|---|---|
| Logistics | railways, supply hubs, infrastructure |
| Air Defence | air bases behind the front, anti-air in bombed states |
| Industry | civilian and military factories, refineries in a lasting fuel crisis |

Railway projects cost a flat 3400 construction, whatever the length of the line. On long lines
this is cheaper than building the same upgrade by hand, on short lines it is more expensive.

It does not touch trade, production lines, front lines or air wings.

## Install

1. Download this repository (Code, Download ZIP).
2. Copy the folder `quartermaster` and the file `quartermaster.mod` into
   `Documents\Paradox Interactive\Hearts of Iron IV\mod\`.
3. In the launcher, add Quartermaster to your playset.
4. Start a new game without Ironman (Ironman is untested).

## Deutsch

Ein kleiner Bau-Assistent für Hearts of Iron IV 1.20. Er reiht Logistik-, Luftabwehr- und
Industrieprojekte in die normale Bauschlange ein. Nichts wird sofort fertig.

**Stand: noch nicht im Spiel getestet.** Die statischen Prüfungen gegen die Spieldateien 1.20
sind bestanden. Rechne mit Fehlern.

Jeder Teil wird einzeln in den Quartermaster-Entscheidungen eingeschaltet und läuft einmal im
Monat. Schienenprojekte kosten pauschal 3400 Bauleistung: Auf langen Strecken ist das billiger
als von Hand, auf kurzen teurer. Handel, Produktionslinien, Fronten und Geschwader bleiben
unberührt.

Installation: Repository als ZIP laden, den Ordner `quartermaster` und die Datei
`quartermaster.mod` nach `Dokumente\Paradox Interactive\Hearts of Iron IV\mod\` kopieren, im
Launcher zum Playset hinzufügen, neues Spiel ohne Ironman starten.

## Origin / Herkunft

Based on [Iron Secretary](https://github.com/usermbzlj/Iron-Secretary) (MIT). See `ORIGIN.md`.
