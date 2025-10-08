<html>
<body>
<!--StartFragment--><html><head></head><body><p>Absolutely—here’s a GitHub-wiki–ready version with clean Markdown tables, consistent columns, and headings. I also smoothed a few labels for clarity (no content removed). You can paste this directly into your wiki page.</p>
<hr>
<h1>Acronyms &amp; Terminology Reference</h1>
<p>Quick reference guide for abbreviations and acronyms used in Project Morning Star and Venus Magellan data processing.</p>
<hr>
<h2>Table of Contents</h2>
<ul>
<li>
<p><a href="https://chatgpt.com/c/68da108b-e3ac-8320-b489-ac432ecc3966#mission--spacecraft">Mission &amp; Spacecraft</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68da108b-e3ac-8320-b489-ac432ecc3966#data-products">Data Products</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68da108b-e3ac-8320-b489-ac432ecc3966#processing--analysis">Processing &amp; Analysis</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68da108b-e3ac-8320-b489-ac432ecc3966#software--tools">Software &amp; Tools</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68da108b-e3ac-8320-b489-ac432ecc3966#organizations">Organizations</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68da108b-e3ac-8320-b489-ac432ecc3966#file-formats--standards">File Formats &amp; Standards</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68da108b-e3ac-8320-b489-ac432ecc3966#coordinate-systems--measurements">Coordinate Systems &amp; Measurements</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68da108b-e3ac-8320-b489-ac432ecc3966#general-remote-sensing">General Remote Sensing</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68da108b-e3ac-8320-b489-ac432ecc3966#project-specific-terms">Project-Specific Terms</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68da108b-e3ac-8320-b489-ac432ecc3966#venus-specific-terms">Venus-Specific Terms</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68da108b-e3ac-8320-b489-ac432ecc3966#quick-reference-data-product-resolution">Quick Reference: Data Product Resolution</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68da108b-e3ac-8320-b489-ac432ecc3966#quick-reference-look-angles">Quick Reference: Look Angles</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68da108b-e3ac-8320-b489-ac432ecc3966#confused-terms">Confused Terms</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68da108b-e3ac-8320-b489-ac432ecc3966#additional-resources">Additional Resources</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68da108b-e3ac-8320-b489-ac432ecc3966#contributing">Contributing</a></p>
</li>
</ul>
<hr>
<h2>Mission &amp; Spacecraft</h2>

Acronym | Full Name | Description
-- | -- | --
MGN | Magellan | NASA spacecraft that mapped Venus (1990–1994).
SAR | Synthetic Aperture Radar | Radar imaging technique used by Magellan.
TDI | Time Delay Integration | Image signal accumulation to improve SNR.
HDR | High Dynamic Range | Technique to improve contrast/dynamic range.
GSD | Ground Sample Distance | Spatial resolution (meters per pixel).


