THE ELEVEN

Start
- PC: index.html öffnen. data/world.js und data/models.js müssen daneben im Ordner data bleiben.
- GitHub Pages: github-site/index.html als index.html veröffentlichen. Die Datei enthält die Modelle und Vereinsdaten.
- Smartphone im Querformat spielen. Alternativ node serve-phone.js im Ordner outputs starten.

Vereinszentrum
- Im Hauptmenü Vereinszentrum öffnen.
- Akademie: Talente scouten, Jugendturnier simulieren und Spieler aufrücken lassen.
- Training: Übungen auswählen und die Aktion zum richtigen Zeitpunkt auslösen. Torwart- und Taktikübungen verwenden Auswahlantworten.
- Fitness: Belastung prüfen und einen Ruhetag einlegen.
- Presse: Interviews vor und nach Spielen führen.
- Museum: Verein auswählen. Historische Einträge sind für ausgewählte Vereine mit Quellen hinterlegt.
- Auszeichnungen: Saisonwertung anhand erfasster Spielaktionen. Nach jeweils zehn abgeschlossenen Spielen wird die Wertung archiviert.
- Taktik: Formation, Spielstil, Pressing, Breite und Abwehrhöhe einstellen.
- Spielstand: Datei exportieren und auf dem anderen Gerät importieren. Tabs desselben Browserprofils synchronisieren lokale Änderungen außerhalb laufender Spiele. Eine automatische Cloud-Synchronisierung ist nicht vorhanden.

Modelle
- football-stadium.glb: Die eingebetteten Metadaten nennen CC0 1.0 und Innerscene Corp.
- soccer-player-character.glb: Bereitgestellt durch den Nutzer. Die Datei enthält keine Angaben zu Nutzungsrechten und kein Animationsskelett. Bewegung erfolgt durch prozedurale Verformung.

Prüfung
Automatisierte Tests prüfen Spielstart, Teamwahl, bestehende Karriere- und Turnierpfade, Modellinitialisierung mit simuliertem WebGL, Vereinszentrum, Abseits, VAR-Rücksetzung und lokale Tab-Synchronisierung. Die simulierten Tests ersetzen keine Prüfung auf echten Smartphones oder GPUs.
