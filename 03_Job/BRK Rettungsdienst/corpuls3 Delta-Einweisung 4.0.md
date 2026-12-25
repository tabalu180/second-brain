---
type: briefing
created: 2026-12-14
tags: [job, rettungsdienst, brk, corpuls, einweisung, delta, medizinprodukt]
status: erledigt
bereich: 03_Job
faellig:
---

# corpuls³ — Delta-Einweisung Software 4.0

Grundlage: **deutsche Originaldokumente**. Delta **GA 3.2 (SW 3.2.0, 21.02.2020) → GA 4.0 (SW 4.0.0,
07.07.2020)**; dazu die corpuls cpr-GA 1.2 A als zweites Gerät derselben Therapie-Kette.

## Dokumentlage

| Dokument | Umfang / Stand | Ablage |
|---|---|---|
| Gebrauchsanweisung corpuls3 **GER V4.0**, Art.-Nr. 04130.1 | 372 Druckseiten, SW 4.0.0, Ausgabe 2020-07-07 (Tabelle 1-1, S. iv) | `.hermes/attachments/20200722_GAN_c3_v4.0_GER_X.pdf` |
| Gebrauchsanweisung corpuls3 **GER V3.2**, Art.-Nr. 04130.1 | SW 3.2.0, Ausgabe 2020-02-21 | `.hermes/attachments/200224_GAN_c3_v3.2_GER_W.pdf` |
| Gebrauchsanweisung corpuls3 GER V3.1 (02/2019) + Beiblätter 03/2019 | Vergleichsbasis für 3.1 | `.hermes/attachments/190218…`, `190322_Beiblätter…` |
| Gebrauchsanweisung **corpuls cpr GER V1.2 A**, Art.-Nr. 09130.01 | 150 Druckseiten, SW cCPR_1.2.x, 07/2020 | `.hermes/attachments/200828_GAN_cpr_v1.2A_DEU_A_print-2.pdf` |
| Sicherheitshinweis **Technisches Bulletin Nr. 023** | 20.02.2023, betrifft 3.2.x und 4.0.x | `corpuls/TM023.pdf` |
| SYNCHRONISATION-Broschüre DE | 22.07.2022, Aussage zur Schulungspflicht | `corpuls/sync_de.pdf` |

**Seitenzählung:** PDF-Seite = Druckseite + 12 (GA 3.2) bzw. + 14 (GA 4.0 und corpuls cpr GA).
Alle Seitenangaben unten sind **Druckseiten der jeweiligen deutschen GA**. Volltexte liegen als JSON im
Scratch-Verzeichnis und werden per Volltextsuche ausgewertet — keine Antwort aus dem Gedächtnis.

## 1. Delta 3.2 → 4.0 (einweisungsrelevante Punkte)

