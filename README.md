# LA28 Olympic Venue Geospatial Surface Temperature Analysis

![Photo: Frederic J. Brown / AFP via Getty Images](images/heat.webp)
*Photo: Frederic J. Brown / AFP via Getty Images*
## About

This project examines how surface temperatures around LA28 Olympic venues compare to the Los Angeles urban area as a whole on a clear summer day, using Landsat thermal imagery from August 21st, 2026.

Highlights of this Analysis:

- Searched the Microsoft Planetary Computer STAC catalog for Landsat Collection 2 Level-2 scenes over the LA urban area, and selected a relevant scene
- Accessed the thermal band (`lwir11`) as an `xarray.DataArray`, applied the scale and offset from the STAC metadata to convert raw values to degrees Celsius, and clipped the raster to the LA urban area boundary
- Calculated the mean surface temperature within a 500 m buffer of each venue and took its difference from the urban-wide mean
- Visualized the results as a sorted bar chart of differences and a map of venues colored by difference over a satellite basemap

## Repository Structure

```
LA28-HeatAnalysis
├── LA28_Spatial_Heat_Analysis.ipynb
├── README.md
├── data/
│   ├── la28-facilities.csv
│   └── tl_2026_us_uac20/
└── images/
    └── heat.webp
```

The `data/` folder is not included in this repository because it is listed in `.gitignore`.

## Data

**Landsat Collection 2 Level-2 surface temperature.** Accessed through the Microsoft Planetary Computer STAC catalog, collection `landsat-c2-l2`. The `lwir11` asset holds surface temperature.

**Los Angeles urban area boundary.** The 2026 TIGER/Line shapefile of Census urban areas from the US Census Bureau, filtered to `Los Angeles--Long Beach--Anaheim, CA`.

**LA28 facility locations.** `la28-facilities.csv` from the EDS-220 course data directory, containing 19 LA28 Olympic Sports venues with approximate coordinates. 

## References

Microsoft Planetary Computer. (2026). *Landsat Collection 2 Level-2* [Data set]. https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2. Accessed December 5, 2026.

U.S. Geological Survey. (2026). *Landsat Collection 2 Level-2 science products* [Data set]. https://www.usgs.gov/landsat-missions/landsat-collection-2-level-2-science-products. Accessed December 5, 2026.

U.S. Census Bureau. (2026). *TIGER/Line shapefiles: Urban areas* [Data set]. https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.html. Accessed December 6, 2026.

Bren School of Environmental Science & Management. (2026). *EDS 220: Working with environmental datasets* [Course materials]. University of California, Santa Barbara. https://meds-eds-220.github.io/MEDS-eds-220-course. Accessed December 5, 2026.