# Known Limitations

vTFMS is in early beta. The following features are not yet implemented or have known issues.

## Not Yet Implemented

- **Profiles** — Save/Load display profiles (Display → Profiles) is not functional yet
- **Preference persistence** — Display settings (Adapt panel), flight display customizations, and map state do not persist between sessions. They reset to defaults on each launch.
- **Projection** — The Maps → Projection panel is disabled
- **FEA/FCA** — Show/Hide, Create, Recall, and Examine options under the FEA/FCA menu are disabled
- **Runway Layout** — The Maps → Runway Layout panel is a placeholder
- **DME** — The Maps → DME panel is a placeholder
- **Semicolon command line** — The TSD command-line interface is not yet implemented
- **Flight List panel** — No sortable list view of tracked flights (the data exists internally but no panel UI yet)
- **Lead lines and history trails** — Projected heading lines and historical position tracking are not yet available
- **Sector boundaries on radar** — Sector data is loaded but not yet rendered on the radar display
- **Lat/lon grid** — No coordinate grid overlay on the radar

## Known Issues

- **Windows Smart App Control** — On newer Windows 11 installations, Smart App Control may hard-block the app. See [#145](https://github.com/Virtual-Traffic-Situation-Display/vtsd/issues/145) for details and workarounds.
- **Windows SmartScreen** — Windows may show a SmartScreen warning on first launch. Click "More info → Run anyway" to proceed.
- **macOS builds are unsigned** — macOS users will need to bypass Gatekeeper on first launch (see [Getting Started](Getting-Started))
- **Great Lakes boundaries** — State boundaries do not render correctly around the Great Lakes. The current GeoJSON uses legal borders rather than shoreline, so state outlines through the lakes are missing. ([#83](https://github.com/Virtual-Traffic-Situation-Display/vtsd/issues/83))
- **NAS Monitor label overlap** — ZJX 15/14 altitude labels overlap in the NAS Monitor panel. ([#94](https://github.com/Virtual-Traffic-Situation-Display/vtsd/issues/94))
- **Font rendering on Linux** — Without the `ttf-corefonts` package installed, data blocks and labels will render in a fallback monospace font instead of Courier New
- **Coverage area** — Navigation data and boundary overlays are currently focused on North America (US and Canada). Other regions have limited data.
- **.NET 10 preview** — The app is built on .NET 10, which is still in preview. Self-contained builds bundle the runtime so this shouldn't affect you, but unexpected framework-level bugs are possible.

## Reporting Issues

Found something not listed here? Please [file a bug report](https://github.com/Virtual-Traffic-Situation-Display/vtsd/issues/new?template=bug_report.yml) or come chat with us on [Discord](https://discord.gg/a3Br8KqcJ4).
