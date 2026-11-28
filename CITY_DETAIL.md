# Bangkok Rail Atlas — detailed city view

The illustrated 3D layer covers the Old Town/Thonburi riverfront and the Siam–Lumphini area. It appears at close zooms in these areas. The broader network uses the standard OpenFreeMap basemap and building layer. Coverage reflects the available mapping, so some structures and street fixtures are absent.

## Sources and method

- Building footprints, levels, explicitly mapped heights, trees, lamp nodes, lane counts, and roads tagged as lit: [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), snapshot retrieved 28 November 2026 via the OpenStreetMap API. ODbL 1.0.
- Old Town footprints and interpreted heritage heights: N. Arkara (2026), [Rattanakosin detail layer and Hero monuments](https://bkk.nonarkara.org/datasets), BKKx. OSM-derived footprints under ODbL 1.0. The monument parts use published dimensional envelopes with interpreted intermediate tiers. BKKx lists the original sources and conflicting figures for Wat Arun.
- Height estimates where locally mapped figures are missing: [Google Research Open Buildings 2.5D Temporal v1](https://developers.google.com/earth-engine/datasets/catalog/GOOGLE_Research_open-buildings-temporal_v1), 2023, using Copernicus Sentinel-2 imagery. This project uses the Open Database License option. The estimates have an effective resolution of about 4 m and a 100 m cap. We sample nearby pixels only when the inferred building presence supports doing so. Explicit OSM heights can exceed the raster cap. Other gaps use approximate heights by building type.
- Roof geometry and glass, tile, and window patterns are rendered from mapped geometry and illustrative rules. Street lamps are modeled at mapped points or at approximate intervals beside mapped lit roads. The displayed fittings, building windows, lane markings, and pools of light are illustrative. Lights do not indicate current operating condition.

The modified city detail database is available under [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) in the `cityDetailData` JSON script element of [index.html](index.html). A building row contains footprint rings in longitude/latitude, top and base heights in metres, style, colour variation, optional roof direction/rise/profile, and any explicit wall and roof colours. A lamp row contains longitude, latitude, height, and either an approximate road-facing direction in radians or null for a mapped lamp node.

Google Earth was consulted visually for the Wat Arun riverfront. The Earth and Street View imagery itself is available on [Google Earth](https://earth.google.com/web/search/Wat%20Arun%20Bangkok).

## Illustrated Old Town

[Small SF's production notes](https://smallsf.com/about) informed the process. The Atlas renders its own Bangkok map and buildings from public data at a fixed orthographic angle of 45°. Two raw, overlapping renders span the Wat Arun riverfront, Grand Palace, Wat Pho and Sanam Chai. The image generator redraws each render as a painted architectural plate. The rendered and painted images are digitally aligned, and one low difference cut joins the overlap with a narrow 14-pixel feather. The river, roads and large building shapes are position references. The model may reinterpret small roofs, vegetation and architectural details.

Station markers, timetable based train animation and modelled streetlight glows are projected from independent geographic data, outside the illustrated image. An approximate depth image from the original render is used to dim vehicles behind above-ground structures. The Blue Line in this part of town runs underground, so its trains appear as translucent markers. Streetlight colours and times of illumination are illustrative.

The artwork covers Old Town only. Choose **Rail map** for geographic navigation throughout the network, route directions, cameras and the full night view. The illustrated layer is a fixed angle view and supports dragging, zooming and keyboard controls.
