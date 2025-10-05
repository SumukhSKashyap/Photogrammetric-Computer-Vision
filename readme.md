# Essential Matrix and Camera Calibration

## Overview

This project implements a complete **computer vision pipeline** for computing the **Essential Matrix**, performing **Camera Calibration**, and **triangulating 3D points** from two sets of corresponding 2D image points.

Originally developed in MATLAB, the code has been carefully **translated to Python** while maintaining numerical accuracy and readability. The workflow integrates key steps of epipolar geometry and camera parameter estimation, providing a clear, educational example of multi-view geometry in action.

### Pipeline Steps

1. **Calibration Point Extraction:** Load 2D and 3D reference points from the provided dataset.
2. **Fundamental Matrix Estimation:** Compute the fundamental matrix using corresponding 2D points between two images.
3. **Camera Calibration Matrices (K₁, K₂):** Derive intrinsic camera parameters for both cameras.
4. **Essential Matrix Computation:** Calculate the essential matrix using the calibrated (normalized) 2D points.
5. **Fourfold Ambiguity Resolution:** Resolve the four possible configurations arising from essential matrix decomposition.
6. **Epipolar Geometry Visualization:** Plot and visualize epipolar lines for the corresponding points.
7. **Geometric Error Evaluation:** Measure and report the reconstruction accuracy using geometric error metrics.
8. **Levenberg–Marquardt Optimization:** Refine the essential matrix to minimize the geometric error and improve reconstruction accuracy.

## Dependencies

This project requires the following Python libraries:

- **NumPy** – for matrix and numerical computations
- **SciPy** – for optimization and linear algebra functions
- **Matplotlib** – for visualization of results

To install all dependencies, run:

```bash
pip install numpy scipy matplotlib
```
