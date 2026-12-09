# 05 – Beziehungen

**Zweck:** Menschen, Netzwerk, Freundschaften außerhalb der Familie

## Gehört hierher

- Personen-Notizen (→ Person-Template): wie kennengelernt, Themen, letzter Kontakt
- Netzwerk: wer kann was, wer schuldet wem einen Gefallen
- Konflikte und ihre Klärung, sofern du sie festhalten willst

## Gehört nicht hierher

- Bewertungen über Menschen, die du nicht vor ihnen vertreten würdest

## Leitfragen

- Wen habe ich länger nicht gesprochen, obwohl es mir wichtig ist?
- Was weiß ich über diese Person, das ich vergessen würde?

## Notizen

```dataview
TABLE created AS Angelegt
FROM "05_Beziehungen"
WHERE type != "hub" AND file.path != this.file.path
SORT created DESC
LIMIT 15
```

## Verwandt

- [[08_Familie]]
- [[06_Emotionen]]
