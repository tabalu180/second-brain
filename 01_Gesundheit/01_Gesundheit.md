# 01 – Gesundheit

**Zweck:** Körper, Fitness, Schlaf, Ernährung, Befunde

## Gehört hierher

- Arztbesuche, Befunde, Laborwerte (Verlauf über Zeit)
- Training, Schlaf, Ernährungsumstellungen, Verletzungen
- Vorsorge- und Impftermine als Notiz mit Datum

## Gehört nicht hierher

- Akute Beschwerden des Tages (das ist Tagebuch, nicht Archiv)

## Leitfragen

- Was hat sich in den letzten drei Monaten messbar verändert?
- Welche Gewohnheit hat gehalten, welche nicht — und warum?

## Notizen

```dataview
TABLE created AS Angelegt
FROM "01_Gesundheit"
WHERE type != "hub" AND file.path != this.file.path
SORT created DESC
LIMIT 15
```

## Verwandt

- [[06_Emotionen]]
- [[08_Familie]]
