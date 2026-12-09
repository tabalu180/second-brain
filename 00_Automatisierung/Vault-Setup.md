---
type: note
created: 2026-12-09
tags: [second-brain, infrastruktur, hermes]
status: aktiv
---
# Vault-Setup

Wie dieses zweite Gehirn technisch läuft. Bei Problemen zuerst hier nachsehen.

## Aufbau

- **Ort:** `/home/hermes/vault` auf dem Contabo-Server. Reines Markdown, ein Ordner pro
  Lebensbereich (00–10), Hub-Notiz je Ordner.
- **Arbeitsweise:** ausschließlich über Hermes im Profil `default`. Kein PC-Klon, kein Obsidian
  auf dem Client — eine Arbeitskopie, ein Wahrheitsstand.
- **Sicherung:** Git-Repository, Branch `main`, Remote `git@github.com:tabalu180/second-brain.git`
  (privat). Das Remote ist Versionierung und Offsite-Kopie, nicht der Arbeitsweg.
- **Auto-Commit:** `~/bin/vault-autocommit.sh`, User-Crontab alle 30 Minuten. Committet nur bei
  Änderung, pusht nur wenn `origin` existiert, rebased bei Divergenz mit `--autostash` und bricht
  bei echtem Konflikt ab, statt den Vault halbfertig zu hinterlassen.
- **Log:** `~/.hermes/logs/vault-autocommit.log` — eine Zeile pro Commit/Push, Warnungen bei Konflikt.

## Zugang zum Remote

Eigener Deploy-Key `/home/hermes/.ssh/vault_write`, im Repo per `core.sshCommand` verdrahtet.
Ein Deploy-Key lässt sich bei GitHub **nur an ein einziges Repo** hängen — deshalb kein
Wiederverwenden des Profil-Backup-Keys (der ist mit `hermes_backup_priv` belegt).
Rechte: *Allow write access* muss im Repo gesetzt sein, sonst scheitert der Push mit
„denied to deploy key".

## Hermes

`OBSIDIAN_VAULT_PATH=/home/hermes/vault` steht in `~/.hermes/.env`; die Skill `obsidian`
kennt Pfad und Konventionen, Hermes kann also ohne Rückfrage lesen und schreiben.

## Regeln

- Änderungen laufen über den Chat und werden vom Auto-Commit gesichert; am Remote wird nicht
  parallel gearbeitet, damit keine Konflikte entstehen.
- Nie Secrets, Keys oder Klarnamen-Daten Dritter in den Vault.
- Originale von Verträgen bleiben physisch, hier steht nur der Fundort.

## Verwandt

- [[00_Automatisierung]]
- [[09_Dokumente]]
