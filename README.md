
# Movie Recommendation System and EDA

## Project Overview

This project explores 16,000 movie records from 2010 to 2025 using Python. It focuses on understanding movie trends, ratings, genres, languages, production countries and financial performance.

A content-based recommendation system is developed to suggest similar movies based on their features.
## Dataset Source

- Source: Kaggle
- Dataset: netflix_movies_detailed_up_to_2025.csv
- Dataset Publisher: Bhargav Chirumamilla
- Total Records: 16,000
- Period: 2010-2025
- License: Apache 2.0
- Dataset Link: https://www.kaggle.com/datasets/bhargavchirumamilla/netflix-movies-and-tv-shows-till-2025

## Project Objectives

- Clean and preprocess movie data.
- Perform exploratory data analysis.
- Identify movie release trends.
- Analyze popular genres and languages.
- Explore Indian movies.
- Analyze budget and revenue relationships.
- Build a content-based movie recommendation system.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- WordCloud
- Scikit-learn
- Jupyter Notebook
- Visual Studio Code

## Key Insights

- Drama is the most common movie genre.
- English is the most represented movie language.
- The United States leads in movie production within the dataset.
- Most movie ratings fall between 5 and 8.
- Budget and revenue have a positive correlation of 0.75.
- The dataset contains 528 movies associated with India.
- Hindi is the most represented language among these Indian movies.

## Recommendation System

The recommendation system uses TF-IDF vectorization and cosine similarity to identify similar movies based on:

- Genres
- Movie descriptions
- Directors
- Cast

The system returns up to 10 similar movies along with their release year, genres, ratings and similarity scores.

## Project Structure

- data/ - Movie dataset
- movie_analysis.ipynb - Analysis and recommendation system
- README.md - Project documentation
- requirements.txt - Python dependencies

## How to Run

1. Download or clone the repository.
2. Install the required Python libraries.
3. Open movie_analysis.ipynb in VS Code or Jupyter Notebook.
4. Run all cells.
5. Enter a movie title in the recommendation function.

## Future Improvements

- Improve recommendation quality.
- Add personalized recommendations.
- Develop an interactive Streamlit application.
- Include additional movie data.

## Author

Nagasai Chintamekala
