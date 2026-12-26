---
type: note
created: 2026-12-23
tags: [finanzen, eauto, kleinwagen, archiv, tochter]
status: aktiv
---
# E-Auto-Recherchearchiv

Alle Rechercheberichte zum Kleinwagen der Tochter werden abgelegt, damit sich Angebote und Kosten über die Zeit vergleichen lassen — Raten und Preise sind Momentaufnahmen, ohne Archiv ist „ist es teurer geworden?" nicht beantwortbar.

## Wo

- **Berichte:** `~/.hermes/reports/eauto/<datum>_<thema>.md`
- **Kennzahlen:** `~/.hermes/reports/eauto/vergleich.csv` — Langformat: `datum, thema, modell, kennzahl, wert, einheit, quelle`

## Stand

- **02.12.2026** – Kaufvergleich, 8 Jahre, 10.000 km/Jahr, PV 40 %, Versicherung Elternvertrag SF15. Ergebnis: Dacia Spring 0,37 €/km, Twingo E-Tech 0,38, Aygo X 0,40, Sandero 0,43, BMW 116 0,58.
- **23.12.2026** – Leasingangebote E-Kleinwagen. Günstigste Raten: Leapmotor T03 73,49 €, Hyundai Inster 87,44 €, Twingo E-Tech 88,99 €; bei 10.000 km/Jahr realistisch Twingo 228 €, Spring 179 €.
- **26.12.2026** – Nissan E-Kleinwagen: Micra 26.290–33.190 € (40/52 kWh), Pixo ab 19.990 € (Anfang 2027), Sakura nur Japan. Micra-Leasing 243,30 € (10 Tkm/Jahr), Sonnleitners „126 €" ist eine Finanzierung. Händler: Sonnleitner Regensburg (17 km), Fritsch Prunn (12 km), Parzefall Mallersdorf (37 km). → [[Nissan-E-Kleinwagen-und-Haendler]]
- **26.12.2026** – BMW i3 Leasing: zwei Autos mit demselben Namen. i3s (I01, gebraucht, 4,01 m) ab 328,58 € (48 M × 5 Tkm) = 354 € bei 10 Tkm/Jahr; i3 Limousine (NA0, 4,76 m, ab 59.900 €) ab 599 € Gewerbe/10 Tkm = 626,78 € effektiv, privat 622 € (5 Tkm) = 638 € effektiv, 50 xDrive ab 699 €. → [[BMW-i3-Leasing]]
- **26.12.2026** – Tesla: Model 3 ab 36.990 €, Model Y ab 39.990 € (Mittelklasse, kein Kleinwagen). Leasing bei 10 Tkm/Jahr: Model 3 441 € (60 Mon., alles inkl.) bzw. 469 € effektiv (48 Mon.); Model Y 471 € (60 Mon.) bzw. 489 € effektiv (429 € + 2.900 € Sonderzahlung). Portalraten ab 318 € rechnen die Förderung ein. Bericht: `~/.hermes/reports/eauto/2026-12-26_tesla-preise-leasing.md`

- **26.12.2026** – Videoanalyse Akkudoktor (11.11.2026) + Nachrechnung 10.000 km/Jahr, 230 V: E-Vorteil 590–794 €/Jahr je nach PV-Anteil (0–40 %), Break-even-Aufpreis 4.100–5.600 € über 7 Jahre. Gebraucht 26.12.: Aygo X 2023 ab 11.990 €, Fiat 500e 2022 ab 13.870 €, Corsa Electric 2022 16.950 €. Tenor: bei 10 Tkm kein klarer E-Sieg, Benziner gleichauf. → [[Benziner-vs-E-Kleinwagen-10Tkm]]

- **26.12.2026** – Benzin-Kleinwagen bei Dörfler Hemau (Renault/Dacia), Ederer Nittendorf und Platzer Regensburg (Toyota): Aygo X Hybrid 189 €/Monat (0 € Anzahlung, 48 M., 10 Tkm, Toyota-Aktion bis 31.12.2026), Yaris Hybrid 199 €, Clio VI ab 19.594 €, Sandero UPE 13.790 € (2★ ausgeschlossen); kein gebrauchter Benziner-Kleinwagen im Bestand. In den Wochen-Cronjob aufgenommen. → [[Benziner-Kleinwagen-Doerfler-Ederer-Platzer]]

- **26.12.2026** – NCAP-Filter ausgesetzt (Nutzerentscheid): Sterne nur noch Bemerkung. Twingo E-Tech, Leapmotor T03, Dacia Spring und Dacia Sandero sind wieder in der Rangfolge (Sicherheitsanker 2★=3, 1★=2, 0★=1); Sandero 6,57, Twingo E-Tech 5,77, T03 5,20, Spring 5,17. Cron-Prompt angepasst (Abschnitt 2b, 4, Ausgabe), Testlauf 13:57 ok. Bericht: `~/.hermes/reports/eauto/2026-12-26_ncap-filter-aus.md` → [[E-Auto-Anforderungsprofil]]

## Anzahlung

Jede Rate wird mit ihren Bedingungen abgelegt (`laufzeit_monate`, `anzahlung`, `ueberfuehrung`) und auf die effektive Monatsrate umgelegt: (Rate × Monate + Anzahlung + Überführung) ÷ Monate. Beispiel aus dem Lauf vom 23.12.: Fiat 500e 156,88 € mit 1.290 € Überführung über 36 Monate = 192,71 €/Monat; das gleiche Modell bei Dünnes 247,50 € mit 4.500 € Sonderzahlung und 890 € Überführung über 48 Monate = 359,79 €/Monat. Fehlt eine Angabe in der Quelle, steht sie leer – nicht 0.

## Bedienung

```
~/.hermes/scripts/eauto-vergleich.py                      # alle Kennzahlen über die Zeit
~/.hermes/scripts/eauto-vergleich.py --kennzahl kosten_pro_km
~/.hermes/scripts/eauto-vergleich.py --modell "Dacia Spring"
~/.hermes/scripts/eauto-vergleich.py --berichte           # archivierte Berichte
```

## Verwandt

- [[04_Finanzen]]
- [[08_Familie]]
