# Smooth Path Simulation Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Make drawn polyline routes simulate realistic GPS movement with smooth interpolation, turn-based speed reduction, and random speed fluctuation.

**Architecture:** Modify the existing playback engine in `map.html`. Add interpolation functions that convert sparse OSRM route coordinates into dense simulation points spaced by 2-second travel distance. Turn detection adjusts point density so turns are slower. The existing play/pause/speed UI is reused as-is.

**Tech Stack:** JavaScript (Leaflet.js, OSRM routing), existing Flask backend unchanged.

---

### Task 1: Add global variable to collect OSRM route coordinates

**Files:**
- Modify: `src/templates/map.html:602` (after `var lineLatLngs = [];`)

**Step 1: Add the global variable**

After line 602 (`var lineLatLngs = [];`), add:

```javascript
var routeCoordinates = []; // Collected OSRM route coordinates for smooth playback
```

**Step 2: Verify no naming conflict**

Search the file for `routeCoordinates` — should only appear in the line you just added.

**Step 3: Commit**

```bash
git add src/templates/map.html
git commit -m "feat: add routeCoordinates global for OSRM coordinate collection"
```

---

### Task 2: Modify `calculateRoute()` to collect OSRM coordinates

**Files:**
- Modify: `src/templates/map.html:1250-1274` (`calculateRoute` function)

**Step 1: Update calculateRoute to store coordinates**

Replace the `calculateRoute` function (lines 1250-1274) with:

```javascript
function calculateRoute(startPoint, endPoint) {
    L.Routing.control({
        waypoints: [
            L.latLng(startPoint[0], startPoint[1]),
            L.latLng(endPoint[0], endPoint[1])
        ],
        routeWhileDragging: false,
        lineOptions: {
            styles: [{color: 'blue', opacity: 1, weight: 5}]
        },
        router: L.Routing.osrmv1({
            serviceUrl: 'https://routing.openstreetmap.de/routed-foot/route/v1/',
            profile: 'walking'
        }),
        show: false
    }).on('routesfound', function(e) {
        var route = e.routes[0];
        var coordinates = route.coordinates;
        // Store coordinates for smooth playback (as [lat, lng] arrays)
        coordinates.forEach(function(coord) {
            routeCoordinates.push([coord.lat, coord.lng]);
        });
        // Draw the polyline on the map
        var polyline = L.polyline(coordinates, {color: 'blue'}).addTo(drawnItems);
    }).addTo(drawnItems);
}
```

Key change: added `coordinates.forEach(...)` to push each OSRM coordinate into `routeCoordinates`.

**Step 2: Verify the change**

Draw a polyline on the map with 2+ points. Open browser console, type `routeCoordinates` — should contain an array of `[lat, lng]` pairs from the OSRM route.

**Step 3: Commit**

```bash
git add src/templates/map.html
git commit -m "feat: calculateRoute now collects OSRM coordinates into routeCoordinates"
```

---

### Task 3: Clear routeCoordinates when clearing polylines

**Files:**
- Modify: `src/templates/map.html:1278-1281` (`clearPolylines` function)

**Step 1: Add routeCoordinates reset**

Replace `clearPolylines` (lines 1278-1281) with:

```javascript
function clearPolylines() {
    drawnItems.clearLayers();
    lineLatLngs = [];
    routeCoordinates = []; // Clear collected route coordinates
}
```

**Step 2: Commit**

```bash
git add src/templates/map.html
git commit -m "fix: clear routeCoordinates when clearing polylines"
```

---

### Task 4: Add smooth simulation utility functions

**Files:**
- Modify: `src/templates/map.html` — insert after the existing `calculateTime` function (after line 1712)

**Step 1: Add the three new functions**

Insert after line 1712 (end of `calculateTime` function), before `simulateGPXPlayback`:

