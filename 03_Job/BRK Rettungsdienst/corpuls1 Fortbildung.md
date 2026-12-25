---
type: briefing
created: 2026-12-20
tags: [job, rettungsdienst, brk, corpuls, corpuls1, fortbildung, medizinprodukt, masimo]
status: erledigt
bereich: 03_Job
faellig:
---

# corpuls1 — Fortbildungsbriefing (GA 2.1.3)

Grundlage: **Gebrauchsanweisung corpuls1 DE, Version 2.1.3 (Art.-Nr. 05130.01, Gerätesoftware 2.1.0,
Ausgabe 2022-12-06)** und **Masimo-Whitepaper „Masimo®-Technologien in corpuls-Geräten“ v1.0
(2022-07-12)**. Beide Dokumente sind **nicht mehr aktuell** — siehe Abschnitt 1 und 6.

## Dokumentlage

| Dokument | Umfang / Stand | Ablage |
|---|---|---|
| GA corpuls1 **DE V2.1.3**, Art.-Nr. 05130.01 | 256 Druckseiten, SW **2.1.0**, Ausgabe **2022-12-06** (S. iv) | `.hermes/attachments/20221206_GAN_corpuls1_v2.1.3_GER_N_Druck.pdf` |
| Masimo-Whitepaper **v1.0** | 16 Seiten, 2022-07-12 (Deckblatt S. 1) | `.hermes/attachments/Masimo_Whitepaper_v1_0_20220712_DE.pdf` |
| Zubehörliste corpuls1 (LOAA) **Version 008** | 13 S., Doku-Historie **2026-07-29** (S. 13) | `corpuls.world/wAssets/docs/technische-mitteilungen/zl-ohne-feedback/d101-11-0001-list-of-approved-accessories-de-08.pdf` |
| GA corpuls1 **EN V2.2.1**, P/N 05130.02 | SW **2.2.0**, Ausgabe **2024-02-20** (S. iv); „New in this Version“: **Integration primeCPR Feedback system**, Betriebszeit Akku, Alarmmeldungen, PI-Meldung (S. v) | theortusgroup.com (nur EN; DE 2.2.x nicht öffentlich gefunden) |
| Sicherheitshinweis **Technisches Bulletin Nr. 031** | 11.02.2026, Feldmaßnahme corpuls1, Platinencharge CH25/00037630 | BfArM-Kundeninfo 06814/26 |
| Feld-Sicherheitshinweis **corPatch-easy-Elektroden** | 2024-07-08 (Leonhard Lang), REF 04324.3 / 05120.1 / 05120.3 | BfArM-Kundeninfo 21724/24 |

**Seitenzählung:** PDF-Seite = Druckseite **+ 2** (PDF 14 = Druck 12, PDF 162 = Druck 160). Alle
Seitenangaben unten sind **Druckseiten der GA 2.1.3 DE**; Whitepaper-Seiten sind die Fußzeilen „Seite | n“.

## 1. Zuerst klären: welcher Softwarestand ist am BRK-Gerät?

- Die GA im Ordner beschreibt **SW 2.1.0** (Ausgabe 12/2022). Aktuell ist **SW 2.2.0** (GA V2.2.1,
  02/2024), die u. a. **primeCPR** als Feedback-System einführt (GA EN V2.2.1, S. v).
- Die aktuelle Zubehörliste (v008, 07/2026) nennt primeCPR-Sensoren 04235.4 / 04235.5 mit
  „**Verwendbar ab SW 2.2.0**“ und hat die alten **corPatch-CPR-Feedbacksensoren 04235.0, 04235.2,
  04235.20, 04235.21 entfernt** (Doku-Historie v007, S. 13). Die GA 2.1.3 kennt nur „corPatch CPR“.
- **Konsequenz für die Fortbildung:** Am Gerät `System ► Info` (SysInfo 1/2) den SW-Stand ablesen
  (Kap. 12.9.3, S. 132). Bei 2.2.x ist die CPR-Feedback-Funktion **primeCPR** und die GA 2.2.1 die
  maßgebliche Quelle; die Gerätedoku sollte beim BRK angefordert werden (deutsche 2.2.x liegt hier nicht vor).

## 2. Kernwerte (GA 2.1.3)

