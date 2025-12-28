# Netflix EDA Project

## Project Overview
This project performs Exploratory Data Analysis (EDA) on Netflix Movies and TV Shows to uncover trends and patterns.  
The analysis focuses on content type distribution, genres, ratings, and country-wise production.

## Dataset
- Source: [Netflix Movies and TV Shows Dataset](https://zenodo.org/records/13925131)
- Rows: 8,807
- Columns: 12 (show_id, type, title, director, cast, country, date_added, release_year, rating, duration, listed_in, description)

## Tools Used
- Python
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

## Key Insights
1. Netflix has more movies than TV shows overall, but TV shows have grown steadily after 2017.
2. The United States produces the majority of content, followed by India and the UK.
3. *International Movies* is the most common genre, highlighting Netflix’s global reach.
4. Most content is rated TV-MA or TV-14, targeting teen and adult audiences, with some family-friendly content (TV-PG, TV-Y).

## How to Run
1. Clone the repository or download the project folder.
2. Open `netflix_eda.ipynb` in Jupyter Notebook or Google Colab.
3. Run all cells to reproduce the analysis and charts.

## Future Work
- Explore cast or director popularity to identify top contributors.
- Analyze trends in movie duration over the years.
- Compare Netflix content trends with other streaming platforms.
- Build a recommendation system based on genres, ratings, and countries.

