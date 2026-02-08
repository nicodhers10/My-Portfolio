# Spotify Playlist Popularity Prediction using Ensemble Methods

Full implementation available in this [notebook](https://github.com/ndhers/My-Portfolio/blob/main/Spotify_Playlist/code.ipynb). Data loading and preprocessing utilities are in this [notebook](https://github.com/ndhers/My-Portfolio/blob/main/Spotify_Playlist/preprocessing.ipynb).

## Data Collection

Data was collected from the Spotify API using the [Spotipy](https://spotipy.readthedocs.io/en/2.22.1/) Python library. Since metadata is available at the song level, features were aggregated across playlists by computing averages. Available features include acousticness, danceability, energy, instrumentalness, valence, and related audio descriptors.

Due to dataset size, a multithreaded Python routine was implemented for parallel data import.

## Exploratory Data Analysis

Preliminary analysis identified feature correlations, assessed feature importance, detected outliers, and quantified class imbalance. High correlations were observed among duration-related features (track count, playlist length, album count).

To address class imbalance, the problem was reformulated as binary classification with a follower threshold, and downsampling was applied to the majority class (low followers):

![img not available](https://raw.githubusercontent.com/ndhers/My-Portfolio/main/Spotify_Playlist/imgs/tsne.png)

t-SNE visualization reveals substantial overlap between popular and unpopular playlist classes, indicating classification difficulty.

## Evaluation Metric

ROC-AUC was selected as the primary evaluation metric to account for class imbalance and assess true/false positive rate tradeoffs.

## Feature Importance

L1-regularized logistic regression (Lasso) identified key predictors. The number of playlist edits emerged as the strongest predictor—playlists with more curation effort tend to achieve higher popularity. Aggregated audio features like loudness and liveness showed minimal predictive power.

## Model Comparison

Three models were benchmarked against Lasso logistic regression:
- Random Forest
- AdaBoost
- Lasso Logistic Regression (baseline)

AdaBoost achieved the best performance:

![img not available](https://raw.githubusercontent.com/ndhers/My-Portfolio/main/Spotify_Playlist/imgs/model_result.png)

![img not available](https://raw.githubusercontent.com/ndhers/My-Portfolio/main/Spotify_Playlist/imgs/roc_curve.png)

Tree-based models were prioritized to handle outliers and feature scale differences, though this approach may underweight the influence of popular playlists which themselves represent outliers.

## Business Applications

Analysis reveals that only a small percentage of playlists achieve high popularity. However, many unpopular playlists share characteristics with popular ones, suggesting potential for growth with increased exposure. The model could identify such high-potential playlists for promotion. Additionally, insights from feature importance analysis could inform creation of curated playlists optimized for popularity.
