# Discovering Hidden Patterns in Non-Communicable Diseases Data Using Clustering

**A case study of Keta Municipal Hospital LHIMS records (2024)**

MSc Health Informatics thesis, Kwame Nkrumah University of Science and Technology (KNUST), by Sabaina Eyram Adoblanui.

---

## What is this project about?

Hospitals in Ghana record every patient visit in an electronic system called **LHIMS** (Lightwave Health Information Management System). Most of that information is used only for routine reporting, such as counting how many patients came in.

This project asks a simple question: **can we use a computer to find natural groups of patients in this data, without telling it in advance what to look for?**

The focus is on **non-communicable diseases (NCDs)**, which are long-term conditions such as hypertension (high blood pressure) and diabetes. The data comes from the Wellness Clinic of Keta Municipal Hospital.

## Key ideas in plain language

| Term | What it means here |
|---|---|
| **NCD** | A long-term illness that does not spread from person to person, such as hypertension or diabetes |
| **Clustering** | A way of letting a computer sort records into groups of "similar" patients on its own |
| **K-Means, Agglomerative, DBSCAN** | Three different clustering methods. We compare them to see if they agree |
| **PCA** | A technique that squeezes many columns of data into a few, so groups are easier to find |
| **Silhouette Score / Davies-Bouldin Index** | Scores for how tidy and well separated the groups are |

## What we did

1. **Collected** 6,583 clinic visit records from 2024.
2. **Cleaned** the data: standardised age, gender and locality, and limited the analysis to patients aged 51 to 83. This left **5,334 records** (81.0%).
3. **Chose four details** about each visit: principal diagnosis, age group, gender and locality.
4. **Simplified** the data with PCA (down to three components).
5. **Ran three clustering methods** and compared them:
   - K-Means (9 clusters)
   - Agglomerative Hierarchical Clustering (10 clusters)
   - DBSCAN (12 clusters, no noise points)
6. **Checked the results** with robustness tests: repeated runs, different random seeds, removing a variable, and different settings.

## What we found

- **The three methods agreed closely.** K-Means and Agglomerative clustering matched almost perfectly (Adjusted Rand Index of 0.95).
- **Women made up 79.4% of records.**
- **Groups were shaped mainly by gender and age band**, and then by locality and diagnosis.
- **Older women with established hypertension** formed the largest clusters (36.6% of records).
- **Older women with mainly diabetes** formed two more clusters (19.4% of records). These held 55.0% of the newly flagged diagnoses and 64.9% of the myalgia (muscle pain) records.

| Method | Clusters | Silhouette | Davies-Bouldin |
|---|---|---|---|
| K-Means | 9 | 0.7516 | 0.4503 |
| Agglomerative | 10 | 0.7648 | 0.4325 |
| DBSCAN | 12 | 0.7154 | 0.3343 |

### An important warning

High scores do **not** prove the groups are medically meaningful. When the locality column was removed, the Silhouette Score rose from 0.75 to 0.91. That shows the scores mostly measure how stable and repeatable the groups are, not whether they are clinically valid.

The clusters are a **starting point for further investigation**, not a diagnosis tool. They need review by clinicians before anyone acts on them.

## Data limitations

Real hospital data is messy, and this project says so openly:

- The diagnosis field has **195 different labels**, and 93 records have no diagnosis.
- Locality is typed in as free text, and **37.5% of records** could not be matched to the list of 41 known communities.
- There is **no patient ID**, so repeat visits by the same person cannot be tracked.
- The data comes from **one hospital in one year**, so results may not apply elsewhere.

## Repository contents

| File | Description |
|---|---|
| `Thesis_Clustering_Corrected.ipynb` | The full analysis notebook, from loading data to final tables and figures |
| `DISCOVERING_HIDDEN_PATTERNS_IN_NON-COMMUNICABLE_DISEASES_DATASET_USING_CLUSTERING_TECHNIQUES.pdf` | The complete thesis (81 pages) |
| `outputs/` | Tables (CSV) and figures (PNG) created when you run the notebook |

## How to run it

1. Open the notebook in **Google Colab** or **Jupyter**.
2. Click **Runtime > Run all** (in Jupyter: **Kernel > Restart & Run All**).
3. Find the results in the `outputs/` folder.

Every number in the notebook is calculated by the code. Nothing is typed in by hand.

**Requirements:** Python 3 with `numpy`, `pandas`, `matplotlib`, `scikit-learn` and `openpyxl`.

```bash
pip install numpy pandas matplotlib scikit-learn openpyxl
```

**Settings you can change** (Section 0 of the notebook):

| Setting | Default | Meaning |
|---|---|---|
| `TRIM_AGE` | `True` | Keep only ages between the 10th and 90th percentile. Set to `False` to keep everyone |
| `K_KMEANS` | `9` | Number of K-Means clusters |
| `DBSCAN_EPS` / `DBSCAN_MIN` | `0.3` / `5` | DBSCAN settings |
| `SEED` | `42` | Makes results repeatable |

## Recommendations from the thesis

- **For hospitals:** improve how data is entered so records are complete and consistent.
- **For LHIMS:** add structured fields (for example, a dropdown for locality) and a patient identifier.
- **For researchers:** treat clusters as exploratory, and validate them with clinical experts.

## Privacy and ethics

The data consists of hospital records. Please do not publish or share any file that could identify an individual patient. Use of the data should follow the ethical guidelines of the hospital and KNUST.

## Contact

Questions or feedback are welcome. Please open an **Issue** in this repository.
