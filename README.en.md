# MOI3 LG · HMI enhancements for the VW Golf 8 (Beta)

[Deutsch](README.md)

**Beta testing is in progress.** The first public installation package is in preparation.

This toolbox extends the LG infotainment system in the Golf 8. It adds vehicle data to the home screen, gives you another quick-launch slot and can mirror Apple CarPlay or Android Auto in the digital instrument cluster (AID). The controls are under **Setup → Advanced settings**.

The extensions have been tested on VW units running software **1985** (HMI 325.131) and **1990** (HMI 325.153).

## Features

| Area | What you can do |
| --- | --- |
| Home screen | Press and hold a tile and select **Sport** to display vehicle data in the performance monitor. Other tiles offer audio playback with a visualizer and video playback. |
| Quick-launch bar and minibar | Add another shortcut to the quick-launch bar. Show selected vehicle readings and the driving profile in the minibar. |
| Appearance | Change backgrounds, app icons and the colours of the standard displays. Choose from more ambient lighting colours or turn on a seasonal snowfall effect. |
| Vehicle preferences | Remember the last start/stop, lane assist and driving profile settings. The oil level display requires the appropriate coding in control unit 5F. |
| Digital instrument cluster | Display Apple CarPlay or Android Auto in place of the VW navigation map. Adjust the picture size, its position and the space reserved for the lower cluster bar. Test build 1106 also lets you adjust the width and height independently. |
| Map updates and diagnostics | Follow offline map updates in Advanced settings and through notifications. Export datasets and coding to USB. The Green Engineering Menu (GEM) and SSH via a USB Ethernet adapter are also available. |

## Installation

Install at your own risk. If the unit can no longer start, recovery may require removing it from the vehicle.

1. Once the package is released, extract it to a **USB drive of at least 32 GB** formatted as **exFAT or NTFS**. Place `Data`, `Meta`, `scripts` and `fix_hw_partnumber.sh` at the root of the drive.
2. Insert the drive in the vehicle and hold the **Menu button for about three seconds**. In the service menu, start the software update from USB.
3. Select **Start** in the toolbox. It saves the original files in the `Backup` folder on the USB drive before installing the extensions. Installation can take **up to twelve minutes**. The unit then restarts automatically.
4. Copy the `Backup` folder to your computer and keep it. You will need the backup from this particular unit to restore it.

## Restoring the original software

Place the unit’s own `Backup` folder alongside `Data` and `Meta` at the root of the toolbox drive. Open the toolbox as described above and select **Restore**. It restores the original files and restarts the unit.

## Known limitations

- **Picture position in the cluster.** Android Auto can leave empty space at the top. The lower edge of the CarPlay picture can sit behind the instrument cluster bar. You can adjust the size and position of the mirrored picture.
- **Parking sensors and reversing camera.** The mirrored phone display in the cluster is hidden while the parking view is active.
- **Wireless CarPlay.** On the bench, toolbox 1104 was tested without the external amplifier configured for the unit. CarPlay disconnected while opening the announcement audio channel. In the subsequent vehicle test, the wireless connection stayed up while mirroring started.

When reporting a problem, include the VW software version, the toolbox version and the steps that led to it. For CarPlay or Android Auto, also mention whether the phone was connected over USB or Wi-Fi. [Report an issue on GitHub](https://github.com/n3oka/MOI3-LG-VW-HMI-enhancements/issues)

*The feature overview and installation instructions are based on “Codierliste Golf 8” by n3oka, section 13.6, pages 86–87 (30 November 2026).*