```javascript
// ============== Smooth Path Simulation ==============

const UPDATE_INTERVAL_S = 2; // seconds between position updates
const SPEED_FLUCTUATION = 0.05; // ±5% random speed variation
const TURN_THRESHOLDS = {
    gentle: { angle: 15, speedFactor: 0.7 },
    medium: { angle: 45, speedFactor: 0.4 },
    sharp:  { angle: 90, speedFactor: 0.2 }
};

// Calculate turn angle (in degrees) at point p2, given points p1 → p2 → p3
// Returns 0 for straight, up to 180 for U-turn
function calculateTurnAngle(p1, p2, p3) {
    const v1x = p1[1] - p2[1]; // lng difference
    const v1y = p1[0] - p2[0]; // lat difference
    const v2x = p3[1] - p2[1];
    const v2y = p3[0] - p2[0];

    const dot = v1x * v2x + v1y * v2y;
    const mag1 = Math.sqrt(v1x * v1x + v1y * v1y);
    const mag2 = Math.sqrt(v2x * v2x + v2y * v2y);

    if (mag1 === 0 || mag2 === 0) return 0;

    const cosAngle = Math.max(-1, Math.min(1, dot / (mag1 * mag2)));
    const angleRad = Math.acos(cosAngle);
    // Convert to turn angle: 0° = straight ahead (vectors opposite), 180° = U-turn
    return 180 - (angleRad * 180 / Math.PI);
}

// Get speed reduction factor based on turn angle
function getSpeedFactor(turnAngle) {
    if (turnAngle >= TURN_THRESHOLDS.sharp.angle) return TURN_THRESHOLDS.sharp.speedFactor;
    if (turnAngle >= TURN_THRESHOLDS.medium.angle) return TURN_THRESHOLDS.medium.speedFactor;
    if (turnAngle >= TURN_THRESHOLDS.gentle.angle) return TURN_THRESHOLDS.gentle.speedFactor;
    // Straight: apply small random fluctuation
    return 1.0 + (Math.random() * 2 - 1) * SPEED_FLUCTUATION;
}

// Interpolate a point along the segment from p1 to p2 at fraction t (0-1)
function lerpPoint(p1, p2, t) {
    return [
        p1[0] + (p2[0] - p1[0]) * t,
        p1[1] + (p2[1] - p1[1]) * t
    ];
}

// Build dense simulation points from route coordinates
// Returns array of [lat, lng] spaced so each pair is ~UPDATE_INTERVAL_S apart at the given velocity
function buildSimulationPoints(coords, velocity) {
    if (coords.length < 2) return coords.slice();

    const speed = {
        "walk": 6, "run": 12, "ride": 20, "drive": 50
    };
    // Support custom numeric speed (km/h)
    const baseSpeedKmh = typeof velocity === 'number' ? velocity :
        (speed[velocity] || parseFloat(velocity) || speed["walk"]);

    // Base distance per tick in km
    const baseDistPerTick = (baseSpeedKmh / 3600) * UPDATE_INTERVAL_S;

    // Pre-calculate turn angles for each point in the original route
    const turnAngles = new Array(coords.length).fill(0);
    for (let i = 1; i < coords.length - 1; i++) {
        turnAngles[i] = calculateTurnAngle(coords[i - 1], coords[i], coords[i + 1]);
    }

    const simPoints = [coords[0]]; // Start with first point
    let segIndex = 0; // Current segment index
    let segOffset = 0; // Distance already consumed on current segment (km)

    while (segIndex < coords.length - 1) {
        const segStart = coords[segIndex];
        const segEnd = coords[segIndex + 1];
        const segLen = calculateDistance(segStart[0], segStart[1], segEnd[0], segEnd[1]);

        if (segLen === 0) {
            segIndex++;
            segOffset = 0;
            continue;
        }

        // Determine speed factor based on nearby turn angles
        const turnAngle = Math.max(turnAngles[segIndex], turnAngles[segIndex + 1]);
        const factor = getSpeedFactor(turnAngle);
        const distThisTick = baseDistPerTick * factor;

        if (segOffset + distThisTick >= segLen) {
            // Move to next segment
            const remaining = segLen - segOffset;
            segIndex++;
            segOffset = distThisTick - remaining; // Carry over
            if (segIndex < coords.length) {
                simPoints.push(coords[segIndex]);
            }
        } else {
            // Interpolate within current segment
            segOffset += distThisTick;
            const t = segOffset / segLen;
            simPoints.push(lerpPoint(segStart, segEnd, t));
        }
    }

    // Ensure last point is included
    const lastCoord = coords[coords.length - 1];
    const lastSim = simPoints[simPoints.length - 1];
    if (lastSim[0] !== lastCoord[0] || lastSim[1] !== lastCoord[1]) {
        simPoints.push(lastCoord);
    }

    console.log(`Built ${simPoints.length} simulation points from ${coords.length} route coords (speed: ${baseSpeedKmh} km/h)`);
    return simPoints;
}

// ============== End Smooth Path Simulation ==============
```

**Step 2: Verify in browser console**

After loading the page, type `typeof buildSimulationPoints` — should return `"function"`.

**Step 3: Commit**

```bash
git add src/templates/map.html
git commit -m "feat: add smooth simulation functions (interpolation, turn detection, point builder)"
```

---

### Task 5: Modify playback to use smooth simulation points

**Files:**
- Modify: `src/templates/map.html:901-927` (play button onClick handler)

**Step 1: Update play button to build simulation points**

Replace the play button's onClick (lines 906-927) with:

```javascript
        onClick: function(btn, map) {
            console.log("play click");
            console.log("isPlaybackStopped: ", isPlaybackStopped);
            if (!isPlaybackStopped) {
                console.log("play if");
                return;
            }

            isPlaybackStopped = false;
            console.log("before playback");

            if (wasPlaybackPaused) {
                processNextPoint();
            } else {
                // If we have OSRM route coordinates, build smooth simulation points
                if (routeCoordinates.length >= 2) {
                    lineLatLngs = buildSimulationPoints(routeCoordinates, velocitySelect);
                    console.log("Using smooth simulation with " + lineLatLngs.length + " points");
                }
                playbackIndex = 0;
                processNextPoint();
            }

            btn.state('pause');
        }
```

