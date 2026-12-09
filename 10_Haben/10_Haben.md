# 10 – Haben

**Zweck:** Besitz, Inventar, Anschaffungen, Wartung

## Gehört hierher

- Inventar mit Seriennummern, Kaufdatum, Garantie bis, Rechnung
- Gebrauchsanleitungen und Modellnummern für Ersatzteile
- Anschaffungsentscheidungen: was, warum, was es ersetzt

## Gehört nicht hierher

- Wertgegenstände mit Versicherungswert → Verweis auf 04_Finanzen

## Leitfragen

- Welche Garantie läuft demnächst ab?
- Was besitze ich, das ich seit zwei Jahren nicht angefasst habe?

## Notizen

```dataview
TABLE created AS Angelegt
FROM "10_Haben"
WHERE type != "hub" AND file.path != this.file.path
SORT created DESC
LIMIT 15
```

## Verwandt

- [[07_Wohnen]]
- [[04_Finanzen]]
- [[09_Dokumente]]
