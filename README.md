# Eberswalde-LiDAR-Canopy-Assessment
Forest canopy structure assessment using airborne LiDAR, Vegetation Watch and QGIS
# LiDAR-Based Forest Canopy Cover Assessment

### Eberswalde, Brandenburg, Germany
![LiDAR-Based Forest Canopy Cover Assessment](./Eberswalde_LiDAR_Canopy_Assessment.png..png)

## Project Overview

This project demonstrates the application of airborne LiDAR technology for forest canopy structure assessment using **Vegetation Watch**, a geospatial forest monitoring software project I am developing, in combination with QGIS 3.44.15.

The study investigates vegetation height distribution and estimated canopy cover within a four-hectare forest area in Eberswalde, Germany.

## Objectives

- Process airborne LiDAR point cloud data.
- Generate Digital Terrain and Digital Surface Models.
- Develop a Canopy Height Model.
- Quantify forest canopy cover.
- Demonstrate an integrated forest remote sensing workflow.

## Methodology

1. Acquisition of airborne LiDAR data from GeoBasis-DE / LGB.
2. Point cloud processing using Vegetation Watch.
3. Generation of DTM, DSM and CHM raster products.
4. Integration of raster products into QGIS.
5. Application of a 2 m height threshold using Raster Calculator.
6. Calculation of canopy cover through raster pixel statistics.
7. Production of thematic maps and quantitative visualizations.

## Results

| Parameter | Result |
|---|---:|
| Study area | 4 hectares |
| Spatial resolution | 2 m |
| Total raster pixels | 10,000 |
| Canopy pixels | 9,452 |
| Pixels at or below 2 m | 548 |
| Estimated canopy cover | 94.52% |
| Estimated canopy area | 3.7808 ha |
| Potential canopy gaps and low vegetation | 5.48% |
| Displayed maximum canopy height | 29.99 m |

## Tools and Technologies

- Vegetation Watch
- QGIS 3.44.15
- Airborne LiDAR
- Raster analysis
- Geospatial data processing

## Potential Applications

- Forest inventory
- Forest structure assessment
- Silvicultural management
- Habitat monitoring
- Biomass and carbon modelling
- Sustainable forest management

## Limitations and Future Development

Canopy cover was estimated using a height-based classification. Independent field validation and the exclusion of non-vegetation objects are required to establish scientific accuracy.

Future work will focus on individual tree detection, crown segmentation, biomass estimation and carbon stock modelling.

## Data Source

GeoBasis-DE / LGB — Datenlizenz Deutschland, Namensnennung 2.0.

https://data.geobasis-bb.de/geobasis/daten/als/laz/

Coordinate reference system: EPSG:25833.

## Author

**Kofi Boakye**

MSc Forest System Transformation  
Eberswalde University for Sustainable Development, Germany

Research interests: Forest remote sensing, LiDAR, GIS, forest carbon modelling and geospatial software development.