| Thema | Inhalt | Fundstelle |
|---|---|---|
| Zweckbestimmung | Defibrillator / Patientenmonitor / externer Schrittmacher: überwachen, Vitalparameter messen, Erwachsene/Kinder/Neonaten defibrillieren und kardiovertieren, externe Stimulation (optional), Qualität der Thoraxkompression kontrollieren (optional) | Kap. 1.1, S. 12 |
| Therapiefunktionen | Defibrillation (AED + manuell), Kardioversion, externe Stimulation (Option) | Kap. 1.1, S. 12 |
| Monitoring | EKG serienmäßig; optional Pulsoximetrie (PP, PI, SpO₂); optional erweiterte Oximetrie (SpCO®, SpHb®, SpMet®) | Kap. 1.1, S. 12; 4.1.1, S. 24 |
| Einsatzbereich | Rettungsdienst vor Ort, RTW, Notaufnahme, Transport; EM-Umgebung „häusliche Gesundheitsfürsorge“ und „professionelle Einrichtungen“ | Kap. 1.2, S. 12 |
| Achtung Röntgen/CT | Betrieb beim diagnostischen Röntgen (z. B. CT) nur **ohne Oximetrie-Option** zugelassen — Messwerte werden verfälscht | Kap. 1.2, S. 12; Warnung 9.4.1, S. 66 |
| Nicht bestimmungsgemäß | u. a. >23 % O₂-Umgebung, brennbare Anästhetika, starke EM-Felder, gleichzeitig mit HF-Chirurgie, mehr als ein Patient, ohne Blickkontakt, als intrakardialer Schrittmacher | Kap. 1.2, S. 13; Kap. 3.1, S. 21–22 |
| Indikation Defi/Kardio | Defibrillation bei tachykarden Rhythmusstörungen (z. B. Kammerflimmern) mit Kreislaufstillstand; Kardioversion bestimmter Rhythmusstörungen | Kap. 1.3, S. 13 |
| Kontraindikationen Defi | normaler EKG-Rhythmus, PEA, Asystolie, tastbarer Puls/Spontankreislauf; **AED bei Lebensalter < 12 Monaten nicht empfohlen** → manueller Modus | Kap. 1.3, S. 13 |
| Kontraindikationen Schrittmacher | Kammerflimmern; FIX-Modus bei indiziertem DEMAND-Modus | Kap. 1.3, S. 14 |
| corPatch CPR | Kontraindikation: Herzdruckmassage nicht indiziert; **< 8 Jahre nicht empfohlen** | Kap. 1.3, S. 14; 10.7, S. 97 |
| EKG-/Pulsoximetrie-Monitoring | keine Kontraindikationen | Kap. 1.3, S. 14 |
| Anforderungen an den Anwender | medizinisches Fachpersonal, geschult in Basis- und erweiterten Reanimationsmaßnahmen, im Umgang mit dem corpuls1 geschult; nationale Gesetze/Richtlinien zur Geräteeinweisung | Kap. 2.1, S. 15 |
| Abmessungen / Gewicht | 17 × 26 × 7 cm; **2.300 g** ohne Taschen, 3.250 g mit Taschen/Frontcover; Akku 250 g | Tab. 8-1/8-2, S. 212 |
| Schutzart / Temperatur | IP55; Betrieb −20 °C bis +55 °C (Defi unter 0 °C nur bei Akkukapazität > 70 %; **Oximetrie nur 0 bis +55 °C**, bei −20 °C Ausfall nach ca. 15 min) | Tab. 8-4, S. 212–213 |
| Akku | Li-Ion 7,4 V, 4,4 Ah (04120.21) oder 5,7 Ah (04120.23); Ladezeit 0→100 % ca. 2 h bzw. 3 h; Betriebszeit ca. 5,5 h (Werkseinstellung), 6,5 h mit EKG + SpO₂; **≥ 200 Schocks à 200 J** bei vollem Akku; Akku-Ersatz alle 3 Jahre | Tab. 8-6/8-7, S. 213–214; Tab. 8-26, S. 224 |
| Defibrillator | biphasisch: positiv 4–7 ms (90 %), negativ 3–4 ms (10 %); Impedanz 15–600 Ω (corPatch/Schockpaddles), Schocklöffel 1–600 Ω; Energieabweichung ≤ 10 % bei 50 Ω; Ladezeit ca. 5,5 s; **Schockbereitschaft 30 s**, danach interne Entladung | Tab. 8-25/8-26, S. 224–225; Kap. 10.4, S. 77 |
| EKG-Analyse (AED) | 3 Blöcke à 4 s, max. 12 s; schockbar = VF und VT > 180/min; Sensitivität 93,93 %, Spezifität 98,11 % | Tab. 8-17, 8-19, 8-20, S. 218–221 |
| Herzfrequenz | Anzeige 18–300/min, Abweichung ≤ ±5/min oder ≤ ±5 % | Tab. 8-16, S. 218 |
| Schrittmacher | Frequenz 30–180/min in 5er-Schritten, Intensität 10–150 mA in 5er-Schritten, Impuls 40 ms; Start immer **DEMAND, 0 mA, 70/min** | Tab. 8-30, S. 229; Kap. 10.5.4, S. 92 |
| corPatch CPR | Messbereich 70–150/min, Tiefe 1,9–16,16 cm, Genauigkeit ±3/min und ±0,635 cm; Referenzbereich **5,0–6,0 cm** | Tab. 8-31, S. 230; Kap. 10.7, S. 98 |
| Pulsoximetrie | SpO₂ Messbereich 1–100 %, kalibriert 70–100 %, Genauigkeit ≤ 2 % (ruhig) / ≤ 3 % (Bewegung); PP 25–240/min; PI 0,02–20 %; Alarmgrenzen SpO₂ 65–99 % / 90–100 % | Tab. 8-22, S. 222–223 |
| Alarmsystem | Prioritäten hoch/mittel/niedrig (Rot/Gelb/Türkis); max. Verzögerung: HF 9 s, SpO₂ 13–32 s (je Mittelungszeit), PI 30 s, PP 16 s, SpMet 60 s, SpCO 57 s, SpHb 114 s | Tab. 4-3, S. 30; Tab. 8-12, S. 216 |

