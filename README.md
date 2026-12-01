# Uni Basel Course Scraping

Data Management for Business Analytics – PS, Uni Graz, WS 2026/27 (Fleiß / Thalmann)

## Goal
Scrape all courses of the current academic year (HS 2026 + FS 2027) from the
University of Basel course directory (https://vorlesungsverzeichnis.unibas.ch),
build a clean CSV dataset, and analyse how often AI is mentioned in courses.

## Team
| Role | Person | Responsible for |
|---|---|---|
| Lead & analysis | Shahroz | coordination, keyword list, AI analysis, documentation |
| Crawler | TBD | collect all course detail URLs (`src/01_crawl.py`) |
| Parser | TBD | extract all fields from detail pages (`src/02_parse.py`) |
| Cleaning & QA | TBD | cleaning, codebook, verification (`src/03_clean.py`) |

## Structure
- `src/` – scraping and cleaning scripts
- `notebooks/` – analysis notebook
- `data/` – output CSVs (raw HTML is cached locally in `data/raw_html/`, not committed)

## Setup
