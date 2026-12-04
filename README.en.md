# Infotainment enhancements for the VW Golf 8

[Deutsch](README.md)

**Beta for the LG infotainment unit (MOI3).** Tested on VW units running software versions **1985 and 1990**. The first public USB package is being prepared.

These enhancements let you add a Sport tile with live vehicle data to the home screen or display CarPlay or Android Auto where the VW map normally appears in the instrument cluster. You’ll find the options under **Setup → Advanced settings**.

## Home screen and displays

- To add the **performance monitor**, press and hold a home screen tile and select **Sport**. Tile sizes S, M, L and XL are available.
- The **quick launch bar** has an extra slot for an app shortcut.
- An **audio player tile** shows a visualizer while music is playing.
- A **video tile** lets you play videos on the home screen.
- The **minibar** can show readings from the vehicle data list or the current driving profile.
- The toolbox enables the **oil level display**. This requires the corresponding coding in control unit **5F**.
- You can **mirror CarPlay or Android Auto in the instrument cluster**, in the space normally used for the VW navigation map.

## Settings the car can remember

You can have the car remember your last selection for each of these features the next time you start it.

- Start-stop system
- Lane Assist
- Driving profile

## Colours, backgrounds and icons

- Choose from a wider range of ambient lighting colours.
- Choose backgrounds for different parts of the infotainment interface.
- Change the colours of the standard readouts.
- Choose alternative designs for the app icons.
- Turn on a snowfall effect on the display.

## Map updates, data and diagnostics

- Follow an offline map update in **Advanced settings**. Progress messages also appear in the notification centre.
- Export datasets and coding to a USB stick.
- Connect to the unit via SSH using a USB Ethernet adapter.
- Access **Testmode** and its **Green Engineering Menu (GEM)**.

## Planned features

- Replace the boot logo and 3D files.
- Choose different skins for the performance monitor.

## Known issues in the beta

- Android Auto can leave a gap above the mirrored image in the Digital Cockpit (AID). With CarPlay, the bar at the bottom of the cluster can cover part of the image.
- The cluster hides the CarPlay or Android Auto mirror while the parking sensors (PDC) or reversing camera are active.
- Wireless CarPlay briefly lost its Wi-Fi connection during a vehicle test. The cause is still under investigation.

## USB installation

**Install at your own risk.** If the unit fails to start after an error, you may need to remove it from the car for recovery.

1. Format a USB stick of **at least 32 GB** as **exFAT or NTFS**. Once the package is available, download it and extract it to the root of the stick. The root should contain `Data`, `Meta`, `scripts` and `fix_hw_partnumber.sh`.
2. Plug the stick into the car. Press and hold the **Menu button for about three seconds**, then select the software update from USB in the service menu.
3. Select **Start** in the toolbox. It backs up the original files to the `Backup` folder on the stick, then installs the enhancements. This can take up to **12 minutes**. The unit restarts automatically.
4. **Copy the `Backup` folder to your PC and keep it.** You will need the backup from your own unit to restore the original files.

## Restore the original files

Place the `Backup` folder created during installation in the root of the toolbox USB stick. Open the toolbox from the service menu as you did during installation and select **Restore**. The toolbox restores the original files and restarts the unit.

## Report a problem

Enable **all logging options**, then repeat the steps that triggered the problem. Copy the log to the USB stick and send it to **n3oka@gmx.de** with a short description of what happened.

*Based on section 13.6 of the “Codierliste Golf 8” by n3oka (30 November 2026). The coding guide is for non-commercial use.*