## 3. Therapie — was in der Fortbildung geübt werden muss

### 3.1 AED-Modus
- Aufruf: **Taste Defi**; bei Betreiber-Einstellung „Man. Defi.“ als Startmodus ggf. **Defi zweimal**
  drücken (Kap. 10.4.3, S. 79–80).
- Ablauf: `Analyse` → schockbar: Defibrillator lädt selbst, Meldung „Schock abgeben“ + Bereitton (Taste
  Schock blinkt rot, wenn konfiguriert) → **Taste Schock gedrückt halten bis zur Abgabe** → „HLW
  durchführen“ mit HLW-Countdown (Kap. 10.4.5, S. 81–82).
- **30-s-Fenster:** Wird innerhalb von 30 s nach Hochladen kein Schock ausgelöst, entlädt das Gerät
  intern; bei nicht schockbarem Rhythmus wird die Schockbereitschaft abgebrochen und intern entladen
  (Kap. 10.4.4, S. 80; Tab. 8-25, S. 224).
- **preShock CPR** (konfigurierbar): Kompressionen vor der Schockabgabe, Schockbereitschaft bleibt
  30 s gespeichert, Bereitton leiser, Taste Schock blinkt nicht; Schock ist jederzeit auslösbar (Kap.
  10.4.4/10.4.5, S. 80, 82). Werkseinstellung: „pre-Schock CPR Kompressionen: keine“ (Tab. 11-43, S. 240).
- AED-Energien (Softkey-Kontext): Erw. 100/120/150/200 J, Kind 20/40/70/100 J, Neonat 12/24/36/50 J
  (Tab. 8-27, S. 226).
- Im AED- und manuellen Modus werden **nur Systemalarme**, keine Patientenalarme signalisiert/gespeichert
  (Kap. 10.4, S. 77).

### 3.2 Manueller Modus / Kardioversion
- Aufruf: **Defi zweimal**, Meldung „Manueller Defibrillationsmodus?“ → `[OK]`; aus der Anwenderebene
  STANDARD ist der **vierstellige Zugangscode für MAN. DEFI.** nötig (Kap. 10.4.6, S. 83; Kap. 12.9.4, S. 132).
- Energie per Softkey `[Energie]` (Kontextmenü oder `[Aufwärts]/[Abwärts]`), Laden mit `[Laden]`,
  Schock mit **gedrückt gehaltener Taste Schock**; Abbruch `[Abbr.]` (Kap. 10.4.8, S. 86).
- **Synchronisation** `[Sync]` (Kap. 10.4.7, S. 85):
  - **Auto Sync.** (Default nach Aufruf): synchron, wenn QRS erkannt; **erkennt das Gerät 1 s lang keinen
    QRS, gibt es asynchron ab**.
  - **Sync.**: synchron nur bei QRS; ohne QRS **keine Schockabgabe möglich**.
  - **Async.**: ausschließlich asynchron, Kardioversion nicht möglich.
- Kardioversion-Warnung: EKG stabil, **Herzfrequenz ≥ 60/min**, QRS-Marken an jedem Komplex prüfen, nicht
  auf den QRS-Ton allein verlassen (GEFAHR, S. 78).
- **Impedanzanzeige**: nur bei weißer Anzeige ist die Schockabgabe möglich; bei Schockpaddles ist
  Hochladen erlaubt, Abgabe gesperrt (Kap. 10.4.2, S. 79). Verbesserung: Haare entfernen, Haut reinigen
  und trocknen, Position prüfen, Gelmenge/Paddeldruck anpassen.
