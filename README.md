# Seismicity of Venezuela, 1990–2026

![Seismicity map of Venezuela](Mapa%20Sismos%20Vzla%20listo.png)

Map of earthquakes with magnitude ≥ 4.5 (1990–2026) in Venezuela and the surrounding region, overlaid with active faults. My first seismic mapping project, built in QGIS.

## Data
- Earthquakes: [USGS Earthquake Catalog](https://earthquake.usgs.gov/earthquakes/search/), M ≥ 4.5, 1990–2026.
- Active faults: [GEM Global Active Faults Database](https://github.com/GEMScienceTools/gem-global-active-faults).
- Basemap: © OpenStreetMap contributors.

## Method
1. Downloaded the USGS catalog (CSV) and loaded it in QGIS.
2. Filtered events to M ≥ 4.5 and classified them by magnitude.
3. Clipped the GEM fault layer to the extent of the earthquake data.
4. Designed the layout (title, legend, scale bar, north arrow, sources) and exported it to PNG.

## Interpretation
Three areas stand out: (1) eastern Venezuela and the Paria–Trinidad area, where the densest offshore cluster appears; (2) the Andes and the eastern foothills of the Colombian Eastern Cordillera, with a very dense cluster in Santander, Colombia; and (3) a discontinuous belt along the northern coast of Venezuela. As expected, the epicenters coincide with major active fault systems of the Caribbean–South American plate boundary region, such as the Boconó, Oca–Ancón, San Sebastián and El Pilar fault systems. This map shows spatial coincidence only; it does not by itself prove which fault generated each earthquake.

## Notes
Fault traces come from a regional compilation and are generalized; some segments may be simplified or inferred.

## Tools
QGIS
