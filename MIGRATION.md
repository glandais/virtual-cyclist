# Migrating from `@glandais/virtual-cyclist` to vcyclist

`@glandais/virtual-cyclist` is deprecated. Its replacement is
[vcyclist](https://github.com/glandais/vcyclist), a Kotlin Multiplatform port of this library that is
published on npm as [`@glandais/vcyclist-engine`](https://www.npmjs.com/package/@glandais/vcyclist-engine).

The physics model is the same one, with corrections and additions. The API is not: classes are
replaced by functions over an opaque `Path`. A few things have no equivalent, so read
[What is missing](#what-is-missing) first if you implement your own providers or edit paths point by
point.

Every TypeScript block marked _after_ was type-checked in strict mode against
`@glandais/vcyclist-engine` and `@glandais/vcyclist-elevation` 6.15.0, and run on the sample files in
[`gpx/`](gpx).

## Install

```bash
npm uninstall @glandais/virtual-cyclist
npm install @glandais/vcyclist-engine
# only if you query elevations without running the engine:
npm install @glandais/vcyclist-elevation
```

- **License**: vcyclist is Apache-2.0; this library is MIT.
- **Node.js**: vcyclist runs on Node 18 and later without a DOM. Remove the `jsdom` / `DOMParser` shim
  you may have added for `GPXParser`: a global `DOMParser` without a global `Node` makes
  `parseGpx` fail with `ReferenceError: Node is not defined`.
- **Formats**: ESM and CommonJS. There is no single-file minified (IIFE) build.

## Quick start

Before:

```typescript
import { Enhancer, GPXParser, GPXWriter } from '@glandais/virtual-cyclist';

export async function virtualize(xml: string): Promise<string> {
    const path = GPXParser.parse(xml).tracks[0];
    const out = await Enhancer.enhanceCourseDefault(path);
    console.log(out.getPointCount(), out.getTotalDistance(), out.getTotalElevationGain());
    return GPXWriter.writeFromPath(out);
}
```

After:

```typescript
import {
    enhance,
    parseGpx,
    pathReportedElevationGain,
    pathSize,
    pathTotalDistance,
    writeGpxAt,
} from '@glandais/vcyclist-engine';

export async function virtualize(xml: string): Promise<string> {
    const path = parseGpx(xml);
    const out = await enhance(path, {
        fixElevation: true,
        demSource: 'mapterhorn', // the tiles virtual-cyclist reads
        computeOnePointPerSecond: true,
        simplifyEnabled: true,
    });
    console.log(pathSize(out), pathTotalDistance(out), pathReportedElevationGain(out));
    return writeGpxAt(out, Date.now());
}
```

**The defaults are different.** `enhance(path, null)` runs the simulation only: no elevation
correction, no 1 Hz resampling, no simplification. `enhanceCourseDefault` did all three.

## Configuring the rider, bike, wind and power

Before:

```typescript
import {
    aeroProviderConstant,
    Bike,
    Cyclist,
    Enhancer,
    Path,
    PowerProviderConstant,
    rhoProviderEstimate,
    WindProviderConstant,
} from '@glandais/virtual-cyclist';

export function ride(path: Path): Promise<Path> {
    return Enhancer.enhanceCourse(
        {
            path,
            cyclist: new Cyclist(75, 0.4, 0.7, 0.5, 35, 90),
            bike: new Bike(0.004, 0.05, 0.07, 0.35, 0.976),
            rhoProvider: rhoProviderEstimate,
            aeroProvider: aeroProviderConstant,
            windProvider: new WindProviderConstant({ windSpeed: 5, windDirection: Math.PI / 2 }),
            cyclistPowerProvider: new PowerProviderConstant(250, false),
        },
        { fixElevation: false, simplifyPath: { enable: false } }
    );
}
```

After:

```typescript
import { enhanceWithCourse, type Path } from '@glandais/vcyclist-engine';

export function ride(path: Path): Promise<Path> {
    return enhanceWithCourse(
        path,
        {
            massKg: 75,
            maxBrakeG: 0.4,
            cd: 0.7,
            frontalAreaM2: 0.5,
            maxLeanAngleDeg: 35,
            maxSpeedKmH: 90,
        },
        {
            crr: 0.004,
            inertiaFront: 0.05,
            inertiaRear: 0.07,
            wheelRadiusM: 0.35,
            efficiency: 0.976,
        },
        { windSpeed: 5, windDirection: 90 }, // degrees, not radians
        { type: 'constant', power: 250 },
        { computeOnePointPerSecond: true }
    );
}
```

- Any argument after `path` can be `null` for the engine defaults, which are the same as here (80 kg,
  280 W, 0.4 g…). When you do pass a cyclist or a bike, all the fields above are required.
- **`windDirection` is in degrees.** The convention is otherwise unchanged: `0` is north, `90` is
  east, and in both libraries the angle acts as the direction the wind blows _toward_ (`0` pushes a
  rider heading north).
- An unknown key throws synchronously, at the call, instead of being ignored.

### Options

| `EnhanceOptions`             | `EnhanceOptionsDto`                                   | Default before → after |
| ---------------------------- | ----------------------------------------------------- | ---------------------- |
| `fixElevation`               | `fixElevation` (source: `demSource`, zoom: `demZoom`) | `true` → `false`       |
| `computeMaxSpeeds`           | `computeMaxSpeeds`                                    | `true` → `true`        |
| `virtualizeTrack`            | `virtualizeTrack`                                     | `true` → `true`        |
| `computeOnePointPerSecond`   | `computeOnePointPerSecond`                            | `true` → `false`       |
| `simplifyPath.enable`        | `simplifyEnabled`                                     | `true` → `false`       |
| `simplifyPath.tolerance`     | `simplifyToleranceM`                                  | 10 → 10                |
| `simplifyPath.zExaggeration` | `simplifyZExaggeration`                               | 3 → 3                  |
| `startTime`                  | none: pass it to `writeGpxAt` or `pathToFit`          | now → starts at 0      |

### Providers

| virtual-cyclist                   | vcyclist                                                                                                                                                |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `new PowerProviderConstant(w, h)` | `{ type: 'constant', power: w, useHarmonics: h }`                                                                                                       |
| `powerProviderFromData`           | `{ type: 'from_data' }`                                                                                                                                 |
| `PowerProviderConstantWithTiring` | `{ type: 'durability' }` or `'critical-power'`, which model fatigue differently: they depend on the work done above critical power, not on elapsed time |
| `new WindProviderConstant(wind)`  | `{ windSpeed, windDirection }`, in degrees                                                                                                              |
| `windProviderNone`                | `null`                                                                                                                                                  |
| `rhoProviderEstimate`             | always used                                                                                                                                             |
| `rhoProviderDefault`              | none                                                                                                                                                    |
| `aeroProviderConstant`            | always used, from `cd` and `frontalAreaM2`                                                                                                              |
| your own provider                 | none, except for [power](#building-a-path-and-custom-power)                                                                                             |

## Reading a path

`Path` has no methods in vcyclist: pass it to functions.

| virtual-cyclist                                    | vcyclist                                                            |
| -------------------------------------------------- | ------------------------------------------------------------------- |
| `GPXParser.parse(xml).tracks`                      | `parseGpxTracksOnly(xml)`; `parseGpxTracks` adds the `<rte>` routes |
| `path.length`, `getPointCount()`                   | `pathSize(path)`                                                    |
| `getTotalDistance()`                               | `pathTotalDistance(path)`                                           |
| `getTotalElevationGain()` / `Loss()`               | `pathElevationGain(path)` / `pathElevationLoss(path)`               |
| `getLatitudeDeg(i)` / `getLongitudeDeg(i)`         | `pathLatitudeDeg(path, i)` / `pathLongitudeDeg(path, i)`            |
| `getSpeed(i)`, `getPAero(i)`, any generated getter | `getField(path, i, 'speed')`, `getField(path, i, 'pAero')`          |
| `GPXWriter.writeFromPath(path)`                    | `writeGpxAt(path, startMs)` or `writeGpx(path)`                     |
| `GPXWriter.write({ tracks })`                      | `writeGpxTracks(paths)`                                             |

Field names and units are unchanged: `time` is in milliseconds, `elapsed` and `dt` in seconds, angles
in radians. `fieldDefinitions()` lists them.

```typescript
import {
    getField,
    pathLatitudeDeg,
    pathLongitudeDeg,
    pathSize,
    type Path,
} from '@glandais/vcyclist-engine';

export function readPoints(path: Path) {
    return Array.from({ length: pathSize(path) }, (_, i) => ({
        lat: pathLatitudeDeg(path, i),
        lon: pathLongitudeDeg(path, i),
        elevation: getField(path, i, 'elevation'),
        distance: getField(path, i, 'distance'),
        speedKmH: getField(path, i, 'speed') * 3.6,
        power: getField(path, i, 'pComputedPower'),
        elapsedS: getField(path, i, 'elapsed'),
    }));
}
```

`getBounds()`, `getMinElevation()` and `getMaxElevation()` have no equivalent. Compute them (`getBounds()`
returned radians, this returns degrees):

```typescript
import {
    getField,
    pathLatitudeDeg,
    pathLongitudeDeg,
    pathSize,
    type Path,
} from '@glandais/vcyclist-engine';

export function bounds(path: Path) {
    const b = {
        minLat: 90,
        maxLat: -90,
        minLon: 180,
        maxLon: -180,
        minEle: Infinity,
        maxEle: -Infinity,
    };
    for (let i = 0; i < pathSize(path); i++) {
        const lat = pathLatitudeDeg(path, i);
        const lon = pathLongitudeDeg(path, i);
        const ele = getField(path, i, 'elevation');
        b.minLat = Math.min(b.minLat, lat);
        b.maxLat = Math.max(b.maxLat, lat);
        b.minLon = Math.min(b.minLon, lon);
        b.maxLon = Math.max(b.maxLon, lon);
        // a point without <ele> is NaN, and Math.min would keep it
        if (!Number.isNaN(ele)) {
            b.minEle = Math.min(b.minEle, ele);
            b.maxEle = Math.max(b.maxEle, ele);
        }
    }
    return b;
}
```

## Building a path, and custom power

A `Path` cannot be created or edited from JavaScript: there is no `addPoint`, `setField` or
constructor. Go through GPX. The same trick replaces a custom `CyclistPowerProvider`, as long as the
power depends on the position only: write it in `<power>` and replay it with `from_data`.

```typescript
import { enhanceWithCourse, parseGpx, type Path } from '@glandais/vcyclist-engine';

export interface InputPoint {
    lat: number; // degrees
    lon: number; // degrees
    ele: number;
    power?: number;
}

export function pathFromPoints(points: InputPoint[]): Path {
    const trkpts = points.map(p => {
        const power =
            p.power === undefined ? '' : `<extensions><power>${p.power}</power></extensions>`;
        return `<trkpt lat="${p.lat}" lon="${p.lon}"><ele>${p.ele}</ele>${power}</trkpt>`;
    });
    return parseGpx(
        `<?xml version="1.0" encoding="UTF-8"?>
<gpx version="1.1" creator="my-app" xmlns="http://www.topografix.com/GPX/1/1"><trk><trkseg>${trkpts.join('')}</trkseg></trk></gpx>`
    );
}

export function rideWithCustomPower(
    points: InputPoint[],
    powerAt: (point: InputPoint, index: number) => number
): Promise<Path> {
    const path = pathFromPoints(points.map((p, i) => ({ ...p, power: powerAt(p, i) })));
    return enhanceWithCourse(path, null, null, null, { type: 'from_data' }, null);
}
```

## Dates, GPX and FIT export

A simulated path starts at time 0. With `writeGpx`, the timestamps are therefore in 1970: use
`writeGpxAt`. As in `GPXWriter`, `<power>` holds the power of the source file by default; pass
`'computed'` for the simulated one. FIT export is new.

```typescript
import { pathToFit, writeGpxAt, type Path } from '@glandais/vcyclist-engine';

export function exportRide(path: Path, start: Date) {
    return {
        gpx: writeGpxAt(path, start.getTime(), true, 'computed', 'My ride'),
        fit: pathToFit(path, 'My ride', start.getTime()), // Int8Array
    };
}
```

## Running one step only

`PointPerSecond`, `PointPerDistance`, `DouglasPeucker`, `MaxSpeedComputer`, `VirtualizeService` and
`Elevation` are not exported one by one. Switch the pipeline steps instead. The pipeline always
resamples to 1–2 m and smooths elevations, even with every option off.

```typescript
import { enhance, type Path } from '@glandais/vcyclist-engine';

/** Elevation correction, smoothing and simplification, with no simulated ride. */
export function cleanPath(path: Path): Promise<Path> {
    return enhance(path, {
        fixElevation: true,
        demSource: 'mapterhorn',
        computeMaxSpeeds: false,
        virtualizeTrack: false,
        simplifyEnabled: true,
        simplifyToleranceM: 10,
        simplifyZExaggeration: 3,
    });
}
```

For elevations alone, use `@glandais/vcyclist-elevation`:

```typescript
import { getElevationsAlong, newElevationProvider } from '@glandais/vcyclist-elevation';

const provider = newElevationProvider({ source: 'mapterhorn' });

export function elevationProfile(points: { latitude: number; longitude: number }[]) {
    return getElevationsAlong(provider, points, {
        step: 30,
        smoothingOptions: { enabled: true, windowSize: 150 },
    });
}
```

## Results will change a little

Ride times on the sample files, default rider, no elevation correction, 1 Hz, no simplification:

| File          | Distance | virtual-cyclist 1.3.2 | vcyclist 6.15.0 | vcyclist, two additions off |
| ------------- | -------- | --------------------- | --------------- | --------------------------- |
| `stelvio.gpx` | 3.6 km   | 575 s                 | 593 s           | 577 s                       |
| `strava.gpx`  | 21 km    | 2882 s                | 2898 s          | 2883 s                      |
| `sample.gpx`  | 130 km   | 19168 s               | 19507 s         | 19174 s                     |

Most of the difference comes from two additions: the rider stops pedalling when the bike leans more
than 20°, and turn radii are estimated differently. To get close to the old figures, set
`maxPedalingLeanAngleDeg: 90` in the bike and `curvatureEnabled: false` in the options.

Elevation gain also has two values now. `pathElevationGain` is the plain sum that
`getTotalElevationGain()` returned. `pathReportedElevationGain` ignores small oscillations and is
measured before the physics smoothing; show that one to people.

With `fixElevation: true`, the default source is IGN LiDAR HD in France and Mapterhorn elsewhere, and
bridges and tunnels are corrected. `demSource: 'mapterhorn'` brings back the previous source.

## What is missing

Not available from JavaScript in vcyclist 6.15.0:

- your own wind, air density or aerodynamics provider: wind is constant over the ride, and density
  always follows altitude;
- a power provider that depends on the state of the simulation (speed, elapsed time);
- creating or editing a `Path` in memory, and calling the pipeline steps one by one;
- track and document names: `parseGpx` does not return them, so read them from the XML if you need
  them, and pass them back to `writeGpxAt` or `writeGpxTracks`;
- `Logger`, `Vector3D`, `EcefConverter`, `toRadians`, `toDegrees` and the physical constants.

The providers, `Path` and pipeline steps do exist in the Kotlin/JVM API. If one of these blocks you,
[open an issue](https://github.com/glandais/vcyclist/issues) on vcyclist.

What you gain: FIT, CSV and JSON export, climb detection, wet roads, fatigue models, racing line,
routes and waypoints. See the
[JavaScript guide](https://github.com/glandais/vcyclist/blob/develop/docs/guides/using-from-javascript.md).