- Schockpaddles: Energie auch bei kurzgeschlossenen Paddles einstellen (APEX grün = verringern, STERNUM
  rot = erhöhen), Laden über eine Paddeltaste, Schock durch **gleichzeitiges** Drücken beider Tasten;
  interne Entladung durch Drücken beider Tasten (Kap. 10.4.9, S. 87).
- **Baby-Elektrodenaufsatz** (Neonat ≤ 5 kg): Energie wird auf **10 %** reduziert (max. 20 J); vor Einsatz
  Funktionstest mit kurzgeschlossenen Paddles, **beide Dioden müssen leuchten** (Kap. 10.4.10, S. 87–88).
- **Schocklöffel**: interne Defibrillation, Energie **automatisch auf 50 J begrenzt**, zweiter Anwender
  bedient die Löffel, zusätzliche GA Art.-Nr. 04137 beachten (Kap. 10.4.11, S. 89).

### 3.3 Elektroden und Patientengruppen (Tab. 10-1, S. 76)

| Therapieelektrode | Anwendung | Patientenpopulation |
|---|---|---|
| corPatch easy pre-connected | AED, manuell, EKG-Überwachung, Schrittmacher | Erwachsene **ab 20 kg** |
| corPatch easy Pediatric / Pediatric Extended | AED, manuell, EKG-Überwachung, Schrittmacher | Neonaten und Kinder **bis 25 kg** |
| Schockpaddles | manuell, EKG-Überwachung | Erwachsene und Kinder **ab 5 kg** |
| Schockpaddles mit Baby-Elektrodenaufsatz | manuell, EKG-Überwachung | Neonaten **bis max. 5 kg** |
| Schocklöffel (Größen A/B/C) | manuell, EKG-Überwachung | Erwachsene und Kinder (nur diese; Kap. 1.4, S. 14) |

- Patientengruppe wird nach Anschluss der Elektrode über die Softkey-Zeile oder im Hauptmenü
  `Patient ► Pat.-Klasse` gewählt (Kap. 10.2, S. 75–76; 12.8.2, S. 125); falsche Wahl = Warnhinweis
  „Fehlerhafte Wahl der Patientengruppe“ (S. 78).
- Paddles nur mit Therapiestammkabel **Art.-Nr. 04326.0 BA**; Schocklöffel nur mit Y-Adapter (S. 74, 76).

### 3.4 Externer Schrittmacher (Option)
- Nur über **corPatch easy-Elektroden**; DEMAND benötigt zusätzlich das **4-polige EKG-Kabel** (Kap.
  10.5, S. 90).
- Aufruf **Taste Schrittmacher**; Start im DEMAND mit 0 mA und 70/min; Stimulation beginnt automatisch,
  sobald Intensität > 0 mA und Frequenz > Herzfrequenz (Kap. 10.5.2/10.5.4, S. 91–92).
- Kabel abgezogen → Stimulation unterbricht („Schrittmacherkabel verbinden“); EKG-Kabel ab → Pause und
  Sicherheitsabfrage „In Schrittmacher-Modus FIX wechseln?“ mit **10-s-Fenster**, sonst aus (S. 91, 93).
- Bedienung `[Freq.]`, `[Intens.]`, `[Modus]`, `[Pause]`, `[Stim. forts.]`, `[Aus]`; Patient ständig
  beaufsichtigen, Wirksamkeit am **zentralen Puls** kontrollieren (S. 90, 93–94).

### 3.5 Metronom und corPatch CPR
- Metronom in AED- und manuellem Modus: Einstellungen Kind/Erwachsener kontinuierlich, 15:2, 30:2, Aus;
  die letzten **fünf Kompressionstöne sind höher** (Beatmungspause) (Kap. 10.6, S. 95). Werkseinstellung
  Erw./Kind 100/min, 30:2, Beatmungsphase 4 s, Autostart AED/Man. Defi **Aus** (Tab. 11-43, S. 240).
- corPatch CPR: Kurve CPR-Drucktiefe + Vitalparameter CPR-Frequenz; Sprach-/Meldungsausgaben „Fester
  drücken“, „Fester drücken, ganz entlasten“, „Druckmassage gut“; **„Fester drücken“ alle 7 s**, bis die
  Tiefe erreicht ist; grüne Balken auch bei **überschrittenem** Zielwert (Kap. 10.7, S. 96–98).
- Ausgaben schweigen u. a. während Laden, EKG-Analyse, ersten 10 s Schockbereitschaft, preShock-Phase,
  Beatmungsphase und außerhalb 70–150/min (S. 98). Sensor **max. 24 h** tragen (VORSICHT, S. 98).

## 4. Monitoring und Masimo-Oximetrie

