---
type: note
created: 2026-12-26
tags: [wohnen, strom, wasser, zaeller, pv, homematic, automatisierung]
status: offen
---

# Zählererfassung und Verbrauchsauswertung

**Ziel:** Strom- und Wasserzähler automatisch erfassen, Verbrauch auswerten, Homematic/RaspberryMatic einbinden, PV-Überschussladen fürs E-Auto vorbereiten, Nebenkostenaufteilung Zweifamilienhaus ermöglichen.

Stand: 26.12.2026. Planung, noch keine Hardware bestellt.

## Zählerbestand

| Nr. | Zähler | Typ / Schnittstelle | Rolle |
|---|---|---|---|
| Z1 | Eigenzähler PV-Erzeugung | **ISCO IS-C 35.80 LE** (VOLTCRAFT), S0-Impulsausgang | PV-Erzeugung (Impulszählung) |
| Z2 | Eingenzähler Gesamtverbrauch | S0-Impulsausgang | Hausverbrauch gesamt |
| Z3 | Offizieller Stromzähler PV-Erzeugung (Netzbetreiber) | **EMH ED300L** (Bj. 2011), optische INFO-Schnittstelle (SML) + RS232 MSB, **wird bald getauscht** | Abrechnung PV-Erzeugung; HmIP-ESI-IEC nur sinnvoll, wenn der neue Zähler wieder eine freigeschaltete Info-Schnittstelle hat |
| Z4 | Zweirichtungszähler | **ISKRA MT831-0ZA52-…** (AM550-Baureihe, Bj. 2025) mit **PPC LTE Smart Meter Gateway**, optisches Port | Netzbezug/Einspeisung; Kundenschnittstelle/HAN des SMGW bei Bayernwerk erfragen |
| Z5 | Wasserzähler | **Zenner** (ZR, Bj. 2023), Q3=4, R80, MAP16, T50, Rollenzählwerk, **kein Impulsausgang** | Verbrauch Wasser |

PV-Anlage hat **Eigenverbrauch** → Zweirichtungszähler Z4 erfasst Bezug und Einspeisung.

**Z1 im Detail (Foto 31.12.2026):** VOLTCRAFT ISCO IS-C 35.80 LE, Drehstromzähler, 3 x 230/400 V, 0,25–5(80) A, 50 Hz, MID (DE-08-MI003-PTB003), Schaltung 4600 (DIN 43856), Aufdruck `RL/RA = 1,0 Wh/Imp`, Zählerstand 14075.10 kWh (T1). S0-Ausgang vorhanden: Klemme 20 = S0+, Klemme 21 = S0−, passiv/potentialfrei (EN 62053-31 Kl. A/B), DC Umax 30 V, Imax 30 mA, tmin 30 ms, verpolsicher. Impulskonstante 1000 Imp/kWh (1 Wh/Imp). Für die Auswertung: 1 Impuls = 1 Wh → bei 8,6 kWp ca. 1 Impuls/s bei Volllast, problemlos für PULSECOUNTER2/HM-ES-TX-WM.

**Z5 im Detail (Foto 31.12.2026):** Zenner (Logo „ZR“, Baujahr 2023), Q3 = 4 m³/h, R80, MAP 16, T50, MID-Kennzeichnung **DE-17-MI001-PTB005**, Serien-Nr. 8 ZRI00 7024 0925, Rollenzählwerk 00372.994 m³, Zeiger x0.0001. Kein Impulsausgang sichtbar. Die PTB-Nummer ist die Baumusterprüfbescheinigung, nicht der Modellname – sie deckt die Zenner-Baureihen ETKD/ETWD, MTKD/MTWD und die Messpatronen MNK-P/RTKD-P ab. Für HmIP-ESI-IND braucht der Zähler ein metallisches induktives Target; auf der Homematic-IP-Kompatibilitätsliste stehen **Zenner ETKD und RTKD** als kompatibel. Typ dieses Zählers noch am Gehäuse/Ring ablesen und Sichtprüfung auf das Target.

