# 07 – Wohnen

**Zweck:** Haus, Hausübergabe, Instandhaltung, Grundstück

## Gehört hierher

- Hausübergabe: Übergabeprotokoll, Zählerstände, Mängelliste, Fristen
- Instandhaltungshistorie: was wurde wann von wem gemacht (mit Rechnung)
- Handwerker, Wartungsintervalle, Ersatzteile, Maße und Modellnummern

## Gehört nicht hierher

- Kaufvertrag und Grundbuch im Original — hier nur Fundstelle notieren

## Leitfragen

- Was ist am Haus als Nächstes fällig und was kostet es?
- Wo liegt das Dokument, wenn ich es in fünf Jahren brauche?

## Notizen

```dataview
TABLE created AS Angelegt
FROM "07_Wohnen"
WHERE type != "hub" AND file.path != this.file.path
SORT created DESC
LIMIT 15
```

## Verwandt

- [[04_Finanzen]]
- [[09_Dokumente]]
- [[10_Haben]]
