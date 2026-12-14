# Unsupervised learning to identify ligand unbinding pathways in simulations

Master thesis, Technical University Berlin, Group of Prof. Dr. Maria Andrea Mroginski (Modeling of Biomolecular Systems).

This repository holds the analysis for a master thesis that tested whether tauRAMD dissociation trajectories can be clustered into unbinding pathways with SHINE, an unsupervised algorithm that had so far only been applied to conformational transitions. Two systems were analysed: CO dissociation from the wild-type [NiFe] hydrogenase of _Desulfovibrio fructosovorans_ (75 trajectories) and the unbinding of ligand 1 from Toll-like receptor 8 (100 trajectories). 

All code was written by me, with the exception of the SHINE clustering algorithm, which is part of the MDANCE package (Chen et al., 2025) and is installed via pip.

## Requirements:

- Python 3.12.7
- MDANCE, MDAnalysis, NumPy, SciPy, pandas, scikit-learn, matplotlib 

## Running the analysis

Open `00_shine_hydrogenase.ipynb`, edit the cell headed `CONFIGURATION` and run the notebook from top to bottom. That cell holds the input file names, the ligand selection, the SHINE parameters and the number of clusters; no other cell has to be changed. Results are written to a subfolder named after the date.

The TLR8 system was analysed with the same notebook after changing the topology, the trajectory pattern and the label pattern.

## Input data

The notebook expects, in the working directory:

- the topology file set in `input_top` (GROMACS `.gro` for the hydrogenase)
- the tauRAMD trajectories as `.xtc`, matched by the glob pattern in `traj_pattern`
- `ground_truth.csv` with the columns `Trajectory`, `Class`, `ClassID`, `Group` and `GroupID`, holding the reference pathway assignment of every trajectory

**The trajectories and `ground_truth.csv` are not part of this repository.** They were provided for this project and are unpublished: the hydrogenase trajectories by Farzin Sohraby (Sohraby & Nunes-Alves, 2024) and the TLR8 trajectories by Valerij Talagayev (Talagayev et al., 2025). Please contact the respective authors to obtain them. The repository is therefore not runnable end to end, it documents the method and the expected input format.

The trajectories were provided already PBC-corrected and fitted. Distances are computed with `distance_array` without the `box` argument, so periodic boundary conditions have to be removed beforehand.

## References

Chen, L., Leung, J. M. G., Zsigmond, K., Chong, L. T. & Miranda-Quintana, R. A. (2025). SHINE: Deterministic Many-to-Many Clustering of Molecular Pathways. _J. Chem. Inf. Model._ 65, 4775-4782. https://doi.org/10.1021/acs.jcim.5c00240

Sohraby, F. & Nunes-Alves, A. (2024). Characterization of the Bottlenecks and Pathways for Inhibitor Dissociation from [NiFe] Hydrogenase. _J. Chem. Inf. Model._ 64, 4193-4203. https://doi.org/10.1021/acs.jcim.4c00187

Talagayev, V., Wolber, G. & Nunes-Alves, A. (2025). Agonists and Antagonists Show Different Unbinding Paths from the TLR8 Receptor. _J. Chem. Inf. Model._ 65, 7678-7688. https://doi.org/10.1021/acs.jcim.5c00496