### 4.1 Grundlagen
- **Alle** Oximetrie-Funktionen von corpuls1 und corpuls3 beruhen auf Masimo-Technologie (Sensoren,
  Zwischenkabel, Module) (Whitepaper S. 1).
- Standard: Plethysmografie, SpO₂, PP, PI. Optional (corpuls1): **SpHb®, SpCO®, SpMet®**. **RRp® gibt es
  nur am corpuls3** (Whitepaper S. 2, Tab. 1).
- Drei Voraussetzungen für eine Option: (1) Board/Modul verbaut, (2) Lizenz erworben und freigeschaltet,
  (3) passende Sensoren **und** Zwischenkabel verwendet (Whitepaper S. 2). Freischaltung durch
  Servicetechniker (GA S. 68).
- Technologie: SET® auf Boards MS-13/MS-2040/MSX-2040; **Rainbow SET® nur mit MX-3/MX-5/MX-7**
  (Whitepaper S. 6). Erweiterte Oximetrie setzt Rainbow SET voraus (GA S. 14, 24, 222).
- Konfiguration am corpuls1 ablesen: **`System ► Oximetrie ► Info`** — Modul, verfügbare
  Gerätefunktionen, verfügbare Sensorfunktion, aktive Funktionen (Whitepaper S. 4; GA Kap. 12.7.2, S. 124).
- Sensorwechsel: ältere Masimo-SET-Sensoren brauchen ein Adapterkabel (GA S. 68). **SpCO® und SpHb®
  nicht gleichzeitig** — unterschiedliche Sensoren nötig (GA S. 68). Sonderfunktionen brauchen **PI
  ≥ 0,07 %** (Whitepaper S. 10).

### 4.2 Einstellungen und ihre klinische Bedeutung
- **Sensitivität** (GA Kap. 12.7.1, S. 123; Whitepaper S. 9): `Normal` (Standardüberwachung), `APOD™`
  (Sensor kann sich lösen, z. B. pädiatrisch, agitiert, desorientiert), `MAX` (sehr schlechte Perfusion;
  **kein Schutz gegen Fehlmessung bei losem Sensor**, nicht ohne Sichtüberwachung).
- **FastSAT**: Mittelung 2–4 s für schnelle Änderungen (Notfallnarkose, Neugeborene) (Whitepaper S. 10);
  Mittelungszeit sonst 2–4 / 4–6 / 8 / 10 / 12 / 14 / 16 s, Werkseinstellung **8 s**, FastSAT aus
  (GA S. 123, 241).
- **Pulston**: aktiv/dynamisch, Werkseinstellung Lautstärke 4; QRS-Ton hat Vorrang (GA S. 124, 241).
- **X-CAL**: Sensoren/Zwischenkabel mit begrenzter Betriebsstundenzahl; corpuls1 warnt vor Ablauf
  (niedrige Priorität) und bei Ablauf (mittlere Priorität) (GA Kap. 9.4, S. 66). Beispielwerte:
  Zwischenkabel 17.250 h (24 Monate), Mehrwegsensor 8.760 h (12 Monate), Einwegsensor 168 h (7 Tage)
  (Whitepaper S. 15).
- **Kalibrierung** von SpCO/SpHb/SpMet kann bis **120 s** dauern; währenddessen sind die Werte unsicher
  (GA Kap. 9.4.3, S. 68).

### 4.3 Sicherheitsrelevante Grenzen
- **Messstelle mindestens alle 4 h prüfen, bei schlechter Durchblutung alle 2 h**; Sensor **max. 4 h** an
  einer Stelle (GA S. 67, 69). Masimo empfiehlt: Einwegsensor mind. alle 8 h, Mehrwegsensor mind. alle 4 h,
  bei instabiler Perfusion stündlich (Whitepaper S. 7) → **GA ist strenger**, in der Fortbildung gilt die GA.
- Streulicht (Sonne, Xenon, Bilirubinlampen): Umlicht-Schutzhülle verwenden (GA S. 67; Artikel 04226.211
  in der LOAA).
- **SpMet 10–15 %** kann SpO₂ auf die unteren bis mittleren 80 % drücken; **SpCO** erhöht SpO₂; erhöhtes
  **SpHb** erhöht SpO₂ → bei Verdacht Laborprobe (GA S. 67; Whitepaper S. 11).
- Kein Apnoe-Monitor; kein Ersatz für EKG-Arrhythmieanalyse; Pulsoximetrie nicht im CT/Röntgen und nicht
  bei ionisierender Strahlung (GA S. 66, 12; 243–246).
- Kein sterilisierendes Aufbereiten (Autoklav/ETO) von Sensoren, keine Reparatur (GA S. 243).

