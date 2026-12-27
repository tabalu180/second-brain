# BRK Rettungsdienst

**Zweck:** MPG-Einweisungen, Geräte- und Fahrzeugunterweisungen beim BRK Rettungsdienst
(Regensburg) — was ich bedienen darf, wann es abläuft, welche Schulung dafür Voraussetzung ist.
Dazu einsatzpraktische Nachschlage-Notizen (Direktnummern, Anmeldewege), die im Einsatz gebraucht
werden.

## Gehört hierher

- MPG-/Betreibereinweisungen (Anmeldung, Termin, Zertifikat, Gültigkeit)
- Gerätepakete und deren Inhalt (Perfusor, corpuls, Lifepak, Lucas, Medumat …)
- Pflicht-Onlineschulungen der Hersteller (z. B. corpuls elearning) samt Zugangshürde
- Wartelisten- und Nachweisstand: welche Einweisung liegt vor, welche fehlt

## Gehört nicht hierher

- Einsatzdokumentation und Patientendaten (nur Fundstelle nennen)
- Personalangelegenheiten und Klarnamen Dritter
- Klinikinterne Abläufe (gehören zu [[Telenotarzt]], wenn sie die Telemedizin betreffen)

## Leitfragen

- Welche Geräte darf ich auf NEF/VEF aktuell bedienen — und bis wann gilt die Einweisung?
- Welche Onlineschulung ist Voraussetzung, bevor die Präsenzschulung überhaupt zählt?

## Notizen

```dataview
TABLE created AS Angelegt, status AS Stand, faellig AS Fällig
FROM "03_Job/BRK Rettungsdienst"
WHERE type != "hub" AND file.path != this.file.path
SORT created DESC
```

- [[MPG-Einweisungen]] — Anmeldungen MPG Einweisung Notarztdienst (NEF/VEF) und Notfallrettung, Stand 2026-12
- [[Fortbildungsnachweise]] — IMS-Formular des BRK zum Dokumentieren von Fortbildungsstunden (Link)
- [[corpuls3 Delta-Einweisung 4.0]] — was Software 4.0 gegenüber 3.2 ändert, inkl. corpuls cpr und TM 023
- [[corpuls1 Fortbildung]] — corpuls1 GA 2.1.3 mit Masimo-Oximetrie: Kernwerte, AED/manuell/Schrittmacher, Funktionstest, TM 031 und corPatch-FSN (2026-12)

### Weiterbildung § 2a NotSanG

- [[Weiterbildung 2a NotSanG]] — Kurshub: Rechtsgrundlage, Prüfungsstrategie, Dokumentlage, Lernpunkte (2026-12)
- [[Fallquiz 2a NotSanG]] — vier Fallbeispiele des Online-Kurses mit allen Fragen und Lösungen
- [[Medikamente nach 2a NotSanG - Fassungen]] — ÄLRD-Liste 1.0 → 1.4 im Vergleich, Dosen zum Auswendiglernen
- [[DBRD Musteralgorithmen 2024]] — Aufbau, Seiten, Medikamentenindex und Abgrenzung zur Bayern-Liste

## Verwandt

- [[03_Job]]
- [[Telenotarzt]]
- [[Telenotarzt-Merkkarte]]
