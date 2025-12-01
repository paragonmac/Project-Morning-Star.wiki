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

### Why are we doing this?

Venus is completely covered by thick clouds, so normal cameras cannot photograph its surface. NASA's Magellan spacecraft used radar (SAR) to "see" through the clouds and map the planet. The spacecraft looked at the same areas from two different angles: once looking left, once looking right. Just like how your two eyes see slightly different views and your brain combines them to perceive depth, we can combine these two radar views to calculate the height of mountains and valleys on Venus.

The problem is that radar images from opposite directions look very different from each other. Imagine shining a flashlight on a basketball from the left side, then from the right side. The bright and dark areas swap places. This confuses the software that tries to match the two images together. Our challenge is to find a way to match these "inverted" images so we can calculate surface elevations.

---

## Phase 0: Data Acquisition

**Status:** Complete

### Why are we doing this?

Before we can do any calculations, we need the actual radar images to work with. We downloaded two images of the same area on Venus: one taken while the spacecraft was looking left, and one taken while looking right. We also downloaded a low-resolution elevation map that scientists have already created. This existing map will serve as our answer key to check if our results are correct.

We originally tried to get images of a region called Alpha Regio, but discovered that area was only photographed from one direction. You cannot perceive depth with only one eye, and similarly, we cannot calculate elevation with only one image. We switched to Lavinia Planitia because that region has complete coverage from both directions.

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

### Why are we doing this?

NASA has already built specialized software for exactly this kind of problem: the Ames Stereo Pipeline (ASP). It was designed to create elevation maps from stereo images taken by Mars rovers and orbiters. We are installing this software and setting up our computer to run it. Rather than writing everything from scratch, we start with NASA's proven tools and then adapt them for Venus radar data, which behaves differently than the optical cameras ASP was designed for.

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

### Why are we doing this?

This is the heart of the project. Stereo matching means finding which pixel in the left image corresponds to which pixel in the right image. Once you know that a mountain peak appears at pixel 1000 in the left image and pixel 1050 in the right image, that 50-pixel shift tells you something about the mountain's height.

Standard stereo software assumes that the same feature looks similar in both images. But in opposite-look radar, the same mountain can appear bright in one image and dark in the other. This breaks all the normal matching methods. We need to systematically test different approaches to find one that works despite this brightness inversion problem.

We are running a series of experiments, starting with methods we expect to fail (to document the problem) and progressing toward more sophisticated techniques that might succeed.

---

### VENUS-001: Baseline Interest Point Matching

**Status:** Failed

### Why are we doing this?

This experiment establishes our baseline. Interest point matching is the standard first step in stereo processing. The software looks for distinctive features like corners and edges, then tries to find the same features in both images. We expected this to fail because the brightness inversion makes features look completely different between the two images. Running this experiment documents the failure scientifically and proves that we cannot simply use off-the-shelf methods.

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

### Why are we doing this?

After interest point matching failed, we tested the next simplest approach: sliding a small window across the image and measuring how similar the pixel brightness values are. We tested three variations of this idea. All of them assume that matching areas should have similar brightness, which is exactly what fails with opposite-look radar. We ran these experiments to systematically rule out all intensity-based methods and build the scientific case for why we need more sophisticated approaches.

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

### Why are we doing this?

The Census transform takes a completely different approach. Instead of comparing raw brightness values, it looks at the pattern of which neighboring pixels are brighter or darker than the center pixel. Imagine describing a face not by skin color, but by saying "the nose is higher than the mouth, the eyes are above the nose." This relative description might survive even if the lighting changes dramatically.

In our radar images, even though absolute brightness is inverted, the local structure of the terrain might still create similar relative patterns. A crater rim might still have "brighter inside, darker outside" in a relative sense. This experiment tests whether the Census transform can find matches where raw brightness comparison failed.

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

### Why are we doing this?

Edges and boundaries between different terrain features tend to appear in the same locations regardless of which direction the radar is looking from. A cliff edge is still a cliff edge whether lit from the left or right. By converting our images into "edge maps" before matching, we remove the problematic brightness information and keep only the structural information that should be consistent between both views.

This is like tracing the outlines of objects in two photographs taken with different lighting. The outlines should match even if the shading is completely different.

**Objective:** Convert SAR images to gradient magnitude before matching.

**Rationale:** Edge locations are preserved regardless of illumination direction.

**Method:**

1. Apply Sobel gradient operator to both images
2. Use gradient magnitude as input to standard correlation

---

### VENUS-005: Mutual Information Matching

**Status:** Queued

### Why are we doing this?

Mutual information is a statistical measure from information theory. It asks: "If I know the brightness of a pixel in the left image, how much does that tell me about the brightness of the corresponding pixel in the right image?" Crucially, it does not assume that bright matches bright. It can detect that bright in the left image consistently corresponds to dark in the right image, and count that as a strong match.

This is the approach recommended by Dr. Robert Herrick, who worked on the original Magellan mission. It is specifically designed for situations where two images are related but not in a simple way. This is our most theoretically promising approach for the opposite-look radar problem.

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

### Why are we doing this?

Once we successfully match the two images, we will have a "disparity map" showing how far each point shifted between the left and right views. But shift measured in pixels is not the same as height measured in meters. We need to convert pixel shifts into actual elevation values.

Normally this conversion uses precise information about camera positions and angles. We do not have that information for these mosaic images. Instead, we will use a shortcut: compare our disparity map to the existing low-resolution elevation map (GTDR) and find a scaling factor that makes them match. This gives us a practical way to produce elevation values even without perfect geometric information.

**Objective:** Convert successful disparity map to elevation.

**Challenge:** No camera models available for map-projected mosaics.

**Method:** Empirical scaling calibrated against GTDR ground truth.

---

### VENUS-007: Decision Gate

**Status:** Queued

### Why are we doing this?

After running all our experiments, we need to objectively evaluate which method worked best. This is not just about picking a winner, but about documenting the decision criteria so others can understand and reproduce our work. We will compare each method's results against our validation data and select the approach that produces the most complete, accurate, and scientifically useful elevation map.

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

### Why are we doing this?

**Phase 3 (DEM Generation):** Once we identify a working matching method, we will run it on the full dataset to produce a complete elevation map of our target region.

**Phase 4 (Validation):** Science requires verification. We will compare our generated elevation map against the existing GTDR data to measure accuracy and identify any systematic errors.

**Phase 5 (OpenSpace Integration):** The final elevation map will be imported into OpenSpace, an open-source visualization software, so that anyone can explore the Venus terrain we have mapped in an interactive 3D environment.

**Phase 6 (Documentation):** All of our methods, code, and results will be documented so that other researchers can reproduce our work, apply it to other regions of Venus, or adapt it for other planetary bodies.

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
