---
type: project
created: 2026-12-15
tags: [finanzen, hausuebergabe, absicherung, schenkung]
status: aktiv
bereich: 04_Finanzen
faellig:
---
# Hausübergabe Absicherung

## Fokus (Stand 15.12.2026)

**Pflege-Thema gestoppt (pausiert).** Bearbeitet wird ausschließlich: **Schenkung des Hauses
durch die Eltern an Katharina + Ausgleichszahlung an Anni** (Geschwisterausgleich).

Nicht mehr im Fokus: Pflegefinanzierung, Pflegegrade, Sale & Lease Back, Teilverkauf,
Seniorenkredit, Immobilienrente, WEG-Teilung. Bestehende Dateien dazu im Repo bleiben liegen
und gelten nur als Historie — nichts löschen, nichts still darauf aufbauen.

## Worum es geht (Fundstelle: Repo `tabalu180/pflege-haus-prj`, Branch `dev`)

- Zweifamilienhaus Osserstraße 3, Deuerling, Baujahr 1980, 944 m² Grundstück, 2 × 100,4 m²
  Wohnfläche. Alleineigentümerin ist die Mutter (Familienangabe, Grundbuchauszug offen).
- Wertannahme **550.000 €** (Marktwertindikation 500.000–625.000 €, Stand 20.10.2026, kein
  Gutachten). Frühere Rechnungen mit 485.000 € bzw. 600.000 € sind überholt.
- Familie bewohnt das Haus gemeinsam: Eltern in Wohnung 1, Katharina und Stefan unentgeltlich
  in Wohnung 2.

## Kernfrage des neuen Fokus: welcher Betrag ist der Ausgleich?

Der Ausgleich für Anni hängt an der Bemessungsgrundlage — das ist die erste zu klärende Frage,
nicht die Nebenkosten.

| Bemessung | Rechnung | Ausgleich an Anni |
|---|---|---|
| Hälfte des vollen Wertes | 550.000 € ÷ 2 | 275.000 € |
| Hälfte nach Wohnrechtsabzug | (550.000 − 141.553) ÷ 2 | 204.223,50 € |
| Pflichtteil vom vollen Wert | 25 % von 550.000 € | 137.500 € |
| Pflichtteil nach Wohnrechtsabzug | 25 % von 408.447 € | ~102.112 € |

Alle vier Werte sind Rechengrößen, keine Empfehlung. Welche Basis gilt (Vollwert, Restwert
nach Wohnrecht, Pflichtteil statt Ausgleich), ist Rechtsfrage → Prüffrage Notar/Fachanwalt.

## Offene Punkte (neu zugeschnitten)

- [ ] **Ausgleichshöhe und Basis** festlegen (Tabelle oben), Notar/Fachanwalt prüfen lassen
- [ ] **Verzichtssicherung**: Abschichtung / Pflichtteilsverzicht von Anni notariell — sonst
      drohen später Pflichtteilsergänzung (§ 2325 BGB) und Rückforderung (§ 528 BGB, 10 Jahre)
- [ ] **Wohnsituation der Eltern** regeln: Wohnungsrecht/Leibgeding im Grundbuch oder Mietvertrag
      — das alte Analyseblatt vom 03.02.2026 ist hier widersprüchlich (mal Miete 1.300 €, mal
      Wohnrecht)
- [ ] **Herkunft des Ausgleichs**: Eigenkapital verfügbar oder Darlehen (dann Belastung des
      geschenkten Hauses, Bankgespräch nötig)
- [ ] **Steuerliche Folge** vorrechnen lassen: Freibetrag 400.000 € pro Kind (Katharina),
      Schwiegerkind-Situation (Stefan, Steuerklasse II, Freibetrag 20.000 €), Schenkungsteuer
      und Grunderwerbsteuerfrage bei der Ausgleichszahlung
- [ ] **Alte Analyse einordnen**: `2-analysis/schenkung_erbschaft/analyse_schenkung_anni_ausgleich.md`
      (03.02.2026) rechnet mit 420.000 € Hauswert, nennt den Ausgleich pauschal „Pflichtteil
      105.000 €" und setzt Grunderwerbsteuer auf die Schenkung an — falsch: Grundstücks-
      schenkungen unter Lebenden sind nach § 3 Nr. 2 GrEStG von der Grunderwerbsteuer
      ausgenommen; bleibt die Auflage (z. B. Wohnrecht), ist deren abziehbarer Wert
      grunderwerbsteuerpflichtig (§ 3 Nr. 2 Satz 2 GrEStG) — vor Wiederverwendung auf
      550.000 € und den neuen Fokus neu rechnen, nicht fortschreiben
