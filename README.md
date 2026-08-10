# Movie Recommendation Engine

## Overview
A content-based movie recommendation system that suggests similar movies based on a user-provided movie title. It uses text features of each movie (genres, keywords, tagline, cast, director) to compute similarity between movies and recommend the closest matches.

## Objective
Given a movie name typed by the user, find the closest matching title in the dataset and recommend other movies that are most similar to it in content.

## Dataset
- **File:** `movies.csv`
- **Rows:** 4,803 movies
- **Columns:** 24, including `index`, `budget`, `genres`, `homepage`, `id`, `keywords`, `original_language`, `original_title`, `overview`, `popularity`, `production_companies`, `production_countries`, `release_date`, `revenue`, `runtime`, `spoken_languages`, `status`, `tagline`, `title`, `vote_average`, `vote_count`, `cast`, `crew`, `director`

Of these, the following five columns are used as recommendation features: `genres`, `keywords`, `tagline`, `cast`, `director`.

See [`data/README.md`](data/README.md) for details on dataset placement.

## Technologies Used
- Python
- NumPy, Pandas
- scikit-learn — `TfidfVectorizer`, `cosine_similarity`
- `difflib` (Python standard library) — approximate string matching
- Jupyter Notebook

## Methodology
This is a **content-based filtering** recommendation system:
1. **Feature selection** — selects `genres`, `keywords`, `tagline`, `cast`, and `director` as the features used for recommendations.
2. **Missing value handling** — fills null values in the selected feature columns with empty strings.
3. **Feature combination** — concatenates the five selected text columns into a single combined text field per movie.
4. **Vectorization** — converts the combined text into TF-IDF feature vectors using `TfidfVectorizer`.
5. **Similarity computation** — computes pairwise cosine similarity between all movies based on their TF-IDF vectors.
6. **Movie lookup** — takes a movie name typed by the user, finds the closest matching title in the dataset using `difflib.get_close_matches`, and retrieves its index.
7. **Recommendation** — looks up the similarity scores for that movie against all others, sorts them in descending order, and prints the top matching titles.

## Algorithm/Model Used
- **TF-IDF Vectorization** (`sklearn.feature_extraction.text.TfidfVectorizer`) for text feature representation.
- **Cosine Similarity** (`sklearn.metrics.pairwise.cosine_similarity`) for measuring similarity between movies.
- **Fuzzy string matching** (`difflib.get_close_matches`) to match user input to the closest movie title in the dataset.

This is a similarity-based/nearest-neighbor style recommender rather than a trained predictive model, so there is no accuracy/error metric to report — its output is a ranked list of similar movie titles for a given input title.

## How the Project Works
The notebook (`notebooks/Movie_recommendation_engine.ipynb`) runs as an interactive, sequential pipeline:
1. Load `movies.csv`.
2. Select and clean the relevant text feature columns.
3. Combine the features into a single text field and vectorize it with TF-IDF.
4. Compute the cosine similarity matrix across all movies.
5. Prompt the user (via `input()`) to type a favorite movie name.
6. Find the closest matching title in the dataset.
7. Rank all movies by similarity to the matched title and print the top recommended titles.

A "consolidated code" cell near the end of the notebook combines the lookup-and-recommend steps into one block for convenience.

## How to Run
1. Create/activate a Python environment (Python 3.9+ recommended).
2. Install dependencies:
   ```
   pip install -r requirements.txt
   ```
3. Ensure `movies.csv` is placed in the `data/` folder (see `data/README.md`).
4. Launch Jupyter and open the notebook:
   ```
   jupyter notebook notebooks/Movie_recommendation_engine.ipynb
   ```
5. Run the cells in order from top to bottom. When prompted, type the name of a movie you like; the notebook will print a ranked list of recommended similar movies.

## Project Structure
```
movie-recommendation-engine/
├── data/
│   ├── movies.csv
│   └── README.md
├── notebooks/
│   └── Movie_recommendation_engine.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```
