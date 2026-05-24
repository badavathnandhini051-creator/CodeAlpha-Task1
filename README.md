# 🕷️ Job Listings Web Scraper

A Python web scraping project that collects job listings from **Python.org/jobs** and **TimesJobs**, and exports them to `job_listings.csv` and `job_listings.json`.

---

## 📁 Project Structure

```
web-scraping-job-listings/
│
├── web_scrapping.ipynb     # Jupyter Notebook (task walkthrough)
├── job_scraper.py          # Main scraper script
├── job_listings.csv        # Output: scraped job data (CSV)
├── job_listings.json       # Output: scraped job data (JSON)
├── requirements.txt        # Python dependencies
└── README.md               # This file
```

---

## 🔍 Data Sources

| Source | Type | Jobs Scraped |
|--------|------|--------------|
| [Python.org/jobs](https://www.python.org/jobs/) | Python developer roles (global) | All paginated listings |
| [TimesJobs](https://www.timesjobs.com/) | Data analyst roles (India-focused) | 3 pages × keyword |

---

## 📊 Output Columns

| Column | Description |
|--------|-------------|
| `Title` | Job title |
| `Company` | Hiring company |
| `Location` | Job location or experience range |
| `Job Type` | Full-time / Contract / Freelance |
| `Skills` | Required skills (from TimesJobs) |
| `Date Posted` | When the job was posted |
| `URL` | Direct link to the job listing |
| `Source` | Which site it was scraped from |
| `Scraped At` | Timestamp of when data was collected |

---

## ⚙️ Setup & Installation

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/web-scraping-job-listings.git
cd web-scraping-job-listings
```

### 2. (Optional) Create a Virtual Environment

```bash
python -m venv venv
source venv/bin/activate        # Linux/Mac
venv\Scripts\activate           # Windows
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 🚀 How to Run

### Option A — Run the Python script directly

```bash
python job_scraper.py
```

### Option B — Run via Jupyter Notebook

```bash
jupyter notebook web_scrapping.ipynb
```

Run all cells in order. The notebook guides you through each scraper step-by-step.

---

## 📤 Output Example

```
📊 Total jobs collected: 35
📁 Sources: {'Python.org': 15, 'TimesJobs': 20}

Title                        Company              Location
Senior Python Developer      DataStream Labs      Remote / USA
Data Analyst                 Infosys Limited      Bengaluru | 2–5 yrs
...
```

Files saved:
- `job_listings.csv` — open in Excel / Google Sheets
- `job_listings.json` — use in web apps or APIs

---

## ⚠️ Notes & Limitations

- **Rate limiting**: A polite delay of 1.5 seconds is built in between page requests to avoid overloading the servers.
- **403 Errors**: Some sites may block scraping in restricted environments (e.g. cloud sandboxes). Run the script from your local machine for best results.
- **Site structure changes**: If a website updates its HTML layout, the CSS selectors in the scraper may need to be updated.
- **Legal**: Always check a website's `robots.txt` and Terms of Service before scraping.

---

## 🛠️ Tech Stack

- **Python 3.8+**
- `requests` — HTTP requests
- `beautifulsoup4` — HTML parsing
- `pandas` — data manipulation and CSV export
- `urllib3` — SSL warning suppression

---

## 📜 License

This project is for educational purposes. Use responsibly.
