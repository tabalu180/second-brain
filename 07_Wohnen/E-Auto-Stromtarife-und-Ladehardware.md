---
type: note
created: 2027-01-01
tags: [wohnen, strom, eauto, wallbox, tarif]
status: aktiv
---

# E-Auto-Stromtarife und Ladehardware in Deuerling

Stand: 01.01.2027. Recherche für Ladestrom zu Hause in 93180. Preise aus Preisblättern und Anbieterangaben; ein tagesaktueller Portalvergleich für 93180 wurde nicht abgerufen (Endpreise beim Anbieter bestätigen).

## Faktenlage vor Ort

- **Netzbetreiber:** Bayernwerk Netz GmbH (für Deuerling, Gem.-Nr. 09375127).
- **Grundversorger 2025–2027:** E.ON Energie Deutschland GmbH (bayernwerk-grundversorger-2025-2027.pdf).
- **Zähler Z4:** ISKRA MT831 mit PPC-LTE-Smart-Meter-Gateway → intelligentes Messsystem ist vorhanden (Voraussetzung für dynamische Tarife und Modul 3). Freischaltung für 15-Minuten-Werte ist mit Lieferant/Bayernwerk zu klären (siehe [[Zaehlererfassung-und-Verbrauchsauswertung]]).
- **PV:** 8,6 kWp (2011), Einspeisevergütung **28,74 ct/kWh** → Eigenverbrauch spart gegenüber Netzbezug (37,3 ct/kWh) nur 8,56 ct/kWh (22,9 %). Details im Zähler-Notiz.
- **Ladebedarf:** 10.000 km/Jahr ≈ 1.800 kWh (Anforderungsprofil, [[E-Auto-Anforderungsprofil]]); Laden nachts an 230-V-Steckdose geplant, Wallbox offen.

## A – Tarifwege

| Nr. | Weg | Voraussetzung | Belegter Preisstand 01.01.2027 (brutto) |
|---|---|---|---|
| A1 | Haushalts-/Kombitarif am Hauszähler | keine | z. B. SWLA Strom Regio Best 37,14 ct/kWh + 15,46 €/Monat (Stadtwerke Landshut, fürs Bayernwerk-Netz) |
| A2 | Dynamischer Tarif (Tibber Smart Dynamic, Octopus, SWLA Regio Flex, aWATTar) | intelligentes Messsystem (Z4 vorhanden) | Börsenpreis-basiert; 2026 lagen günstige Stunden im Schnitt bei ~22 ct, nachts ~29 ct (vor Anbieteraufschlag) |
| A3 | § 14a EnWG **Modul 1** (Standardmodul) | Wallbox >4,2 kW, steuerbar, angemeldet | pauschale Netzentgelt-Gutschrift **129,17 €/Jahr**; z. B. SWLA Modul 1 Regio 35,94 ct/kWh + 15,46 €/Monat (Gutschrift erst in der Jahresrechnung) |
| A4 | § 14a EnWG **Modul 3** (Zusatz zu A3) | zusätzlich intelligentes Messsystem | Q2/Q3: 10–15 Uhr 0,65 ct/kWh Netzentgelt, 18–21 Uhr 10,40 ct, sonst 6,56 ct (Bayernwerk 2027) |
| A5 | Eigener Zähler / **Modul 2** | zweiter Zählpunkt, Einbau, Messentgelt | Netzentgelt 2,62 ct/kWh; z. B. SWLA Modul 2 Regio 27,57 ct/kWh + 9,85 €/Monat; Einbau ca. 100–900 €, intelligentes Messsystem ca. 2,30 €/Monat |
| A6 | **E.ON Home Charge 12/24** (Kombi, kein Extra-Zähler) | Wallbox, iMSys, App-kompatibles Auto; Renault/Dacia und BYD sind Partner | ca. 38,78 ct/kWh (München 2027) + Grundpreis, minus **12 ct/kWh Ladebonus** für smart geladene kWh → effektiv ca. 27 ct/kWh |

