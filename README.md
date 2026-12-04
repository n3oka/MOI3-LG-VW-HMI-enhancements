# MOI3 LG · HMI-Erweiterungen für den VW Golf 8 (Beta)

[English](README.en.md)

**Beta in Erprobung.** Das erste öffentliche Installationspaket ist in Vorbereitung.

Mit dieser Toolbox lässt sich die Bedienoberfläche des LG-Infotainments im Golf 8 erweitern. Du kannst Fahrzeugwerte auf dem Startbildschirm anzeigen, die Schnellstartleiste anpassen und Apple CarPlay oder Android Auto im digitalen Kombiinstrument (AID) spiegeln. Die Einstellungen findest du im Infotainment unter **Setup → Erweiterte Einstellungen**.

Die Erweiterungen wurden auf VW-Geräten mit Software **1985** (HMI 325.131) und **1990** (HMI 325.153) erprobt.

## Funktionen

| Bereich | Was du einstellen oder nutzen kannst |
| --- | --- |
| Startbildschirm | Halte eine Kachel gedrückt und wähle **Sport**, um den Performancemonitor mit Fahrzeugwerten einzublenden. Weitere Kacheln bieten Audiowiedergabe mit Visualisierung und Videowiedergabe. |
| Schnellstartleiste und Minibar | Die Schnellstartleiste erhält einen zusätzlichen Platz. In der Minibar lassen sich Werte aus dem Wertekatalog und das Fahrprofil einblenden. |
| Darstellung | Hintergründe, App-Symbole und Farben der Standardanzeigen anpassen. Für die Ambientebeleuchtung stehen zusätzliche Farben zur Wahl. Ein Schneefalleffekt lässt sich zuschalten. |
| Fahrzeugeinstellungen | Die letzte Einstellung für Start-Stopp, Spurhalteassistent und Fahrprofil speichern. Die Ölstandsanzeige setzt die passende Codierung im Steuergerät 5F voraus. |
| Digitales Kombiinstrument | Das Bild von Apple CarPlay oder Android Auto anstelle der VW-Navigationskarte anzeigen. Größe, Position und der freie Rand über der unteren AID-Leiste sind einstellbar. In der Testversion 1106 lassen sich Breite und Höhe auch unabhängig voneinander anpassen. |
| Kartenupdates und Diagnose | Den Fortschritt von Offline-Kartenupdates in den erweiterten Einstellungen und über Benachrichtigungen verfolgen. Datensätze und Codierungen auf USB exportieren. Das Green Engineering Menu (GEM) und SSH über einen USB-Ethernet-Adapter stehen ebenfalls zur Verfügung. |

## Installation

Die Installation erfolgt auf eigene Gefahr. Für eine Wiederherstellung bei einer nicht mehr startenden Unit kann der Ausbau erforderlich sein.

1. Nach Veröffentlichung das Paket auf einen **mindestens 32 GB großen USB-Stick** mit **exFAT oder NTFS** entpacken. `Data`, `Meta`, `scripts` und `fix_hw_partnumber.sh` gehören direkt ins Hauptverzeichnis des Sticks.
2. Den Stick im Fahrzeug einstecken und die **Menütaste etwa drei Sekunden** gedrückt halten. Im Servicemodus das Softwareupdate vom USB-Stick starten.
3. In der Toolbox **Start** wählen. Die Toolbox sichert die Originaldateien im Ordner `Backup` auf dem Stick und installiert dann die Erweiterungen. Der Vorgang kann bis zu **zwölf Minuten** dauern. Danach startet die Unit automatisch neu.
4. Den Ordner `Backup` anschließend auf dem PC sichern. Du brauchst die Sicherung genau dieser Unit für die Wiederherstellung.

## Werkszustand wiederherstellen

Den zur Unit gehörenden Ordner `Backup` neben `Data` und `Meta` ins Hauptverzeichnis des Toolbox-Sticks legen. Die Toolbox wie bei der Installation starten und **Restore** wählen. Sie spielt die gesicherten Originaldateien zurück und startet die Unit neu.

## Bekannte Einschränkungen

- **Bildausschnitt im AID.** Bei Android Auto kann oben Platz frei bleiben. Bei CarPlay kann der untere Bildrand hinter der AID-Leiste liegen. Größe und Position lassen sich für die Spiegelung im Tacho einstellen.
- **Einparkhilfe und Rückfahrkamera.** Während die Parkansicht aktiv ist, wird die Telefonspiegelung im AID ausgeblendet.
- **Kabelloses CarPlay.** Auf dem Prüfstand ohne den konfigurierten externen Verstärker brach CarPlay mit Toolbox 1104 beim Aufbau des Ansagekanals ab. Im anschließenden Fahrzeugtest blieb die Verbindung während des aufgezeichneten Spiegelungsstarts bestehen.

Wenn ein Fehler auftritt, gib beim Melden den VW-Softwarestand, die Toolbox-Version und die Schritte bis zum Fehler an. Bei CarPlay und Android Auto hilft auch die Angabe, ob das Telefon per USB oder WLAN verbunden war. [Fehler auf GitHub melden](https://github.com/n3oka/MOI3-LG-VW-HMI-enhancements/issues)

*Quelle für die Funktionsübersicht und Installation ist die „Codierliste Golf 8“ von n3oka, Abschnitt 13.6, Seiten 86–87 (30. November 2026).*
