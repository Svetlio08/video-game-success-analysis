# Data Sources

## 1. VGChartz – Video Game Sales

- **Source:** Kaggle
- **Dataset:** Video Game Sales
- **URL:** https://www.kaggle.com/datasets/gregorut/videogamesales
- **Original data origin:** VGChartz
- **Local filename:** `vgchartz_sales.csv`
- **Purpose:** Provides global and regional video game sales, release years, platforms, genres and publishers.
- **Important limitation:** The dataset does not represent every video game released. Its coverage is biased towards games with reported sales above 100,000 units.

## 2. Metacritic – Video Game Ratings

- **Source:** Kaggle
- **Dataset:** Video Game Sales with Ratings
- **URL:** https://www.kaggle.com/datasets/rush4ratio/video-game-sales-with-ratings
- **Original rating data origin:** Metacritic
- **Local filename:** `metacritic_ratings_source.csv`
- **Purpose:** Provides critic scores, user scores and review counts.
- **Important limitation:** Ratings are missing for many games. The Kaggle dataset combines VGChartz sales data with a separate Metacritic web scrape. Its stated license is unknown.

## Data Integration

The project will use VGChartz as the primary source for sales figures and Metacritic-derived fields for critic ratings.

The datasets will be inspected, cleaned and matched using game titles and platform information. Missing values, duplicate records and matching errors will be documented.

Raw datasets are stored locally and are not included in the public GitHub repository.