Weitere Autostrom-Anbieter mit eigenem Zähler (bundesweit, Verfügbarkeit für 93180 im Portal prüfen): ESB LADE Ökostrom, EnBW Strom Wallbox, Green Planet Energy Autostrom 24, Yippie Ladestrom, MONTANA, SimplyGreen, Energie von nebenan. Üblich 27–32 ct/kWh plus 5–14 €/Monat Grundpreis.

Hinweis: Stromsteuersenkung 2027 (2,05 → 0,1 ct/kWh, brutto ~2,32 ct) ist in den 2027er-Preisblättern enthalten; Netzentgelte Bayernwerk 2027 gestiegen (3.500-kWh-Beispiel: 291,40 € statt 263,75 €).

## B – Hardware

| Nr. | Komponente | Wofür | Hinweis |
|---|---|---|---|
| B1 | Eigener 230-V-Stromkreis (CEE blau 16 A, 2,5 mm², FI Typ A) + mobiler Lader mit Temperaturschutz | Minimalvariante 2,3–3,7 kW | Nur Elektrofachkraft; Schuko für Dauerlast vermeiden. Kein § 14a, kein Modul 1, kein E.ON-Bonus (verlangt Wallbox), keine PV-Steuerung |
| B2 | 11-kW-Wallbox, 1-/3-Phasen-Umschaltung, OCPP/Modbus, offene API, § 14a-fähig | Komfort + Modul 1 + Bonus + Tarif-/PV-Steuerung | z. B. go-e Charger Gemini 2.0/flex 2.0, Zaptec Go 2, Fronius Wattpilot Home 11 J, Heidelberg Energy Control; ca. 500–900 € |
| B3 | Drehstromkreis 16 A, FI, ggf. Zählerschrank + Anmeldung bei Bayernwerk | Pflicht bei Wallbox >4,2 kW | Installation ca. 500–1.500 €; Steuerbarkeit (Gateway/EMS) vorher mit Installateur klären |
| B4 | Shelly Pro 3EM am Netzanschluss + Raspberry Pi 5 mit EVCC | Netzmessung, PV-Überschuss-/Tarifsteuerung | Shelly ~100–150 €, Pi 5 ~150 €; RaspberryMatic bleibt getrennt (siehe A4/A5 im Zähler-Plan) |
| B5 | Zweiter Zähler (nur für A5) | Modul 2 / separater Autostromtarif | bei 1.800 kWh/Jahr nicht wirtschaftlich |
| B6 | Intelligentes Messsystem | A2/A4 | Z4 hat PPC-LTE-SMGW → kein Tibber Pulse nötig, nur Freischaltung klären |

Zählerschrank öffnen und Anschlussarbeiten nur durch Elektrofachkraft; an offiziellen Zählern nichts verändern.

## C – Wirtschaftlichkeit

Basis 1.800 kWh/Jahr:

| Maßnahme | Rechnung | Ersparnis/Jahr |
|---|---|---|
| A2 dynamischer Tarif statt 37,3 ct | 1.800 × (37,3 − 24 ct) | ~240 € |
| A3 Modul 1 | Pauschale Bayernwerk 2027 | 129 € (braucht Wallbox >4,2 kW) |
| A6 E.ON-Ladebonus | 1.800 × 12 ct | 216 € (braucht Wallbox, iMSys, kompatibles Auto) |
| A5 eigener Zähler/Modul 2 | 27,57 vs. 37,14 ct = 172 € − 118 € Grundpreis − ~28 € Messentgelt − Einbau | ~26 €/Jahr → Einbau amortisiert sich erst nach Jahrzehnten |
| PV-Überschuss | Einspeisung 28,74 ct vs. Eigenverbrauchsvorteil 8,56 ct | max. ~154 €, aber Opportunitätskosten 28,74 ct > Nachtstrom ~24–27 ct |

**Kernbefund:** Bei der Alt-PV mit 28,74 ct/kWh Einspeisevergütung ist Einspeisen + nachts günstig aus dem Netz laden wirtschaftlich besser als PV-Überschussladen (28,74 ct vs. ~24 ct plus ~10 % Ladeverluste). Überschussladen ist Komfort, nicht der Kostentreiber. Große Hebel: dynamischer Tarif, Modul 1 und ggf. E.ON-Ladebonus.

## D – Empfehlung

