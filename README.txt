FAHRERKALENDER · KV-FAHRDIENST
Offline-Prototyp 1.0

DATEIEN
- index.html: vollständige App (HTML, CSS und JavaScript in einer Datei)
- manifest.webmanifest und sw.js: optionale PWA-Dateien für Installation/Offline-Cache über eine HTTPS-Adresse

DATENSCHUTZ
Die App verwendet ausschließlich den lokalen Browser-Speicher (localStorage). Es gibt keine Anmeldung, keine Cloud-Synchronisierung, keine Datenbank auf einem Server und keine Netzwerkaufrufe zum Übertragen von Dienstdaten.

FUNKTIONEN
- Wochen- und Monatsansicht
- Persönliche Dienste mit Beginn und Ende
- Mehrere Einsatzblöcke pro Dienst
- Arzt, Adresse/Standort und Fahrzeug pro Einsatzblock
- Kennzeichen und Ärztenamen können gespeichert oder direkt eingetragen werden
- KM Anfang/Ende, automatische Differenzberechnung
- Fahrtenzähler und Tages-/Wochenübersicht
- JSON-Backup importieren/exportieren
- CSV-Export für Excel

WICHTIG ZUR IPHONE-INSTALLATION
Die index.html ist die eigenständige App-Datei und kann zum Testen in einem Browser geöffnet werden. Für eine zuverlässige Installation als Symbol auf dem iPhone-Home-Bildschirm und den Offline-Cache benötigt iOS eine HTTPS-Adresse. Dabei werden nur die statischen App-Dateien ausgeliefert; die persönlichen App-Daten bleiben im lokalen Safari-Speicher auf dem iPhone und werden nicht hochgeladen. Die App sollte regelmäßig über "Backup exportieren" gesichert werden.

HINWEIS
Dies ist ein erster Prototyp. Vor einem produktiven Einsatz bitte gründlich testen. Browserdaten löschen, privates Surfen oder ein Gerätewechsel können lokale Daten entfernen. Bei Import wird der aktuelle Datenbestand ersetzt.
