# 02 – Lebenssinn

**Zweck:** Werte, Reflexion, größere Fragen, Lesefrüchte

## Gehört hierher

- Werteklärung, Lebensziele, Reflexionen mit Datum
- Bücher, Zitate, Predigten, Podcasts, die etwas ausgelöst haben (→ Quelle-Template)
- Antworten auf die Frage: wofür das Ganze?

## Gehört nicht hierher

- Tagespolitik und Nachrichtenlage ohne Bezug zu deinem Leben

## Leitfragen

- Welche Entscheidung der letzten Zeit war mit meinen Werten vereinbar?
- Was würde ich tun, wenn ich in zehn Jahren zurückschaue?

## Notizen

```dataview
TABLE created AS Angelegt
FROM "02_Lebenssinn"
WHERE type != "hub" AND file.path != this.file.path
SORT created DESC
LIMIT 15
```

## Verwandt

- [[06_Emotionen]]
- [[05_Beziehungen]]
