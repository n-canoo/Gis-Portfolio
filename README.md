# Norbert Cano — GIS Portfolio

Geospatial analysis, raster modeling, and cartography using QGIS. Focused on energy/oil & gas infrastructure, environmental hazard mapping, and site suitability.

---
## 1. Oil & Gas Infrastructure & Well Density — Ellis County, Kansas

![Oil & Gas Infrastructure and Well Density Map - Ellis County, KS](ellis-county-oil-gas-map/EllisCounty_OilGas_Layout.png)

* **Goal:** Map active, plugged, permitted, and injection/SWD oil and gas wells across Ellis County, KS alongside a PLSS section-level density analysis (0–131 wells/sq. mi.).
* **Coordinate Reference System:** EPSG:26914 (NAD83 / UTM Zone 14N)
* **Tools Used:** QGIS (Print Layout, Count Points in Polygon, categorized & graduated symbology)
* **Data Sources:** Kansas Geological Survey (KGS), U.S. Census TIGER/Line (2026), KDOT/DASC
* **[View Full Project Details & High-Res PDF](ellis-county-oil-gas-map/)**

---
## 2. Landslide Susceptibility Model — Hood River County, Oregon

![Landslide Susceptibility Map of Hood River County, Oregon](HoodRiver_Landslide.png)

* **Goal:** Identify landslide-prone zones across Hood River County by combining terrain, geology, and climate factors.
* **Methodology:** Weighted Multi-Criteria Decision Analysis (MCDA) in QGIS (`EPSG:26910`, NAD83 / UTM Zone 10N, 10 m grid) combining:
  * **Slope:** 40%
  * **Geology:** 35%
  * **Precipitation:** 25%
* **Classification:** Equal Interval (5 classes, 1.35–4.50).
* **Validation (DOGAMI SLIDO, n = 153 historical landslides):**
  * Very Low: 36 (23.5%)
  * Low: 55 (35.9%)
  * Moderate: 43 (28.1%)
  * High + Very High: 19 (12.4%)
* **Data Sources:** USGS DEM, SGMC Geology, PRISM Climate Data, DOGAMI SLIDO Landslide Inventory.
* **Tools Used:** QGIS (Raster Calculator, Reclassify, Print Layout, HTML styling)
---
