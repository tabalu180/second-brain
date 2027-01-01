---
type: note
created: 2027-01-01
tags: [automatisierung, ki, prompting, methodik]
status: aktiv
---

# Methodik: KI-Aufträge mit unvernünftigen Zielen

Quelle: Worth Making, „Claude-Entwicklungschef: Hört auf, Claude zu nutzen wie 2026"
(YouTube `1vtO8Jip3DU`, 30.12.2026). Fünf Tipps von Felix Rieseberg (leitet die Claude-App
bei Anthropic), getestet mit Claude Opus 5.6. Gilt für Code, Texte, Folien, Angebote.
Die fünf Regeln und die Checkliste stehen auch als Skill `ki-auftragsmethodik`.

**Kern:** Rolle raus, Situation rein – Ziel so hoch setzen, dass es unverschämt ist.

## Die fünf Regeln

1. **Expertenrolle streichen.** „Du bist ein Experte für …" bringt nichts oder schadet.
   Test: 18 Textvergleiche → 12 unentschieden, 5× ohne Rolle besser, 1× mit. Wirkt
   stattdessen: 3–4 Sätze Situation (wer schreibt, wer liest, welche Folgeaktion) – Sprung
   von 1 auf 7/10. Technik: **Substantiv → Verb** („schreib mir ein Angebot" → „überzeuge
   einen Betrieb, dass ein Telefonat sich lohnt"). Anthropics Doku empfiehlt weiter eine
   Rolle – kein Konsens.
2. **Unvernünftiges Ziel + „ich halte das für ein sehr vernünftiges Ziel".** Kleines Ziel
   = Feinschliff am alten Ansatz; absurdes Ziel = Umbau der Architektur.

   | Ziel | Ergebnis (Ritter-Browserspiel, Basis 500 Ritter / 36 fps) |
   |---|---|
   | 5 % schneller | 1 Stelle geändert, 600 Ritter |
   | so schnell wie möglich | bis 150.000 Ritter, alter Ansatz |
   | 100.000 bei 60 fps | geschafft, alter Ansatz |
   | 1 Mio. Ritter + „sehr vernünftiges Ziel" | GPU-Rendering neu gebaut, ~15 min, < 3 $ |

   Wenn das Modell „unmöglich" sagt: ermutigen und das größte erreichbare Teilziel erfragen.
3. **Das Ziel hinter dem Ziel.** Nicht den Einzelfehler schicken, sondern den Sollzustand.
   Test mit 8 eingebauten Bugs: Bug-Prompt → 1/8 behoben, 5 weitere gemeldet aber nicht
   angefasst; Ziel-Prompt („soll nie abstürzen") → 8/8 in 3/3 Läufen. Auch beim Mittel
   fragen: sind Folien überhaupt das richtige Werkzeug?
4. **Fremder Richter – Form statt Person.** Neuer Chat ist billiger (kein Altkontext), aber
   im Test nicht bestätigt: 5 Läufe, 3× gleiche Note, 2× Selbstbewertung strenger. Der
   Unterschied lag an der Formulierung („nenne zuerst die schlimmsten Fehler" statt „ist
   das gut?").
5. **Fremde Perspektiven explizit einladen.** „Was würden Filmemacher, Lichtsetzer,
   Komponisten, Historiker tun? Denk an die Oscars." Wissen ist im Modell, wird aber nur
   auf Abruf aktiv. Ergebnis: aus „Schachfiguren auf Golfplatz" wurde ein Film mit Story,
   die nicht im Prompt stand.

## Checkliste pro Auftrag

1. Rolle löschen, 3–4 Sätze Kontext (wer, liest wer, Folgeaktion) einsetzen.
2. Ziel als Verb/Zustand formulieren, nicht als Dokument.
3. Ziel 10–100× über Bedarf setzen + „ich halte das für vernünftig".
4. Ziel hinter dem Ziel nennen; Symptome nur als Beispiele.
5. Mittel hinterfragen lassen („ist das der beste Weg?").
6. Berufe/Disziplinen/große Vorbilder explizit nennen.
7. Prüfung im neuen Chat, als „schlimmste Fehler zuerst".

## Prompt-Bausteine

- Kontext: „Ich bin [Position]. Das liest [konkrete Person]. Danach soll sie [Handlung]."
- Hochziel: „Ziel: [10–100× Bedarf]. Ich halte das für ein sehr vernünftiges Ziel."
- Sollzustand: „[Symptom] ist nur ein Beispiel – ich will, dass [Endzustand] nie vorkommt."
- Perspektive: „Was würden [3–5 Berufe] hier tun? Denk an [große Bühne]."
- Review: „Schau es dir an und nenne zuerst die schlimmsten Fehler."

## Anwendung im Alltag

- Angebot: nicht „kürzen", sondern „Handwerksbetrieb versteht in 30 Sekunden, was er
  bekommt und was es kostet".
- Folien: nicht „verbessern", sondern „Vorstand sagt Ja zu Entscheidung X".
- Code/Review: Endzustand statt Einzelmeldung; „läuft stabil" als Ziel.

## Schluss des Videos

Felix dreht die Frage um: nicht „worin ist KI noch schlecht" (Lücken schwinden wie
Wetter), sondern „was bringe ich mit, das sonst keiner hat". Beispiel: Hobby-Astronom
ließ Claude 126.000 Sterne durchsuchen und fand einen Planetenkandidaten (noch nicht
bestätigt). Der Engpass ist die Zielsetzung, nicht die Fähigkeit des Modells.

## Grenzen

- Evidenz klein: 1–3 Läufe, ein Modell (Opus 5.6), ein Rechner, ein Tester – Demo, keine
  Studie.
- Tipp 4 (fremder Richter) war im Test nicht bestätigt.
- Quellen: Interview Nate Herk × Felix Rieseberg (`WAgDpy3XecM`), felixrieseberg.com
  „How to be more ambitious", Anthropic Prompting-Best-Practices, claude.dev-Blog,
  Gizmodo zum Planetenkandidaten.

## Verwandt

- [[00_Automatisierung]]
