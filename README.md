# HMI-Erweiterungen für den VW Golf 8 / Caddy / Skoda mit MOI3 (MIB3, kein Facelift) Infotainment.

[English](README.en.md)

${\color{red}\textbf{Es funktioniert derzeit nicht mit der NAR-Version!}}$

Nur für VW 5H0 035 816 x und 5H0 035 820 x Infotainmentsystemen mit der Software 1985, 1989 und 1990 (Golf 8).

${\color{green}\textbf{Neu: Experimentell für Skoda mit der Software Version 1989.}}$

${\color{green}\textbf{Danke hierfür an Pirrotto fürs Mitwirken}}$ -> https://github.com/Pirrotto 

${\color{red}\textbf{Die Installation erfolgt auf eigene Gefahr!}}$

Falls die Unit nach einem Fehler nicht mehr startet und in einer Bootschleife festhängt, kann sie wiederhergestellt werden. Ein Ausbau ist dafür erforderlich.

## Installation:

1. Den Inhalt der ZIP-Datei auf einen Formatierten USB-Stick mit FAT32 oder NTFS-Dateisystem kopieren
2. Im Infotainmentsystem den "Home-Button" für paar Sekunden gedrückt halten -> Software-Aktualisierung/Versionen -> Aktualisierung starten
3. USB-Stick einstecken in Slot 1 oder 2
4. Im REM auf folgendes klicken Start Update -> USB x -> Start Update -> Start Update
5. Die Toolbox sollte starten mit einem Hinweis. Start drücken. Das Programm läuft selbstständig durch. Es wird ebenfalls ein **Backup** auf dem USB-Stick angelegt, dieses **nicht** löschen und **sichern**
6. Das Infotainment startet nach erfolgreichen durchlauf selbstständig neu

## Update:

1. Den Inhalt der ZIP-Datei auf den USB-Stick mit dem Backup kopieren
2. USB-Stick einstecken in Slot 1 oder 2
3. Im Infotainmentsystem den "Home-Button" für paar Sekunden gedrückt halten -> Software-Aktualisierung/Versionen -> Aktualisierung starten
4. Die Toolbox sollte direkt starten -> "Update". Manchmal kommt es vor, dass erst das REM bootet und dort nur "Resume" zur Auswahl steht. Dann Punkt "3." Widerholen.
5. Das Infotainment startet nach erfolgreichen durchlauf selbstständig neu

 ## Werkszustand wiederherstellen

Den bei der Installation erstellten Ordner `Backup` ins Hauptverzeichnis des Toolbox-Sticks legen. Die Toolbox wie bei der Installation über das Servicemenü starten und diesmal **Restore** wählen. Die Toolbox spielt die Originaldateien zurück und startet die Unit neu.

## Recovery:

${\color{green}\textbf{kommt bald}}$

## Infos:

Mit den HMI-Erweiterungen kannst du dir zum Beispiel Fahrzeugwerte als Sport-Kachel anzeigen lassen oder die VW-Karte im Tacho durch das Bild von CarPlay oder Android Auto ersetzen. Die Einstellungen findest du unter **Setup → Erweiterte Einstellungen**.

## Startbildschirm und Anzeigen

- Für den **Performancemonitor** hältst du auf dem Startbildschirm eine Kachel gedrückt und wählst **Sport**. Zur Auswahl stehen die Kachelgrößen S, M, L und XL.
- Die **Schnellstartleiste** bekommt einen zusätzlichen Platz für eine App.
- Den **Audioplayer mit Visualisierung** kannst du als Kachel auf den Startbildschirm legen.
- Eine weitere Kachel ermöglicht die **Videowiedergabe** auf dem Startbildschirm.
- In der **Minibar** kannst du Werte aus dem Wertekatalog oder das aktuelle Fahrprofil einblenden.
- Die **Ölstandsanzeige** wird freigeschaltet. Voraussetzung ist die passende Codierung im Steuergerät **5F**.
- Du kannst **CarPlay oder Android Auto im Tacho spiegeln**. Das Telefonbild erscheint anstelle der VW-Navigationskarte.

![](IMG_9973.png)
![](IMG_9885.png)
![](IMG_9375.png)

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

![](IMG_9684.png)

## Kartenupdates, Daten und Diagnose

- Bei einem Offline-Kartenupdate siehst du den Fortschritt in den **Erweiterten Einstellungen**. Statusmeldungen erscheinen auch in den Benachrichtigungen.
- Datensätze und Codierungen lassen sich auf einen USB-Stick exportieren.
- Über einen USB-Ethernet-Adapter ist ein SSH-Zugang zur Unit möglich.
- Der **Testmode** mit dem **Green Engineering Menu (GEM)** wird freigeschaltet.
- Das Bootlogo und die 3D-Dateien austauschen.
  
## Sonstiges

- Begrüßungs-/Verabschiedungston (über die Einstellungen aktivierbar; wird durch „Zündung ein/aus“ ausgelöst)
- Failsafe-System eingebaut (danke an Anthony für die Idee):
     Nach drei Fehlstarts in Folge startet die Unit in einen Notbetrieb. Ohne gültigen Backup wird direk ins REM gebootet.
     Von dort kann das Softwareupdate gestartet werden. Dafür entweder die Toolbox mit Backup einlegen oder ein Softwareupdate, das mindestens der installierten Softwareversion entspricht.
     Auf keinen Fall eine niedrigere Version! Das kann die Unit komplett unbrauchbar machen (sollte eigentlich nicht möglich sein).

## Geplant

Für Ideen bin ich immer offen

## Bekannte Fehler der Beta

- Farbeinstellungen für manche Skins funktionieren noch nicht korrekt
- Manche Einträge des Wertekatalogs werden noch nicht korrekt ausgewertet

## Fehler melden

Aktiviere im Logging **alle Punkte** und wiederhole den Vorgang, bei dem der Fehler aufgetreten ist. Kopiere das Log auf den USB-Stick und schicke es mit einer kurzen Fehlerbeschreibung an **n3oka@gmx.de**.

*Aus der „Codierliste Golf 8“ von n3oka, Abschnitt 13.6 (30. November 2026). Die Codierliste ist für die nichtkommerzielle Nutzung bestimmt.*
Codierliste Golf 8: https://drive.google.com/file/d/1vhBTx2-Em56PfCfmnEX4eaNtcSbIC1qR/view
