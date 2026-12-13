# MSCS 634 – Lab 3: Clustering Using K-Means and K-Medoids

**Name:** Anuj Shrestha

## Purpose
This lab compares two clustering algorithms, K-Means and K-Medoids, on the Wine dataset from scikit-learn (178 wines, 13 chemical features, 3 real classes). The features are standardized with z-score normalization, both algorithms are run with k = 3, and the clusters are judged with the Silhouette Score (how well-defined the clusters are) and the Adjusted Rand Index (how closely the clusters match the real classes). The results are shown side by side on a 2D PCA projection, with the centroids and medoids marked.

## Repository Contents
- `Lab3_Assignment_Anuj_Shrestha.ipynb` – the full notebook, with all outputs
- `Lab3_Assignment_Anuj_Shrestha.docx` – the written report with step-by-step code, outputs and findings
- `kmeans_vs_kmedoids.png` – the side-by-side cluster plot from the notebook
- `README.md` – this summary

## How to Run
```
pip install numpy pandas matplotlib scipy scikit-learn jupyterlab
jupyter lab
```
Open the notebook and use *Kernel → Restart Kernel and Run All Cells*.

## Results

| Algorithm | Silhouette Score | Adjusted Rand Index | Wines in matching class | Cluster sizes |
|---|---|---|---|---|
| K-Means | 0.2849 | 0.8975 | 96.6% (172 of 178) | 65, 51, 62 |
| K-Medoids (PAM) | 0.2676 | 0.7411 | 91.0% (162 of 178) | 74, 49, 55 |

The real class sizes are 59, 71 and 48.

![K-Means vs K-Medoids](kmeans_vs_kmedoids.png)

## Key Insights
- K-Means gave the better result on both metrics. The Silhouette gap is small (0.285 versus 0.268), and both values are modest, which means the three wine groups overlap in feature space. The gap in ARI is larger (0.898 versus 0.741).
- Both methods recover the two outer groups (class 0 and class 2) almost completely. The difference is the middle group (class 1): K-Medoids placed 15 class-1 wines in the same cluster as class 0, which inflated that cluster to 74 wines.
- K-Means centroids are averages and need not be real wines. K-Medoids markers are always real wines, which makes them easy to interpret.
- K-Means suits clean numeric data like this standardized dataset and scales well. K-Medoids is preferable when outliers are present, when a distance other than Euclidean is needed, or when real representative examples are wanted, but it is slower on large datasets.
- The 2D plot uses PCA, which keeps about 55% of the variance, so some overlap looks stronger in the plot than it is in the full 13-feature space.

## Challenges and Decisions
- **K-Medoids implementation:** scikit-learn has no K-Medoids. The usual package, `scikit-learn-extra`, is a compiled extension that may not install on newer Python versions, so the PAM (Partitioning Around Medoids) algorithm was written directly in the notebook with Euclidean distance. As a check, its total cost (500.93) matched the lowest cost found over 300 random restarts of an alternating K-Medoids search.
- **Standardization:** features such as proline (up to 1680) would dominate distance calculations without z-score scaling, so all 13 features were standardized before clustering.
- **Reproducibility:** K-Means uses `n_init=10` and `random_state=42`, and gave identical results for all five seeds tested.
- **Plot colors:** cluster numbers are arbitrary, so clusters were matched to the real classes (one-to-one assignment) only to give both plots consistent colors. This does not change any metric.
- **Metrics:** Silhouette Score uses only the data, while ARI uses the true labels, so the two can disagree. Here the ARI shows a clearer difference between the methods than the Silhouette Score does.
