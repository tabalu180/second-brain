# AGENTS.md — Router für den Vault

Dieser Ordner ist das zweite Gehirn (Second Brain) von Stefan Tautz. Diese Datei sagt
Agenten und Menschen, wo was hingehört. **Zuerst lesen:**

- [[Start|Start.md]] — Einstieg, Schnellzugriff, Wochenritual
- [[README|README.md]] — Konventionen, Ablageregeln, Zugriff

Weiterführend: [[Vault-Setup]] (Technik, Git, Auto-Commit).

## Ordnerstruktur 00–10

| Ordner | Zweck | Einstieg |
|---|---|---|
| 00_Automatisierung | Werkzeuge, Automatisierung, Abläufe; enthält `Inbox/` und `Templates/` | [[00_Automatisierung]] |
| 01_Gesundheit | Körper, Schlaf, Befunde | [[01_Gesundheit]] |
| 02_Lebenssinn | Werte, Sinn, Reflexion | [[02_Lebenssinn]] |
| 03_Job | Beruf, Feuerwehr, Rettungsdienst, SK Tautz GmbH | [[03_Job]] |
| 04_Finanzen | Vermögen, Dividenden, Versicherungen, Hauskauf | [[04_Finanzen]] |
| 05_Beziehungen | Menschen und Netzwerk | [[05_Beziehungen]] |
| 06_Emotionen | Innenleben, Muster, Auslöser | [[06_Emotionen]] |
| 07_Wohnen | Haus, Übergabe, Instandhaltung | [[07_Wohnen]] |
| 08_Familie | Frau, Kinder, Herkunftsfamilie | [[08_Familie]] |
| 09_Dokumente | Register für Papiere und Scans (nur Fundort, keine Originale) | [[09_Dokumente]] |
| 10_Haben | Besitz, Inventar, Garantien | [[10_Haben]] |

Jeder Ordner hat eine Hub-Notiz `NN_Bereich.md` mit Zweck, „Gehört hierher / nicht
hierher“, Leitfragen und Dataview-Liste der Notizen.

## Ablageregeln

- Ordner sind **Bereiche, keine Themen** — Themen entstehen über Links und Tags.
- Unklar? Erst in die **Inbox** (`00_Automatisierung/Inbox/Inbox.md`), sonntags entscheiden.
- **Erst festhalten, dann sortieren.** Die Inbox darf voll sein, der Rest nicht.
- **Eine Notiz, ein Gedanke.** Zwei Themen im Titel → zwei Notizen.
- **Verlinken statt einsortieren:** Jede neue Notiz bekommt mindestens einen Link zurück
  in ihren Bereich (Hub-Notiz).
- **Tiefe:** höchstens drei Ebenen `Bereich/Projekt/Notiz.md`; tiefer heißt meist, eine
  Übersichtsnotiz fehlt.
- Vorlagen für neue Notizen: `00_Automatisierung/Templates/` (Notiz, Daily, Person,
  Projekt, Entscheidung, Quelle).
- Neue Notiz: aus passender Vorlage anlegen, Frontmatter ausfüllen, in den richtigen
  Bereich legen, vom Hub verlinken.

## Datums- und Link-Konventionen

**Dateinamen**

- Zeitlose Notiz: `Thema.md` — im Zweifel der Satz, den die Notiz behauptet.
- Datierte Notiz: `YYYY-MM-DD Thema.md` (Tagesnotizen, Besprechungen, Entscheidungen).
- Keine Sonderzeichen außer `-` und `_`, keine Umlaute in Dateinamen (im Text frei).

**Datumsformat:** `YYYY-MM-DD` (ISO), z. B. `2026-12-27` — in Dateinamen und im
Frontmatter-Feld `created`.

**Frontmatter** (oben in jeder Notiz)

```yaml
---
type: note | person | project | decision | source | daily | hub
created: YYYY-MM-DD
tags: [bereich, thema]
status: aktiv | offen | erledigt | archiviert
---
```

**Links**

- `[[Dateiname]]` verlinkt eine Notiz, `[[Dateiname|Anzeigetext]]` mit eigenem Text.
- Tags klein, ein Wort, ohne `#`-Rauten im Frontmatter.
- Verwandte Notizen im Abschnitt `## Verwandt` sammeln.

## Schreibfreigabe und Grenzen

- Gepflegt wird der Vault **ausschließlich über Hermes im Profil `default`** im Chat
  (`/home/hermes/vault` auf dem Server). Kein Klon auf dem PC, kein Obsidian-Client,
  keine zweite Arbeitskopie — eine Wahrheit.
- Änderungen kommen über den Chat („notiere …“, „was steht in …“).
- Git-Remote `tabalu180/second-brain` ist Versionierung und Sicherung, **nicht** der
  Arbeitsweg; dort wird nicht parallel gearbeitet. Auto-Commit alle 30 Minuten.
- **Nichts Bestehendes löschen oder umbenennen**, ohne ausdrücklichen Auftrag.
- **Nie in den Vault:** Zugangsdaten, API-Keys, TANs, Passwörter, Klarnamen-Daten
  Dritter, Personalakten. Originale von Verträgen bleiben physisch, hier steht nur der
  Fundort.
- Keine Inhalte erfinden: Fakten und Quellen aus Notizen, Dokumenten oder Chat belegen.
- Unsicher? Lieber in die Inbox legen oder zurückfragen als Struktur zu ändern.