<hr>
<h2>Confused Terms</h2>
<h3>DEM vs DSM vs DTM</h3>
<ul>
<li>
<p><strong>DEM:</strong> Generic term for an elevation grid (can be DSM or DTM).</p>
</li>
<li>
<p><strong>DSM:</strong> Includes surface features (e.g., structures); for Venus, effectively “surface heights.”</p>
</li>
<li>
<p><strong>DTM:</strong> Bare-earth only (Earth context—vegetation removed).</p>
</li>
</ul>
<h3>FMAP vs F-MIDR</h3>
<ul>
<li>
<p><strong>FMAP:</strong> USGS-produced global mosaics from F-BIDRs.</p>
</li>
<li>
<p><strong>F-MIDR:</strong> Individual full-resolution mosaicked quadrangles.</p>
</li>
<li>
<p><em>Often used interchangeably in casual references.</em></p>
</li>
</ul>
<h3>GTDR vs GXDR</h3>
<ul>
<li>
<p><strong>GXDR:</strong> Family name (topography, emissivity, reflectivity, slope).</p>
</li>
<li>
<p><strong>GTDR:</strong> Specific global <strong>topography</strong> product within GXDR.</p>
</li>
</ul>
<h3>SAR vs Radar</h3>
<ul>
<li>
<p><strong>Radar:</strong> General radio ranging/detection.</p>
</li>
<li>
<p><strong>SAR:</strong> Synthetic-aperture method for higher resolution.</p>
</li>
</ul>
<h3>GeoTIFF vs TIFF</h3>
<ul>
<li>
<p><strong>TIFF:</strong> Image file format.</p>
</li>
<li>
<p><strong>GeoTIFF:</strong> TIFF with embedded georeferencing.</p>
</li>
</ul>
<hr>
<h2>Additional Resources</h2>
<ul>
<li>
<p><a href="https://pds.nasa.gov/datastandards/documents/">PDS Data Standards</a></p>
</li>
<li>
<p><a href="https://planetarynames.wr.usgs.gov/">USGS Planetary Nomenclature</a></p>
</li>
<li>
<p><a href="https://openspaceproject.com/docs">OpenSpace Documentation</a></p>
</li>
<li>
<p><a href="https://gdal.org/drivers/raster/index.html">GDAL Formats</a></p>
</li>
</ul>
<hr>
<h2>Contributing</h2>
<p>Found a missing acronym or need clarification? Please submit an issue or pull request!</p>
<hr>
<p><strong>Last Updated:</strong> October 8, 2025</p>
<hr>
<p>If you want, I can push this as a new wiki page (e.g., <code inline="">Acronyms-and-Terminology.md</code>) and open a quick PR with a sidebar link.</p></body></html><!--EndFragment-->
</body>
</html>Absolutely—here’s a GitHub-wiki–ready version with clean Markdown tables, consistent columns, and headings. I also smoothed a few labels for clarity (no content removed). You can paste this directly into your wiki page.

---

# Acronyms & Terminology Reference

Quick reference guide for abbreviations and acronyms used in Project Morning Star and Venus Magellan data processing.

---

## Table of Contents

