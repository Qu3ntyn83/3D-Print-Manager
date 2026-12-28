# Sicherheit

## Schwachstelle melden

Bitte kein öffentliches Issue mit Einzelheiten. Gibt es im Repository unter **Security** den Knopf **Report a vulnerability**,
nutze ihn. Sonst reicht ein Issue ohne Details mit der Bitte um Kontakt.

Unterstützt wird der aktuelle Stand von `main`.

## Betrieb


- Es gibt **keine Anmeldung**. Nur im internen Netz betreiben oder hinter einen Reverse Proxy mit Anmeldung und HTTPS stellen.
- Bambu-Token und LAN-Zugangscodes liegen im Klartext in `data/inventar.db`. Das Verzeichnis `data` und die Backups schützen.
- `scripts/move-storage-to-smb.sh` legt die Zugangsdaten der Freigabe unter `/root` ab, nur für root lesbar.
