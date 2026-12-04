# HMI-Erweiterungen für den VW Golf 8

[English](README.en.md)

**Beta für das LG-Infotainment (MOI3).** Getestet auf VW-Geräten mit den Softwareständen **1985 und 1990**. Das erste öffentliche USB-Paket ist in Vorbereitung.

Mit den HMI-Erweiterungen kannst du dir zum Beispiel Fahrzeugwerte als Sport-Kachel anzeigen lassen oder die VW-Karte im Tacho durch das Bild von CarPlay oder Android Auto ersetzen. Die Einstellungen findest du unter **Setup → Erweiterte Einstellungen**.

## Startbildschirm und Anzeigen

- Für den **Performancemonitor** hältst du auf dem Startbildschirm eine Kachel gedrückt und wählst **Sport**. Zur Auswahl stehen die Kachelgrößen S, M, L und XL.
- Die **Schnellstartleiste** bekommt einen zusätzlichen Platz für eine App.
- Den **Audioplayer mit Visualisierung** kannst du als Kachel auf den Startbildschirm legen.
- Eine weitere Kachel ermöglicht die **Videowiedergabe** auf dem Startbildschirm.
- In der **Minibar** kannst du Werte aus dem Wertekatalog oder das aktuelle Fahrprofil einblenden.
- Die **Ölstandsanzeige** wird freigeschaltet. Voraussetzung ist die passende Codierung im Steuergerät **5F**.
- Du kannst **CarPlay oder Android Auto im Tacho spiegeln**. Das Telefonbild erscheint anstelle der VW-Navigationskarte.

## Fahrzeugeinstellungen speichern

Für diese drei Funktionen kannst du festlegen, dass die zuletzt gewählte Einstellung beim nächsten Start wieder gilt.

- Start-Stopp-System
- Spurhalteassistent (Lane Assist)
- Fahrprofil

## Farben, Hintergründe und Symbole

- Für die Ambientebeleuchtung stehen deutlich mehr Farben zur Auswahl.
- Die Hintergründe lassen sich für verschiedene Bereiche des Infotainments getrennt auswählen.
- Die Farben der serienmäßigen Anzeigen lassen sich anpassen.
- Für die App-Symbole stehen verschiedene Designs zur Auswahl.
- Auf dem Display lässt sich ein Schneefalleffekt einschalten.

## Kartenupdates, Daten und Diagnose

- Bei einem Offline-Kartenupdate siehst du den Fortschritt in den **Erweiterten Einstellungen**. Statusmeldungen erscheinen auch in den Benachrichtigungen.
- Datensätze und Codierungen lassen sich auf einen USB-Stick exportieren.
- Über einen USB-Ethernet-Adapter ist ein SSH-Zugang zur Unit möglich.
- Der **Testmode** mit dem **Green Engineering Menu (GEM)** wird freigeschaltet.

## Geplant

- Das Bootlogo und die 3D-Dateien austauschen.
- Verschiedene Skins für den Performancemonitor auswählen.

## Bekannte Fehler der Beta

- Bei Android Auto kann über dem gespiegelten Bild im Digital Cockpit (AID) ein freier Bereich bleiben. Bei CarPlay kann die untere Leiste im Tacho einen Teil des Bildes verdecken.
- Wenn die Einparkhilfe (PDC) oder die Rückfahrkamera aktiv ist, wird die Spiegelung von CarPlay und Android Auto im Tacho ausgeblendet.
- Bei kabellosem CarPlay wurde im Fahrzeug eine kurze WLAN-Unterbrechung beobachtet. Die Ursache wird noch untersucht.

## Installation per USB

**Die Installation erfolgt auf eigene Gefahr.** Falls die Unit nach einem Fehler nicht mehr startet, kann für die Wiederherstellung ein Ausbau erforderlich sein.

1. Einen USB-Stick mit **mindestens 32 GB** als **exFAT oder NTFS** formatieren. Sobald das Paket verfügbar ist, die Datei herunterladen und direkt ins Hauptverzeichnis des Sticks entpacken. Dort müssen `Data`, `Meta`, `scripts` und `fix_hw_partnumber.sh` liegen.
2. Den Stick im Fahrzeug einstecken und die **Menütaste etwa drei Sekunden** gedrückt halten. Im Servicemenü das Softwareupdate vom USB-Stick auswählen.
3. In der Toolbox **Start** wählen. Die Toolbox legt zuerst eine Sicherung der Originaldateien im Ordner `Backup` auf dem Stick an. Anschließend installiert sie die Erweiterungen. Das kann bis zu **zwölf Minuten** dauern. Danach startet die Unit automatisch neu.
4. **Den Ordner `Backup` auf dem PC sichern und aufbewahren.** Du brauchst die Sicherung deiner eigenen Unit, um den Werkszustand wiederherzustellen.

## Werkszustand wiederherstellen

Den bei der Installation erstellten Ordner `Backup` ins Hauptverzeichnis des Toolbox-Sticks legen. Die Toolbox wie bei der Installation über das Servicemenü starten und diesmal **Restore** wählen. Die Toolbox spielt die Originaldateien zurück und startet die Unit neu.

## Fehler melden

Aktiviere im Logging **alle Punkte** und wiederhole den Vorgang, bei dem der Fehler aufgetreten ist. Kopiere das Log auf den USB-Stick und schicke es mit einer kurzen Fehlerbeschreibung an **n3oka@gmx.de**.

*Aus der „Codierliste Golf 8“ von n3oka, Abschnitt 13.6 (30. November 2026). Die Codierliste ist für die nichtkommerzielle Nutzung bestimmt.*
