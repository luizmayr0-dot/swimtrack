# SwimTrack

Statische, mobile Web-App (PWA), ohne Build-Schritt.

## GitHub
Privates Repository `swimtrack` erstellen, ZIP entpacken und alle enthaltenen Dateien in das Repository-Stammverzeichnis hochladen. Für Hosting z. B. Vercel mit dem Repository verbinden (Framework Preset: Other, kein Build-Befehl, Root-Verzeichnis als Ausgabe). Alternativ GitHub Pages, sofern im jeweiligen Tarif verfügbar. HTTPS ist für Offline-Funktionen erforderlich.

## Lokal testen
`python -m http.server 8000` im Projektordner starten, dann http://localhost:8000 öffnen.

## iPhone
Gehostete URL in Safari öffnen, Teilen → Zum Home-Bildschirm.

## Funktionen
Trainingstagebuch, Statistiken, Rekorde, JSON/CSV-Export, Monatskarte mit standardmäßig fünf Besuchen pro Kalendermonat, zusätzliche bezahlte Besuche, bevorzugte Trainingstage Dienstag/Donnerstag. Mehrere Einträge am gleichen Tag zählen als ein Kartenbesuch. Plantermine sind Vorschläge, keine Buchungen; verpasste Termine werden noch nicht automatisch verschoben.

## Grenzen
Lokale Browserdaten, kein Login, keine Cloud-Synchronisierung, kein HealthKit, keine Push-Nachrichten. Regelmäßig JSON-Backup exportieren. Private Repository-Sichtbarkeit schützt nicht automatisch die gehostete Website; keine persönlichen Daten in das Repository hochladen.
