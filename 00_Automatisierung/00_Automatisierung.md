# 00 – Automatisierung

**Zweck:** Systeme, Werkzeuge und Abläufe, die dir Arbeit abnehmen

## Gehört hierher

- Hermes-Setups, Cronjobs, Skripte, Backup-Läufe (nur *wie*, nicht die Secrets)
- Vorlagen und Inbox liegen als Unterordner hier
- Werkzeug-Entscheidungen: welches Tool, warum, was es ersetzt

## Gehört nicht hierher

- Zugangsdaten, API-Keys, Passwörter — niemals in den Vault
- Betriebliche Vorgänge der SK Tautz GmbH → 03_Job

## Leitfragen

- Welche Routine kostet mich Zeit und lässt sich automatisieren?
- Was habe ich gebaut und wie starte ich es in sechs Monaten wieder?

## Notizen

```dataview
TABLE created AS Angelegt
FROM "00_Automatisierung"
WHERE type != "hub" AND file.path != this.file.path
SORT created DESC
LIMIT 15
```

## Verwandt

- [[03_Job]]
- [[04_Finanzen]]
- [[09_Dokumente]]