- [ ] **Energie-Nachrüstpflichten nach der Übergabe**: Geschossdecke dämmen (U ≤ 0,24) und
      Heizleitungen in unbeheizten Räumen; 2 Jahre ab Grundbucheintrag, Bußgeld bis 50.000 €.
      Befreiung der Mutter bestätigt (Eigentümerin und Selbstnutzerin am 01.02.2002), Pflichten
      starten erst mit der Schenkung. Details: Repo
      `2-analysis/gebaeudeenergie/analyse_energiepflichten_nach_uebergabe_2026-12-28.md`
- [ ] **Energieausweis neu ausstellen lassen** — Ausweis 2008 abgelaufen; für die Schenkung nicht
      Pflicht, für Bank und spätere Verwertung nötig
- [ ] **Entscheidungsblatt** für die Familie als Output (die bestehende
      `entscheidungsblatt_A_vs_B_2026-03-07.md` deckt den neuen Fokus nicht ab)
- [ ] Fokuswechsel im Repo festhalten (nur nach Rückfrage — Repo-Regel: committen nur auf
      Aufforderung)

## Arbeitsort

- Hermes-Projekt: **Hausübergabe Absicherung**, Ordner
  `/home/hermes/projects/hausuebergabe-absicherung`
- Repository: `tabalu180/pflege-haus-prj` (privat), geklont unter `pflege-haus-prj/`,
  Branch `dev` (einziger Branch), Stand `4b21228` vom 15.12.2026.
- Zugriff: eigener Deploy-Key `~/.ssh/hausuebergabe_write` mit Schreibrecht, als lokale
  `core.sshCommand` im Klon gesetzt; Schreibrecht per Test-Push belegt.
- Regel im Repo: **nur auf Aufforderung committen oder pushen** — private Familien- und
  Vermögensdaten, kein `main`-Branch. Details im `README.md` des Arbeitsordners.

## Entscheidungen

- 2026-12-15 — Repository-Zugriff über eigenen Deploy-Key mit Schreibrecht (nicht read-only,
  nicht Token) — Push aus dem Projekt heraus möglich.
- 2026-12-15 — **Fokuswechsel**: Pflege gestoppt; bearbeitet wird die Schenkung der Eltern an
  Katharina mit Ausgleichszahlung an Anni.

## Log

- 2026-12-15 — Projektnotiz angelegt; Hermes-Projekt und Arbeitsordner erstellt, Chat ins
  Projekt verschoben. Deploy-Key erzeugt und in GitHub hinterlegt, Repo geklont
  (`dev`, `4b21228`), Schreibrecht per Test-Branch belegt und wieder entfernt.
- 2026-12-15 — Fokus auf Schenkung + Anni-Ausgleich gesetzt; Ausgleichsbasen durchgerechnet
  (275.000 / 204.223,50 / 137.500 / ~102.112 €); Analyse vom 03.02.2026 als veraltet markiert.
- 2026-12-28 — Energiepflichten nach der Übergabe recherchiert und als datierte Analyse im Repo
  abgelegt (`2-analysis/gebaeudeenergie/analyse_energiepflichten_nach_uebergabe_2026-12-28.md`,
  mit Fristenplan; Quellen WL43–WL58). Befreiung nach § 35 Abs. 3 / § 69 Abs. 3 GModG bestätigt:
  Elfriede war am 01.02.2002 Eigentümerin und Selbstnutzerin → Nachrüstpflichten (Geschossdecke,
  Rohre) erst ab Schenkung, 2 Jahre ab Grundbucheintrag.
- 2026-12-28 — Klarstellung: 29.01.2027 ist das Erstgespräch Fachanwalt Erbrecht Käsbauer (MTG,
  Kelheim), **kein Notartermin**; Notartermin offen. Kanban-Karten #53–#55 angelegt, Karte #28
  kommentiert.

## Verwandt

- [[04_Finanzen]]
- [[07_Wohnen]]