* [[Mission & Spacecraft](https://chatgpt.com/c/68da108b-e3ac-8320-b489-ac432ecc3966#mission--spacecraft)](#mission--spacecraft)
* [[Data Products](https://chatgpt.com/c/68da108b-e3ac-8320-b489-ac432ecc3966#data-products)](#data-products)
* [[Processing & Analysis](https://chatgpt.com/c/68da108b-e3ac-8320-b489-ac432ecc3966#processing--analysis)](#processing--analysis)
* [[Software & Tools](https://chatgpt.com/c/68da108b-e3ac-8320-b489-ac432ecc3966#software--tools)](#software--tools)
* [[Organizations](https://chatgpt.com/c/68da108b-e3ac-8320-b489-ac432ecc3966#organizations)](#organizations)
* [[File Formats & Standards](https://chatgpt.com/c/68da108b-e3ac-8320-b489-ac432ecc3966#file-formats--standards)](#file-formats--standards)
* [[Coordinate Systems & Measurements](https://chatgpt.com/c/68da108b-e3ac-8320-b489-ac432ecc3966#coordinate-systems--measurements)](#coordinate-systems--measurements)
* [[General Remote Sensing](https://chatgpt.com/c/68da108b-e3ac-8320-b489-ac432ecc3966#general-remote-sensing)](#general-remote-sensing)
* [[Project-Specific Terms](https://chatgpt.com/c/68da108b-e3ac-8320-b489-ac432ecc3966#project-specific-terms)](#project-specific-terms)
* [[Venus-Specific Terms](https://chatgpt.com/c/68da108b-e3ac-8320-b489-ac432ecc3966#venus-specific-terms)](#venus-specific-terms)
* [[Quick Reference: Data Product Resolution](https://chatgpt.com/c/68da108b-e3ac-8320-b489-ac432ecc3966#quick-reference-data-product-resolution)](#quick-reference-data-product-resolution)
* [[Quick Reference: Look Angles](https://chatgpt.com/c/68da108b-e3ac-8320-b489-ac432ecc3966#quick-reference-look-angles)](#quick-reference-look-angles)
* [[Confused Terms](https://chatgpt.com/c/68da108b-e3ac-8320-b489-ac432ecc3966#confused-terms)](#confused-terms)
* [[Additional Resources](https://chatgpt.com/c/68da108b-e3ac-8320-b489-ac432ecc3966#additional-resources)](#additional-resources)
* [[Contributing](https://chatgpt.com/c/68da108b-e3ac-8320-b489-ac432ecc3966#contributing)](#contributing)

---

## Mission & Spacecraft

| Acronym | Full Name                | Description                                    |
| ------: | ------------------------ | ---------------------------------------------- |
| **MGN** | Magellan                 | NASA spacecraft that mapped Venus (1990–1994). |
| **SAR** | Synthetic Aperture Radar | Radar imaging technique used by Magellan.      |
| **TDI** | Time Delay Integration   | Image signal accumulation to improve SNR.      |
| **HDR** | High Dynamic Range       | Technique to improve contrast/dynamic range.   |
| **GSD** | Ground Sample Distance   | Spatial resolution (meters per pixel).         |

---

## Data Products

### Raw & Basic Products

|     Acronym | Full Name                               | Description                                |
| ----------: | --------------------------------------- | ------------------------------------------ |
|     **EDR** | Experiment Data Record                  | Raw data from spacecraft instruments.      |
|  **F-BIDR** | Full-Resolution Basic Image Data Record | Full-res radar image swaths (~75 m/pixel). |
|  **C-BIDR** | Compressed Basic Image Data Record      | Compressed radar image swaths.             |
| **ALT-EDR** | Altimetry Experiment Data Record        | Raw altimeter measurements.                |

### Mosaicked Products

|     Acronym | Full Name                            | Description                            |
| ----------: | ------------------------------------ | -------------------------------------- |
|    **FMAP** | Full-Resolution Mosaic               | 75 m/pixel radar mosaics from F-BIDRs. |
|  **F-MIDR** | Full-Res Mosaicked Image Data Record | Full-res radar mosaics in quadrangles. |
| **C1-MIDR** | Compressed Once MIDR                 | ~225 m/pixel mosaic.                   |
| **C2-MIDR** | Compressed Twice MIDR                | ~675 m/pixel mosaic.                   |
| **C3-MIDR** | Compressed Three Times MIDR          | ~2025 m/pixel mosaic.                  |

### Topographic Products

|   Acronym | Full Name                       | Description                                             |
| --------: | ------------------------------- | ------------------------------------------------------- |
|  **GTDR** | Global Topographic Data Record  | Global elevation grid (~4.6 km/pixel).                  |
|  **GXDR** | Global Data Record (family)     | Umbrella for GTDR, GEDR, GREDR, GSDR.                   |
|  **GEDR** | Global Emissivity Data Record   | Global emissivity measurements.                         |
| **GREDR** | Global Reflectivity Data Record | Global radar reflectivity.                              |
|  **GSDR** | Global Slope Data Record        | Global surface slope.                                   |
|   **DEM** | Digital Elevation Model         | Gridded elevation (generic term).                       |
|   **DSM** | Digital Surface Model           | Elevation including surface “stuff” (e.g., structures). |
|   **DTM** | Digital Terrain Model           | Bare-earth elevation (vegetation removed).              |

### Composite Records

|     Acronym | Full Name                                      | Description                                 |
| ----------: | ---------------------------------------------- | ------------------------------------------- |
|   **ARCDR** | Altimetry & Radiometry Composite Data Record   | Combined altimeter + radiometer data.       |
|   **SCVDR** | Surface Characteristics Vector Data Record     | Orbit-by-orbit scattering/emission vectors. |
|    **GVDR** | Global Vector Data Record                      | Gridded scattering vectors.                 |
| **LOSAPDR** | Line Of Sight Acceleration Profile Data Record | Radio tracking gravity data.                |

---

## Processing & Analysis

### Stereo Processing

| Acronym | Full Name                       | Description                               |
| ------: | ------------------------------- | ----------------------------------------- |
| **SfM** | Structure from Motion           | 3D from multiple overlapping images.      |
| **MVS** | Multi-View Stereo               | 3D using ≥3 images.                       |
| **MGM** | More Global Matching            | ASP stereo correlation algorithm.         |
| **SGM** | Semi-Global Matching            | Stereo disparity optimization algorithm.  |
| **ICP** | Iterative Closest Point         | Point-cloud alignment.                    |
| **GCP** | Ground Control Point            | Known location/height for georeferencing. |
|  **BA** | Bundle Adjustment               | Joint camera/feature optimization.        |
| **RPC** | Rational Polynomial Coefficient | Compact camera model approximation.       |

### Accuracy Metrics

|  Acronym | Full Name                  | Description                             |
| -------: | -------------------------- | --------------------------------------- |
| **RMSE** | Root Mean Square Error     | Standard deviation of errors.           |
| **NMAD** | Normalized Median Abs Dev. | Robust spread metric.                   |
|  **MAE** | Mean Absolute Error        | Mean magnitude of errors.               |
| **CE90** | Circular Error 90%         | 90% of horizontal errors within radius. |
| **LE90** | Linear Error 90%           | 90% of vertical errors within range.    |

### Image Processing

|  Acronym | Full Name                         | Description                            |
| -------: | --------------------------------- | -------------------------------------- |
|   **MI** | Mutual Information                | Robust similarity metric for matching. |
| **SIFT** | Scale-Invariant Feature Transform | Feature detector/descriptor.           |
| **SURF** | Speeded Up Robust Features        | Feature detector/descriptor.           |
|   **EM** | Expectation-Maximization          | Statistical optimization method.       |
|  **AOI** | Area Of Interest                  | Selected geographic region.            |
|  **LOD** | Level Of Detail                   | Multi-resolution tile pyramid level.   |

---

## Software & Tools

|  Acronym | Full Name                                       | Description                         |
| -------: | ----------------------------------------------- | ----------------------------------- |
|  **ASP** | Ames Stereo Pipeline                            | NASA stereo photogrammetry toolkit. |
| **ISIS** | Integrated Software for Imagers & Spectrometers | USGS planetary image processing.    |
| **GDAL** | Geospatial Data Abstraction Library             | Raster/vector geospatial toolkit.   |
| **QGIS** | QGIS (formerly “Quantum GIS”)                   | Open-source desktop GIS.            |
| **CMOS** | Complementary Metal-Oxide-Semiconductor         | Image sensor tech (general).        |
|  **TMS** | Tile Map Service                                | Web map tiling convention.          |
|  **WMS** | Web Map Service                                 | OGC web mapping standard.           |

---

## Organizations

|   Acronym | Full Name                                     | Description                                |
| --------: | --------------------------------------------- | ------------------------------------------ |
|  **NASA** | National Aeronautics and Space Administration | U.S. civil space agency.                   |
|   **JPL** | Jet Propulsion Laboratory                     | NASA center managing Magellan.             |
|  **USGS** | United States Geological Survey               | Produced FMAP mosaics, planetary mapping.  |
|   **PDS** | Planetary Data System                         | NASA’s planetary data archive.             |
|  **AMNH** | American Museum of Natural History            | OpenSpace leadership (Hayden Planetarium). |
|   **MIT** | Massachusetts Institute of Technology         | Generated GXDR products.                   |
| **CSDAP** | Commercial Smallsat Data Acquisition Program  | NASA program (referenced in papers).       |
|   **RGI** | Randolph Glacier Inventory                    | Earth cryosphere DB (used in examples).    |

---

## File Formats & Standards

|     Acronym | Full Name                           | Description                         |
| ----------: | ----------------------------------- | ----------------------------------- |
|     **PDS** | Planetary Data System               | NASA planetary data standard.       |
|    **PDS3** | PDS Version 3                       | Legacy PDS standard.                |
|    **PDS4** | PDS Version 4                       | Current PDS standard.               |
|     **IMG** | Image File                          | Binary raster (often with `.LBL`).  |
|     **LBL** | Label File                          | PDS metadata label.                 |
| **GeoTIFF** | Geographic Tagged Image File Format | Georeferenced TIFF.                 |
|    **TIFF** | Tagged Image File Format            | Generic raster format.              |
|     **PNG** | Portable Network Graphics           | Compressed image format.            |
|    **JPEG** | Joint Photographic Experts Group    | Lossy image format.                 |
|     **HDF** | Hierarchical Data Format            | Scientific data container.          |
|  **NetCDF** | Network Common Data Form            | Scientific data container.          |
|     **XML** | eXtensible Markup Language          | Metadata format.                    |
|    **JSON** | JavaScript Object Notation          | Data interchange format.            |
|     **Lua** | —                                   | Scripting language (OpenSpace cfg). |

---

## Coordinate Systems & Measurements

### Projections

|   Acronym | Full Name                        | Description                                |
| --------: | -------------------------------- | ------------------------------------------ |
|   **CRS** | Coordinate Reference System      | Spatial reference framework.               |
|  **EPSG** | EPSG Code Registry               | Codes for CRSs (Earth-centric).            |
| **WGS84** | World Geodetic System 1984       | Earth CRS (not used for Venus).            |
|   **IAU** | International Astronomical Union | Defines planetary body coordinate systems. |
|   **UTM** | Universal Transverse Mercator    | Earth map projection.                      |
|  **ECEF** | Earth-Centered, Earth-Fixed      | 3D Cartesian Earth frame.                  |

### Units & Measurements

| Acronym | Full Name      | Description       |
| ------: | -------------- | ----------------- |
|   **m** | meter          | Linear distance.  |
|  **km** | kilometer      | 1000 meters.      |
|  **mm** | millimeter     | 0.001 meters.     |
|  **μm** | micrometer     | 0.000001 meters.  |
| **deg** | degree         | Angular measure.  |
| **rad** | radian         | π rad = 180°.     |
|  **DN** | Digital Number | Raw pixel value.  |
| **NIR** | Near-Infrared  | EM spectrum band. |

---

## General Remote Sensing

|   Acronym | Full Name                                                    | Description                       |
| --------: | ------------------------------------------------------------ | --------------------------------- |
|   **SAR** | Synthetic Aperture Radar                                     | Radar imaging technique.          |
| **InSAR** | Interferometric SAR                                          | DEM/deformation from SAR phase.   |
| **LiDAR** | Light Detection and Ranging                                  | Laser ranging (Earth context).    |
|  **SRTM** | Shuttle Radar Topography Mission                             | Global Earth DEM (2000).          |
| **ASTER** | Advanced Spaceborne Thermal Emission & Reflection Radiometer | Earth observation instrument.     |
|  **ALOS** | Advanced Land Observing Satellite                            | JAXA Earth observation satellite. |
|  **NAIP** | National Agriculture Imagery Program                         | U.S. aerial imagery program.      |
|   **NED** | National Elevation Dataset                                   | U.S. elevation data (legacy).     |
|  **NLCD** | National Land Cover Database                                 | U.S. land cover classification.   |
|   **VHR** | Very High Resolution                                         | < 1 m spatial resolution.         |
|   **SWE** | Snow Water Equivalent                                        | Water content of snowpack.        |

---

## Project-Specific Terms

| Acronym | Full Name        | Description                         |
| ------: | ---------------- | ----------------------------------- |
|  **P0** | Phase/Priority 0 | Baseline ingest (GTDR → OpenSpace). |
|  **P1** | Phase/Priority 1 | Toy stereo implementation.          |
|  **P2** | Phase/Priority 2 | Full ASP stereo pipeline.           |
|  **P3** | Phase/Priority 3 | F-BIDR processing (stretch goal).   |

---

## Venus-Specific Terms

| Term             | Description                                                   |
| ---------------- | ------------------------------------------------------------- |
| **Alpha Regio**  | Highly deformed (tessera) highland (≈0–30°E, 0–25°S).         |
| **Tessera**      | Complex, highly deformed terrain type on Venus.               |
| **Eistla Regio** | Volcanic rise/highland region (includes Gula Mons, Sif Mons). |
| **Venus radius** | 6051 km (Earth ≈ 6371 km).                                    |
| **Cycle 1**      | Magellan first mapping cycle (Sep 1990–May 1991), left-look.  |
| **Cycle 2**      | Second cycle (May 1991–Jan 1992), right-look.                 |
| **Cycle 3**      | Third cycle (Jan–Sep 1992), left-look stereo coverage.        |
| **Cycle 4**      | Gravity mapping cycle (no imaging).                           |

---

## Quick Reference: Data Product Resolution

| Product     | Resolution    | Coverage      | Use Case                    |
| ----------- | ------------- | ------------- | --------------------------- |
| **F-BIDR**  | 75 m/pixel    | Swaths (~98%) | Highest-quality stereo.     |
| **FMAP**    | 75 m/pixel    | Global mosaic | Stereo (demo/ingest).       |
| **C1-MIDR** | 225 m/pixel   | Global        | Intermediate visualization. |
| **C2-MIDR** | 675 m/pixel   | Global        | Context.                    |
| **C3-MIDR** | 2025 m/pixel  | Global        | Overview/context.           |
| **GTDR**    | ~4641 m/pixel | Global        | Baseline topography.        |

---

## Quick Reference: Look Angles

| Look Type   | Cycle(s) | Off-Nadir Angle       | Coverage | Use              |
| ----------- | -------: | --------------------- | -------: | ---------------- |
| Left-Look   |     1, 3 | ~27° left             |     ~92% | Primary imaging. |
| Right-Look  |        2 | ~27° right            |     ~55% | Gap filling.     |
| Stereo-Look |        3 | ~27° left (new orbit) |     ~17% | Stereo pairs.    |

---

## Confused Terms

### DEM vs DSM vs DTM

* **DEM:** Generic term for an elevation grid (can be DSM or DTM).
* **DSM:** Includes surface features (e.g., structures); for Venus, effectively “surface heights.”
* **DTM:** Bare-earth only (Earth context—vegetation removed).

### FMAP vs F-MIDR

* **FMAP:** USGS-produced global mosaics from F-BIDRs.
* **F-MIDR:** Individual full-resolution mosaicked quadrangles.
* *Often used interchangeably in casual references.*

### GTDR vs GXDR

* **GXDR:** Family name (topography, emissivity, reflectivity, slope).
* **GTDR:** Specific global **topography** product within GXDR.

### SAR vs Radar

* **Radar:** General radio ranging/detection.
* **SAR:** Synthetic-aperture method for higher resolution.

### GeoTIFF vs TIFF

* **TIFF:** Image file format.
* **GeoTIFF:** TIFF with embedded georeferencing.

---

## Additional Resources

* [[PDS Data Standards](https://pds.nasa.gov/datastandards/documents/)](https://pds.nasa.gov/datastandards/documents/)
* [[USGS Planetary Nomenclature](https://planetarynames.wr.usgs.gov/)](https://planetarynames.wr.usgs.gov/)
* [[OpenSpace Documentation](https://openspaceproject.com/docs)](https://openspaceproject.com/docs)
* [[GDAL Formats](https://gdal.org/drivers/raster/index.html)](https://gdal.org/drivers/raster/index.html)

---

## Contributing

Found a missing acronym or need clarification? Please submit an issue or pull request!

---

**Last Updated:** October 8, 2025

---

If you want, I can push this as a new wiki page (e.g., `Acronyms-and-Terminology.md`) and open a quick PR with a sidebar link.