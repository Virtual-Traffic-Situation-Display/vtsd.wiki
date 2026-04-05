# Getting Started

## Download

1. Go to the [Releases page](https://github.com/Virtual-Traffic-Situation-Display/vtsd/releases)
2. Download the appropriate file for your platform (see the [Home](Home) page for which file matches your OS)

## Installation

### Windows

Run `vTFMS-win-x64-Setup.exe`. The installer will set up vTFMS and create a shortcut. Future updates are delivered automatically through the app.

**SmartScreen warning:** Windows may show a "Windows protected your PC" warning since the app isn't code-signed yet. Click **More info → Run anyway** to proceed.

**Smart App Control:** On some newer Windows 11 installations, Smart App Control may block the app entirely without offering a "Run anyway" option. See issue [#145](https://github.com/Virtual-Traffic-Situation-Display/vtsd/issues/145) for workarounds. We are actively working on a solution.

### Linux

Extract the zip to a folder of your choice, then open a terminal in that folder and run:

```
chmod +x vTFMS
./vTFMS
```

The `chmod` step is only needed the first time — it marks the file as executable.

> **Note:** For correct font rendering, install the `ttf-corefonts` package from the AUR (Arch-based distros) or the `ttf-mscorefonts-installer` package (Debian/Ubuntu). Without it, the app will use a fallback monospace font.

### macOS

macOS will likely block the app since it's unsigned. To open it:

1. Right-click (or Control-click) `vTFMS` in the extracted folder
2. Select **Open**
3. Click **Open** in the dialog that appears

You only need to do this the first time.

## First Launch

When the app starts, you'll see a dark radar display centered on the continental US. To get going:

1. **Enable VATSIM data** — VATSIM traffic data loads automatically on launch. Aircraft matching your filters will appear on the radar as colored icons.
2. **Set up flight filters** — Go to **Flights → Select Flights** and add a filter (for example, set Arrival to `KJFK`). Each filter can have its own color.
3. **Toggle map overlays** — Go to **Maps → Overlays** to turn on state boundaries, TRACON boundaries, ARTCC boundaries, or other map layers. Or press **B** for a quick toggle.
4. **Add navigation data** — Go to **Maps → Show Map Item** to add airports, VORs, NDBs, or waypoints by identifier.
5. **Enable weather** — Press **W** or go to **Weather → Select Weather** to toggle the NOAA radar overlay.
6. **Inspect a flight** — Left-click any aircraft icon to open its Flight Detail window with full flight plan information.

## Checking Your Version

Your version number is shown in the footer bar at the bottom of the main window, and in **Help → About**. Include this when reporting bugs.

## Updating

On Windows, vTFMS will notify you when a new version is available and can update automatically. You can also check manually via **Help → Check for Updates**.

On Linux and macOS, download the latest release from the [Releases page](https://github.com/Virtual-Traffic-Situation-Display/vtsd/releases) and replace your existing files.
