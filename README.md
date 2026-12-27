# Monocular 3D Surface Reconstruction & Depth-Map Analysis

[![Open In Colab](https://google.com)](https://google.com) 

An end-to-end Python pipeline that estimates relative scene depth from a single 2D RGB photograph, applies edge-preserving bilateral filtering, back-projects pixels into 3D space via a pinhole camera model, and reconstructs a watertight 3D surface mesh.

![3D Reconstruction Summary](reconstruction_summary.png)

## Methodology

1. **Monocular Depth Estimation:** Predicts dense inverse relative depth from a single RGB image (`864 × 1152`) using a pretrained `MiDaS_small` neural network in PyTorch.
2. **Edge-Preserving Depth Filtering:** Applies a bilateral filter (`d=9`, $\sigma_{\text{color}}=0.05$, $\sigma_{\text{space}}=9$) to suppress high-frequency surface noise while preserving architectural edges, evaluated quantitatively via Root Mean Square Error (**RMSE**) and Mean Absolute Error (**MAE**).
3. **Pinhole Camera 3D Back-Projection:** Maps each 2D pixel $(u, v)$ and filtered depth $Z$ to 3D Cartesian coordinates $(X, Y, Z)$:
$$X = \frac{(u - c_x)Z}{f_x}, \quad Y = \frac{(v - c_y)Z}{f_y}$$
4. **Point Cloud & Surface Mesh Reconstruction:** Downsamples the colored point cloud via voxel grid filtering (`Open3D`), estimates and orients surface normals toward the optical center, and generates a triangle mesh via **Poisson Surface Reconstruction** (`depth=8`) with low-density outlier pruning.

## Repository Contents

* `Monocular_3D_Surface_Reconstruction.ipynb` — Complete runnable Google Colab / Jupyter notebook.
* `reconstruction_summary.png` — Side-by-side comparison of input RGB image, filtered depth map, and reconstructed 3D point cloud.
* `reconstructed_cloud.ply` — Exported 3D colored point cloud.
* `reconstructed_mesh.obj` — Exported 3D Poisson triangle mesh.

## Tech Stack

* **Languages & Frameworks:** Python 3, PyTorch, Open3D, OpenCV, NumPy, Matplotlib

## Background

Developed as an independent applied extension of spatial computing and 3D modeling concepts introduced during the *STEM-UP with AI and 3D Workshop* (Centre for Artificial Intelligence and Machine Learning Systems, Kwara State University & Ai4FS, May 2024).
