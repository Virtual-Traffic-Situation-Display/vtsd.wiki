# Known Limitations

vTFMS is in early beta. The following features are not yet implemented or have known issues.

## Not Yet Implemented

- **Profiles** — Save/Load display profiles (Display → Profiles) is not functional yet
- **Projection** — The Maps → Projection panel is disabled
- **FEA/FCA** — Show/Hide, Create, Recall, and Examine options under the FEA/FCA menu are disabled
- **Runway Layout** — The Maps → Runway Layout panel is a placeholder

## Known Issues

- **macOS builds are unsigned** — macOS users will need to bypass Gatekeeper on first launch (see [Getting Started](Getting-Started))
- **Windows builds are unsigned** — Windows users may see a SmartScreen warning on first launch
- **Font rendering on Linux** — Without the `ttf-corefonts` package installed, data blocks and labels will render in a fallback monospace font instead of Courier New
- **Coverage area** — Navigation data and boundary overlays are currently focused on North America (US and Canada). Other regions have limited data.
- **.NET 10 preview** — The app is built on .NET 10, which is still in preview. Self-contained builds bundle the runtime so this shouldn't affect you, but unexpected framework-level bugs are possible.

## Reporting Issues

Found something not listed here? Please [file a bug report](https://github.com/Virtual-Traffic-Situation-Display/vtsd/issues/new?template=bug_report.yml) — it helps us improve the app for everyone.