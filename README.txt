FAHRERKALENDER · KV-FAHRDIENST
Version 6 · Update-Paket

DATEIEN IM HAUPTVERZEICHNIS
- index.html: vollständige App (HTML, CSS und JavaScript)
- manifest.webmanifest: PWA-Manifest
- sw.js: Offline-Cache und Aktualisierung

ENTHALTENE FUNKTIONEN
- Kilometerstand einmal pro Dienst (Anfang und Ende), nicht je Einsatzblock.
- Mehrere Einsatzblöcke je Dienst mit Arzt, Adresse, Fahrzeug und Fahrtenzähler.
- Arztliste speichert Name und Adresse. Die Adresse kann im Tab „Ärzte“ jederzeit geändert werden.
- Bei Auswahl eines Arztes wird dessen aktuell gespeicherte Adresse automatisch in den Einsatzblock übernommen.
- Bereits gespeicherte ältere Protokolle bleiben bei späteren Adressänderungen unverändert.
- Speichern & minimieren mit Statusanzeige: grün = fertig, orange = in Bearbeitung, rot = nicht begonnen.
- Standby (nicht abgerufen) ohne Dienstzeiten und ohne Kilometerfelder. Speichern minimiert den Eintrag.
- Frei und Urlaub als eigene Tageseinträge.
- Schichtvorschläge abhängig vom Wochentag; Uhrzeiten können manuell geändert werden.
- JSON-Backup/Import und CSV-Export.
- Lokale Speicherung auf dem Gerät. Keine Anmeldung und keine Cloud-Synchronisierung.

UPDATE AUF GITHUB PAGES
1. Vor dem Update in der bisherigen App ein JSON-Backup exportieren.
2. ZIP-Datei entpacken.
3. Die drei Dateien index.html, manifest.webmanifest und sw.js aus diesem Ordner in das Hauptverzeichnis des GitHub-Repositories hochladen und die vorhandenen Dateien ersetzen.
4. Auf GitHub „Commit changes“ ausführen.
5. Unter „Actions“ warten, bis „pages build and deployment“ erfolgreich abgeschlossen ist.
6. Die App auf dem iPhone vollständig schließen und danach erneut öffnen. Wenn noch die alte Ansicht erscheint, in Safari die Website neu laden und die Home-Bildschirm-App danach erneut starten.

WICHTIG
Die ZIP-Datei selbst nicht als ZIP-Datei ins Repository legen. Die drei enthaltenen Dateien müssen entpackt im Hauptverzeichnis liegen.
Das Repository enthält den Programmcode. Persönliche Dienst- und Fahrerdaten werden von dieser App lokal im Browser-Speicher gehalten und nicht zu GitHub hochgeladen.
Vor dem Austausch bitte ein JSON-Backup aufbewahren. Beim Austausch der Dateien bleibt der lokale Speicher normalerweise erhalten; eine Garantie gegen Geräte-/Browserdatenverlust gibt es nicht.
