# Master thesis project: Unsupervised learning to identify ligand unbinding pathways in simulations

Project at Technical University Berlin, Group of Prof. Dr. Maria Andrea Mroginski (Modeling of Biomolecular Systems)

All code was written by me, with the exception of the SHINE clustering algorithm which is part of the MDANCE package (Chen et al., 2025) and is installed via pip.
## Requirements:
- Python 3
- MDANCE 0.5.0
- MDAnalysis, NumPy, SciPy, pandas, scikit-learn, matplotlib

## Note for pre-processing:
The τRAMD trajectories were provided already PBC-corrected and fitted. The hydrogenase trajectories by Farzin Sohraby (Sohraby & Nunes-Alves, 2024) and the TLR8 trajectories by Valerij Talagayev (Talagayev et al., 2025). This pre-processing is not part of this repository.
Distances are calculated with distance_array without the box argument (no minimum-image correction), so PBC must be removed beforehand.
Ligand and Cα atoms are selected by resid.
