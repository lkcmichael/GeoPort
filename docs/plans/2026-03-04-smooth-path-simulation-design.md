# Smooth Path Simulation Design

## Goal
Draw a route on the map, select movement mode, and simulate realistic GPS movement along the path with smooth interpolation and turn-based speed adjustment.

## Current State
- Polyline drawing exists (`handleMapClick` + OSRM routing) but only draws on map
- GPX playback exists (`processNextPoint`) but moves point-to-point with long gaps
- Speed selection menu exists (walk/run/ride/drive/custom)
- These features are disconnected

## Design: Improve Existing Playback Engine (Approach A)

### Flow
1. User draws route via polyline mode (existing)
2. OSRM calculates actual street-based route (existing)
3. **NEW**: Collect all OSRM route coordinates into `routeCoordinates[]`
4. User clicks Play → selects speed
5. **NEW**: `buildSimulationPoints()` generates dense interpolated points
6. **NEW**: Points spaced by distance traveled in 2 seconds at selected speed
7. **NEW**: Turn detection adjusts point density (closer points = slower movement)
8. Playback sends one point every 2 seconds to iOS device

### Interpolation Logic
- Calculate distance per tick: `speed_km_h / 3600 * 2` (km per 2 seconds)
- Walk (6 km/h) → ~3.33m per tick
- Run (12 km/h) → ~6.67m per tick
- Ride (20 km/h) → ~11.11m per tick
- Drive (50 km/h) → ~27.78m per tick
- Walk along OSRM route segments, inserting a point every `distance_per_tick` meters

### Turn Detection & Speed Reduction
Calculate angle between consecutive segments (3-point angle):
- Straight (< 15°): maintain speed ± 5% random fluctuation
- Gentle turn (15°-45°): reduce to 70% speed
- Medium turn (45°-90°): reduce to 40% speed
- Sharp turn (> 90°): reduce to 20% speed

Implementation: at turn points, reduce `distance_per_tick` proportionally → denser points → slower movement with constant 2-second interval.

### Random Speed Fluctuation
- On straight segments: ±5% random variation on distance_per_tick
- Makes movement look more natural/human

### Files to Modify
**`src/templates/map.html` only** — backend unchanged

New functions:
- `interpolateRoute(coordinates, velocity)` — equal-distance interpolation
- `calculateTurnAngle(p1, p2, p3)` — angle between three points
- `buildSimulationPoints(routeCoords, velocity)` — combines interpolation + turn slowdown + random fluctuation

Modified functions:
- `handleMapClick()` — store OSRM route coordinates (currently only draws polyline)
- `calculateRoute()` — collect coordinates from `routesfound` event into global array
- Play button `onClick` — use interpolated points instead of raw `lineLatLngs`

### Unchanged
- Speed selection menu (Walk/Run/Ride/Drive/Custom)
- Play/Pause button logic
- GPX file loading behavior
- Backend `/set_location` endpoint
- All device connection logic

### Update Frequency
- 1 position update every 2 seconds to iOS device
- Map marker updates at same frequency

### Constants
```javascript
const UPDATE_INTERVAL_MS = 2000;  // 2 seconds
const SPEED_FLUCTUATION = 0.05;   // ±5%
const TURN_THRESHOLDS = {
    gentle: { angle: 15, speedFactor: 0.7 },
    medium: { angle: 45, speedFactor: 0.4 },
    sharp:  { angle: 90, speedFactor: 0.2 }
};
```
