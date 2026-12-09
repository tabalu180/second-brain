# 08 – Familie

**Zweck:** Frau, Kinder, Herkunftsfamilie, Familienlogistik

## Gehört hierher

- Familienchronik, Anekdoten, wichtige Gespräche
- Kinder: Entwicklungsschritte, Schule, Verein, Absprachen
- Familienregeln und Rituale, die funktionieren

## Gehört nicht hierher

- Sensible Details über Dritte, die besser Papier bleiben

## Leitfragen

- Welche Absprache haben wir getroffen und hält sie?
- Was will ich festhalten, bevor ich es vergesse?

## Notizen

```dataview
TABLE created AS Angelegt
FROM "08_Familie"
WHERE type != "hub" AND file.path != this.file.path
SORT created DESC
LIMIT 15
```

## Verwandt

- [[05_Beziehungen]]
- [[01_Gesundheit]]
