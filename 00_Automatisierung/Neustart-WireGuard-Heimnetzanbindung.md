---
type: project
created: 2026-12-26
tags: [automatisierung, wireguard, netzwerk, hermes, server, fritzbox]
status: offen
---
# Neustart – WireGuard-Anbindung Server an das Heimnetz

Wiedereinstieg für den Arbeitsstrang „Linux-Server bekommt eine Adresse aus dem Heimnetz“.
Stand: **26.12.2026**. Kanban-Karte: `t_06e399d9` auf `hermes-priv`, Projekt Zählererfassung.

## Ziel

Der Contabo-Server (77.216.154.169) soll über WireGuard und die **FRITZ!Box 7490** eine
Adresse aus dem Heimnetz (`192.168.178.x`) erhalten. Damit:

- Hermes greift auf **RaspberryMatic (CCU3)** und die **SMA-Geräte** im Heimnetz zu.
- Der **EDGAR-Screener** (heute nur `127.0.0.1:8765`) ist über seine Heimnetz-Adresse erreichbar.

## Was geprüft ist (am 26.12.2026 gelesen, nicht geraten)

| Punkt | Beleg |
| --- | --- |
| 7490 kann WireGuard | AVM: WireGuard ab FRITZ!OS 7.56, aktuelle Version 7.63 (info_de.txt der 7490) |
| Heimnetz-Adresse für den Client | Modus „Einzelnes Gerät oder Nutzer“ erzeugt die `.conf` mit `Address = 192.168.178.xxx/24`, `DNS = 192.168.178.1`, `Endpoint = <zufall>.myfritz.net:51820`, `AllowedIPs = 0.0.0.0/0, ::/0` |
| Server-Basis | Ubuntu 24.04.5, Kernel 6.8.0-155, `wireguard.ko` vorhanden, `wg`/`wg-quick` **fehlen** |
| Server-Netz | öffentliche IPv4 77.216.154.169 und IPv6 `2a02:c207:3021:4583::1`, nftables leer, UDP 51820 frei |
| Rechte | `hermes` hat kein sudo; Root nur über die stefa-admin-Bridge (Allowlist: status/netfix/purge-kernels/reboot → kein apt) |
| Screener-Bindung | `screener/server.py` Zeile 518: Nicht-Loopback ohne `--auth-file` wird abgelehnt; `edgar-screener.service` läuft als `--host 127.0.0.1 --port 8765` im Profil `dv` |

## Architektur-Entscheidung

Die 7490 ist der **WireGuard-Endpunkt**, der Server ist der **Client** (Modus „Einzelnes Gerät“).
Nur so bekommt der Server eine Adresse aus dem Heimnetz; die LAN-LAN-Kopplung (Server als
Gegenstelle, 7490 importiert eine Server-`.conf`) gäbe dem Server nur eine Tunnel-Adresse
(10.x) und wäre ein zweiter Bauweg.

## Schritte

- **A1** (Mensch) Fritzbox: *Internet → Freigaben → VPN (WireGuard) → Verbindung hinzufügen →
  Einzelnes Gerät oder Nutzer*, Name `hermes-server`, `.conf` herunterladen.
- **A2** (Mensch) Fritzbox: *Heimnetz → Netzwerk* → Gerät `hermes-server` öffnen und
  **IP-Adresse dauerhaft zuweisen** — sonst kann die Box dieselbe `.203` später an ein anderes
  Gerät vergeben und der Tunnel bricht.
- **A3** (Mensch) `.conf` auf den Server legen (z. B. `scp` nach `/home/hermes/wg-fritzbox.conf`).
- **B1** (Hermes) conf anpassen: `AllowedIPs` auf `192.168.178.0/24` kürzen (kein Full-Tunnel,
  sonst läuft der ganze Server-Internetverkehr über das Heimnetz), `DNS`-Zeilen entfernen.
- **B2** (Hermes) Installationsskript für `stefa-admin`: `apt install wireguard-tools`,
  `/etc/wireguard/wg0.conf` (0600), `systemctl enable --now wg-quick@wg0`, Gegenprobe
  `wg show` + Ping auf die CCU. Pflicht: `--dry-run`, `--rollback`, Testausgabe.
- **B3** (Hermes) EDGAR-Screener (Profil `dv`, nur weil ausdrücklich gewünscht): `--host` auf die
  WG-Adresse (nicht `0.0.0.0`), `--auth-file` mit generiertem Passwort, Unit anpassen, Neustart.
- **B4** (Hermes) Verifikation: Ping/Porttest CCU3 und SMA vom Server, Screener-Aufruf mit
  Heimnetz-IP, Firewall des Servers auf SSH begrenzen.

## Offene Punkte

- [ ] FRITZ!OS-Version der 7490 prüfen (Tab *VPN (WireGuard)* muss unter *Internet → Freigaben* da sein; sonst Update auf ≥ 7.56)
- [ ] MyFRITZ!-Konto aktiv? (AVM verlangt es für WireGuard; Endpoint ist ein `*.myfritz.net`-Name — bei DS-Lite läuft der Tunnel über IPv6, der Server hat IPv6)
- [ ] Heimnetz-Subnetz bestätigen (Standard `192.168.178.0/24`) und IPs von CCU3 und SMA notieren
- [ ] Entscheiden: ganzes `/24` erlauben oder nur einzelne Geräte (7490 kann nicht auf Geräte begrenzen; Begrenzung nur serverseitig über `AllowedIPs = …/32` + `Table=off` + Einzelrouten)
- [ ] Benutzername für den Screener-Login (Passwort wird generiert)
- [ ] Nach dem Umbau: Server-Firewall (nftables ist derzeit leer) auf SSH begrenzen

## Log

- **2026-12-26** — Beratung im Chat, Stand auf dem Server geprüft, Architektur festgelegt,
  Kanban-Karte `t_06e399d9` angelegt, diese Notiz erstellt. Nichts installiert, keine Schlüssel
  erzeugt — die `.conf` fehlt noch.

## Verwandt

- [[00_Automatisierung]]
- [[Zaehlererfassung-und-Verbrauchsauswertung]]
