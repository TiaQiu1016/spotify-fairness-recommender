# 🎵 Spotify Fairness-Aware Recommender System

> **McGill University · MGSC 661 Multivariate Statistical Analysis · Fall 2025**  
> Tian (Tia) Qiu · Master of Management in Analytics

---

## Overview

Standard music recommendation algorithms optimize for engagement — which systematically favours already-popular artists and leaves high-quality music from emerging artists undiscovered. This project identifies and quantifies that **"discovery gap"**, then builds a fairness-aware KNN recommender that surfaces emerging artists without sacrificing recommendation quality.

**Key result:** Emerging artist visibility increased **4×** while preserving **93%** recommendation relevance.

---

## The Problem: A Systemic Discovery Gap

Using ANOVA tests across 32,828 Spotify tracks from 10,691 unique artists, we found that **4 out of 6 core audio features show no statistically significant difference** between top-tier and emerging artists — meaning emerging artists produce music that is sonically comparable to mainstream hits. Yet conventional recommenders expose users to emerging artist tracks only **~9%** of the time.

The gap is not in music quality. It's in algorithmic exposure.

---

## Methodology

### Phase 1 — Artist-Level Analysis & Statistical Testing
- Classified artists into **Top / Mid / Emerging** tiers by popularity score
- Ran **one-way ANOVA** + pairwise **t-tests** across 6 audio features (danceability, energy, valence, acousticness, speechiness, loudness)
- Validated the hypothesis: emerging artists are statistically competitive on most audio dimensions

### Phase 2 — Listener Profiling & Dimensionality Reduction
- Applied **PCA** to reduce audio feature space and identify primary sonic patterns
- Built user taste profiles from `user_top10_from_spotify.csv` listening data
- Standardized features to remove the influence of track popularity from the similarity signal

### Phase 3 — Fairness-Aware KNN Recommender
- Fit a **KNN model with cosine similarity** on audio features (ignoring artist popularity entirely)
- Designed a **fairness re-ranking algorithm**: applies a configurable boost multiplier to emerging artist recommendations
- Tuned `fairness_strength` parameter to maximize emerging artist discovery while maintaining recommendation quality

---

## Results

| Metric | Baseline KNN | Fairness-Boosted KNN |
|--------|-------------|----------------------|
| Emerging artist exposure | ~9% | ~36% (+4×) |
| Recommendation relevance | 100% (baseline) | 93% retained |
| Audio similarity score | — | Maintained |

---

## Repository Structure

```
spotify-fairness-recommender/
├── MGSC661_Spotify_Fairness_Recommender.ipynb   # Full analysis & model code
├── Final_Written_Report.pdf                      # Academic report
├── data/
│   ├── spotify_with_artist_popularity.csv        # Main track dataset (32,828 tracks)
│   ├── merged_user_spotify.csv                   # User listening history merged with track features
│   └── user_top10_from_spotify.csv               # Top 10 tracks per user with play counts
└── README.md
```

---

## How to Run

### Requirements
```bash
pip install pandas numpy scikit-learn matplotlib seaborn scipy jupyter
```

### Steps
1. Clone the repository
2. Place the data files in the same directory as the notebook (or update the `pd.read_csv()` paths)
3. Open and run `MGSC661_Spotify_Fairness_Recommender.ipynb` top to bottom

> The notebook is fully self-contained with markdown explanations between each code section.

---

## Tech Stack

| Category | Tools |
|----------|-------|
| Data Processing | Python, Pandas, NumPy |
| Statistical Analysis | SciPy (ANOVA, t-tests) |
| Machine Learning | Scikit-learn (KNN, PCA, K-Means) |
| Visualization | Matplotlib, Seaborn |
| Data Source | Spotify Web API |

---

## Key Findings

1. **Audio quality is not the barrier** — ANOVA results confirm emerging artists produce statistically comparable music on 4/6 key features
2. **Popularity bias is algorithmic** — existing systems amplify fame, not quality
3. **Fairness boosting works** — a lightweight re-ranking multiplier dramatically improves equity without degrading user experience
4. **PCA revealed** that energy + valence account for the majority of listener taste variance

---

---

## Team

| Name | Program |
|------|---------|
| Tian (Tia) Qiu | McGill Master of Management in Analytics |
| Yanfei Wu | McGill Master of Management in Analytics |
| Zihan Xu | McGill Master of Management in Analytics |
| Yujia Sun | McGill Master of Management in Analytics |

*Part of the McGill MMA Analytics program · Multivariate Statistical Analysis (MGSC 661)*