Key change: before starting playback, if `routeCoordinates` has data, we replace `lineLatLngs` with dense interpolated points.

**Step 2: Commit**

```bash
git add src/templates/map.html
git commit -m "feat: play button uses buildSimulationPoints for smooth movement"
```

---

### Task 6: Make `processNextPoint` use fixed 2-second intervals

**Files:**
- Modify: `src/templates/map.html:1212-1248` (`processNextPoint` function)

**Step 1: Update processNextPoint**

Replace `processNextPoint` (lines 1212-1248) with:

```javascript
function processNextPoint() {
    console.log("process next point");
    console.log("Velocity is set to: ", velocitySelect);

    if (playbackIndex >= lineLatLngs.length || isPlaybackStopped) {
        isPlaybackInProgress = false;
        return;
    }

    const [lat, lng] = lineLatLngs[playbackIndex];
    console.log(`Processing point ${playbackIndex + 1} of ${lineLatLngs.length}: (${lat}, ${lng})`);

    if (!gpxMarker || !map.hasLayer(gpxMarker)) {
        gpxMarker = L.marker([lat, lng], { icon: orangeIcon }).addTo(drawnItems);
    } else {
        gpxMarker.setLatLng([lat, lng]);
    }

    setCoordinates(lat, lng);
    setLocationArrows();

    // If using smooth simulation (routeCoordinates populated), use fixed interval
    // Otherwise fall back to distance-based timing for GPX file playback
    let intervalMs;
    if (routeCoordinates.length >= 2) {
        intervalMs = UPDATE_INTERVAL_S * 1000; // Fixed 2-second intervals
        timeToNextPoint = UPDATE_INTERVAL_S;
    } else {
        const velocity = velocitySelect;
        const distance = playbackIndex > 0 ?
            calculateDistance(lineLatLngs[playbackIndex - 1][0], lineLatLngs[playbackIndex - 1][1], lat, lng) :
            0;
        timeToNextPoint = calculateTime(distance, velocity);
        intervalMs = timeToNextPoint * 1000;
    }

    console.log(`Time to next point: ${timeToNextPoint} seconds`);
    map.fire('playbackchange');

    setTimeout(() => {
        playbackIndex++;
        processNextPoint();
    }, intervalMs);
}
```

Key changes:
- When `routeCoordinates` has data → fixed 2-second interval (speed already baked into point spacing)
- When no route data (GPX file) → original distance-based timing preserved

**Step 2: Test end-to-end**

1. Open the app in browser
2. Enable drawing mode (pencil button)
3. Click 3+ points on the map to draw a route
4. Select a speed from the menu (e.g. Walk)
5. Click Play
6. Observe: marker should move smoothly along the blue route, slowing at turns

**Step 3: Commit**

```bash
git add src/templates/map.html
git commit -m "feat: processNextPoint uses fixed 2s intervals for smooth simulation"
```

---

### Task 7: Reset routeCoordinates on new drawing session

**Files:**
- Modify: `src/templates/map.html:978-992` (draw polyline button onClick)

**Step 1: Clear routeCoordinates when entering drawing mode**

In the draw polyline button's onClick (around line 978), add `routeCoordinates = [];` when entering drawing mode:

```javascript
        onClick: function(btn, map) {
            isDrawingMode = !isDrawingMode;

            if (isDrawingMode) {
                routeCoordinates = []; // Clear previous route data
                lineLatLngs = []; // Clear previous waypoints
                map.on('click', handleMapClick);
                btn.button.innerHTML = '<i class="lni lni-pencil"></i>';
                btn.button.classList.add('active');
                map.getContainer().style.cursor = 'crosshair';
            } else {
                map.off('click', handleMapClick);
                btn.button.innerHTML = '<i class="lni lni-travel"></i>';
                btn.button.classList.remove('active');
                map.getContainer().style.cursor = '';
            }
        }
```

**Step 2: Commit**

```bash
git add src/templates/map.html
git commit -m "fix: reset routeCoordinates and lineLatLngs when starting new drawing"
```

---

### Summary of all changes

| Task | What | Lines |
|------|------|-------|
| 1 | Add `routeCoordinates` global | ~602 |
| 2 | `calculateRoute()` collects OSRM coords | 1250-1274 |
| 3 | `clearPolylines()` resets routeCoordinates | 1278-1281 |
| 4 | Add `calculateTurnAngle`, `getSpeedFactor`, `lerpPoint`, `buildSimulationPoints` | after 1712 |
| 5 | Play button builds simulation points | 906-927 |
| 6 | `processNextPoint` uses fixed 2s intervals | 1212-1248 |
| 7 | Reset data on new drawing session | 978-992 |

All changes in **one file**: `src/templates/map.html`. Backend unchanged.
