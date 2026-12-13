OVERVIEW:
What it does: Type a movie name, pick it, and get similar movies.

Features

Home feed with Trending, Popular, Top Rated, Now Playing and Upcoming movies
Keyword search with suggestions and poster results
Movie details page (poster, overview, genres, backdrop)
Two kinds of recommendations: content-based (TF-IDF) and genre-based

How it works: Overview, genres and tagline of 45K+ movies are cleaned (lowercase, stopword removal, lemmatization) and converted to TF-IDF vectors (unigrams + bigrams). Cosine similarity finds the closest movies. The TMDB API supplies posters, details and genre-based picks.

Tech: Python, FastAPI, Streamlit, Scikit-learn, Pandas, NLTK, TMDB API. Backend on Render, frontend on Streamlit Cloud.

#HOME PAGE
<img width="1917" height="901" alt="Screenshot 2026-12-13 172607" src="https://github.com/user-attachments/assets/ba9120e7-e596-4061-9843-3a3d3101cdf0" />
#CONTENT OVERVEIW
<img width="1916" height="902" alt="Screenshot 2026-12-13 172636" src="https://github.com/user-attachments/assets/677f4002-fb3e-4623-9ca8-db68dfec42ae" />
#RECOMMENDATION
<img width="1917" height="907" alt="image" src="https://github.com/user-attachments/assets/2b50744d-98e9-4c56-a8e5-e6bbccd9a2f8" />