1. Solange kein E-Auto feststeht: nichts kaufen; Haushaltstarif prüfen und SMGW-Freischaltung für dynamische Tarife bei Bayernwerk/Tibber klären.
2. Wenn ein E-Auto kommt: 11-kW-Wallbox (B2) + Elektroinstallation/Anmeldung (B3), Modul 1 wählen, dynamischen Tarif (A2) und E.ON Home Charge prüfen, EVCC/Shelly (B4) für Steuerung. Investition ca. 1.200–2.500 €, Gegenwert ca. 250–450 €/Jahr → Amortisation grob 4–8 Jahre.
3. Sparvariante: CEE-blau-230-V-Anschluss + mobiler Lader (B1); reicht für 1.800 kWh/Jahr (bei 2,3 kW ca. 8 h/Woche), verzichtet auf Modul 1 und Ladebonus.
4. Separater Zähler/Autostromtarif: bei 1.800 kWh/Jahr nicht empfehlenswert, erst ab höherer Fahrleistung (>10.000–15.000 km/Jahr, Faustregel E.ON/Verivox).

## Offene Punkte

- [ ] E.ON-Tarifpreis für 93180 (Home Charge 12/24) und Bonuskonditionen bestätigen
- [ ] Bayernwerk: SMGW-Freischaltung für 15-Minuten-Werte / dynamischen Tarif klären
- [ ] Auto-Kompatibilität mit E.ON-App prüfen (Renault/Dacia, BYD oder andere)
- [ ] Wallbox-Modell + Steuerbarkeit (Gateway/EMS) mit Elektriker/Bayernwerk abstimmen
- [ ] Entscheidung: Wallbox oder zunächst 230-V-Variante

## Quellen

- Bayernwerk Grundversorger-Feststellung 2025–2027: https://www.bayernwerk-netz.de/content/dam/revu-global/bayernwerk-netz/files/netz/grundversorger/bayernwerk-grundversorger-2025-2027.pdf
- Bayernwerk Preisblatt Netzentgelte Strom 2027: https://www.bayernwerk-netz.de/content/dam/revu-global/bayernwerk-netz/files/netz/netzzugang/netzentgeltestrom/bayernwerk-preisblatt-netzentgelte-2027.pdf
- Stadtwerke Landshut, Preisblatt sVE § 14a EnWG (Regio, Bayernwerk-Netz) 01.01.2027: https://www.stadtwerke-landshut.de/wp-content/uploads/Preisblatt-Strom-steuerbare-Verbrauchseinrichtungen-Umland-Bayernwerk-01.01.2027.pdf
- Stadtwerke Landshut, Haushaltskunden Regio 01.01.2027: https://www.stadtwerke-landshut.de/wp-content/uploads/Preisblatt-Strom-Umland-Bayernwerk-01.01.2027.pdf
- Stadtwerke Landshut, dynamischer Tarif Regio 01.01.2027: https://www.stadtwerke-landshut.de/wp-content/uploads/Preisblatt-Strom-Dynamischer-Tarif-Umland-Bayernwerk-01.01.2027.pdf
- E.ON Autostromtarife: https://www.eon.de/de/pk/e-mobility/autostromtarife.html
- E.ON Smart Charging / Home Charge: https://www.eon.de/de/pk/e-mobility/smart-charging.html
- E.ON–Renault/Dacia-Partnerschaft (12 ct/kWh Ladebonus): https://presse.renault.de/eon-und-renault-group-starten-partnerschaft-fur-smarte-e-mobilitat/?lang=deu
- Bundesnetzagentur zur Stromsteuersenkung 2027: https://bundesnetzagentur.de/DE/Vportal/Energie/PreiseAbschlaege/Preise-table.html?nn=664722
- Verbraucherzentrale zur Stromsteuersenkung: https://www.verbraucherzentrale.de/wissen/energie/preise-tarife-anbieterwechsel/stromsteuersenkung-wie-viel-sparen-haushalte-wirklich-127336

## Verwandt

- [[07_Wohnen]]
- [[Zaehlererfassung-und-Verbrauchsauswertung]]
- [[E-Auto-Anforderungsprofil]]
