# 04 – Finanzen

**Zweck:** Vermögen, Dividenden, Haushalt, Versicherungen, Steuern

## Gehört hierher

- Depotstrategie, Dividendendenken, Thesen je Position (keine Live-Kurse)
- Versicherungen mit Vertragsnummern-Ablage und Kündigungsfristen
- Hauskauf, Finanzierung, Tilgung, Nebenkosten

## Gehört nicht hierher

- Zugangsdaten, Depot-Logins, TANs — nur ins Passwort-Management
- Tageskurse und Kursverläufe (die kommen aus IBKR/Hermes)

## Leitfragen

- Welche These steckt hinter dieser Position — gilt sie noch?
- Welche Frist läuft in den nächsten zwölf Monaten ab?

## Notizen

```dataview
TABLE created AS Angelegt
FROM "04_Finanzen"
WHERE type != "hub" AND file.path != this.file.path
SORT created DESC
LIMIT 15
```

## Verwandt

- [[07_Wohnen]]
- [[10_Haben]]
- [[09_Dokumente]]