## 5. Anwenderebenen, Betreiberkonfiguration und Alltag

- Drei Ebenen: **STANDARD**, **MAN. DEFI.**, **BETREIBER**; Anmeldung mit vierstelligem Code über
  `System ► Anmelden`; Code für BETREIBER beim Betreiber erfragen (GA S. 109, 132–133, 150).
- Werkseitig: Gerätestart im **Monitoringmodus**, Patientengruppe Erw., Start-Benutzerebene **Man. Defi.**,
  Sprache Englisch, Netzfilter 50 Hz, Sparbetrieb nach 10 min (Tab. 11-46, S. 241).
- Bedienritual: Einschalten bis zu 20 s; automatische Abschaltung 20 s nach Meldung, wenn Restlaufzeit
  ≤ 10 min (Kap. 5.2, S. 34–35). Nach jedem Einsatz **spätestens nach 12 h aus- und wieder einschalten**
  (WARNUNG Dauerbetrieb, S. 22).
- Systemabsturz: Taste Ein/Aus **8 s** halten, hilfsweise Akku ziehen (S. 21) — dabei werden Einsatzdaten
  nicht ordnungsgemäß gespeichert (S. 22).
- Funkgeräte mindestens **30 cm** Abstand; nicht stapeln; Leitfähige Teile (Trage, Metall) von Elektroden
  fernhalten (S. 22).
- EKG-Farbcode CODE 1 (Europa): R rot, L gelb, F grün, N schwarz (Tab. 9-1, S. 65).
- corPatch easy: Verpackung erst kurz vor Gebrauch öffnen, kein zusätzliches Gel, Schockpaddles nicht über
  den Elektroden entladen, nicht überlappen, separate EKG-Elektroden für Schrittmacher (S. 75).
- **Sichtkontrolle vor jedem Dienst** (Tab. 14-2/14-3, S. 161–162): corPatch easy-Verpackung und
  Verfallsdatum, Ersatz-Elektroden, Schockpaddles-Tasten (hörbarer Bestätigungston), Elektrodengel inkl.
  Ersatztube, Oximetrie-Sensor + Zwischenkabel, EKG-Kabel und -Elektroden, corPatch CPR, SD-Karte,
  Testbox/simulator.

## 6. Funktionstest und Wartung

| Maßnahme | Intervall | Fundstelle |
|---|---|---|
| Sichtkontrolle | täglich/Dienst, nach Benutzung, bei Störung | Tab. 14-1, S. 160 |
| Basis-Funktionstest | täglich/Dienst (einschließlich Erstinbetriebnahme), monatlich, bei Störung | Tab. 14-1, S. 160; 14.3, S. 162–164 |
| Erweiterter Funktionstest | monatlich, bei Störung | Tab. 14-1, S. 160; 14.3, S. 164–165 |
| Reinigung/Desinfektion | vor Erstinbetriebnahme und nach jedem Einsatz/Gebrauch | Kap. 14.6, S. 166 |
| Sicherheitstechnische Kontrolle (STK) | **alle 2 Jahre** (MPBetreibV), bei Störung | Tab. 14-1, S. 160; 14.5.1, S. 166 |
| Wartung | nur durch autorisierten Service- und Vertriebspartner | Kap. 14.5, S. 166 |

- Basis-Funktionstest (S. 163–164): Einschalten (Selbsttest, keine Alarme in der Alarmhistorie), Paddles
  prüfen, **Defi/Schrittmacher mit Testload 04312, Testbox 04310 oder corpuls simulator 04311** (200 J
  wählen und laden, Herstellereingabe empfiehlt 50 J), Schock auslösen, Akkuladestand **> 30 %**
  (unter 0 °C **> 50 %**), ausschalten.
- Erweiterter Test (S. 164–165): zusätzlich EKG-Monitoring mit Testbox/simulator, Pulsoximetrie am
  Patienten, corPatch CPR (Sensor am Zwischenkabel bewegen), SD-Karte, Alarmtest visuell/auditiv.
- **Prüfliste** in Anhang XII (S. 242) — direkt als Vorlage für die BRK-Dokumentation verwendbar.
- Automatischer Selbsttest im ausgeschalteten Zustand: LED Betriebszustand **blitzt grün** = ok, **aus** =
  Fehler (Kap. 14.4.2, S. 166).
- Achtung: Der corpuls simulator zeigt im Schrittmacher-Modus sicherheitsbedingt die Ableitung DE und ist
  zur Simulation der Schrittmachertherapie nur eingeschränkt geeignet (HINWEIS, S. 163).

## 7. Sicherheitshinweise, die in die Fortbildung gehören

