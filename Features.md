# Features

## Radar Display

The main view is a radar-style traffic situation display that renders aviation data on a dark background, similar to real-world air traffic management tools.

- Pan the map by dragging, or press **M** to center on your mouse cursor
- Press **Z** to zoom in, **U** to zoom out
- Press **X** to swap between current and previous view (undo/redo)
- Press **I** to reset to the default CONUS view
- Fine-tune positioning via **Maps → Move/Zoom**

## VATSIM Live Traffic

vTFMS connects to the VATSIM network and displays real-time pilot positions on the radar. Traffic data refreshes automatically every 60 seconds.

### Flight Filters

Create filters via **Flights → Select Flights** to show only traffic matching specific criteria. Each filter row can match on arrival airport, departure airport, or both, and can be assigned a unique color to visually separate traffic flows. Multiple filters can be active at once — the topmost matching filter determines the flight's color.

### Flight Detail

Left-click any aircraft icon to open the **Flight Detail** window, which displays all available information for that flight: callsign, pilot name, CID, aircraft type, full ICAO equipment string, departure/arrival/alternate airports, filed altitude, transponder code, flight rules, route, remarks, times, and current position data.

Clicking a different aircraft updates the same window. The detail window can also be opened via right-click → **Flight Detail...**.

### Find Flight

Open via **Flights → Find Flight** or press **@**. Search for flights by callsign using wildcard patterns (`*` matches any string, `?` matches a single character). Found flights are highlighted on the radar in a configurable color and display with data blocks regardless of active filters.

### Data Blocks

Hover over any aircraft to see its data block (callsign, aircraft type, altitude, speed, destination). Data blocks can be made persistent per-flight via right-click → **Show Data Block**, or globally via **Flights → Customize**.

### Customize Flight Display

The **Flights → Customize** dialog controls global flight display settings: persistent data blocks, origin/destination display, route text in data blocks, and global Draw Route.

### Flight Count

Toggle a live count of visible flights via **Flights → Show/Hide Flight Count**.

### Display All Aircraft

Press **F** or use **Flights → Display All Aircraft** to bypass all filters and show every tracked flight. Press again to return to filtered view.

### Right-Click Context Menus

Right-click on the radar for context-sensitive actions:

- **On a flight icon** — Show/hide data block, show/hide org/dest, draw/hide route, show/hide route text, change color, open flight detail, delete icon
- **On a map item** — Show/hide label, center on item, remove item
- **On empty space** — Center here, undo move/zoom, quick access to Select Flights, Show Map Item, and Range Rings

### Restore Hidden Flights

Flights hidden via right-click → Delete Icon can be restored via **Flights → Restore Hidden Flights**.

## Map Overlays

Toggle map layers via **Maps → Overlays**:

- US state boundaries
- Canadian province boundaries
- Country boundaries
- TRACON boundaries
- ARTCC boundaries
- Sector boundaries

Press **B** to toggle all boundaries on/off. Press **A** to toggle ARTCC boundaries.

All boundary colors are user-configurable through the **Display → Adapt** panel.

## Navigation Data

Add aviation data to the radar via **Maps → Show Map Item**:

- **Airports** — by ICAO identifier (e.g. KJFK, KLAX)
- **VORs** — VHF omnidirectional range stations
- **NDBs** — Non-directional beacons
- **Waypoints/Fixes** — named intersection points

### Draw Route

Routes can be drawn on the radar for individual flights (right-click → **Draw Route**) or globally (**Flights → Customize → Draw Route**). Routes are resolved against FAA navigation data and displayed as colored lines from the aircraft's current position through the remaining waypoints.

### Range Rings

Add range rings to any point on the map via **Maps → Range Rings**. Configure the center point, ring spacing, and number of rings.

## NAS Monitor

The **Display → NAS Monitor** panel provides traffic flow monitoring for the National Airspace System:

- ARTCC-level traffic counts with configurable thresholds
- TRACON monitoring
- Sector combine tracking
- Cell detail drill-down

## Weather Radar

Enable NOAA MRMS (Multi-Radar Multi-Sensor) weather radar overlay via **Weather → Select Weather**. The overlay shows real-time precipitation data over the continental US. Toggle on/off quickly with the **W** key.

## Altitude Filter

Filter displayed traffic by altitude range via **Flights → Altitude Filter**. Set minimum and maximum altitudes to focus on specific traffic layers (e.g., high-altitude en route traffic only).

## Display Customization

The **Display → Adapt** panel lets you customize:

- Background color
- Boundary and overlay colors (state, country, ARTCC, TRACON, sector)
- Data block color and font
- Map label color and font
- Range ring appearance
- Airport, VOR, NDB, and fix colors

## Filter Profiles

Save and load your flight filter configurations via **Display → Filters**. Profiles capture your current filters, map position, zoom level, boundary visibility, and active map items — letting you quickly switch between different traffic views.

## In-App Updates

vTFMS checks for updates automatically. When a new version is available, you'll be prompted to download and install it. The app restarts automatically after the update is applied. You can also check manually via **Help → Check for Updates**.

## Keyboard Shortcuts

See the [Keyboard Shortcuts](Keyboard-Shortcuts) page for the full reference.

| Key | Action |
|---|---|
| W | Toggle weather radar |
| F | Toggle Display All Aircraft |
| D | Redraw display |
| B | Toggle boundaries |
| A | Toggle ARTCC boundaries |
| I | Reset to default CONUS view |
| M | Center map on mouse cursor |
| Z | Zoom in |
| U | Zoom out |
| X | Swap current/previous view |
| @ | Open Find Flight |
