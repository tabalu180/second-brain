---
type: note
created: 2026-12-23
tags: [automatisierung, systembericht, server, archiv]
status: aktiv
---
# Berichtsarchiv

Jeder Systembericht wird dauerhaft abgelegt, damit sich Kennzahlen über die Zeit vergleichen lassen statt nur den letzten Stand zu lesen.

## Wo

- **Berichte:** `~/.hermes/reports/system/<datum>.md` – reiner Berichtstext, ein Frontmatter-Kopf mit Datum und Quelle. Mehrere Läufe am selben Tag bekommen die Uhrzeit im Dateinamen (`2026-12-09_2158.md`).
- **Kennzahlen:** `~/.hermes/reports/metrics.csv` – eine Zeile pro Lauf: Uptime in Tagen, Load, RAM belegt/gesamt, Disk-Auslastung, Inode-Auslastung, größter Prozess, Anzahl Maßnahmen, höchste Priorität, Zahl der Journal-Quellen mit Treffern in 24 h.
- **Quelle:** die Rohausgaben der Cron-Läufe unter `~/.hermes/cron/output/<job-id>/`. Das Archiv ist die aufbereitete Sicht darauf, die Rohdateien bleiben unangetastet.

## Bedienung

```
~/.hermes/scripts/report-archive.py --new      # neue Berichte einsammeln (läuft automatisch)
~/.hermes/scripts/report-archive.py --backfill # alles neu einlesen
~/.hermes/scripts/report-archive.py --list 20  # Kennzahlen-Tabelle der letzten 20 Läufe
```

Automatisch: Cron-Eintrag `45 10 * * 6` – eine Dreiviertelstunde nach dem Wochenbericht (Sa 10:00). Der Import ist idempotent, ein zweiter Lauf ändert nichts.

## Was die Tabelle zeigt

Die Spalten sind bewusst so gewählt, dass Verschlechterungen auffallen, bevor sie weh tun: steigende Disk-Auslastung, wachsender Speicherverbrauch des Agenten, mehr Maßnahmen mit hoher Priorität. Ein Blick auf `--list` beantwortet „wird es besser oder schlechter?" ohne den letzten Bericht lesen zu müssen.

## Verwandt

- [[00_Automatisierung]]
- [[Vault-Setup]]
