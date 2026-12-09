# Vault — Zweites Gehirn

Markdown-Dateien, ein Ordner pro Lebensbereich. Kein Programm nötig, um sie zu lesen.

## Konventionen

**Dateinamen**
- Zeitlose Notiz: `Thema.md` — im Zweifel der Satz, den die Notiz behauptet.
- Datierte Notiz: `YYYY-MM-DD Thema.md` (Tagesnotizen, Besprechungen, Entscheidungen).
- Keine Sonderzeichen außer `-` und `_`, keine Umlaute in Dateinamen (Umlaute im Text sind frei).

**Frontmatter** (oben in jeder Notiz)
```yaml
---
type: note | person | project | decision | source | daily | hub
created: YYYY-MM-DD
tags: [bereich, thema]
status: aktiv | offen | erledigt | archiviert
---
```

**Verknüpfen**
- `[[Dateiname]]` verlinkt eine Notiz, `[[Dateiname|Anzeigetext]]` mit eigenem Text.
- Tags klein, ein Wort, ohne `#`-Rauten im Frontmatter.
- Jede neue Notiz bekommt mindestens einen Link zurück in ihren Bereich.

**Tiefe**
- Höchstens drei Ebenen: `Bereich/Projekt/Notiz.md`. Tiefere Struktur ist meist ein Zeichen
  dafür, dass eine Übersichtsnotiz fehlt.

## Wo was hingeht

Unklar? Dann in die Inbox und sonntags entscheiden. Ordner sind Bereiche, keine Themen —
Themen entstehen über Links und Tags.

## Nichts hiervon

Zugangsdaten, API-Keys, TANs, Passwörter, Klarnamen-Daten Dritter, Personalakten.
Originale von Verträgen bleiben physisch, hier steht nur der Fundort.

## Zugriff

Gepflegt wird der Vault ausschließlich über Hermes im Profil `default` (`/home/hermes/vault`
auf dem Server). Kein Klon auf dem PC, keine zweite Arbeitskopie — es gibt genau eine Wahrheit.

Das bedeutet auch: Änderungen kommen im Chat zustande („notiere …", „was steht in …"),
nicht durch Dateibearbeitung am Rechner.

Das Repo ist zusätzlich mit einem privaten Remote verbunden und wird alle 30 Minuten
committet — als Versionsstand und Sicherung, nicht als Arbeitsweg.
