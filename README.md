# NC-GBGF: Network Clustering using Graph-Boosting and Graph-Factorization
Overview
This repository contains a demo version of the NC-GBGF method proposed in our paper: “Towards Network Clustering Using Graph-Boosting and Graph-Factorization”. NC-GBGF addresses key challenges in deep graph clustering, including handling sparse and large-scale graphs, capturing global relationships, and robust feature extraction. The method integrates:
•	Graph-Boosting: constructs auxiliary, enhanced, and refined graphs to model global node relationships.
•	Graph-Factorization: uses batch low-rank SVD (BLR-SVD) to extract primary patterns and reduce feature dimensionality.
•	Pseudo-Siamese Neural Network with Dual-Guidance Supervisor: improves representation learning by jointly leveraging feature and structural information.
•	Subspace Clustering Framework: produces final node clusters.
Comprehensive experiments in the paper demonstrate the effectiveness of NC-GBGF in improving clustering accuracy compared to state-of-the-art methods.
Code Information
•	The code is written in MATLAB.
•	The repository includes a demo version of the code along with raw/input datasets for reproducibility.
Running the Code
1.	Set the input dataset: adjust the dataset path or select one of the provided raw datasets.
2.	Run the main script: execute main.m in MATLAB.
3.	The program will perform network clustering and output the clustering results.

