# IMDB Movie Data Analysis

Exploratory data analysis of a 1000-movie IMDB dataset (2006–2016): data cleaning,
outlier removal, and visual insights into ratings, votes, revenue, directors, and genres.

## What's inside

- `data_analysis.ipynb` – the analysis notebook (cleaning → outlier removal → EDA → charts)
- `data/IMDB-Movie-Data.csv` – the dataset (place your CSV here)
- `requirements.txt` – Python dependencies

## Getting started

```bash
git clone https://github.com/Ebrahim-Hamdy11/imdb-movie-data-analysis.git
cd imdb-movie-data-analysis
pip install -r requirements.txt
jupyter notebook data_analysis.ipynb
```

Make sure the dataset CSV is placed at `data/IMDB-Movie-Data.csv` relative to the notebook
(or update the path in the "Load the data" cell).

## Analysis covered

- Missing value inspection and cleanup
- Outlier removal using the IQR method
- Rating vs. votes relationship
- Votes and movie counts by year
- Revenue by director and by movie
- Votes by genre (genres are split so multi-genre movies count toward each genre)
- Top rated movies

## Notes on fixes from the original version

- Replaced the hardcoded Google Colab path (`/content/...`) with a relative `data/` path.
- Limited the "revenue by movie" chart to the top 10 titles instead of plotting all ~1000.
- Split multi-genre strings (e.g. `Action,Adventure,Sci-Fi`) before grouping, so genre
  averages reflect individual genres rather than genre combinations.
- Replaced an incorrect `sns.histplot(x=, y=)` call with `sns.barplot` for the
  top-rated-movies chart.
- Removed unused/duplicate lines and renamed variables that shadowed Python builtins
  (`dir`, `film`).
