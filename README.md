# Berlin Sun Map

Berlin Sun Map is an open-source web map for finding sunny places to walk, sit, and spend time outdoors in Berlin, when possible. It combines a 3D map with the current and upcoming position of the sun to explore how sunlight moves through the city. The goal is to enable users to get as much sunlight as possible, by showing where the sun is hitting at street-level in real time and over the next few hours.
The project is an early prototype.

## Current features

- Berlin-focused MapLibre map using [OpenFreeMap](https://openfreemap.org/).
- 3D building extrusion from the map's building vector tiles.
- Street names without points-of-interest or parking symbols.
- Current sun altitude and compass direction calculated with
  [SunCalc](https://github.com/mourner/suncalc).
- A camera-aware sun marker shown in the sky when it is above the horizon and
  within the map view.
- Map darkening that follows the sun's altitude through sunset, night, and dawn.
- Approximate building shadows based on visible building footprints, heights,
  sun altitude, and sun direction.
- Map rotation, pitch, zoom, and pan controls.

## How the current shadow model works

The prototype uses building footprints and height attributes available in the
visible OpenFreeMap vector tiles. SunCalc provides azimuth clockwise from north
and altitude in degrees. For each building, the app estimates shadow length
using:

```text
shadow length = building height / tan(sun altitude)
```

It then projects the outer footprint away from the sun and draws both the
projected footprint and connecting wall surfaces as a semi-transparent overlay.
Only these geometry-based shadows indicate shade on the map; the visualization
does not mark an entire screen region as sunny. This is useful for exploring
the concept, but it is not yet a precise street-level exposure model. It does
not currently account for detailed roof geometry, occlusion between buildings,
or trees.

The sky marker is positioned from the sun's azimuth and altitude relative to the
map camera, so rotating or pitching the map changes where it appears on screen.
It disappears when the sun is below the horizon, outside the camera view, or
covered by a rendered building. The marker is a visual direction indicator,
not a ray-traced sun disk or atmosphere simulation. The current shadow overlay
is a footprint extrusion approximation, not per-pixel raycasting; accurate
street-level visibility requires more detailed geometry and a ray-based
analysis or renderer.

## Development

### Requirements

- Node.js 22.18 or newer, or Node.js 24.12 or newer.
- An internet connection for OpenFreeMap styles and vector tiles.

### Setup

```sh
cd berlin-sun-map
npm install
npm run dev
```

Open the local URL printed by Vite, normally
`http://localhost:5173/`.

### Validation

```sh
npm run type-check
npm run build
```

## Technology

- [Vue 3](https://vuejs.org/)
- [TypeScript](https://www.typescriptlang.org/)
- [Vite](https://vite.dev/)
- [MapLibre GL JS](https://maplibre.org/)
- [OpenFreeMap](https://openfreemap.org/)
- [SunCalc](https://github.com/mourner/suncalc)

## Roadmap

### Sunlight controls

- Add a time slider and date picker for exploring the day.
- Show sunrise, sunset, golden hour, and nighttime states.
- Compare sunlight conditions at several times or across a full day.
- Let users choose a location in Berlin and inspect its sun exposure.

### More accurate buildings and shadows

- Integrate Berlin's official
  [LoD2 building models](https://www.berlin.de/sen/sbw/planung/geoinformation/).
- Build a preprocessing pipeline for Geoportal Berlin/FIS-Broker data.
- Convert the detailed dataset into efficient vector tiles, potentially using
  [Tippecanoe](https://github.com/mapbox/tippecanoe).
- Use more accurate building footprints, heights, wall surfaces, and roof
  shapes.
- Fine-tune shadow geometry for sloped roofs, roof ridges, setbacks, and
  elevated building sections.
- Account for buildings blocking sunlight from other buildings.
- Render a clearer sunlit/shaded suitability layer for streets, courtyards,
  parks, and public spaces.

### Trees and urban features

- Add Berlin tree data where open datasets and licensing permit.
- Model tree crowns and approximate seasonal shadow coverage.
- Account for tree height, canopy size, and deciduous versus evergreen trees.
- Add other relevant obstacles such as awnings, bridges, and large structures.

### User experience

- Add explanations and legends for sun direction, altitude, and shadows.
- Improve mobile touch controls and responsive layout.
- Add search and place lookup for Berlin streets and landmarks.
- Let users save or share a location and time.
- Add accessibility improvements, including color-safe overlays and keyboard
  controls.

## Data and accuracy

Map data, building data, and sunlight calculations have different sources and
different levels of accuracy. The current map should be treated as an
exploratory visualization rather than a guarantee that a particular street or
seat will be sunny.

Future releases will document dataset versions, processing steps, attribution,
and known limitations more precisely as additional official Berlin data is
integrated.