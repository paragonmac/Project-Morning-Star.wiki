# Venus SAR Stereo DEM Generation

**AMNH "Hack the Solar System" Hackathon — The Hidden Face of Venus**

## Table of Contents

- [Project Overview](#project-overview)
- [Phase 0: Data Acquisition](#phase-0-data-acquisition)
- [Phase 1: Environment Setup](#phase-1-environment-setup)
- [Phase 2: Stereo R&D](#phase-2-stereo-rd)
  - [VENUS-001: Baseline Interest Point Matching](#venus-001-baseline-interest-point-matching)
  - [VENUS-002: Intensity-Based Correlation](#venus-002-intensity-based-correlation)
  - [VENUS-003: SGM and Census Transform](#venus-003-sgm-and-census-transform)
  - [VENUS-004: Gradient Domain Preprocessing](#venus-004-gradient-domain-preprocessing)
  - [VENUS-005: Mutual Information Matching](#venus-005-mutual-information-matching)
  - [VENUS-006: Disparity to Elevation](#venus-006-disparity-to-elevation)
  - [VENUS-007: Decision Gate](#venus-007-decision-gate)
- [Phase 3-6: Downstream Tasks](#phase-3-6-downstream-tasks)
- [Technical Reference](#technical-reference)
- [Timeline](#timeline)

---

## Project Overview

**Objective:** Generate Digital Elevation Models (DEMs) from NASA Magellan opposite-look SAR stereo pairs using the NASA Ames Stereo Pipeline (ASP).

**Core Problem:** Standard stereo matching algorithms fail because opposite-look SAR imagery has inverted illumination. Bright features in left-look appear dark in right-look, violating the brightness constancy assumption.

**Recommended Solution:** Dr. Robert Herrick (NASA, Magellan team) recommends mutual information matching instead of cross-correlation.

---

## Phase 0: Data Acquisition

**Status:** Complete

### Region Selection

**Final Region:** Lavinia Planitia, Venus (~60.5°S, 348.8°E)

**Failed Attempt:** Alpha Regio (25°S, 4°E) had 0% right-look coverage in the target area. Switched to Lavinia after verifying overlap via NASA JPL reference images.

### Downloaded Files

| File | Size | Dimensions | Resolution | Valid Coverage | Source |
|:-----|:-----|:-----------|:-----------|:---------------|:-------|
| `lavinia_left.tif` | 111 MB | 11263 x 9859 px | 75 m/pixel | 67% | USGS FMAP Left-Look (Cycles 1 and 3) |
| `lavinia_right.tif` | 111 MB | 11263 x 9859 px | 75 m/pixel | 85% | USGS FMAP Right-Look (Cycle 2) |
| `lavinia_gtdr.tif` | 59 KB | 182 x 159 px | 4641 m/pixel | 100% | USGS GTDR (validation data) |

### GTDR Validation Data

- **Elevation Range:** 201 to 3218 meters
- **Purpose:** Ground truth for validating generated DEMs

### File Structure

```
/AstroData/stereo/
├── lavinia_left.tif
├── lavinia_right.tif
├── lavinia_gtdr.tif
└── output/
```

---

## Phase 1: Environment Setup

**Status:** Complete

| Component | Details |
|:----------|:--------|
| OS | CachyOS Linux (native) |
| Shell | Fish |
| Software | NASA Ames Stereo Pipeline 3.5.0 |
| Installation | Conda environment `asp` |
| Working Directory | `/AstroData/stereo/` |
| Additional Tools | GDAL, QGIS, Python (numpy, scipy) |

### ASP Activation

```bash
conda activate asp
```

---

## Phase 2: Stereo R&D

**Status:** In Progress

### VENUS-001: Baseline Interest Point Matching

**Status:** Failed

**Objective:** Establish baseline failure using standard ASP interest point matching.

**Method:** Default ASP correlator with SIFT/ORB interest points and RANSAC homography filtering.

**Results:**

| Metric | Value |
|:-------|:------|
| Interest points (left) | 3,316 |
| Interest points (right) | 3,896 |
| Initial matches | 96 |
| After RANSAC filtering | 6 inliers |
| Required minimum | 20 inliers |
| Homography determinant | 0.0209 |

**Error:**

```
Number of IPs left after filtering is 6 which is less than the required amount of 20
```

**Failure Analysis:** Homography determinant of 0.0209 indicates severe scale/geometry mismatch. Interest point descriptors encode local intensity patterns, which are inverted between opposite-look images, causing descriptor mismatch.

---

### VENUS-002: Intensity-Based Correlation

#### VENUS-002-A: Cost Mode 0 (Absolute Difference)

**Status:** Failed

**Objective:** Test simplest intensity-based correlation.

**Command:**

```bash
stereo lavinia_left.tif lavinia_right.tif output/cost_mode_0 \
    --correlator-mode \
    --cost-mode 0 \
    --corr-seed-mode 0 \
    --corr-search -200 -200 200 200
```

**Runtime:** 35 minutes

**Results:**

| Metric | Value |
|:-------|:------|
| X disparity range | -204.4 to 203.8 pixels |
| Y disparity range | -202.4 to 202.3 pixels |
| X disparity mean | 1.64 px |
| Y disparity mean | 1.11 px |
| Valid pixel coverage | 5.6% |

**Failure Analysis:**

The disparity map exhibits spurious correlation peaks: random local maxima that pass the confidence threshold but do not represent true surface correspondences. Valid pixels form a salt-and-pepper pattern with no spatial coherence or terrain correlation.

**Root Cause — Radiometric Decorrelation:**

| Terrain Feature | Left-Look | Right-Look |
|:----------------|:----------|:-----------|
| East-facing slope | Bright | Dark |
| West-facing slope | Dark | Bright |

This violates the brightness constancy assumption: the expectation that corresponding pixels have similar intensities.

**Output Files:**

```
/AstroData/stereo/output/cost_mode_0/
├── cost_mode_0-F.tif          (disparity map, 70 MB)
├── cost_mode_0_validmask.tif
└── cost_mode_0_disp_x.tif
```

#### VENUS-002-B: Cost Mode 1 (Squared Difference)

**Status:** Failed

**Objective:** Test squared difference correlation.

**Command:**

```bash
stereo lavinia_left.tif lavinia_right.tif output/cost_mode_1 \
    --correlator-mode \
    --cost-mode 1 \
    --corr-seed-mode 0 \
    --corr-search -200 -200 200 200
```

**Results:** Identical failure pattern to cost mode 0. Same salt-and-pepper noise, approximately 5-6% valid pixels, no terrain correlation.

**Failure Analysis:** Squared difference amplifies intensity discrepancies, making it even more sensitive to the illumination inversion problem. No improvement over absolute difference.

#### VENUS-002-C: Cost Mode 2 (NCC)

**Status:** Skipped

**Rationale:** Normalized cross-correlation still assumes a linear intensity relationship. Given identical failures of modes 0 and 1, NCC would fail for the same fundamental reason. Proceeding to structure-based methods.

#### VENUS-002 Summary

All intensity-based correlation methods fail due to radiometric decorrelation. The brightness constancy assumption is fundamentally violated by opposite-look SAR geometry.

**Key Terms:**

| Term | Definition |
|:-----|:-----------|
| Radiometric decorrelation | Loss of intensity correlation due to different viewing geometries |
| Brightness constancy assumption | Assumption that corresponding pixels have similar intensities |
| Spurious correlation peaks | False matches where random noise produces high correlation scores |
| Salt-and-pepper mismatches | Spatially random distribution of isolated valid pixels |

---

### VENUS-003: SGM and Census Transform

**Status:** Running

**Objective:** Test Semi-Global Matching with Census transform.

**Hypothesis:** Census transform encodes local structure as bit strings comparing whether each neighbor is brighter or darker than the center pixel. This relative ordering may be preserved even when absolute intensities are inverted.

**Command:**

```bash
parallel_stereo lavinia_left.tif lavinia_right.tif output/sgm_census \
    --correlator-mode \
    --stereo-algorithm asp_sgm \
    --cost-mode 3 \
    --corr-seed-mode 0 \
    --corr-search -200 -200 200 200 \
    --corr-memory-limit-mb 8000
```

**Note:** SGM requires `parallel_stereo` rather than `stereo`.

**Expected Runtime:** 2-6 hours

**Results:** Pending

---

### VENUS-004: Gradient Domain Preprocessing

**Status:** Queued

**Objective:** Convert SAR images to gradient magnitude before matching.

**Rationale:** Edge locations are preserved regardless of illumination direction.

**Method:**

1. Apply Sobel gradient operator to both images
2. Use gradient magnitude as input to standard correlation

---

### VENUS-005: Mutual Information Matching

**Status:** Queued

**Objective:** Implement statistical matching based on information theory.

**Rationale:** Mutual information measures statistical dependence without assuming a linear intensity relationship. Recommended by Dr. Robert Herrick.

**Method:**

1. Tile-based disparity search
2. Compute joint histogram for each candidate disparity
3. Calculate MI = H(left) + H(right) - H(joint)
4. Select disparity maximizing MI

---

### VENUS-006: Disparity to Elevation

**Status:** Queued

**Objective:** Convert successful disparity map to elevation.

**Challenge:** No camera models available for map-projected mosaics.

**Method:** Empirical scaling calibrated against GTDR ground truth.

---

### VENUS-007: Decision Gate

**Status:** Queued

**Objective:** Select best method for final DEM generation.

**Criteria:**

- Valid pixel coverage (target greater than 50%)
- Spatial coherence
- Correlation with GTDR
- Computational feasibility

---

## Phase 3-6: Downstream Tasks

| Phase | Description | Status |
|:------|:------------|:-------|
| Phase 3 | DEM Generation | Blocked (awaiting Phase 2) |
| Phase 4 | Validation against GTDR | Blocked |
| Phase 5 | OpenSpace Integration | Blocked |
| Phase 6 | Documentation | Ongoing |

---

## Technical Reference

### ASP Cost Modes

| Mode | Algorithm | Description |
|:-----|:----------|:------------|
| 0 | asp_bm | Absolute difference |
| 1 | asp_bm | Squared difference |
| 2 | asp_bm | Normalized cross-correlation |
| 3 | asp_sgm/mgm | Census transform (5x5) |
| 4 | asp_sgm/mgm | Ternary census transform |

### SAR Stereo Geometry

Without camera models, disparity-to-height conversion uses empirical scaling:

```
elevation = disparity × scale_factor
```

Scale factor is determined by regression against GTDR.

---

## Timeline

| Date | Milestone |
|:-----|:----------|
| Dec 1 | Data acquisition, setup, initial experiments |
| Dec 2-5 | Complete stereo R&D |
| Dec 6-10 | DEM generation |
| Dec 11-15 | Validation |
| Dec 16-18 | Documentation and presentation |

---

*Last Updated: December 1, 2025*
