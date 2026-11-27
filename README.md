# US Wildfire Map

Pulls the "USA Wildfire Activity" layer from Esri's ArcGIS Living Atlas and draws it on an interactive Folium map: each fire's perimeter, and a marker at its centre that shows its name when clicked.

## How it works

- Connects to ArcGIS Online anonymously with the ArcGIS API for Python, finds the layer by search and reads every feature.
- Keeps each incident's name, discovery date, daily acres and shape, and converts them to a GeoPandas frame to find each fire's centre.
- Draws perimeters in red and centres in blue, and saves the map to `wildland_fires_map.html`.

## Run it

```bash
pip install arcgis geopandas pandas folium matplotlib
jupyter notebook Wildfires_visualize.ipynb
```

The layer is live, so each run maps the fires active at that moment. `wildland_fires_map.html` is the map from my run in June 2024.
