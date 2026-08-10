# Data Folder

This folder contains the dataset used by `notebooks/Movie_recommendation_engine.ipynb`.

- **File:** `movies.csv`
- **Size:** ~23 MB, 4,803 rows
- The dataset is included in this repository for convenience.

The notebook loads it with a relative path:
```python
data = pd.read_csv('../data/movies.csv')
```

If `movies.csv` is missing, place your copy of the file directly in this `data/` folder before running the notebook.

**Note:** At ~23 MB, this file is within GitHub's normal file size limits, but it is on the larger side for a repository. If you'd prefer not to store it in GitHub, you can remove it from `data/` and rely on this README as a placeholder — just be sure to add it back locally before running the notebook.
