# Sentiment Analysis using Times.mw Data

This project scrapes news articles from Times.mw, tags each one by topic, scores its sentiment with TextBlob, and shows the results in a Streamlit dashboard.

## What it does

- **Fetches the articles.** `scrapers/times_articles_scraper.py` reads a list of headlines and URLs, downloads each article's text (waiting 1 second between requests), and saves the results to `data/times_articles.csv`.
- **Tags topics by keyword.** Each article is labelled `sports`, `politics`, `economy` or `other`. The title is checked first (for example "football", "Flames", "AFCON" for sports; "parliament", "election", "minister" for politics; "budget", "kwacha", "inflation" for economy). The body is checked only when the title gives no match.
- **Scores sentiment.** `analyze_sentiment.py` uses TextBlob to give each article a polarity score (-1 to +1) and a subjectivity score (0 to 1). An article is `positive` when polarity is above 0.1, `negative` when it is below -0.1, and `neutral` otherwise.
- **Shows a dashboard.** `dashboard/app.py` lets you filter by source, category and sentiment. It charts sentiment counts and the average polarity and subjectivity per category, and lists every article with its scores, full text and a link to the original.

## Data

`data/times_articles_with_sentiment.csv` holds 23 Times.mw articles that have already been scored: 10 politics, 7 sports, 4 economy and 2 other. 18 are neutral and 5 positive. The article text belongs to Times.mw, and each row links back to the original story.

## How to run

The dashboard runs straight away on the included data:

```bash
pip install -r requirements.txt
streamlit run dashboard/app.py
```

Run it from the repo root, because the app reads `data/times_articles_with_sentiment.csv` using a relative path.

To score a new batch of articles:

```bash
python scrapers/times_articles_scraper.py   # needs data/times_headlines.csv (columns: title, url; source is optional)
python analyze_sentiment.py                 # writes data/times_articles_with_sentiment.csv
python check_categories.py                  # optional: prints category counts
```

`analyze_sentiment.py` and `check_categories.py` use Windows-style paths (`data\times_articles.csv`), so as written they run on Windows only.

**Note:** the headline scrapers that `main.py` imports (`scrapers/times_scraper.py`, which creates `data/times_headlines.csv`, and `scrapers/nation_scraper.py`) are not in this repo. As a result, `python main.py` and `run_pipeline.bat` fail as they stand; `run_pipeline.bat` also changes to a fixed local folder path, so it only works on the original machine. Until the scrapers are added, you have to supply `data/times_headlines.csv` yourself.

## Project structure

```
scrapers/times_articles_scraper.py  fetch article text and tag a category
analyze_sentiment.py                TextBlob polarity, subjectivity and label
dashboard/app.py                    Streamlit dashboard
data/                               times_articles_with_sentiment.csv (committed)
check_categories.py                 print category counts
main.py, run_pipeline.bat           pipeline runner (needs the missing headline scraper)
net_test.py, test_selenium.py       connection and Selenium checks
```

## Author

[George Sichinga](https://georgesichinga.github.io)
