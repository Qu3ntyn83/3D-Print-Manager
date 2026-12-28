# Änderungen

Das Projekt hat keine festen Versionsnummern, maßgeblich ist der Stand von `main` bzw. das Image `latest`.

## 29.12.2026

- Flask 3.1.3 und jsPDF 4.2.1, schließt bekannte Sicherheitslücken
- `scripts/move-storage-to-smb.sh`: Das NAS muss jetzt angegeben werden (`NAS=…`), eine Vorgabe gibt es nicht mehr

## November 2026

- Umbenennung von 3D Manager in 3D Print Manager, neues Design, neues App-Icon
- Kalkulation und Angebote: 3MF-Import mit allen Druckplatten, optionaler Slicer-Dienst
- Wartung der Drucker: Aufgaben nach Zeit, Filament und Druckstunden
- Menü mit fünf Bereichen und Unterseiten
- RFID-Tag direkt bei der Farbe und je Box zuordnen, Spule und Refill als Schalter
- Unterstützung für Home-Assistant-Ingress
- Pillow 13.0.0

## Oktober 2026

- Erste Veröffentlichung am 12.10.
- Android-App mit NFC-Leser für Bambu-RFID-Tags
- Bibliothek für Druckdateien mit Tags, Sammlungen und MakerWorld-Sync
- Statistik, Massenbearbeitung für Filament, Backups, Etiketten
- Bibliothek und Backups auf eine SMB-Freigabe umziehen