### 7.1 Technisches Bulletin Nr. 031 (11.02.2026) — corpuls1, Platinencharge CH25/00037630
- **Betroffen:** ein begrenzter Seriennummernkreis des corpuls1 (Anhang B listet Seriennummern von
  **25300920 bis 25301040**); Leiterplatten der Hochspannungs-Baugruppe mit reduzierter elektrischer
  Spannungsfestigkeit. Nach wiederholten Hochspannungs-Schockzyklen kann die Isolation degenerieren und
  die Hochspannungs-Baugruppe ausfallen.
- **Risiko:** Schockabgabe nicht oder nicht zuverlässig möglich → Therapieausfall (Defibrillation/Kardioversion).
- **Maßnahme:** betroffenes Gerät **nicht weiter verwenden**, unverzüglich an den Hersteller einschicken
  (Leihgerät wird koordiniert). Antwortformular an md-vigilance@corpuls.com.
- **Fristen:** Versand des
  Hinweises bis 2026-02-25, Antwortformular bis **2026-03-25**. BfArM-Referenz 06814/26.
- **Prüfen:** am BRK klären, ob Geräte mit Seriennummern aus Anhang B im Bestand sind bzw. ob die
  Feldmaßnahme abgeschlossen und dokumentiert ist.

### 7.2 Feld-Sicherheitshinweis corPatch-easy-Elektroden (08.07.2024, Leonhard Lang)
- **Betroffen:** REF **04324.3** corPatch easy, **05120.1** corPatch easy pre-connected, **05120.3** corPatch
  easy pediatric mit Verfallsdatum **≤ 2025-10-13** (Chargenliste in Attachment I).
- **Fehler:** möglicher Kontaktfehler am Elektrodenstecker → Elektrode wird nicht erkannt, keine
  Schockabgabe; Meldung **„Therapieelektroden anschließen“** trotz angeschlossener Elektroden.
- **Sofortmaßnahme:** Elektrode abziehen, **sofort Ersatzelektrode** anschließen; immer Ersatzelektrode
  vorhalten. Wahrscheinlichkeit im Worst Case 1:40.000.000; Fertigungsverbesserung seit 11/2022.
- **Abgleich:** Die aktuelle LOAA v008 führt 05120.1 als **nicht mehr verfügbar** (Kreuz in Spalte „Nein“,
  S. 1); verfügbar sind 05120.4 Pro und 05120.5 pre-connected (S. 1–2). Bestand beim BRK auf Restbestände
  prüfen.

### 7.3 Weitere Herstellerhinweise
- Technische Mitteilung Nr. 017 (05.09.2019) betrifft corpuls1 Software **1.0.1** — für 2.x nicht einschlägig,
  aber im Einweisungsordner auf Abarbeitung prüfen.

## 8. Befunde / Widersprüche (nicht glätten)

1. **Dokumentstand auseinander:** GA 2.1.3 = SW 2.1.0 (2022-12-06); aktuelle GA EN 2.2.1 = SW 2.2.0
   (2024-02-20) mit primeCPR; Zubehörliste v008 (2026-07-29) nennt primeCPR „ab SW 2.2.0“ und hat die
   corPatch-CPR-Sensoren entfernt. Die GA 2.1.3 im Ordner ist als alleinige Fortbildungsgrundlage **zu alt**.
2. **GA-Anhang VI (S. 210) nennt nur `my.corpuls.world`**, keine Artikelnummern. Die LOAA v008 ist
   öffentlich über corpuls.world abrufbar und deutlich neuer — Artikelnummern nur von dort zitieren.
3. **Messstellen-Intervall:** GA (4 h, bei schlechter Perfusion 2 h) ist strenger als das Whitepaper
   (Einwegsensor 8 h, Mehrwegsensor 4 h). Es gilt die GA.
4. **SpHb-Genauigkeit:** Whitepaper „ca. ±1 %“ (S. 11) vs. GA „≤ 1 g/dl bzw. ≤ 1 %“ (Tab. 8-22, S. 223) —
   Einheit/Wording weicht ab; die GA-Angabe ist maßgeblich.
5. **corPatch CPR unter 8 Jahren „nicht empfohlen“** (GA S. 97, 14) — keine harte Kontraindikation;
   Wortlaut so übernehmen.
6. **Werkseinstellung Sprache Englisch** (Tab. 11-46, S. 241) — vor Ort prüfen, inwieweit das am
   BRK-Gerät geändert wurde (betrifft Sprachausgabe im AED-Modus).
7. **AED unter 12 Monaten „nicht empfohlen“**, manueller Modus vorgesehen (S. 13); Schocklöffel nur für
   Kinder und Erwachsene.

## 9. Prüf-Checkliste für die Fortbildung

