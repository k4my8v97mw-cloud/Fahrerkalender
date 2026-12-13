FAHRERKALENDER · UPDATE V7

ÄNDERUNGEN
- Standby hat eine eigene Schaltfläche „Standby speichern & minimieren“. Beim Speichern werden Schicht, Uhrzeiten, Kilometerfelder und Einsatzblöcke geleert. Der Eintrag wird als abgeschlossen gespeichert und in der Wochenübersicht eingeklappt.
- Im Tab „Ärzte“ können gespeicherte Adressen nachträglich geändert werden. Änderungen werden beim Verlassen des Adressfeldes automatisch lokal gespeichert; die Schaltfläche speichert ebenfalls sofort.
- Bei Auswahl eines Arztes im Dienstprotokoll wird dessen aktuell gespeicherte Adresse automatisch in den Einsatzblock übernommen.
- Die bestehende lokale Speicherkennung bleibt unverändert (kv_fahrerkalender_v1), damit vorhandene Einträge erhalten bleiben.

INSTALLATION
1. Vorher in der App ein JSON-Backup exportieren.
2. Die Dateien index.html, manifest.webmanifest und sw.js direkt im Hauptverzeichnis des GitHub-Repositories ersetzen.
3. Commit changes ausführen und unter Actions auf den erfolgreichen Pages-Build warten.
4. Die installierte App vollständig schließen und erneut öffnen.

DATEN
Persönliche Einträge werden weiterhin nur im lokalen Speicher des Geräts gehalten.
