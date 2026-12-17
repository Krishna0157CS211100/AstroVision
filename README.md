# AstroVision: Exoplanet Transit Detection Using Astronomical Light-Curve Analysis

AstroVision is a Python-based astronomical data analysis project that searches for possible exoplanet transit signals using stellar brightness observations from NASA's Kepler mission.

The project uses the **Box Least Squares (BLS)** algorithm to identify periodic decreases in a star's brightness. These decreases may occur when a planet passes in front of its host star.

## Project Objective

The main objectives of AstroVision are:

- Analyse real astronomical light-curve data.
- Identify periodic decreases in stellar brightness.
- Apply the Box Least Squares algorithm to search for potential transit signals.
- Estimate orbital period, transit duration and transit time.
- Visualise observations using original, normalized, flattened and phase-folded light curves.
- Compare an inconclusive observation with a dataset showing a clear transit-like signal.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Google Colab | Development and execution environment |
| Lightkurve | Accessing and analysing Kepler observations |
| Astropy | Astronomical data analysis |
| NumPy | Numerical computations |
| Pandas | Data handling |
| Matplotlib | Data visualization |
| SciPy | Scientific computing |

## Methodology

AstroVision follows a sequence of data analysis operations:

1. **Data Acquisition:** Retrieve stellar light-curve observations from the Kepler mission using Lightkurve.
2. **Data Cleaning:** Remove missing or invalid observations.
3. **Normalization:** Scale brightness measurements for easier comparison.
4. **Flattening:** Reduce long-term brightness variations and improve the visibility of short-duration events.
5. **Period Detection:** Apply the Box Least Squares algorithm to search for repeating transit-like patterns.
6. **Phase Folding:** Align observations according to the estimated orbital period.
7. **Visualization:** Plot and compare the resulting light curves to interpret the detected patterns.

## Datasets and Results

The project analyses two Kepler targets using the same general workflow.

### Dataset 1: KIC 3733346

- Mission: NASA Kepler
- Target ID: KIC 3733346
- Best estimated orbital period: 0.68 days
- Estimated transit duration: 0.19 days
- Result: Inconclusive

Although BLS identified a strong periodogram peak, the resulting folded light curve did not provide sufficiently convincing evidence of a consistent transit profile. Therefore, this observation was not classified as a successful transit detection.

### Dataset 2: KIC 10874614 (Kepler-6)

- Mission: NASA Kepler
- Target ID: KIC 10874614
- Best estimated orbital period: 3.23 days
- Estimated transit duration: 0.18 days
- Result: Clear transit-like signal

The periodogram showed a prominent peak near 3.23 days. The phase-folded and binned light curves displayed a recurring decrease in stellar brightness near the expected transit phase. This result is consistent with the known orbital signal of Kepler-6 b.

**Note:** AstroVision demonstrates the recovery of a known transit signal; it does not claim the discovery of a new exoplanet.

## Key Visualizations

The notebook generates the following plots:

- Original Kepler Light Curve
- Normalized Light Curve
- Flattened Light Curve
- BLS Periodogram
- Phase-Folded Light Curve
- Binned Phase-Folded Light Curve

These visualizations help examine stellar brightness variations and evaluate the consistency of potential transit signals.

## Installation and Execution

You can run AstroVision directly in Google Colab.

Install the required libraries:

```python
!pip install lightkurve astropy numpy pandas matplotlib scipy
```

Then open the project notebook and execute its cells sequentially.

**Notebook:** `AstroVision2.ipynb`

## Project Significance

AstroVision demonstrates how computational astronomy and scientific data analysis can be used to investigate exoplanet transit signals.

By analysing two different astronomical observations, the project illustrates the importance of evaluating both successful-looking and inconclusive results rather than treating every detected period as a confirmed planet.

## Limitations

- The analysis is based on a limited number of Kepler targets.
- Instrumental noise and stellar variability can affect transit detection.
- A BLS periodogram peak alone cannot confirm the presence of an exoplanet.
- Further validation using astronomical catalogues and independent observations is required for scientific confirmation.

## Data Source

- [NASA Exoplanet Archive](https://exoplanetarchive.ipac.caltech.edu/)
- [NASA Mikulski Archive for Space Telescopes (MAST)](https://mast.stsci.edu/)
- [Lightkurve Documentation](https://lightkurve.github.io/lightkurve/)

## Author
