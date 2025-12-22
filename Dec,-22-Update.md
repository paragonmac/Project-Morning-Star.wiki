# Dec, 22 update

**Status:** Phase 2 (Stereo R&D) Continuing  
**Focus:** VENUS-002 Completion & VENUS-005 Initiation

---

## VENUS-002: Intensity-Based Correlation
**Status:** Failed (As Expected)

### Results
The execution of intensity-based correlation methods (Absolute Difference, Squared Difference, NCC) confirmed our hypothesis: standard matching metrics cannot handle the opposite-look SAR brightness inversion.

* **Cost Mode 0 (Absolute Difference):** Produced pure noise. No coherent disparity map.
* **Cost Mode 2 (NCC):** Failed to converge on meaningful matches in high-contrast terrain.

**Failure Analysis:**
The fundamental assumption of "brightness constancy" (that a feature has the same intensity in both images) is violated in this dataset. Ridges that are bright in the Left-Look image are dark in the Right-Look image, resulting in negative correlation or near-zero correlation scores which ASP's filter rejects.

---

## VENUS-003: SGM and Census Transform
**Status:** [Skipped / In Progress / Failed]

*Note: We [decided to skip/proceed with] SGM as it relies on the same underlying cost functions (Hamming distance on census strings) which may still be susceptible to the inversion, though more robust than simple block correlation.*

---

## VENUS-005: Mutual Information Matching
**Status:** In Progress

### Why are we doing this?
Following Dr. Robert Herrick's recommendation, we are now implementing Mutual Information (MI) matching. Unlike correlation (which assumes linear relationship), MI measures the statistical dependence between the two images. It asks "how much does knowing the pixel value in the Left image tell me about the pixel value in the Right image?" regardless of whether they are inverted.

### Implementation Details
* **Software:** [e.g., ASP with custom `stereo_rfne` settings / Python prototype]
* **Current Hurdle:** [e.g., Calculating the joint entropy histogram / defining the search window size]
* **Early Indicators:** [e.g., Preliminary histograms show a "saddle" shape indicating potential matchability.]

---

## Timeline Update
* **Dec 01:** Baseline Failure (VENUS-001) - *Complete*
* **Dec 15:** Correlation Failure (VENUS-002) - *Complete*
* **Dec 22:** Mutual Information R&D (VENUS-005) - *Active*
* **Jan 05 (Target):** First successful DEM generation.