- [ ] SW-Stand und Seriennummer am Gerät aufnehmen (`System ► Info`); Abgleich mit TM 031 Anhang B
- [ ] `System ► Oximetrie ► Info`: Board, aktive Optionen, Sensorfunktion dokumentieren
- [ ] Geräte-Startmodus und Anwenderebene (STANDARD/MAN. DEFI.) prüfen, PIN für manuellen Modus erklären
- [ ] AED-Ablauf: Analyse → Schock halten → 30-s-Fenster → HLW-Countdown; preShock-Einstellung ansehen
- [ ] Manueller Modus: Defi zweimal, Energie, `[Laden]`, Schock halten, `[Abbr.]`
- [ ] Kardioversion: Auto Sync. / Sync. / Async. erklären, 1-s-Regel und „HF ≥ 60/min“ nennen
- [ ] Impedanzanzeige erklären und Maßnahmen bei schlechter Impedanz zeigen
- [ ] Elektroden-Wahl nach Gewicht (20 kg / 25 kg / 5 kg), Baby-Aufsatz mit Diodentest
- [ ] Schrittmacher: DEMAND vs. FIX, 70/min und 0 mA, 4-poliges EKG-Kabel, 10-s-Abfrage
- [ ] Metronom und corPatch CPR: 5–6 cm, 70–150/min, „Fester drücken“ alle 7 s, 24-h-Wechsel
- [ ] Oximetrie: Sensitivität Normal/APOD/MAX, FastSAT, Mittelungszeit, Kalibrierung 120 s
- [ ] SpCO/SpHb/SpMet: Indikationen, PI ≥ 0,07 %, SpCO/SpHb nicht gleichzeitig, Laborprobe bei Verdacht
- [ ] Oximetrie nicht im CT, kein Apnoe-Monitor, 4-h-Messstelle, Streulicht-Schutzhülle
- [ ] Täglicher Basis-Test mit Testload/Testbox/Simulator inkl. Akku > 30 % (> 50 % unter 0 °C)
- [ ] Prüfliste Anhang XII (S. 242) vorstellen und als Dokumentationsvorlage benennen
- [ ] Sicherheitshinweise TM 031 und corPatch-easy-FSN abfragen (Status, betroffene Geräte)

## 10. Offene Punkte (beim BRK erfragen)

1. **Welcher SW-Stand** läuft auf den corpuls1-Geräten (2.1.x oder 2.2.x)? Liegt die deutsche GA 2.2.x vor?
2. **TM 031:** Sind Geräte mit Seriennummern aus Anhang B (25300920–25301040) im Bestand, ist die
   Feldmaßnahme abgeschlossen und dokumentiert?
3. **Oximetrie-Ausbau:** Welches Board, welche Lizenzen, welche Sensoren/Zwischenkabel sind im Bestand?
4. **Restbestände corPatch easy** mit Verfall ≤ 2025-10-13 (FSN 2024) vorhanden?
5. **STK-Termin, Wartungstermin, Akkuwechsel** (Gerät zeigt Service-Ereignisse, Kap. 15, S. 172;
   Betreiber pflegt Termine unter `System ► Service`, S. 155–156).
6. **Zugangscode MAN. DEFI.** und **BETREIBER**-Code für die Schulung, sowie aktueller Startmodus.

## Quellen

- GA corpuls1 DE V2.1.3 (05130.01), SW 2.1.0, 2022-12-06 — `.hermes/attachments/20221206_GAN_corpuls1_v2.1.3_GER_N_Druck.pdf`
- Masimo-Whitepaper „Masimo®-Technologien in corpuls-Geräten“ v1.0, 2022-07-12 — `.hermes/attachments/Masimo_Whitepaper_v1_0_20220712_DE.pdf`
- corpuls1 Zubehör und Verbrauchsmaterial, LOAA Version 008 (Doku-Historie 2026-07-29) — corpuls.world
- GA corpuls1 EN V2.2.1 (05130.02), SW 2.2.0, 2024-02-20 — knowledge.theortusgroup.com
- Technisches Bulletin Nr. 031 (11.02.2026), BfArM-Kundeninfo 06814/26 — bfarm.de
- Feld-Sicherheitshinweis corPatch easy (08.07.2024), BfArM-Kundeninfo 21724/24 — bfarm.de

## Log

- 2026-12-25 — Fortbildung erledigt (Angabe Stefan); Notiz auf `erledigt` gesetzt.

## Verwandt

- [[BRK Rettungsdienst]] · [[MPG-Einweisungen]] · [[Fortbildungsnachweise]]
- [[corpuls3 Delta-Einweisung 4.0]] — corpuls3-Software 4.0, corpuls cpr, TM 023