| # | Thema | GA 3.2 | GA 4.0 | Was sich ändert |
|---|---|---|---|---|
| 1 | **Kompressionssynchronisierte Therapie (Kernstück)** | — | **Kap. 5.9–5.9.4, S. 103–106** | Neu: Steuerung des corpuls cpr über den corpuls3. Softkeys `[Start mCPR]` / `[Stop mCPR]`; `[Konf. mCPR]` ► `[Tiefe]` / `[Freq.]` / `[Modus]` mit `[+]`/`[−]`; **Dreh-/Drückrad ist hierfür nicht verwendbar**; `[Abbr.]` schließt ohne Übernahme |
| 2 | **corpuls-cpr-Parameter im Display** | — | **Kap. 5.8, S. 103** (Bild 5-22) | Neu: mCPR-Modus, mCPR-Drucktiefe, mCPR-Frequenz, Akkuladestand des cpr als Parameterfelder + Symbol „verbundener corpuls cpr" |
| 3 | **preShock-CPR-Dauer** | — | **S. 102 und S. 105** | Bei bestehender Verbindung dauert die preShock-CPR-Phase **immer 8 s**, unabhängig von der Betreiber-Konfiguration |
| 4 | **AED-Ablauf mit cpr** | — | **S. 105** | `Analyse` pausiert laufende Kompressionen; bei schockbarem Rhythmus 8 s preShock, Pause beim Gedrückthalten der Taste Schock; nach Schock automatischer Wiederbeginn. Zu kurzer Tastendruck → cpr stoppt nur kurz |
| 5 | **Manueller Ablauf mit cpr** | — | **S. 106** | `[Stop mCPR]` → Rhythmuskontrolle → `[Start mCPR]` → `[CPR fort.]` → `Laden` → Schock; cpr wartet in **neutraler Position** bis zur Schockabgabe |
| 6 | **Neue Warnhinweise zur cpr-Kopplung** | — | **S. 103–104** | Verzögerte Therapie bei Inkompatibilität (nur corpuls cpr, keine anderen Thoraxkompressionsgeräte); Fehlkommunikation → Alarm „corpuls cpr prüfen"; Patient kann durch Schock verrutschen → Druckpunkt korrigieren; **Quetschgefahr** durch preShock-Kompressionen am Stempel |
| 7 | **Neuer Alarm „corpuls cpr prüfen"** | — | **S. 255**, Verweis S. 104 | Systemalarm mittlere Priorität: Befehl gesendet, nach **3 s** keine Bluetooth-Antwort. Wird auch ausgelöst, wenn der Feststellhebel am cpr noch offen ist |
| 8 | **Kardioversion: Schockauslösung** | S. 24, 80: „Synchronisationsstatus muss im Auto Sync Modus konstant auf SYNC stehen bleiben"; „Erfolgt die Schockabgabe nicht innerhalb einer Sekunde … wird der Schock unabhängig vom Synchronisationsstatus abgegeben" | **S. 24, S. 82** (Warnhinweis wiederholt im Anhang **S. 334**) | Neu gefasst: „Der Synchronisationsmodus muss auf SYNC eingestellt sein"; „**Taste Schock am Monitor bzw. die Tasten an den Schockpaddles gedrückt halten, bis ein Schock abgegeben wird**". Der 1-Sekunden-Passus ist entfallen — das Verhalten am Gerät hat sich geändert |
| 9 | **Biphasischer Impuls 6/4 vs. 4/3** | nur 6/4 | **S. 23** (Bild 3-14/3-15), **S. 73, 80**, Anhang **S. 332, 335–337**, Technische Daten **S. 322** | Neu: Standard ist **6/4**; **4/3** kann „auf Anfrage durch einen Servicetechniker" eingestellt werden. Dazu neue Energietabellen (Genauigkeit über Impedanz) für 6/4, 4/3 und Schocklöffel |
| 10 | **Auto-Analyse-Symbol** | — | **S. 75** (Bild 5-5) | Neu: Symbol „Auto Analyse" neben dem Defibrillationsmodus zeigt, dass die Option aktiv ist (genau diese Einstellung prüft TM 023) |
| 11 | **Energiewahl im manuellen Modus** | S. 75/76/82: „… mit dem Dreh-/Drückrad oder über die Softkeys die Energie wählen." | **S. 77, 78, 84** | Ergänzt: „… und durch **Drücken des Dreh-/Drückrades bestätigen**" |
| 12 | **30-s-Schockbereitschaft** | ohne Klammerzusatz | **S. 75, 82** | Meldung/Protokolleintrag ergänzt um „(Ablauf der 30 s Schockbereitschaft, durch Anwender oder aufgrund von technischen Problemen)" |
| 13 | **Tastensperre → Sperre von Tastatur und Touchscreen** | Kap. „Tastatursperre", S. 36 | **S. 37** | Neue Softkeys: `[Touch]` sperrt nur den Touchscreen, `[Tastatur]` alle Tasten und Softkeys, `[Alles]` beides; Entsperren über `[Entsperren]` |
| 14 | **Produktvariante corpuls3T / Touchscreen** | — | **S. 35, 43 (Kap. 4.1.3)**, Technische Daten **S. 317** | Ab 4.0 gibt es den corpuls3T mit kapazitivem Touchscreen; aktive Bereiche (Alarmhistorie gelb, Parameter blau, Kurven grün, Softkey pink, Hauptmenü rot); **Hauptmenü nur per Dreh-/Drückrad**; Alarme nur per Drehrad oder Taste Alarm bestätigbar |
| 15 | **Module corpuls3 ↔ corpuls3T nicht austauschbar** | — | **S. 6/7 und S. 11** | Neuer Hinweis mit Artikelnummern: Monitoreinheit 04100 nur mit Patientenbox 04200/04300/04301; Module des corpuls3T (04101, 04201, 04302) nicht mit corpuls3-Modulen mischen |
| 16 | **Neue Symbole (Kap. 1.4)** | — | **S. 3** | Symbol „Medizinprodukt" und Symbol „Neuverpackung" ergänzt |
| 17 | **Bluetooth-Verbindung aus dem Defi-Modus** | — | **S. 227, 230**; Anhang D **S. 308** | Neuer Softkey `[Verbinden]`; Betreiber-Option „Schnellwahl AED / Man. Defi." steuert, ob der Softkey im AED- bzw. manuellen Modus verfügbar ist (Werkseinstellung: aktiviert) |
| 18 | **Desinfektionsmittel-Liste** | tabellarisch, ohne Wirkstoffangaben | **S. 247** | Neue Tabelle mit Wirkstoffgruppen, CAS-Nummern und **maximaler Anwendungskonzentration**; nur vom Hersteller auf Wirksamkeit und Materialverträglichkeit geprüfte Mittel |
| 19 | **Aufbereitung Baby-Elektrodenaufsätze** | — | **S. 250** (neu als eigener Punkt) | Eigene Reinigungsanleitung; Nummerierung 10.7.x verschiebt sich entsprechend |
| 20 | **Montage Baby-Schockelektroden** | S. 85 | **S. 87** | Handlungsanweisung umformuliert (Elektroden auf die Paddles drücken, bis der gewölbte Rand einrastet) |
| 21 | **corpuls simulator** | — | **S. 88** | Neuer Hinweis: zeigt im Schrittmacher-Modus sicherheitsbedingt die **Ableitung DE** und ist zur Simulation der Schrittmachertherapie nur eingeschränkt geeignet |
| 22 | **Neue Hinweistexte / Meldungen (Kap. 11.3)** | — | **S. 282–294** | u. a. „Alles entsperrt/gesperrt", „Eingabegerät entsperren?", „Touchscreen entsperrt/gesperrt", „**Gerät führt preShock CPR aus**", „**Mit corpuls cpr verbunden**", „GSM-Link erkannt", „Einsätze hochladen?", „NIBD R-wave-Gating ausgeschaltet" |
| 23 | **Technische Daten** | — | **S. 317, 322, 330** | Touchscreen-Daten; Defibrillationsimpuls 6/4 (4/3 „auch von Servicetechniker einstellbar"); Herzfrequenz Untergrenze **3 1/min**, Obergrenze 150 1/min |

## 2. Was **kein** 3.2→4.0-Delta ist (häufige Fehlannahme)

- **DE-Ableitung wird bevorzugt** — steht **schon in 3.2** (S. 72, 79, 123), einschließlich des Satzes,
  dass IIauto ↔ DEauto erst bei validem EKG-Signal umschaltet. Das war ein Delta **3.1 → 3.2**
  (Beiblatt 2019-11-15).
- **Druckerintensität 0–20, Standard 10** — ebenfalls schon in 3.2 (S. 161, Tabelle 7-21 auf S. 194).
  Beiblatt 2019-05-08, ebenfalls 3.1 → 3.2.
- Beide Beiblätter sind in 3.2 **und** 4.0 in Tabelle 1-2 (S. iv) gelistet. Wer von 3.1 kommt, braucht sie;
  wer von 3.2 kommt, nicht.

## 3. Struktur und Umfang (belegt, nicht geschätzt)

- Abschnittsnummern 1–11 + Anhänge sind zwischen 3.2 und 4.0 **deckungsgleich**; neu sind genau
  5.8, 5.9–5.9.4, 4.1.3 (Touchscreen) und 4.1.7 (SLIM) — die folgenden Nummern verschieben sich um eins.
- GA 4.0 hat 372 Druckseiten gegenüber 363 in 3.2 (Zuwachs +9 Seiten, überwiegend Kap. 4/5 und Anhang A).
- Verglichen wurde per Wort-Diff über die Volltexte beider **deutschen** GAs; nur ersetzte/eingefügte
  Passagen mit inhaltlichem Gewicht sind oben gelistet. Reine Seiten-/Satzumbrüche, Kopfzeilen und
  Querverweisnummern sind herausgefiltert.

## 4. Sicherheitshinweis TM 023 — gilt ausdrücklich auch für 4.0.x

| Punkt | Inhalt (Bulletin Nr. 023, 20.02.2023) |
|---|---|
| Betroffen | SW **3.2.x, 4.0.x, 4.1.x, 4.2.x, 4.3.0** (keine Seriennummernabhängigkeit) |
| Fehler | AED-Modus + **„Auto Analyse" aktiv** + **Metronom** mit bestimmten Einstellungen → in sehr seltenen Fällen **Ausfall der Defibrillatorbedienung** |
| Fehlerbild | Bildschirm zeigt **0 Joule**, Zeit seit letztem Schock und Tortendiagramm **1:54**; EKG/Parameter laufen normal weiter |
| Behebung | **Neustart des Geräts**; Schock erst danach wieder möglich; Monitoring und manuelle Analyse bleiben möglich |
| Verbotene Kombination | 30:2 mit **110/min + 3 s** Beatmungsphase **oder** **100/min + 6 s** Beatmungsphase — jeweils zusammen mit „Auto Analyse" und Metronom |
| Werkseinstellung (empfohlen) | Erwachsen: 100/min, 30:2, **4 s**; Kind: 100/min, 15:2 bzw. 30:2, 4 s |
| Prüfweg am Gerät | System ► Info (SW-Stand); Defi ► Einstellungen (Analyse AED); Defi ► CPR (CPR-Einstellungen) |
| Frist Hersteller | Antwortformular bis 30.04.2023 an corpuls (md-vigilance@corpuls.com) |

Das gehört in die Delta-Einweisung, weil die Teilnehmer Geräte mit 4.0.x bedienen: **Fehlerbild kennen,
Neustart können, Einstellungen prüfen**. Ob der Sicherheitshinweis beim BRK dokumentiert abgearbeitet
ist, im Einweisungsordner prüfen.

## 5. corpuls cpr — GA 1.2 A (07/2020), SW cCPR_1.2.x

Passt exakt zur Kompatibilitätstabelle der GA 4.0 (corpuls3 4.0.0 ↔ corpuls cpr 1.2.0).
Aufbau: Kap. 2 Leistungsbeschreibung (Zweckbestimmung, bestimmungsgemäße/nicht bestimmungsgemäße
Verwendung, Indikation, Kontraindikation), Kap. 3 Sicherheit, Kap. 5 Komponenten (Scoopboard,
Stempelverlängerung, Quadboard, externes Akkuladegerät), Kap. 6 Inbetriebnahme (Akku, **Pairing
Bluetooth**), Kap. 8 Alarme, **Kap. 9 Therapie (S. 60 ff.)**, Kap. 11/12 Benutzerebenen ANWENDER und
BETREIBER, Kap. 16 Funktionstest und Wartung (inkl. Reinigung/Desinfektion).

Einweisungspflicht (Hersteller, SYNCHRONISATION-Broschüre DE, FAQ S. 6):
> „Die Bedienung ist wie immer sehr intuitiv, **eine Schulung ist aber Pflicht. Ohne Einweisung durch
> Anwendungsspezialisten oder Partner darf die synchronisierte Therapie nicht verwendet werden.**"

Dieselbe Broschüre nennt die Entlastung der Hands-off-Zeit mit **16,08 %** bei synchronisierter
Gerätebedienung (hausinterne Studie, REVIEW-Auswertung) — als Einordnung, nicht als GA-Aussage zitieren.

## 6. Prüf-Checkliste am Gerät

- [ ] System ► Info: SW-Stand corpuls3 (4.0.x) und cpr (1.2.x) protokollieren
- [ ] Defi ► Einstellungen: „Auto Analyse"; Defi ► CPR: Metronom gegen TM-023-Kombination prüfen
- [ ] cpr per Bluetooth koppeln → Symbol + Parameterfelder mCPR (Modus, Tiefe, Frequenz, cpr-Akku)
- [ ] AED: Analyse pausiert cpr → 8 s preShock → Schock gedrückt halten → CPR läuft weiter
- [ ] Manuell: `[Stop mCPR]` → Rhythmus → `[Start mCPR]` → `[CPR fort.]` → `Laden` → Schock
- [ ] `[Konf. mCPR]`: Tiefe/Freq./Modus in Einzelschritten, Drehrad geht nicht
- [ ] cpr im Betrieb aus → „corpuls cpr prüfen" zeigen, manuellen Weiterbetrieb erklären
- [ ] Kardioversion: Schock-Taste **gedrückt halten** bis Schock (neue Formulierung, S. 82)
- [ ] Tastensperre: `[Touch]` / `[Tastatur]` / `[Alles]` (Touchscreen nur am corpuls3T)
- [ ] Druckbild/Druckerintensität prüfen (0–20, Standard 10)
- [ ] Fehlerbild TM 023 (0 J, Tortendiagramm 1:54) zeigen, Neustart üben

## 7. Befunde / offene Punkte

1. **Dokumentfehler in der GA 4.0 selbst:** im Tabellenverzeichnis (S. 362) steht zu „Tabelle 10-5
   Desinfektionsmittel, Wirkstoffe mit Konzentration" der Platzhalter „**Fehler! Textmarke nicht
   definiert.**" — bei Zitaten auf die Seite 247 verweisen, nicht auf das Tabellenverzeichnis.
2. **Redaktioneller Versatz:** das Inhaltsverzeichnis der GA 4.0 listet Tabelle 1-2 mit abweichendem
   Leerzeichen („…i v"); rein kosmetisch.
3. **Zubehörliste** (10.8) verweist auch in 4.0 nur auf die Herstellerwebsite; lokal liegt nur
   `corpuls/corpuls_cpr_zugelassenes_zubehoer_Rev004.pdf` — corpuls3-Zubehörliste für 4.0 noch beschaffen.
4. **TM 023** ist im Ordner nicht als abgearbeitet dokumentiert (Frist 30.04.2023) → beim BRK erfragen.

## Quellen

- GA corpuls3 GER V4.0 (04130.1), 2020-07-07 — `.hermes/attachments/20200722_GAN_c3_v4.0_GER_X.pdf`
- GA corpuls3 GER V3.2 (04130.1), 2020-02-21 — `.hermes/attachments/200224_GAN_c3_v3.2_GER_W.pdf`
- GA corpuls cpr GER V1.2 A (09130.01), 07/2020 — `.hermes/attachments/200828_GAN_cpr_v1.2A_DEU_A_print-2.pdf`
- Sicherheitshinweis Technisches Bulletin Nr. 023, 20.02.2023 — `corpuls/TM023.pdf`
- SYNCHRONISATION von corpuls3 und corpuls cpr, DE, 22.07.2022 — `corpuls/sync_de.pdf`

## Log

- 2026-12-25 — Delta-Einweisung 4.0 erledigt (Angabe Stefan); Notiz auf `erledigt` gesetzt.

## Verwandt

- [[MPG-Einweisungen]] — Anmeldung, Onlineschulung bis SW 4.3, Paketwiderspruch
- [[BRK Rettungsdienst]] · [[Telenotarzt]] — corpuls C3/C3T im RTW, Telemetrie
