# Zee Recommender System

Movie recommendations from 1,000,209 ratings given by 6,040 users to 3,706 movies, using collaborative filtering and matrix factorization.

**Notebook:** [Zee_recommender_system.ipynb](Zee_recommender_system.ipynb)

## Results

Matrix factorization was tested on 100,021 ratings held out of training. The number of factors was chosen on a separate validation set.

| Model | RMSE | MAPE |
|---|---|---|
| Baseline (movie and user averages) | 0.9128 | 28.3% |
| **Matrix factorization, 20 factors** | **0.8870** | **27.5%** |

Lower is better. Ratings run from 1 to 5.

## Approach

1. **Data preparation and EDA:** merges ratings, users and movies, then looks at age groups, professions, gender and release decades.
2. **Pearson correlation (item-based):** finds movies rated similarly by the same users, with a minimum number of shared users.
3. **Cosine similarity with nearest neighbours:** item-based (similar movies) and user-based (movies liked by similar users).
4. **Matrix factorization (Truncated SVD):** learns movie embeddings, used to find similar movies and predict ratings.

## Example

Movies most similar to *Liar Liar (1997)*, item-based nearest neighbours:

| Movie | Similarity |
|---|---|
| Mrs. Doubtfire (1993) | 0.56 |
| Ace Ventura: Pet Detective (1994) | 0.52 |
| Dumb & Dumber (1994) | 0.51 |

## Limitations

- The held-out ratings were chosen at random, not by date, so this does not measure how well the model predicts future ratings.
- New users and movies with no ratings are not handled.
- Only rating accuracy is measured, not the quality of the ranked list.

## Files

- `Zee_recommender_system.ipynb`: full analysis
- `zee-ratings.dat`, `zee-users.dat`, `zee-movies.dat`: the dataset

## Tech stack

Python, pandas, NumPy, SciPy, scikit-learn, Matplotlib
