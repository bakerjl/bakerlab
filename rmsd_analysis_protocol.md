---
title: RMSD Analysis
description: Step-by-step protocol for loading trajectories and performing RMSD alignment in VMD.
---

# RMSD Analysis

Follow the steps below to load your simulation trajectories into Visual Molecular Dynamics (VMD), configure the visualization, and perform a Root-Mean-Square Deviation (RMSD) alignment.

## 1. Load Topology and Trajectory Files

1. Open a new **VMD** session.
2. Load your topology file (`prot.parm7`) as a new molecule.
3. Load the production trajectory files from one of your simulation directories (for example, starting with the `run1` directory) directly into the `prot.parm7` molecule.

!!! warning "Multiple Trajectory Files"
    Your production directory contains multiple sequential trajectory files (`prod.1.nc`, `prod.2.nc`, `prod.3.nc`, etc.). You must load these files **one by one** into the **same VMD molecule**, as they are continuous segments of the same simulation trajectory.

!!! tip "Use Frame Striding"
    As you load each trajectory file in the **Molecule File Browser** window, set the **Stride** value to `10`. This loads every 10th frame, significantly reducing memory usage and speeding up visualization.

## 2. Configure Visualization

Once all trajectory segments have finished loading:

1. Drag the main VMD trajectory slider bar back to the **beginning** of the trajectory (`Frame 0`).
2. Open the **Graphical Representations** window via the main menu (**Graphics** $\rightarrow$ **Representations...**).
3. Under the **Draw Style** tab:
    * Set **Drawing Method** to `NewCartoon`.
    * Set **Coloring Method** to `Secondary Structure`.

## 3. Align the Trajectory

To remove translational and rotational motion prior to analysis, align the trajectory frames using an RMSD alignment:

1. In the VMD Main window, navigate to **Extensions** $\rightarrow$ **Analysis** $\rightarrow$ **RMSD Trajectory Tool**.