# 09 – Dokumente

**Zweck:** Register und Ablage für Papiere und Dateien

## Gehört hierher

- Ein Register: Dokument, ausgestellt am, gültig bis, Fundort (Ordner, Schrank, Cloud-Pfad)
- Scans und Anhänge, wenn du sie im Vault halten willst
- Ablauf- und Verlängerungsdaten für Ausweise, Verträge, Zeugnisse

## Gehört nicht hierher

- Originale und alles mit Haftungsrelevanz — die bleiben physisch

## Leitfragen

- Welches Dokument läuft in den nächsten sechs Monaten ab?
- Wo liegt es genau?

## Notizen

```dataview
TABLE created AS Angelegt
FROM "09_Dokumente"
WHERE type != "hub" AND file.path != this.file.path
SORT created DESC
LIMIT 15
```

## Verwandt

- [[07_Wohnen]]
- [[04_Finanzen]]
- [[10_Haben]]
