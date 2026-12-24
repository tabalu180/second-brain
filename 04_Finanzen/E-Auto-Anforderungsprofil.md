---
type: note
created: 2026-12-24
tags: [eauto, kleinwagen, anforderungsprofil, bewertung, tochter]
status: aktiv
---
# E-Auto: Anforderungsprofil und technische Bewertung

Maschinenlesbar: `~/.hermes/reports/eauto/anforderungsprofil.json`. Grundlage für jede Angebotsbewertung im wöchentlichen Leasingjob.

## Anforderungsprofil (Stand 24.12.2026)

- **Fahrprofil:** unter 30 km/Tag, Stadt und Landstraße, Einkäufe
- **Fahrerin:** Tochter überwiegend, Eltern ab und zu
- **Laden:** nachts 10+ Stunden, 230-V-Steckdose, PV-Überschuss nutzbar
- **Priorität:** Sicherheit und Preis zuerst, Ausstattung zweitrangig
- **Reichweite:** 200 km real im Winter reichen; Gebrauchtwagen erlaubt
- **Platz:** 4 Sitze reichen, 5 sind Bonus; Kofferraum für Wocheneinkauf, Rückbank häufig genutzt
- **Sicherheit: Euro NCAP 3 Sterne plus gute Assistenzsysteme reichen** – harte Ausschlussgrenze: unter 3 Sternen (geändert 24.12.2026, ursprünglich 4 Sterne)
- **Marke egal**, Hauptsache Werkstatt ≤ 30 km und Ersatzteile gesichert
- **Zeitrahmen:** möglichst sofort, Führerschein ist da

## Gewichtung

| Kriterium | Gewicht | Warum |
|---|---|---|
| Sicherheit | 35 % | Pflichtkriterium des Profils, 3 Sterne als Untergrenze |
| Kosten | 30 % | Preis zweitwichtigstes Kriterium, auf effektive Monatsrate gerechnet |
| Platz/Alltag | 15 % | Kofferraum und Rückbank, aber 4 Sitze reichen |
| Reichweite/Laden | 10 % | Nur 200 km Winter nötig, nachts 10 h Ladezeit |
| Werkstatt/Ersatzteile | 5 % | Marke egal, aber ≤ 30 km Weg |
| Lieferzeit | 5 % | möglichst sofort, aber kein Ausschluss |

Skala 1–10: 10 = Bestwert der Klasse, 7 = erfüllt klar, 5 = gerade erfüllt, 1 = nicht erfüllt. Sicherheitsanker: 5 Sterne = 9, 4 Sterne = 7, 3 Sterne mit guter Assistenz = 5.

## Ergebnis (gewichtet, 24.12.2026)

| Rang | Modell | Sicherheit | Kosten | Platz | Reichweite | Werkstatt | Lieferzeit | **Gesamt** |
|---|---|---|---|---|---|---|---|---|
| 1 | **Opel Corsa Electric** | 7,0 | 7,5 | 8,5 | 9,0 | 9 | 7 | **7,67** |
| 2 | **BYD Dolphin Surf** | 9,0 | 6,0 | 7,0 | 7,0 | 8 | 6 | **7,40** |
| 3 | **Hyundai Inster** | 7,0 | 7,0 | 8,0 | 7,5 | 9 | 7 | **7,30** |
| 4 | VW ID.Polo | 7,5 | 6,0 | 8,5 | 8,0 | 9 | 5 | 7,20 |
| 5 | Cupra Raval | 7,5 | 6,5 | 8,0 | 8,0 | 6 | 4 | 7,08 |
| 6 | Fiat 500e | 6,5 | 5,5 | 5,0 | 7,0 | 9 | 9 | 6,28 |

## Ausgeschlossen durch die 3-Sterne-Grenze

- **Renault Twingo E-Tech** – nur **2 Sterne** (Euro NCAP 2026). Bleibt auch bei gesenkter Grenze draußen.
- **Leapmotor T03** – **keine Sterne**, Crash Protection „Weak" (56 %).
- **Dacia Spring** – **1 Stern** (2021).
- Gebrauchte Twingo ZE fällt aus demselben Grund praktisch raus (Note von 2014).

## Datenlage und Zweifel

- NCAP-Werte vom 24.12.2026 recherchiert; die 2026-Kampagne „Small affordable cars" hat die Werte für T03, Twingo, Dolphin Surf und ID.Polo erst Anfang Dezember 2026 gesetzt.
- Corsa-Note stammt aus 2019 (älteres Protokoll), 500e aus 2021 – beide sind nicht mit 2026er Ergebnissen vergleichbar.
- **Kosten-Scores** beruhen auf den dokumentierten Raten des 23.12.-Laufs, überwiegend 5.000 km/Jahr. Für 10.000 km/Jahr fehlen bei Corsa, Inster, ID.Polo, Raval, Dolphin Surf die Raten; sobald der Wochenjob sie liefert, werden die Scores nachgezogen.
- Kofferraum- und Reichweitendaten: Herstellerangaben/WLTP, Stand 24.12.2026.

## Verwendung

Der Cronjob „E-Auto-Kleinwagen Leasing wöchentlich" lädt `anforderungsprofil.json`, filtert Angebote mit NCAP < 3 Sternen vor der Top-3-Auswahl aus und gewichtet die übrigen nach diesem Profil.

## Verwandt

- [[04_Finanzen]]
- [[E-Auto-Recherchearchiv]]
