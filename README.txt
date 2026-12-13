FAHRERKALENDER · KV-FAHRDIENST
Version 3.0 · Offline-Prototyp

DATEIEN
- index.html: vollständige App (HTML, CSS und JavaScript in einer Datei)
- manifest.webmanifest und sw.js: PWA-Dateien für Installation und Offline-Cache über HTTPS

ÄNDERUNGEN IN VERSION 2
- Kilometerstand nur einmal pro Dienst: KM Anfang und KM Ende, automatische Gesamtdifferenz.
- Einsatzblöcke enthalten keine Kilometerfelder mehr. Arzt, Adresse, Fahrzeug und Fahrten bleiben je Einsatzblock erfasst.
- Fahrtenzähler je Einsatzblock mit Plus- und Minus-Schaltfläche.
- Tage können als Dienst, Frei oder Urlaub eingetragen werden.
- Dienstarten werden abhängig vom Wochentag angeboten:
  Montag/Dienstag: Nacht 19:00–07:00
  Mittwoch/Freitag: Früh 13:00–22:00 oder Spät 22:00–07:00
  Donnerstag: Nacht 19:00–07:00 oder Nacht kurz 19:00–01:00
  Samstag/Sonntag: Tag 07:00–19:00 oder Nacht 19:00–07:00
- Uhrzeiten sind manuell als HH:MM eingebbar und werden nach Auswahl einer Schicht vorausgefüllt.
- Vorhandene lokale Daten werden weiterverwendet. Alte KM-Anfangswerte aus Einsatzblöcken werden, soweit vorhanden, zum Dienst übernommen (erster vorhandener Anfangsstand und letzter vorhandener Endstand).

DATENSCHUTZ
Die App verwendet ausschließlich den lokalen Browser-Speicher (localStorage). Es gibt keine Anmeldung, keine Cloud-Synchronisierung und keine Übertragung von Dienstdaten. Die App-Dateien liegen auf GitHub Pages; persönliche Einträge werden nicht dorthin hochgeladen.

IPHONE / UPDATE
Nach dem Aktualisieren der Dateien auf GitHub Pages kann es nötig sein, die installierte App vollständig zu schließen und erneut zu öffnen. Der Service-Worker-Cache wurde auf Version 3 aktualisiert.

WICHTIG
Vor dem Austausch der Dateien bitte in der bisherigen App unter „Backup exportieren“ eine JSON-Sicherung erstellen. Auch wenn die Datenstruktur kompatibel gehalten wurde, sollte das Backup aufbewahrt werden. Browserdaten löschen, privates Surfen oder ein Gerätewechsel können lokale Einträge entfernen.


Version 3 - Ergänzungen:
- Arztverwaltung speichert Name und Adresse gemeinsam; die Adresse wird beim Auswählen eines Arztes in den Einsatzblock übernommen.
- Dienste können mit „Speichern & minimieren“ eingeklappt werden. Status: grün (fertig), orange (in Bearbeitung), rot (nicht begonnen).
- Standby (nicht abgerufen) ist als eigener Tageseintrag verfügbar.
- Manuelle Uhrzeitfelder bleiben für Dienst- und Standby-Zeiten bearbeitbar.
- Alte Arztlisten aus Backups mit reinen Namenseinträgen werden beim Laden/Import in das neue Format übernommen.


Version 5 - Arztadressen bearbeiten:
- Im Tab „Ärzte“ kann die gespeicherte Adresse jedes Arztes nachträglich geändert und gespeichert werden.
- Beim Auswählen eines Arztes im Einsatzblock wird die aktuell in der Arztliste gespeicherte Adresse automatisch in das Dienstprotokoll übernommen.
- Hat ein neu ausgewählter Arzt keine gespeicherte Adresse, wird eine zuvor im Einsatzblock stehende Adresse geleert, damit keine falsche alte Adresse stehen bleibt.
- Bereits gespeicherte historische Einsatzblöcke werden bei einer späteren Adressänderung nicht rückwirkend verändert.
