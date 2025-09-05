# Book Scraper

[![Python](https://img.shields.io/badge/Python-3.7%2B-blue?logo=python)](https://python.org/) [![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-green?logo=mongodb)](https://mongodb.com/) [![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

Python scraper for books.toscrape.com, saves to MongoDB.

## Features
- Scrapes book info, images
- Stores in MongoDB
- Handles pagination

## Tech
- Python, BeautifulSoup, Requests, PyMongo

## Install & Run
```bash
pip install -r requirements.txt
python scrapper.py
```

## Config
- Update MongoDB URI in `scrapper.py`

## Troubleshooting
- Check MongoDB URI, internet, permissions

## Future
- More fields, error handling, scheduling
