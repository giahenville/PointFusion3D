# PointFusion3D

**Aligning partial 3D scans into a shared coordinate system.**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/giahenville/PointFusion3D/blob/main/PointFusion3D.ipynb)

[View the executed notebook](PointFusion3D.ipynb)

PointFusion3D explores the mathematical and computational foundations of spatial AI through point cloud registration. Using Python, NumPy and Open3D, the project demonstrates how noisy, partially overlapping scans can be aligned through iterative rigid transformations.

## Visual results

### Stanford Bunny — partial scan alignment

| Before registration | After ICP |
| :---: | :---: |
| ![Two independent bunny scans](assets/bunny-before.png) | ![Aligned bunny scans](assets/bunny-after.png) |

### Indoor room — coarse-to-fine ICP

| Before registration | After ICP |
| :---: | :---: |
| ![Perturbed room fragments](assets/room-before.png) | ![Aligned room fragments](assets/room-after.png) |

The room experiment starts from a reference alignment with an intentionally applied rotation and translation.

### Mesh surface sampling

<img src="assets/elmo-sampled.png" alt="Elmo mesh sampled into 20,000 points" width="420">

All figures are saved outputs from the executed project notebook.

## Registration pipeline

| Stage | Method |
| --- | --- |
| Preprocessing | Statistical outlier removal using KD-tree neighborhoods |
| Correspondence | Nearest-neighbor search |
| Rigid alignment | Kabsch algorithm with singular value decomposition (SVD) |
| Registration | Iterative Closest Point (ICP) |
| Validation | Synthetic Stanford Bunny scans and real-world room fragments |
| Extensions | Gaussian seed initialization and area-weighted mesh surface sampling |

## Validation

The saved notebook execution (Open3D 0.20.0) passed the registration and sampling checks:

| Metric | Observed | Acceptance criterion |
| --- | ---: | ---: |
| Bunny rotation error | 0.139° | < 5° |
| Bunny translation error | 0.00010 | < 0.02 |
| Room mean distance from reference pose | 0.9 cm | < 5 cm |
| Mesh samples on surface | 100% | > 99.9% |
| Mesh worst band mismatch | 0.8% | < 3% |

Additional validation details:

- **Stanford Bunny:** rotation error below 5° and translation error below 0.02 coordinate units against the known inverse transform.
- **Room scans:** mean pose error below 0.05 m relative to the reference alignment, using coarse-to-fine ICP.
- **Mesh sampling:** surface membership and distribution checks.

Gaussian initialization is an exploratory seed representation, not a trained Gaussian splatting model.

## Environment

Python, NumPy, Open3D, Matplotlib and Jupyter/Google Colab.

```bash
pip install -r requirements.txt
```

Open the notebook using the Colab badge and select Runtime → Run all. The setup cell installs Open3D and clones the original workshop repository for data when needed. Interactive 3D outputs are omitted from the committed notebook to reduce file size; rerun the visualization cells to regenerate them. Static plots and numerical results are retained.

## Project background and credits

Developed as a personalized project based on the [Reboot × Spatial AI Foundations workshop led by Dwayne Jones](https://github.com/Dwaynekj/3d-portfolio-starter). 
Datasets: Stanford 3D Scanning Repository (Stanford Bunny), Open3D DemoICPPointClouds, and the workshop Elmo phone scan. Original materials and datasets remain subject to their respective terms.

## Portfolio

[giahenville.com](https://giahenville.com)
