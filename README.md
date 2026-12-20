# Bocholt house listings (buy + rent)

Runs daily on GitHub Actions, scrapes the sources in `scraper/config.py`, removes duplicates across portals,
and publishes two filterable pages: `/buy/` and `/rent/`.

## Setup (5 minutes)
1. Create a new GitHub repo and upload everything in this folder (keep the `.github` folder).
2. Repo -> Settings -> Pages -> Source: **GitHub Actions**.
3. Repo -> Actions -> "Daily Bocholt listings" -> **Run workflow**. Open the log and check the
   "[buy] Source: N listings" lines.
4. Your sites: `https://<user>.github.io/<repo>/buy/` and `.../rent/`.

## If a source shows 0 listings
Portals change their HTML and some block bots. Open the search in your browser, set filters, paste the URL
into `scraper/config.py`, or send me the log and I'll adjust the parser.
