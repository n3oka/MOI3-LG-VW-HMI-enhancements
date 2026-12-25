# HMI enhancements for the VW Golf 8 / Caddy / Skoda with MOI3 (MIB3, pre-facelift) infotainment.

[Deutsch](README.md)

${\color{red}\textbf{It currently does not work with the NAR version!!}}$

Only for VW 5H0 035 816 x and 5H0 035 820 x infotainment systems with software versions 1985, 1989, and 1990 (Golf 8).

${\color{green}\textbf{New: Experimental, for Skoda with software version 1989.}}$

${\color{green}\textbf{Thanks to Pirrotto for contributing}}$ -> https://github.com/Pirrotto

${\color{red}\textbf{Installation is at your own risk.}}$

If the unit fails to start after an error and becomes stuck in a boot loop, it can be restored. This requires removing the unit.

## Installation:

1. Copy the contents of the ZIP file onto a USB flash drive formatted with a FAT32 or NTFS file system.
2. In the infotainment system, press and hold the "Home" button for a few seconds, then navigate to "Software Update/Versions." -> "Start update"
3. Insert the USB flash drive into slot 1 or 2
4. In the REM (Recovery/Engineering Menu), select the following: "Start Update" -> "USB x" -> "Start Update" -> "Start Update."
5. The toolbox should launch and display a prompt; press "Start." The program will run automatically. A **backup** will also be created on the USB flash drive—do **not** delete it; please **save/keep** it.
6. Once the process is complete, the infotainment system will restart automatically.

## Update:

1. Copy the contents of the ZIP file onto the USB flash drive that contains the backup.
2. Insert the USB flash drive into slot 1 or 2
3. In the infotainment system, press and hold the "Home" button for a few seconds, then navigate to "Software Update/Versions." -> "Start update"
4. The toolbox should launch immediately  -> "Update". Occasionally, the REM may boot up showing only the "Resume" option; if this happens, repeat step 3.
5. Once the process is complete, the infotainment system will restart automatically.

## Restore the original files

Place the `Backup` folder created during installation in the root of the toolbox USB stick. Open the toolbox from the service menu as you did during installation and select **Restore**. The toolbox restores the original files and restarts the unit.

## Recovery: 

${\color{green}\textbf{coming soon}}$

## Info:

These enhancements let you add a Sport tile with live vehicle data to the home screen or display CarPlay or Android Auto where the VW map normally appears in the instrument cluster. You’ll find the options under **Setup → Advanced settings**.

## Home screen and displays

- To add the **performance monitor**, press and hold a home screen tile and select **Sport**. Tile sizes S, M, L and XL are available.
- The **quick launch bar** has an extra slot for an app shortcut.
- An **audio player tile** shows a visualizer while music is playing.
- A **video tile** lets you play videos on the home screen.
- The **minibar** can show readings from the vehicle data list or the current driving profile.
- The toolbox enables the **oil level display**. This requires the corresponding coding in control unit **5F**.
- You can **mirror CarPlay or Android Auto in the instrument cluster**, in the space normally used for the VW navigation map.
- 
![](IMG_9973.png)
![](IMG_9885.png)
![](IMG_9375.png)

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

![](IMG_9684.png)

## Map updates, data and diagnostics

- Follow an offline map update in **Advanced settings**. Progress messages also appear in the notification centre.
- Export datasets and coding to a USB stick.
- Connect to the unit via SSH using a USB Ethernet adapter.
- Access **Testmode** and its **Green Engineering Menu (GEM)**.
- Replace the boot logo and 3D files.

## Miscellaneous

- Welcome/leaving sound (can be activated via settings; triggered by "ignition on/off")
- Added a failsafe system (thanks to Anthony for the idea):
    After three failed starts in a row, the unit boots into an emergency mode. Without a valid backup, the system boots directly into the REM.
    From there you can start a software update. Insert either the toolbox with your backup or a software update that is at least the installed software version.
    Never use a lower version! It can brick the unit completely (this should not actually be possible).

## Planned features

I'm always open to new ideas.

## Known issues in the beta

- Color settings for some skins do not yet work correctly
- Some entries in the value catalog are not yet evaluated correctly
- Its not working with the NAR-Version!

## Report a problem

Enable **all logging options**, then repeat the steps that triggered the problem. Copy the log to the USB stick and send it to **n3oka@gmx.de** with a short description of what happened.

*Based on section 13.6 of the “Codierliste Golf 8” by n3oka (30 November 2026). The coding guide is for non-commercial use.*
Coding list Golf 8: https://drive.google.com/file/d/1Ybj7CvYJjE81WpjKkBgFsONvx6q1fgpP/view
