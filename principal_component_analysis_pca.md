---
title: Principal Component Analysis (PCA)
description: Advanced molecular dynamics trajectory analysis using Principal Component Analysis in AmberTools cpptraj.
---

# Principal Component Analysis (PCA)

This protocol outlines how to perform Principal Component Analysis (PCA) on a molecular dynamics trajectory using `cpptraj`. By diagonalizing the coordinate covariance matrix of $C_\alpha$ atoms, you can extract the dominant collective motions (eigenvectors) and generate a pseudo-trajectory to visualize the primary mode of motion in VMD.

## Usage

Run the `cpptraj` input script from your terminal and redirect the output to a log file:

```bash
cpptraj -i pca_analysis.in > pca_analysis.log
```

## Input Script (`pca_analysis.in`)

Save the following configuration as `pca_analysis.in`. Note that the residue mask (`:1-20@CA`) should be adjusted to match the $C_\alpha$ residue range of your specific protein system.

```bash title="pca_analysis.in" linenums="1"
# ==============================================================================
# Baker Lab: Advanced Analysis - Principal Component Analysis (PCA)
# Usage: cpptraj -i pca_analysis.in > pca_analysis.log
# ==============================================================================

# 1. Load Topology and Trajectory
parm hmass.parm7
trajin prod.nc

# 2. Centering and Stripping
autoimage
strip :WAT,Na+,Cl-

# 3. Load Trajectory into Memory
createcrd MyRAMTraj
run # EXECUTE QUEUE 1: RAM loading complete

# ================= PHASE 1: PREPARATION =======================================

# Align the RAM trajectory to the first frame using C-alpha atoms.
crdaction MyRAMTraj rms first :1-20@CA

# Calculate the average structure and save it strictly to a RAM dataset (MyAverage)
crdaction MyRAMTraj average crdset MyAverage

# Explicitly write that RAM dataset to disk so we can view it in VMD later
crdout MyAverage my_average.pdb

# Write a C-alpha ONLY average structure to disk (20 atoms).
# This provides the exact topology VMD needs to read the PCA movie!
crdaction MyRAMTraj average my_average_CA.pdb :1-20@CA

run # EXECUTE QUEUE 2: The average structure is now physically written AND in RAM.

# ================= PHASE 2: COVARIANCE & DIAGONALIZATION ======================

# Re-align the RAM trajectory to the newly calculated average structure.
crdaction MyRAMTraj rms ref MyAverage :1-20@CA

# Build the coordinate covariance matrix based on the C-alpha atoms.
crdaction MyRAMTraj matrix covar name MyMatrix :1-20@CA

# Diagonalize the matrix to extract the Principal Components (eigenvectors).
runanalysis diagmatrix MyMatrix out pca_eigenvalues.dat vecs 3 name MyVectors

# ================= PHASE 3: PROJECTION & VISUALIZATION ========================

# Project the original trajectory onto the first 3 Principal Components.
crdaction MyRAMTraj projection MyPCA modes MyVectors beg 1 end 3 :1-20@CA out pca_projection.dat

# Generate a Pseudo-Trajectory of Principal Component 1 
runanalysis modes name MyVectors trajout pc1_movie.nc pcmin -50 pcmax 50 trajoutmask :1-20@CA trajoutfmt netcdf

run # EXECUTE QUEUE 3: Covariance, diagonalization, and projection complete!
```

## Workflow Breakdown

### Queue 1: Preprocessing & RAM Loading
* **Image & Strip:** `autoimage` wraps molecules back into the primary periodic box, while `strip :WAT,Na+,Cl-` removes solvent and ions to reduce memory overhead.
* **In-Memory Coordinates:** `createcrd MyRAMTraj` caches the stripped trajectory into RAM, allowing subsequent passes (alignment, averaging, covariance) to run rapidly without repeated disk I/O.

!!! info "Why Multiple `run` Commands?"
    In `cpptraj`, actions are queued and executed sequentially. Placing explicit `run` statements separates the workflow into distinct phases, ensuring that datasets like `MyRAMTraj` and `MyAverage` are fully populated in memory before downstream commands attempt to reference them.

### Queue 2: Alignment & Average Structure
* **Initial Alignment:** Aligns all frames to the first frame (`rms first :1-20@CA`) to remove global translational and rotational drift before computing an average structure.
* **Reference Generation:** Saves the full solute average (`my_average.pdb`) and a $C_\alpha$-only average (`my_average_CA.pdb`).

### Queue 3: Covariance, Diagonalization & Projection
* **Covariance & Eigenvalues:** Re-aligns the trajectory to `MyAverage`, constructs the covariance matrix (`matrix covar`), and extracts the top 3 eigenvectors into `pca_eigenvalues.dat`.
* **Projection & Visualization:** Projects the simulation frames onto the top 3 modes (`pca_projection.dat`) and generates a NetCDF pseudo-trajectory (`pc1_movie.nc`) illustrating motion along Principal Component 1.

!!! tip "Visualizing the PC1 Movie in VMD"
    Because `pc1_movie.nc` contains only $C_\alpha$ coordinates (`trajoutmask :1-20@CA`), you must load `my_average_CA.pdb` as the topology file in VMD first, and then load `pc1_movie.nc` into that molecule.