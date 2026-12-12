# DBSCAN-clustering
DBSCAN Clustering of Single-Cell Data

An unsupervised machine learning lab exploring Density-Based Spatial Clustering of Applications with Noise (DBSCAN) on simulated single-cell RNA-seq UMAP embeddings. The objective is to demonstrate how density-based clustering recovers non-convex cell populations (such as differentiation trajectories) and isolates outlier cells as noise (-1), outperforming centroid-based K-Means clustering.

📋 Overview & Workflow

Data Visualisation (Step 1)

Visualised a simulated 2D UMAP embedding of 620 cells containing 3 compact circular cell populations (150 cells each), 1 curved crescent-shaped trajectory (150 cells), and 20 scattered outlier cells (doublets / low-quality cells).

K-Means Baseline (Step 2)

Fitted K-Means ($k = 4$) as a baseline and evaluated clustering accuracy using the Adjusted Rand Index (ARI).

Observed that K-Means splits the crescent trajectory and forces scattered outliers into nearby clusters due to its spherical Voronoi partitioning assumption.

Parameter Selection via $k$-Distance Plot (Step 3)

Computed each cell's distance to its 5th nearest neighbour (min_samples = 5) using NearestNeighbors and plotted the sorted 5-NN distances.

Identified the sharp inflection point ("elbow") at eps = 0.8.

DBSCAN Clustering & Evaluation (Step 4)

Fitted DBSCAN (eps = 0.8, min_samples = 5), successfully recovering all 4 distinct cell populations (including the full crescent trajectory) while isolating outlier points as noise (-1).

Achieved a substantially higher Adjusted Rand Index (ARI) compared to the K-Means baseline.

Parameter Sensitivity Analysis (Step 5)

Evaluated eps across [0.3, 0.5, 0.8, 1.2, 2.0] to observe how under-estimating eps fragments true populations into excessive noise, whereas over-estimating eps merges distinct populations and absorbs outliers.

📁 Repository Contents

File

Description

Lab2_DBSCAN_Student.ipynb

Completed Jupyter Notebook containing Python code, UMAP & 5-NN distance visualisations, parameter sensitivity table, ARI comparisons, and interpretation answers.

Lab11.docx

Lab instructions, background notes, and marking rubric.

🛠️ Technologies & Libraries

Python 3

Jupyter Notebook

numpy & pandas — Data handling and parameter sensitivity summary table

scikit-learn — Synthetic dataset generation (make_blobs, make_moons), clustering (DBSCAN, KMeans), neighbour search (NearestNeighbors), and evaluation (adjusted_rand_score)

matplotlib — Scatter plots and $k$-distance elbow curve visualisation

🚀 How to Run

Clone this repository:

git clone https://github.com/YOUR_USERNAME/DBSCAN-clustering.git
cd DBSCAN-clustering

Install the required packages:

pip install numpy pandas matplotlib scikit-learn jupyter

Launch Jupyter Notebook and open Lab2_DBSCAN_Student.ipynb:

jupyter notebook Lab2_DBSCAN_Student.ipynb
