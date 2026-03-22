# Getting Started

## Download

1. Go to the [Releases page](https://github.com/Virtual-Traffic-Situation-Display/vtsd/releases)
2. Download the zip for your platform (see the [Home](Home) page for which file matches your OS)
3. Extract the zip to a folder of your choice

## Running vTFMS

### Windows

Double-click `vTFMS.exe` in the extracted folder. Windows may show a SmartScreen warning since the app isn't code-signed — click **More info → Run anyway**.

### Linux

Open a terminal in the extracted folder and run:
```bash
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

When the app starts, you'll see a dark radar display. To get going:

1. **Connect to VATSIM data** — Go to **Flights → Select Flights** and add a filter (for example, set Arrival to `KJFK`). Traffic matching your filters will appear on the radar.
2. **Toggle map overlays** — Go to **Maps → Overlays** to turn on state boundaries, TRACON boundaries, or other map layers.
3. **Add navigation data** — Go to **Maps → Show Map Item** to add airports, VORs, NDBs, or waypoints by identifier.
4. **Enable weather** — Go to **Weather → Select Weather** to toggle the NOAA radar overlay.

## Checking Your Version

Your version number is shown in the footer bar at the bottom of the main window, and in **Help → About**. Include this when reporting bugs.