**Z3 im Detail (Foto 31.12.2026):** EMH **ED300L** (Generation 2011), Typ W2E8-ON-E00-D2-000002-E50/K2, 3 x 230/400 V, 0,25–5(60) A, 50 Hz, Kl. A, CE M11 0102, `RL = 10000 imp/kWh` (IR), Eigentum des Netzbetreibers, Zählernummer 1020 1100 0281 7706 / Nr. 2817706, Anzeige 14092.7 kWh / 0 W. Register: 1.8.0 (+A, tariflos), 1.8.1 (Tarif 1), 1.8.2 (Tarif 2). Schnittstellen: optische INFO-Schnittstelle vorn (unidirektional Push, SML 9600 Bd, 1–4 s Takt, Endkunden-zugänglich) und RS232 (MSB, RJ10) unter dem plombierten Klemmendeckel. **HmIP-ESI-IEC ist für den ED300L freigegeben** (Homematic-IP-Kompatibilitätsliste V1.1 11/2024; ELV-Zählerliste: SML, 9600 Bd, OBIS 1.8.0). Voraussetzung: INFO-Schnittstelle freigeschaltet – zeigt der erste Leseversuch. **Wird laut Stefan bald vom Netzbetreiber getauscht** – HmIP-ESI-IEC für Z3 erst kaufen, wenn Typ und Schnittstelle des Tauschzählers geklärt sind (Anfrage bei Bayernwerk zusammen mit Z4). Z1 (ISCO, 14075.10 kWh) und Z3 messen beide die PV-Erzeugung (Differenz ~17,6 kWh).

