# Web Scraping Movies

A Python project that scrapes the 100 most highly ranked films from an archived EverybodyWiki page, then exports the results to CSV and SQLite formats.

## Features

- Downloads a snapshot of the EverybodyWiki film ranking page
- Parses the ranking table with BeautifulSoup
- Extracts the average rank, film title, release year, and Rotten Tomatoes rank
- Saves 100 records to `top_50_films.csv`
- Stores the same records in the `Top_50` table in `Movies.db`

## Project Files

| File | Description |
| --- | --- |
| `webscraping_movies.py` | Main scraping and export script |
| `top_50_films.csv` | Generated CSV containing the scraped movie data |
| `Movies.db` | Generated SQLite database containing the `Top_50` table |

## Data Schema

The CSV and SQLite table contain these columns:

| Column | Description |
| --- | --- |
| `Average Rank` | Rank assigned to the film |
| `Film` | Film title |
| `Year` | Release year |
| `Rotten Tomatoes' Top 100` | Rotten Tomatoes ranking, or `unranked` when applicable |

## Requirements

- Python 3
- Internet access
- Python packages:
  - `requests`
  - `beautifulsoup4`
  - `pandas`

## Installation

Clone the repository and install the required packages:

```bash
git clone https://github.com/GuruduttJangid97/webscraping_movies.git
cd webscraping_movies
pip install requests beautifulsoup4 pandas
```

## Usage

Run the scraper from the project directory:

```bash
python webscraping_movies.py
```

The script recreates:

- `top_50_films.csv`
- `Movies.db` with a `Top_50` table

Existing data is replaced whenever the script runs.

## Example Output

```text
Average Rank,Film,Year,Rotten Tomatoes' Top 100
1,The Godfather,1972,17
2,Citizen Kane,1941,2
3,Casablanca,1942,8
```

## Querying the SQLite Database

Using Python:

```python
import sqlite3

with sqlite3.connect("Movies.db") as conn:
    rows = conn.execute(
        'SELECT * FROM Top_50 LIMIT 10'
    ).fetchall()

for row in rows:
    print(row)
```

Using the SQLite CLI:

```bash
sqlite3 Movies.db "SELECT * FROM Top_50 LIMIT 10;"
```

## Data Source

The script reads an archived snapshot of:

- `https://web.archive.org/web/20230902185655/https://en.everybodywiki.com/100_Most_Highly-Ranked_Films`

An internet connection is required because the script fetches the archived page at runtime.
