REPLOG – TRAININGSTAGEBUCH

Die App ist ohne externe Abhängigkeiten in HTML, CSS und JavaScript implementiert. Kein Konto, kein Backend, keine Übermittlung von Trainingsdaten. 25 Übungen und 3 Beispielvorlagen; der Verlauf beginnt leer.

PC-Schnellstart:
index.html in einem Browser öffnen. Je nach Browser können lokaler Speicher und Import/Export bei file:// eingeschränkt sein. Eine stabilere lokale Variante: In diesem Ordner eine Konsole öffnen, mit installiertem Python den Befehl `python -m http.server 8000` ausführen und http://localhost:8000 öffnen. Dies startet einen lokalen Entwicklungsserver; nicht ins Internet freigeben.

iPhone/PWA:
Alle fünf App-Dateien (index.html, manifest.webmanifest, sw.js und beide Icons) zusammen auf einem HTTPS-Webserver bereitstellen, nach Möglichkeit mit privatem Zugang. Die URL in Safari öffnen, die Seite vollständig laden, dann Teilen → Zum Home-Bildschirm wählen. Service Worker und Manifest ermöglichen Offline-Betrieb nach erfolgreich abgeschlossenem ersten Laden. Ein per Datei geöffneter HTML-Download ist keine installierbare PWA. Es gibt keine bereits bereitgestellte öffentliche oder private Hosting-URL.

Daten bleiben pro Browser/Ursprung lokal gespeichert. JSON-Export unter Einstellungen; Import ersetzt die Daten nach Bestätigung. Browserdaten löschen oder privates Surfen kann zu Datenverlust führen. Regelmäßig exportieren.

TEST:
Automatisierte Bedienung im Chromium-Browser bei 390 × 844: Vorlage starten, 22,5 kg eintragen, Satz abhaken, Timer-Zielzeit erhalten, +15 s, überspringen, Einheit abschließen, Verlauf, Statistik (22,5 kg, 225 kg bei 10 Wiederholungen), vorherige Werte übernehmen, Dezimalpunkt, Vorlage erstellen, Verlauf bearbeiten. Keine JavaScript-Fehler im geprüften Ablauf. Wegen Browser-Richtlinie sind lokale URL-Aufrufe gesperrt; das Neuladen wurde durch erneutes Laden des Dokuments mit übernommener Speicher-Kopie simuliert. Echter localStorage-Neuladetest, Service-Worker-Offlinebetrieb und physisches iPhone/Safari sind hier nicht verifiziert.
