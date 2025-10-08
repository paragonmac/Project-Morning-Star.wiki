# 3D Terrain Generation from Venus Magellan Data

## Overview

This page documents methods for generating 3D terrain visualizations from NASA Magellan mission data of Venus, with a focus on integrating these products into OpenSpace for interactive visualization.

---

## Table of Contents
- [[Understanding Height Data vs Imagery](https://claude.ai/chat/f731ade0-6bf2-451e-bf32-4ca3ad218522#understanding-height-data-vs-imagery)](#understanding-height-data-vs-imagery)
- [[Input Data Types](https://claude.ai/chat/f731ade0-6bf2-451e-bf32-4ca3ad218522#input-data-types)](#input-data-types)
- [[3D Generation Methods](https://claude.ai/chat/f731ade0-6bf2-451e-bf32-4ca3ad218522#3d-generation-methods)](#3d-generation-methods)
- [[Processing Workflows](https://claude.ai/chat/f731ade0-6bf2-451e-bf32-4ca3ad218522#processing-workflows)](#processing-workflows)
- [[Tools & Software](https://claude.ai/chat/f731ade0-6bf2-451e-bf32-4ca3ad218522#tools--software)](#tools--software)
- [[OpenSpace Integration](https://claude.ai/chat/f731ade0-6bf2-451e-bf32-4ca3ad218522#openspace-integration)](#openspace-integration)
- [[References](https://claude.ai/chat/f731ade0-6bf2-451e-bf32-4ca3ad218522#references)](#references)

---

## Understanding Height Data vs Imagery

### Height Data (DEMs)
- **Elevation values** at each grid point
- Represents distance from Venus datum (radius = 6051 km)
- Ready for direct 3D visualization
- Examples: GTDR, stereo-derived DEMs

### Radar Imagery
- **Backscatter intensity** values (brightness)
- Shows surface texture/roughness, NOT elevation
- Requires stereo processing to extract 3D information
- Examples: C3-MDIR, FMAP, F-BIDR

**Key Point:** You can't directly make a 3D heightmap from a single radar image - you need either existing elevation data (GTDR) or stereo radar pairs to calculate elevation.

---

## Input Data Types

### 1. **GTDR (Global Topographic Data Record)** ✅ Recommended for P0
- **Resolution:** 4641 m/pixel
- **Coverage:** Global
- **Data Type:** Elevation (meters above datum)
- **Format:** PDS IMG/LBL or GeoTIFF
- **Status:** Ready to use as heightmap
- **Use Case:** Baseline 3D terrain, validation reference

**Download:**
```bash
# USGS Astrogeology (when available)
https://planetarymaps.usgs.gov/mosaic/Venus_Magellan_Topography_Global_4641m_v02.tif

# Or PDS Geosciences Node
http://pds-geosciences.wustl.edu/mgn/mgn-v-gxdr-v1/mg_3002/gtdr/
```

### 2. **FMAP Stereo Pairs** (For P1/P2)
- **Resolution:** 75 m/pixel
- **Coverage:** ~17% of Venus (stereo coverage)
- **Data Type:** Radar backscatter (imagery)
- **Format:** GeoTIFF mosaics or PDS IMG/LBL tiles
- **Required:** Two images (Left-look + Stereo-look)
- **Use Case:** Generate high-resolution DEMs via stereo processing

**Components needed:**
- Left-Look FMAP (Cycle 1/3 data)
- Stereo-Look FMAP (Cycle 3 data)
- OR Right-Look FMAP (Cycle 2 data)

**Download:**
```bash
# Pre-mosaicked GeoTIFFs
https://asc-pds-services.s3.us-west-2.amazonaws.com/mosaic/Venus_Magellan_LeftLook_mosaic_global_75m.tif
https://asc-pds-services.s3.us-west-2.amazonaws.com/mosaic/Venus_Magellan_StereoLook_mosaic_global_75m.tif

# Or individual tiles from PDS
https://pds-imaging.jpl.nasa.gov/volumes/magellan.html#mgnFMAP
```

### 3. **F-BIDR (Full-Resolution Basic Image Data Record)** (P3 Stretch Goal)
- **Resolution:** 75 m/pixel
- **Coverage:** Individual swaths (~98% global coverage)
- **Data Type:** Radar backscatter (imagery)
- **Format:** PDS IMG/LBL with complex geometry
- **Challenge:** Requires ISIS3 for preprocessing
- **Use Case:** Highest quality DEM generation

### 4. **C3-MDIR (Compressed Mosaicked Image Data Record)**
- **Resolution:** 2025 m/pixel  
- **Coverage:** Global
- **Data Type:** Radar backscatter (imagery)
- **Format:** PDS IMG/LBL or GeoTIFF
- **Limitation:** Too coarse for stereo, best for context/visualization only

---

## 3D Generation Methods

### Method 1: Direct Heightmap (Existing Elevation Data)

**Input:** GTDR or other existing DEM

**Process:**
```
GTDR elevation data
    ↓
Extract region (gdalwarp)
    ↓
Reproject if needed
    ↓
Generate tiles (gdal2tiles)
    ↓
Create OpenSpace layer
```

**Pros:**
- Simple, fast
- No stereo processing required
- Works immediately

**Cons:**
- Limited to GTDR resolution (~4.6 km/pixel)
- Can't improve quality

---

### Method 2: Stereo Photogrammetry (Generate New DEMs)

**Input:** Overlapping radar image pairs with different view angles

**Process:**
```
Left-Look FMAP + Stereo-Look FMAP
    ↓
Camera model refinement (bundle adjustment)
    ↓
Feature matching (correlate images)
    ↓
Disparity map generation (parallax)
    ↓
Triangulation (calculate elevation from disparity)
    ↓
DEM generation
    ↓
DEM compositing (if multiple pairs)
    ↓
Tile and visualize
```

**Pros:**
- Higher resolution (~75 m/pixel from FMAP)
- Can generate DEMs for regions without GTDR coverage
- Captures surface changes over time

**Cons:**
- Complex processing pipeline
- Requires stereo overlap
- SAR-specific challenges (speckle, opposite-look geometry)

---

### Method 3: Hybrid Approach

**Combine existing GTDR with stereo-derived DEMs:**

1. Use GTDR for initial camera alignment
2. Generate high-res DEMs from stereo pairs
3. Co-register stereo DEMs to GTDR
4. Composite/blend for best coverage and resolution

---

## Processing Workflows

### Workflow A: P0 - GTDR Baseline (Quickest Path to 3D)

**Goal:** Get Alpha Regio elevation into OpenSpace

**Steps:**
1. **Download GTDR**
   ```bash
   # If available as GeoTIFF
   curl -O https://planetarymaps.usgs.gov/mosaic/Venus_Magellan_Topography_Global_4641m_v02.tif
   ```

2. **Extract Alpha Regio**
   ```bash
   # Alpha Regio: 0-30°E, 0-25°S
   gdal_translate -projwin 0 0 30 -25 \
     Venus_Magellan_Topography_Global_4641m_v02.tif \
     alpha_regio_gtdr.tif
   ```

3. **Generate Tiles**
   ```bash
   gdal2tiles.py -z 0-7 alpha_regio_gtdr.tif alpha_regio_tiles/
   ```

4. **Create OpenSpace Layer** (see [[OpenSpace Integration](https://claude.ai/chat/f731ade0-6bf2-451e-bf32-4ca3ad218522#openspace-integration)](#openspace-integration))

**Time Estimate:** 2-4 hours

---

### Workflow B: P1 - Stereo DEM Generation (Toy Implementation)

**Goal:** Generate a DEM from FMAP stereo pair

**Prerequisites:**
- NASA Ames Stereo Pipeline (ASP) installed
- GDAL installed
- FMAP stereo pair (Left + Stereo/Right look)

**Steps:**

1. **Download FMAP Stereo Pair**
   ```bash
   # Left-look
   curl -O https://asc-pds-services.s3.us-west-2.amazonaws.com/mosaic/Venus_Magellan_LeftLook_mosaic_global_75m.tif
   
   # Stereo-look
   curl -O https://asc-pds-services.s3.us-west-2.amazonaws.com/mosaic/Venus_Magellan_StereoLook_mosaic_global_75m.tif
   ```

2. **Extract Alpha Regio from Both**
   ```bash
   gdal_translate -projwin 0 0 30 -25 \
     Venus_Magellan_LeftLook_mosaic_global_75m.tif \
     alpha_left.tif
     
   gdal_translate -projwin 0 0 30 -25 \
     Venus_Magellan_StereoLook_mosaic_global_75m.tif \
     alpha_stereo.tif
   ```

3. **Generate Frame Camera Models**
   ```bash
   # Using ASP cam_gen (requires camera parameters)
   cam_gen --reference-dem gtdr.tif \
     --focal-length 3600 \
     --pixel-pitch 0.0065 \
     alpha_left.tif alpha_left.tsai
   
   cam_gen --reference-dem gtdr.tif \
     --focal-length 3600 \
     --pixel-pitch 0.0065 \
     alpha_stereo.tif alpha_stereo.tsai
   ```

4. **Bundle Adjustment**
   ```bash
   bundle_adjust alpha_left.tif alpha_stereo.tif \
     alpha_left.tsai alpha_stereo.tsai \
     -o ba/run
   ```

5. **Stereo Correlation**
   ```bash
   stereo alpha_left.tif alpha_stereo.tif \
     ba/run-alpha_left.tsai ba/run-alpha_stereo.tsai \
     results/stereo \
     --alignment-method affineepipolar \
     --corr-kernel 21 21 \
     --stereo-algorithm mgm
   ```

6. **Generate DEM**
   ```bash
   point2dem results/stereo-PC.tif \
     --tr 2.0 \
     -o alpha_regio_stereo_dem.tif
   ```

7. **Co-register to GTDR**
   ```bash
   pc_align --max-displacement 1000 \
     alpha_regio_gtdr.tif \
     alpha_regio_stereo_dem.tif \
     -o aligned/run
   ```

8. **Generate Tiles** (same as P0)

**Time Estimate:** 1-2 days

---

### Workflow C: P2 - Full ASP Pipeline

**Enhancements over P1:**
- Process multiple stereo pairs
- DEM compositing
- Advanced correlation parameters
- Mutual information for interest points

**See:** [[NASA ASP Documentation](https://stereopipeline.readthedocs.io/)](https://stereopipeline.readthedocs.io/) and [[Bhushan et al. 2021 paper](https://www.sciencedirect.com/science/article/pii/S0924271620303506)](https://www.sciencedirect.com/science/article/pii/S0924271620303506)

---

## Tools & Software

### Required Tools

#### 1. **GDAL** (Geospatial Data Abstraction Library)
- **Purpose:** Raster data manipulation, format conversion, reprojection
- **Install (Windows):** OSGeo4W
- **Key Commands:**
  - `gdalinfo` - Inspect raster metadata
  - `gdal_translate` - Extract subsets, convert formats
  - `gdalwarp` - Reproject, resample, mosaic
  - `gdal2tiles.py` - Generate tile pyramids

#### 2. **NASA Ames Stereo Pipeline (ASP)**
- **Purpose:** Stereo photogrammetry, DEM generation
- **Install:** https://github.com/NeoGeographyToolkit/StereoPipeline/releases
- **Key Tools:**
  - `cam_gen` - Generate frame camera models
  - `bundle_adjust` - Refine camera models
  - `stereo` - Stereo correlation and triangulation
  - `point2dem` - Point cloud to DEM conversion
  - `pc_align` - DEM co-registration

#### 3. **Python Packages**
```bash
pip install numpy rasterio matplotlib
```

#### 4. **ISIS3** (Optional, for F-BIDR processing)
- **Purpose:** Planetary image processing
- **Install:** https://github.com/USGS-Astrogeology/ISIS3
- **Use Case:** Convert F-BIDR to ASP-compatible format

---

### Optional Tools

- **QGIS** - Visualize/inspect DEMs and imagery
- **CloudCompare** - 3D point cloud visualization
- **Blender** - 3D rendering with DEMs as displacement maps
- **ParaView** - Scientific visualization

---

## Possible Avenues & Approaches

### Avenue 1: Resolution Enhancement
**Goal:** Improve GTDR resolution using FMAP stereo

**Method:**
1. Use GTDR as initial alignment reference
2. Generate 75m DEMs from FMAP stereo
3. Blend/composite for enhanced resolution

**Benefit:** Best of both worlds - GTDR coverage + FMAP detail

---

### Avenue 2: Multi-Temporal Analysis
**Goal:** Detect surface changes over time

**Method:**
1. Generate DEMs from different Magellan cycles
2. Co-register all DEMs
3. Compute elevation differences

**Benefit:** Identify volcanic activity, mass wasting, etc.

---

### Avenue 3: Texture + Geometry Fusion
**Goal:** Combine high-res radar imagery with elevation

**Method:**
1. Generate DEM (any method)
2. Drape C3-MDIR or FMAP imagery as texture
3. Create photorealistic 3D terrain

**Benefit:** Visually compelling for outreach

---

### Avenue 4: Machine Learning Enhancement
**Goal:** Super-resolution or gap-filling

**Method:**
1. Train neural network on high-res/low-res DEM pairs
2. Apply to enhance GTDR resolution
3. Or fill GTDR data gaps

**Benefit:** Novel approach, potential publication

**Challenge:** Requires training data and ML expertise

---

## OpenSpace Integration

### Understanding OpenSpace Globebrowsing

OpenSpace uses a **multi-layer approach** for planetary globes:

1. **Base globe** - Spherical mesh with Venus radius
2. **Height layer** - Elevation data (displaces sphere surface)
3. **Color/texture layers** - Imagery draped on surface
4. **Overlay layers** - Annotations, vectors, etc.

### Layer Configuration Format

OpenSpace layers use Lua configuration files with this structure:

```lua
local Layer = {
    Identifier = "AlphaRegioTopography",
    Name = "Alpha Regio GTDR",
    FilePath = "/path/to/tiles/or/geotiff",
    Settings = {
        Gamma = 1.0,
        Multiplier = 1.0
    }
}

return Layer
```

---

### Method 1: Single GeoTIFF Layer (Simplest)

**Best for:** P0 baseline, quick testing

**Prepare Data:**
```bash
# Your DEM should be:
# - GeoTIFF format
# - Appropriate coordinate system for Venus
# - 2m posting or coarser

# Example
gdalinfo alpha_regio_gtdr.tif
```

**Create Layer Configuration:**

Create `alpha_regio_layer.lua` in OpenSpace sync folder:

```lua
local globe = asset.require("scene/solarsystem/planets/venus/venus")

local AlphaRegioLayer = {
    Identifier = "AlphaRegioGTDR",
    Name = "Alpha Regio Topography",
    FilePath = asset.localResource("alpha_regio_gtdr.tif"),
    Description = [[Alpha Regio elevation from Magellan GTDR at 4.6km resolution]],
    LayerGroupID = "Overlays",
    Settings = {
        Opacity = 1.0,
        Gamma = 1.0,
        Multiplier = 1.0
    }
}

asset.onInitialize(function()
    openspace.globebrowsing.addLayer(globe.Venus.Identifier, "HeightLayers", AlphaRegioLayer)
end)

asset.onDeinitialize(function()
    openspace.globebrowsing.deleteLayer(globe.Venus.Identifier, "HeightLayers", AlphaRegioLayer.Identifier)
end)

asset.export("AlphaRegioLayer", AlphaRegioLayer)
```

**Directory Structure:**
```
openspace/
  sync/
    project_morningstar/
      alpha_regio_layer.asset
      alpha_regio_gtdr.tif
```

**Load in OpenSpace:**

Add to your `.scene` file:
```lua
asset.require('project_morningstar/alpha_regio_layer')
```

---

### Method 2: Tiled Layer (Better Performance)

**Best for:** Large datasets, production use

**Generate Tiles:**
```bash
# Create tile pyramid
gdal2tiles.py -p raster -z 0-10 \
  --processes=4 \
  alpha_regio_gtdr.tif \
  alpha_tiles/
```

**Tile Structure:**
```
alpha_tiles/
  0/  (zoom level 0)
    0/
      0.png
  1/  (zoom level 1)
    0/
      0.png
      1.png
    1/
      0.png
      1.png
  ...
  tilemapresource.xml
```

**Create Layer Configuration:**

```lua
local globe = asset.require("scene/solarsystem/planets/venus/venus")

local AlphaRegioTiles = {
    Identifier = "AlphaRegioTiled",
    Name = "Alpha Regio Topography (Tiled)",
    FilePath = asset.localResource("alpha_tiles"),
    Description = [[Tiled Alpha Regio elevation data]],
    TilePixelSize = 256,
    LayerGroupID = "Overlays",
    Settings = {
        Opacity = 1.0,
        Gamma = 1.0,
        Multiplier = 1.0
    }
}

asset.onInitialize(function()
    openspace.globebrowsing.addLayer(
        globe.Venus.Identifier, 
        "HeightLayers", 
        AlphaRegioTiles
    )
end)

asset.onDeinitialize(function()
    openspace.globebrowsing.deleteLayer(
        globe.Venus.Identifier, 
        "HeightLayers", 
        AlphaRegioTiles.Identifier
    )
end)

asset.export("AlphaRegioTiles", AlphaRegioTiles)
```

---

### Method 3: WMS/TMS Server (Advanced)

**Best for:** Remote data serving, web integration

**Setup TileServer:**
```bash
# Install TileServer GL
npm install -g tileserver-gl

# Serve tiles
tileserver-gl alpha_tiles/
```

**OpenSpace WMS Configuration:**
```lua
local WMSLayer = {
    Identifier = "AlphaRegioWMS",
    Name = "Alpha Regio (WMS)",
    URL = "http://localhost:8080/styles/alpha_tiles/{z}/{x}/{y}.png",
    Format = "PNG",
    LayerGroupID = "Overlays"
}
```

---

### Coordinate System Considerations

**Venus Coordinate Systems in OpenSpace:**

1. **IAU Venus** - Standard planetary coordinates
   - Equatorial radius: 6051 km
   - Planetocentric latitude
   - East-positive longitude (-180 to 180 or 0 to 360)

2. **Ensure DEM matches:**
   ```bash
   # Check coordinate system
   gdalinfo alpha_regio_gtdr.tif | grep PROJCS
   
   # Should see something like:
   # PROJCRS["Equirectangular Venus"...]
   # or
   # GEOGCRS["GCS_Venus"...]
   ```

3. **Reproject if needed:**
   ```bash
   gdalwarp -t_srs "+proj=longlat +R=6051000 +no_defs" \
     input.tif output.tif
   ```

---

### Elevation Scaling

**Important:** Magellan elevation values are in **meters above Venus radius**

**GTDR Range:** -2951 to +11687 meters

**OpenSpace expects:**
- Values in meters relative to planet radius
- Exaggeration factor can be applied for visualization

**Optional vertical exaggeration:**
```lua
Settings = {
    HeightExaggeration = 2.0  -- Makes features 2x taller
}
```

---

### Testing Your Layer

**1. Launch OpenSpace**
```bash
# Windows
OpenSpace.exe

# Check console for errors
```

**2. Navigate to Venus**
```lua
# In OpenSpace console (press ~)
openspace.setPropertyValue("NavigationHandler.OrbitalNavigator.Anchor", "Venus")
openspace.setPropertyValue("NavigationHandler.OrbitalNavigator.Aim", "")
openspace.setPropertyValue("NavigationHandler.OrbitalNavigator.RetargetAnchor", nil)
```

**3. Enable Your Layer**
```lua
# In OpenSpace GUI or console
openspace.globebrowsing.goToGeo(venus, 12.5, -12.5)  -- Center of Alpha Regio
```

**4. Adjust View Settings**
```lua
# Toggle layer visibility
openspace.setPropertyValue("Scene.Venus.Renderable.Layers.HeightLayers.AlphaRegioGTDR.Settings.Opacity", 1.0)

# Adjust height exaggeration
openspace.setPropertyValue("Scene.Venus.Renderable.Layers.HeightLayers.Settings.HeightExaggeration", 3.0)
```

---

### Creating a Flyover

**Record Navigation Path:**

```lua
-- Define waypoints over Alpha Regio
local waypoints = {
    {lat = -10, lon = 5, altitude = 100000},   -- Starting point
    {lat = -15, lon = 10, altitude = 50000},   -- Descend
    {lat = -20, lon = 15, altitude = 25000},   -- Close pass
    {lat = -22, lon = 20, altitude = 50000},   -- Climb out
}

-- Create session recording
openspace.sessionRecording.startRecording("alpha_regio_flyover")

-- Navigate through waypoints
for i, wp in ipairs(waypoints) do
    openspace.globebrowsing.goToGeo("Venus", wp.lat, wp.lon, wp.altitude)
    openspace.time.interpolateDeltaTime(5)  -- 5 second transition
end

-- Stop recording
openspace.sessionRecording.stopRecording()
```

**Playback:**
```lua
openspace.sessionRecording.startPlayback("alpha_regio_flyover")
```

---

### Performance Optimization

**For Large Datasets:**

1. **Use appropriate zoom levels**
   - Global data: z=0-7
   - Regional detail: z=8-12
   - Local detail: z=13-15

2. **Tile size**
   - 256x256 recommended
   - 512x512 for higher quality

3. **Compression**
   ```bash
   # PNG with compression
   gdal2tiles.py --tiledriver=PNG --resampling=average ...
   ```

4. **LOD (Level of Detail) settings**
   ```lua
   Settings = {
       LodScaleFactor = 2.0  -- Adjust quality/performance
   }
   ```

---

### Troubleshooting

**Layer not appearing:**
1. Check file paths in `.asset` file
2. Verify coordinate system matches Venus
3. Check OpenSpace console for errors
4. Confirm elevation range is reasonable

**Performance issues:**
1. Reduce tile pyramid depth
2. Lower tile resolution
3. Check for proper LOD settings

**Elevation artifacts:**
1. Verify NoData values are set correctly
2. Check for projection mismatches
3. Ensure proper co-registration

---

## Complete P0 Example

**Goal:** GTDR → OpenSpace in under 6 hours

### Step 1: Data Acquisition (30 min)
```bash
# Create project directory
mkdir MorningStar
cd MorningStar

# Download GTDR (if available)
curl -L -O https://planetarymaps.usgs.gov/mosaic/Venus_Magellan_Topography_Global_4641m_v02.tif
```

### Step 2: Extract Region (15 min)
```bash
# Extract Alpha Regio
gdal_translate -projwin 0 0 30 -25 \
  Venus_Magellan_Topography_Global_4641m_v02.tif \
  alpha_regio_gtdr.tif

# Verify
gdalinfo alpha_regio_gtdr.tif
```

### Step 3: Generate Tiles (2 hours)
```bash
# Using OSGeo4W shell
python -m osgeo_utils.gdal2tiles -p raster -z 0-10 \
  alpha_regio_gtdr.tif \
  alpha_tiles/
```

### Step 4: Create OpenSpace Asset (30 min)

**File: `openspace/sync/morning_star/alpha_regio.asset`**
```lua
local globe = asset.require("scene/solarsystem/planets/venus/venus")

local AlphaRegioGTDR = {
    Identifier = "AlphaRegioTopography",
    Name = "Alpha Regio - Magellan GTDR",
    FilePath = asset.localResource("alpha_tiles"),
    Description = [[
        Alpha Regio topography from Magellan Global Topographic Data Record.
        Resolution: ~4.6 km/pixel
        Coverage: 0-30°E, 0-25°S
    ]],
    TilePixelSize = 256,
    Settings = {
        Opacity = 1.0,
        Gamma = 1.0,
        Multiplier = 1.0,
        HeightExaggeration = 2.0
    }
}

asset.onInitialize(function()
    openspace.globebrowsing.addLayer(
        globe.Venus.Identifier,
        "HeightLayers",
        AlphaRegioGTDR
    )
end)

asset.onDeinitialize(function()
    openspace.globebrowsing.deleteLayer(
        globe.Venus.Identifier,
        "HeightLayers",
        AlphaRegioGTDR.Identifier
    )
end)

asset.export("AlphaRegioGTDR", AlphaRegioGTDR)
```

### Step 5: Configure OpenSpace (30 min)

**Add to your scene file or profile:**
```lua
asset.require('morning_star/alpha_regio')
```

### Step 6: Test & Document (1.5 hours)

1. Launch OpenSpace
2. Navigate to Venus
3. Zoom to Alpha Regio (12.5°S, 15°E)
4. Take screenshots
5. Record flyover
6. Document results

**Total Time: ~6 hours** ✅

---

## Expected Deliverables

### P0 Deliverables:
- [ ] Alpha Regio GTDR extracted (GeoTIFF)
- [ ] Tile pyramid generated
- [ ] OpenSpace layer configured
- [ ] Screenshot of 3D visualization
- [ ] 60-90 second flyover video

### P1 Deliverables (Additional):
- [ ] FMAP stereo pair processed
- [ ] Pseudo-DEM generated
- [ ] Comparison to GTDR
- [ ] Documentation of workflow

### P2 Deliverables (Additional):
- [ ] ASP full pipeline run
- [ ] DEM composite from multiple pairs
- [ ] Accuracy assessment report
- [ ] Complete runbook

---

## References

### Papers
- [[Bhushan et al. 2021 - Automated DEM generation from SkySat](https://www.sciencedirect.com/science/article/pii/S0924271620303506)](https://www.sciencedirect.com/science/article/pii/S0924271620303506)
- [[Herrick et al. - Fine-Scale Venusian Topography](https://agupubs.onlinelibrary.wiley.com/doi/pdf/10.1029/2012EO120002)](https://agupubs.onlinelibrary.wiley.com/doi/pdf/10.1029/2012EO120002)
- [[d'Angelo & Kuschk 2012 - Dense Multi-view Stereo](https://elib.dlr.de/77726/)](https://elib.dlr.de/77726/)

### Documentation
- [[NASA Ames Stereo Pipeline Docs](https://stereopipeline.readthedocs.io/)](https://stereopipeline.readthedocs.io/)
- [[OpenSpace Documentation](https://openspaceproject.com/docs)](https://openspaceproject.com/docs)
- [[GDAL Documentation](https://gdal.org/)](https://gdal.org/)
- [[Magellan Mission Overview](https://pds-imaging.jpl.nasa.gov/portal/magellan_mission.html)](https://pds-imaging.jpl.nasa.gov/portal/magellan_mission.html)

### Data Sources
- [[PDS Geosciences Node - Magellan](https://pds-geosciences.wustl.edu/missions/magellan/)](https://pds-geosciences.wustl.edu/missions/magellan/)
- [[USGS Astrogeology - Venus Maps](https://astrogeology.usgs.gov/search?pmi-target=venus)](https://astrogeology.usgs.gov/search?pmi-target=venus)
- [[PDS Imaging Node - Magellan Data](https://pds-imaging.jpl.nasa.gov/volumes/magellan.html)](https://pds-imaging.jpl.nasa.gov/volumes/magellan.html)

### Project Resources
- [[Project Morning Star GitHub](https://github.com/your-repo)](https://github.com/your-repo)
- [[AMNH Hack the Solar System Wiki](https://github.com/amnh/HackTheSolarSystem/wiki/The-Hidden-Face-of-Venus)](https://github.com/amnh/HackTheSolarSystem/wiki/The-Hidden-Face-of-Venus)

---

## Contributors

- Michael Macaluso - Project Lead
- [Your collaborators]

---

## License

Data: NASA/JPL Public Domain  
Code: MIT License (or specify)

---

**Last Updated:** October 7, 2025