# 🎬 Movie Recommendation System

A content-based movie recommendation system built using the TMDB dataset. This system recommends movies based on the similarity of their content (like genres, keywords, cast, etc.) using Natural Language Processing (NLP) and machine learning techniques.

## 📌 Features

- Suggests top 5 similar movies based on a user's selected movie
- Uses content-based filtering with cosine similarity
- Cleaned and preprocessed TMDB movie metadata
- Streamlit web app interface for interactive usage 

## 🧠 Recommendation Algorithm

We used a **content-based filtering approach**:
- Combine movie metadata (title, genres, overview, keywords, cast, crew)
- Applied **CountVectorizer** to convert text to numeric vectors
- Calculate similarity between movies using **cosine similarity**

## 📁 Dataset

- Source: [TMDB 5000 Movie Dataset](https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata)
- Files used:
  - `tmdb_5000_movies.csv`
  - `tmdb_5000_credits.csv`

## ⚙️ Tech Stack

- **Python**
- **Pandas**, **NumPy** for data manipulation
- **Scikit-learn** for feature extraction and similarity
- **NLTK** for text preprocessing
- **Streamlit** for front-end interface
- **Pickle** for saving similarity matrix and data

## 🧾 How It Works

1. Load and merge movie and credits datasets
2. Extract and clean important features: `genres`, `keywords`, `cast`, `crew`, `overview`
3. Create a new feature called `tags` by combining all useful metadata
4. Convert `tags` into lowercase, remove spaces, and apply stemming
5. Vectorize `tags` using CountVectorizer 
6. Compute cosine similarity between all movie vectors
7. Recommend top N most similar movies based on a selected title

## 📌 WebApp Screenshots

![App Screenshot](ui.png)

## 👨‍💻 Author

Darshan Dukhande

Aspiring Data Scientist | ML Enthusiast

📫 dukhandedarshan8@gmail.com

---