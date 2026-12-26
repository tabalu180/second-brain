---
type: note
created: 2026-12-24
tags: [eauto, kleinwagen, anforderungsprofil, bewertung, tochter]
status: aktiv
---
# E-Auto: Anforderungsprofil und technische Bewertung

Maschinenlesbar: `~/.hermes/reports/eauto/anforderungsprofil.json`. Grundlage für jede Angebotsbewertung im wöchentlichen Job „Kleinwagen Leasing wöchentlich (E + Benziner)“.

**Änderung 26.12.2026: Der Euro-NCAP-Filter ist ausgesetzt.** Euro-NCAP-Sterne werden nur noch als Bemerkung gespeichert und in die Sicherheitsnote eingerechnet — kein Modell wird mehr wegen fehlender Sterne ausgeschlossen. (Vorher: harte Grenze 3 Sterne seit 24.12.2026, davor 4 Sterne.)

## Anforderungsprofil (Stand 26.12.2026)

- **Fahrprofil:** unter 30 km/Tag, Stadt und Landstraße, Einkäufe
- **Fahrerin:** Tochter überwiegend, Eltern ab und zu
- **Laden:** nachts 10+ Stunden, 230-V-Steckdose, PV-Überschuss nutzbar
- **Priorität:** Sicherheit und Preis zuerst, Ausstattung zweitrangig
- **Reichweite:** 200 km real im Winter reichen; Gebrauchtwagen erlaubt
- **Platz:** 4 Sitze reichen, 5 sind Bonus; Kofferraum für Wocheneinkauf, Rückbank häufig genutzt
- **Sicherheit:** Euro NCAP ist nur noch Bemerkung, kein Ausschluss mehr (ausgesetzt 26.12.2026)
- **Marke egal**, Hauptsache Werkstatt ≤ 30 km und Ersatzteile gesichert
- **Zeitrahmen:** möglichst sofort, Führerschein ist da

## Gewichtung

| Kriterium | Gewicht | Warum |
|---|---|---|
| Sicherheit | 35 % | wichtigstes Kriterium, aber ohne harte Untergrenze (Sterne = Bemerkung) |
| Kosten | 30 % | Preis zweitwichtigstes Kriterium, auf effektive Monatsrate gerechnet |
| Platz/Alltag | 15 % | Kofferraum und Rückbank, aber 4 Sitze reichen |
| Reichweite/Laden | 10 % | Nur 200 km Winter nötig, nachts 10 h Ladezeit |
| Werkstatt/Ersatzteile | 5 % | Marke egal, aber ≤ 30 km Weg |
| Lieferzeit | 5 % | möglichst sofort, aber kein Ausschluss |

Skala 1–10: 10 = Bestwert der Klasse, 7 = erfüllt klar, 5 = gerade erfüllt, 1 = nicht erfüllt. Sicherheitsanker: 5★ = 9, 4★ = 7, 3★ mit guter Assistenz = 5, 2★ = 3, 1★ = 2, 0★ = 1.

## Ergebnis (gewichtet, Stand 26.12.2026 — Filter aus)

| Rang | Modell | NCAP | Sicherheit | Kosten | Platz | Reichweite | Werkstatt | Lieferzeit | **Gesamt** |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Toyota Yaris Hybrid (Benziner-Hybrid) | 5★ (2021) | 9,0 | 7,5 | 8,0 | 9,0 | 9 | 7 | **8,3** |
| 2 | Opel Corsa Electric | 4★ (2019) | 7,0 | 7,5 | 8,5 | 9,0 | 9 | 7 | **7,67** |
| 3 | Toyota Aygo X Hybrid (Benziner-Hybrid) | 4★ (2025) | 7,0 | 8,0 | 6,5 | 9,0 | 9 | 8 | **7,57** |
| 4 | BYD Dolphin Surf | 5★ (2025) | 9,0 | 6,0 | 7,0 | 7,0 | 8 | 6 | **7,4** |
| 5 | Hyundai Inster | 4★ (2025) | 7,0 | 7,0 | 8,0 | 7,5 | 9 | 7 | **7,3** |
| 6 | VW ID.Polo | 4★ (2026) | 7,5 | 6,0 | 8,5 | 8,0 | 9 | 5 | **7,2** |
| 7 | Renault Clio VI (Benziner) | 4★ (2025) | 7,0 | 6,0 | 8,5 | 9,0 | 9 | 6 | **7,17** |
| 8 | Cupra Raval | 4★ (2026) | 7,5 | 6,5 | 8,0 | 8,0 | 6 | 4 | **7,08** |
| 9 | Nissan Micra Electric | 4★ (2025) | 7,0 | 6,0 | 7,5 | 7,5 | 9 | 7 | **6,92** |
| 10 | Dacia Sandero (Benziner) | 2★ (2026) | 3,0 | 8,5 | 8,5 | 9,0 | 9 | 7 | **6,57** |
| 11 | Fiat 500e | 4★ (2021) | 6,5 | 5,5 | 5,0 | 7,0 | 9 | 9 | **6,28** |
| 12 | Renault Twingo E-Tech | 2★ (2026) | 3,0 | 8,0 | 5,5 | 7,0 | 8 | 8 | **5,77** |
| 13 | Leapmotor T03 | 0★ (2026) | 1,0 | 8,5 | 7,0 | 7,0 | 4 | 7 | **5,2** |
| 14 | Dacia Spring | 1★ (2021) | 2,0 | 8,0 | 5,5 | 5,0 | 8 | 7 | **5,17** |

## Nicht mehr ausgeschlossen (frühere 3-Sterne-Grenze)

- **Renault Twingo E-Tech** – 2 Sterne (2026), Sicherheitsnote 3,0 → Rang 12
- **Leapmotor T03** – 0 Sterne (2026), Sicherheitsnote 1,0 → Rang 13
- **Dacia Spring** – 1 Stern (2021), Sicherheitsnote 2,0 → Rang 14
- **Dacia Sandero** – 2 Sterne (2021 und Facelift 2026 erneut), Sicherheitsnote 3,0 → Rang 10
- Ausgeschlossen bleibt nur der **Renault Twingo Benziner** aus einem Sachgrund: nicht mehr neu erhältlich.

## Datenlage und Zweifel

- NCAP-Werte vom 24.12.2026 recherchiert; die 2026-Kampagne „Small affordable cars“ hat die Werte für T03, Twingo, Dolphin Surf und ID.Polo erst Anfang Dezember 2026 gesetzt. Aygo X (4★, 2025), Clio (4★, 2025), Yaris (5★, 2021) am 26.12.2026 ergänzt.
- Corsa-Note stammt aus 2019 (älteres Protokoll), 500e aus 2021 – nicht mit 2026er Ergebnissen vergleichbar.
- **Kosten-Scores** beruhen auf dokumentierten Raten (23.12./26.12.), teils nur 5.000 km/Jahr. Für 10.000 km/Jahr fehlen bei Corsa, Inster, ID.Polo, Raval, Dolphin Surf die Raten.
- Kofferraum- und Reichweitendaten: Herstellerangaben/WLTP.

## Verwendung

Der Job „Kleinwagen Leasing wöchentlich (E + Benziner)“ lädt `anforderungsprofil.json`, bewertet **alle** Angebote nach diesem Profil und führt die NCAP-Sterne nur als Bemerkung („NCAP 2★, 2026“) mit.

## Verwandt

- [[04_Finanzen]]
- [[E-Auto-Recherchearchiv]]
- [[Benziner-vs-E-Kleinwagen-10Tkm]]
