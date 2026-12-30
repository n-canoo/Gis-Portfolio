# Norbert Cano — GIS Portfolio

Geospatial analysis, raster modeling, and cartography using QGIS. Focused on environmental hazard mapping, site suitability, and energy/oil & gas infrastructure.

---

## 1. Landslide Susceptibility Model — Hood River County, Oregon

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
*Featured Cartography: [Ellis County Oil & Gas Infrastructure & Well Density Map](https://github.com/n-canoo/ellis-county-oil-gas-map)*
