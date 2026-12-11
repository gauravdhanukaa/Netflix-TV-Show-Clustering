# Netflix TV Show Clustering
## Highlight
End-to-end unsupervised learning project on the public Netflix catalogue. Five standardized features (seasons, release year, maturity level, genre-tag count, country count) feed K-Means (elbow curve, k = 4) and Ward hierarchical clustering, compared by cross-tabulation. A final run without the country feature tests cluster stability, with cluster sizes staying close (about 1,594 / 593 / 162 / 59 versus 1,586 / 596 / 160 / 66 with it).

Tools: Python, pandas, NumPy, scikit-learn, SciPy, Matplotlib, Jupyter.

## Introduction
An end-to-end clustering project that groups 2,408 TV shows from the Netflix public catalogue snapshot using five numerical features:

- Number of seasons
- Release year
- Maturity level
- Number of genre tags
- Number of countries

The completed Colab notebook compares K-Means and Ward hierarchical clustering, evaluates `k = 4`, and checks how removing the country feature changes the clusters.

## Deliverable

- [netflix_tv_show_clustering.ipynb](netflix_tv_show_clustering.ipynb): executed notebook with outputs, dendrogram, four required `RESULTS` dictionaries, and written answers

## Project Tasks

1. **Prepare the data**: filter TV shows, construct the five features, drop missing maturity ratings, and standardize the features.
2. **K-Means clustering**: calculate the elbow curve, fit four groups, and profile each group by original feature values.
3. **Hierarchical clustering**: draw a 40-show Ward dendrogram, cut the sample tree, cluster all shows, and cross-tabulate both methods.
4. **Recommendation**: rerun K-Means without the country feature and summarize catalogue implications and limitations.

## Steps Performed

### 1. Prepare the TV-show data

1. Load `netflix_titles.csv` with pandas.
2. Keep only rows where `type == "TV Show"` and reset the index.
3. Extract the number of seasons from `duration` as a float.
4. Map `rating` to the maturity levels `0` through `3` using the pinned level dictionary.
5. Drop TV shows with no age rating and reset the index.
6. Calculate `n_genres` from the comma-separated `listed_in` values.
7. Calculate `n_countries` from `country`; a missing country counts as one country.
8. Run 4-group K-Means on the unscaled five-column table and print its centres and sizes.
9. Standardize seasons, release year, maturity, genre count, and country count with `StandardScaler`.
10. Store the standardized values in `X` for Tasks 2 through 4.

### 2. Cluster with K-Means

1. Run K-Means on `X` for `k = 1` through `k = 8`.
2. Round the eight inertia values and plot the elbow curve.
3. Choose `k = 4` and defend the choice using the curve.
4. Fit `KMeans(n_clusters=4, n_init=10, random_state=42)` on `X`.
5. Renumber groups by decreasing size with `by_size`, where group `0` is largest.
6. Calculate the original-unit profile of each group:
   seasons, release year, maturity, genre count, and country count.
7. Use the `"Kids' TV"` tag only after clustering to calculate a percentage for each group.
8. Name each group from its numerical profile and tag share.
9. Print `results_2` with the elbow values, chosen `k`, sizes, profiles, and tag percentages.

### 3. Compare with hierarchical clustering

1. Select 40 TV shows with `shows.sample(40, random_state=42)`.
2. Use their corresponding rows of `X` for the sample.
3. Build a Ward linkage tree with `method="ward"`.
4. Draw and inspect the dendrogram.
5. Record the height of the final join.
6. Cut the sample tree into four groups with `fcluster(..., criterion="maxclust")`.
7. Reorder the sample cut sizes from largest to smallest.
8. Fit `AgglomerativeClustering(n_clusters=4, linkage="ward")` on all TV shows.
9. Renumber Ward groups by decreasing size with `by_size`.
10. Cross-tabulate K-Means groups as rows and Ward groups as columns.
11. Print `results_3` and compare one strong-agreement area with one disagreement area.

### 4. Recommend for the catalogue team

1. Remove `n_countries` from the feature table.
2. Scale the remaining seasons, release year, maturity, and genre-count columns with `StandardScaler`.
3. Fit K-Means with `n_clusters=4`, `n_init=10`, and `random_state=42`.
4. Renumber and record group sizes by decreasing size.
5. Compare those sizes with the original five-feature K-Means sizes.
6. State where the four groups could help catalogue planning.
7. Explain the catalogue and behavior information the groups cannot provide.
8. Describe whether the groups are sharp or fuzzy using the elbow and cross-table disagreement.
9. Print `results_4`.

## Selected Results

- TV shows kept: **2,408**
- Median seasons: **1.0**
- Maximum seasons: **16.0**
- Chosen K-Means group count: **4**
- K-Means sizes: **1,586; 596; 160; 66**
- Ward sizes: **1,167; 1,009; 167; 65**
- Sizes without `n_countries`: **1,594; 593; 162; 59**

## Open in Google Colab

Upload `netflix_titles.csv`, open the notebook, and choose **Runtime → Run all**.

The notebook can also run in a local Jupyter environment with `netflix_titles.csv` placed beside the `.ipynb` file.

## Dataset

The input file is named `netflix_titles.csv`. It contains a public catalogue snapshot with 7,787 rows, of which 2,410 are TV shows. The project retains 2,408 TV shows after removing the two entries with no age rating.

Genre tags are not used to construct clusters. “Kids' TV” is used only after clustering to help name and interpret the K-Means groups.

## Reproducibility

The notebook uses:

- `SEED = 42`
- `KMeans(n_init=10, random_state=42)`
- `StandardScaler`
- Ward linkage for hierarchical clustering
- Four clusters for K-Means and hierarchical comparison

## Setup

```bash
python -m pip install pandas numpy scikit-learn scipy matplotlib jupyter
jupyter notebook netflix_tv_show_clustering.ipynb
```
