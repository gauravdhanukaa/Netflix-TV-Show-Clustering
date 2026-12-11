# Netflix TV Show Clustering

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