**Z4 im Detail (Foto 31.12.2026):** ISKRA (Iskraemeco) Drehstrom-Zweirichtungszähler, Typ **MT831-0ZA52-…** (AM550-Baureihe), Bj. 2025 („Made in EU“), 3 x 230/400 V, 0,25–5(100) A, 50 Hz, Zählernummer `1_ISK00 9523 8477` / Nr. 05.238.477, Anzeige 2.8.0 (Einspeisung) **668,3 kWh**. Oben rechts optisches Port (grün), aufgesetzt ein **PPC LTE Smart Meter Gateway** (SMGW) – der Zähler läuft über das SMGW. Die HmIP-ESI-IEC-Kompatibilitätsliste führt nur Iskra AM550-Varianten für NL (P1) und AT (Idis CII); für dieses deutsche Modell also nicht auf HmIP-ESI-IEC setzen, sondern die Kundenschnittstelle/HAN des SMGW bei Bayernwerk erfragen (#15).

**Bayernwerk-Infomaterial (Flyer 12/2026):** kostenloses Kundenportal `www.bayernwerk-netz.de/kundenportal` – Verbrauchs- und Einspeisedaten, visualisiert ab Folgetag, bis auf Viertelstunden genau, Excel-Download; Display-Erklärung 1.8.0 = Verbrauch, 2.8.0 = Einspeisung; **optische Schnittstelle** dient der optionalen PIN-Eingabe zur Anzeige der aktuellen Leistung (PIN-Freischaltung: `www.bayernwerk-netz.de/imsys`); **Gateway** = Smart Meter Gateway (verschlüsselt, Status-LEDs); **HAN-Anschluss** = Ethernet-Schnittstelle am Gateway, für spätere Zusatzfunktionen (Smart Home) vorgesehen. MsbG-Einbaupflicht, Wahl des Messstellenbetreibers frei.

## Vorhandene Infrastruktur

- **RaspberryMatic** vorhanden (klassisches Homematic + HmIP nutzbar, sofern Funkmodul **RPI-RF-MOD** verbaut – noch prüfen).
- **PV-Anlage**: SMA, 2 x Sunny Boy 4000TL-20 + Sunny WebBox (Bluetooth), im Portal **SUNNY PORTAL powered by ennexOS** – Details in Abschnitt B.
- E-Auto-Laden später über 230-V-Steckdose, keine Wallbox (siehe [[E-Auto-Anforderungsprofil]]).

## Plan

### A – Hardware (abgestimmt auf RaspberryMatic)

| Nr. | Gerät | Wofür | Hinweis |
|---|---|---|---|
| A1 | HmIP-ESI-IEC | Smartmeter Z3 optisch auslesen | ~6-Min-Takt → nur Statistik, nicht Laderegelung; optisch, kein Kabel |
| A2 | PULSECOUNTER2-LAN (stall.biz) **oder** HM-ES-TX-WM + Sensor | Z1 und Z2 (S0-Impulse) | HM-ES-TX-WM ist nur die Sendeeinheit (braucht Sensor ES-LED/ES-Gas/ES-Fer); Impulsfaktor (meist 1000 Imp/kWh) korrekt setzen |
| A3 | HmIP-ESI-IND | Wasserzähler Z5 mit induktivem Target | vorher Kompatibilitätsliste prüfen; sonst Alternative: IMPULSGEBER-W (Opto-S0) + HM-ES-TX-WM |
| A4 | Shelly Pro 3EM | schnelle Netzleistung fürs PV-Überschussladen | entfällt, falls Sunny Home Manager 2.0 vorhanden ist |
| A5 | Raspberry Pi 5 + Netzteil/SSD | EVCC + Home Assistant + MQTT-Broker zuhause | EVCC muss lokal regeln; getrennt von RaspberryMatic halten |
| A6 | Unterzähler je Einheit (Shelly / Wasser-Unterzähler mit Reed) | nur falls Aufteilung nach Verbrauch | siehe „Nebenkosten“ |

### B – PV-Anlage (SMA, Sunny Portal ennexOS)

**Steckbrief (26.12.2026):** Standort Deuerling (93180), Inbetriebnahme 30.05.2011, 8,600 kWp, ca. 8.600 kWh/Jahr (1.000 kWh/kWp), CO2-Vermeidung ca. 2,4 t/Jahr; Module Schüco MPE 210 PS 05; **2 x Sunny Boy 4000TL-20**; Kommunikation **Sunny WebBox mit Bluetooth**; **kein Sunny Home Manager 2.0** → Shelly Pro 3EM (A4) bleibt gesetzt. Anlagenkennung `093d31da-ddd0-0d5a-ac07-fb77175c80b7`, Koordinaten 49,0305 / 11,9027, 9 m Höhe.

**Portal (26.12.2026):** Anlage liegt in **SUNNY PORTAL powered by ennexOS**. Menüpunkte u. a. Anlagenlogbuch (4 Einträge), String-Konfiguration, Datenfreigaben (nur Weitergabe an Portale wie sonnenertrag.eu – keine API).

**Vergütung und Ertrag (Portalangaben):**
- Einspeisevergütung **0,2874 €/kWh** (EEG 2011), CO2-Faktor 284 g/kWh.
- Erwarteter Jahresertrag 8.600 kWh; Monatsverteilung (Stand 2011): Jan 3,93 %, Jul 11,69 %, Dez 3,44 %.
- Tatsächliche Verteilung seit IBN: Winter schwächer (Nov 2,92 %, Dez 1,86 %, Jan 2,29 %), Sommer stärker (Jun 13,88 %, Jul 13,57 %) → für Ladestrategie die **tatsächliche** Verteilung ansetzen.

**Wirtschaftlichkeit Eigenverbrauch (abgeleitet):** Netzbezug 37,3 ct/kWh − Einspeisevergütung 28,74 ct/kWh = **Vorteil nur ~8,56 ct/kWh** (22,9 % des Netzbezugspreises; Rest ist entgangene Vergütung). 10.000 km/Jahr ≈ 1.800 kWh → max. ~154 €/Jahr Vorteil gegenüber Einspeisung. Überschussladen ist daher Komfort-/Netzdienlichkeitsthema; eine Wallbox amortisiert sich darüber allein nicht.

**Datenwege (Reihenfolge):**
1. **SMA Monitoring API** (developer.sma.de, REST/OAuth2): offizielle API für Anlagen aus Sunny Portal und ennexOS, ~5-Min-Takt, Betreiber-Rolle nötig → passt zur server-seitigen Auswertung auf Hermes.
2. **SMA Live API** (near-realtime EnergyBalance für WebConnect-Anlagen) – prüfen, ob die Anlage freigeschaltet ist.
3. **Lokales Modbus TCP/Speedwire** oder **Sunny WebBox RPC** an den beiden 4000TL-20 – noch offen (Firmware/Ausstattung von 2011).
4. **Sunny Portal** selbst nur für historische Erträge/CSV; zu träge für Steuerung.
5. Bei Zählertausch (Z3): Falls optische Schnittstelle gesperrt → PV-Erzeugung kommt vom Wechselrichter/API; Zähler nur noch für Abrechnung.

### C – Datenfluss

- RaspberryMatic → MQTT (RedMatic/Node-RED-Addon) → Broker auf Pi (A5) → **WireGuard-Tunnel** zum Contabo-Server → Hermes. Stand und nächste Schritte der Tunnel-Einrichtung: [[Neustart-WireGuard-Heimnetzanbindung]].
- Einstiegspunkte je Messpunkt fest vergeben: `strom_eg`, `strom_og`, `wasser_eg`, `wasser_og`, `pv_erzeugung`, `netz_bezug`, `netz_einspeisung`; Felder: Einheit, Impulsfaktor, Flag `geeicht`, Eichdatum, Einbaudatum.
- Hermes-Cronjob monatlich: Zählerstände, Verbrauch, Eigenverbrauchsquote, interne Abrechnung als PDF.

## Nebenkosten Zweifamilienhaus

- **Aktuell keine eichrechtlich gültige Abrechnung nötig** – DIY-Messung reicht für interne Aufteilung.
- Werden Unterzähler später nötig: Tausch gegen geeichte Zähler an gleicher Stelle; Datenmodell bleibt, nur `geeicht`/Faktor ändern.
- Ohne Unterzähler keine verbrauchsgenaue Aufteilung – dann nur nach Fläche/Personen.
- **Vorbereitung:** Hutschienenplatz (2–3 TE) frei halten, 230-V-Abzweig und Netzwerkkabel in den Verteiler mit einziehen.

## Offene Punkte

- [ ] Wasserzählermodell / Foto (entscheidet A3 vs. Alternative)
- [x] SMA-Wechselrichter-Modell und SHM: 2 x Sunny Boy 4000TL-20, Sunny WebBox mit Bluetooth, kein SHM2 (Steckbrief 26.12.2026)
- [ ] PV-Datenweg festlegen: SMA Monitoring API (OAuth2) beantragen und/oder lokalen Zugang (Modbus TCP/Speedwire bzw. WebBox-RPC) prüfen
- [ ] Funkmodul RPI-RF-MOD in der RaspberryMatic vorhanden?
- [ ] Aufteilung nach Verbrauch oder nach Fläche/Personen?
- [ ] Eigene Zuleitung/Unterverteilung je Wohnung im Verteiler?
- [ ] Bayernwerk: optische Kundenschnittstelle Z4 frei? Zählertausch-Termin?
- [ ] Technik/Hinweis: Zählerschrank nur durch Elektrofachkraft öffnen, nichts an offiziellen Zählern verändern

## Links (Hersteller / Bezug)

- HmIP-ESI-IEC: https://homematic-ip.com/de/produkt/schnittstelle-smart-meter
- HmIP-ESI-IND (Wasser/Gas): https://homematic-ip.com/de/produkt/schnittstelle-fuer-wasser-und-gaszaehler
- HM-ES-TX-WM Bausatz (ELV): https://de.elv.com/p/elv-homematic-bausatz-zaehlersensor-sendeeinheit-stromgas-hm-es-tx-wm-P140143/
- Shelly Pro 3EM v2: https://www.shelly.com/products/shelly-pro-3em-v2
- Shelly Pro 3EM 3CT63: https://www.shelly.com/products/shelly-pro-3em-3ct63
- PULSECOUNTER2-LAN: https://www.stall.biz/project/verbraeuche-von-strom-wasser-gas-solar-komfortabel-messen-mit-dem-pulsecounter2-lan/
- IMPULSGEBER-W: https://www.stall.biz/project/intelligenter-impulsgeber-w-mit-s0-schnittstelle-zum-nachruesten-fuer-konventionelle-wasserzaehler/
- Raspberry Pi 5: https://www.raspberrypi.com/products/raspberry-pi-5/
- RaspberryMatic: https://raspberrymatic.de
- EVCC: https://evcc.io
- Home Assistant: https://www.home-assistant.io

## Verwandt

- [[07_Wohnen]]
- [[00_Automatisierung]]
- [[E-Auto-Anforderungsprofil]]