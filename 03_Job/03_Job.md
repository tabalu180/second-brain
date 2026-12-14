# 03 – Job

**Zweck:** Beruf, Ehrenamt, Feuerwehr, Rettungsdienst, SK Tautz GmbH

## Gehört hierher

- Dienstanweisungen, Übungsabende, Einsatznachbereitungen (ohne Personendaten Dritter)
- Fortbildungen, Zertifikate, Gültigkeiten (mit Ablaufdatum)
- Themen der SK Tautz GmbH, die du als GF verantwortest

## Gehört nicht hierher

- Vertrauliche Personaldaten, Kundendaten, Dokumente mit Klarnamen Dritter
- Reine Termine ohne Inhalt (die gehören in den Kalender)

## Leitfragen

- Welche Qualifikation läuft demnächst ab?
- Was habe ich gelernt, das ich beim nächsten Einsatz anders mache?

## Notizen

- [[BRK Rettungsdienst]] — MPG-Einweisungen, Geräte- und Fahrzeugunterweisungen beim BRK Regensburg

```dataview
TABLE created AS Angelegt
FROM "03_Job"
WHERE type != "hub" AND file.path != this.file.path
SORT created DESC
LIMIT 15
```

## Verwandt

- [[04_Finanzen]]
- [[10_Haben]]
