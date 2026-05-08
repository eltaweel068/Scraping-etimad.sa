# Etimad Pre-Planning Tender Scraper

A Jupyter notebook that extracts pre-planned tender records from the Saudi procurement platform (Etimad) and exports them to Excel and CSV.

---

## Requirements

- Python 3.8+
- Chromium browser installed at `/usr/sbin/chromium-browser`
- Jupyter Notebook or JupyterLab

Install Python dependencies by running Cell 1:

```
pip install selenium pandas openpyxl beautifulsoup4 requests webdriver-manager
```

Selenium 4 includes a built-in driver manager — no manual ChromeDriver installation is needed.

---

## How to Use

Open `etimad.ipynb` and run the cells in order from top to bottom.

### Cell 1 — Install dependencies
Installs all required Python packages. Run once. Safe to skip on subsequent runs if packages are already installed.

### Cell 2 — Documentation
This markdown cell. No action needed.

### Cell 3 — Import libraries
Loads Selenium, pandas, and supporting modules into the session. Must be run before Cells 4 and 5.

### Cell 4 — Launch browser and verify connection
Starts a headless Chromium browser, navigates to the Etimad pre-planning page, and confirms the table has loaded correctly. Retries up to 3 times on failure.

If this cell fails, check:
- Chromium is installed: `chromium-browser --version`
- You have internet access
- The site structure has not changed (table selector `table.table` must exist)

**The `driver` object created here is used by Cell 5. Do not restart the kernel between Cell 4 and Cell 5.**

### Cell 5 — Navigate and extract records
This is the main scraping cell. Before running, set the target range at the top:

```python
start_record = 90   # first record number to collect
end_record   = 113  # last record number to collect
```

**What it does, step by step:**

1. **Calculates the starting page** using `math.ceil(start_record / 6)`. Since each page shows 6 records, record 90 is on page 15.

2. **Fast-forwards to the target page** by clicking the Next button repeatedly without reading any table data. This avoids processing irrelevant pages.

3. **Reads each page** in the target range. For every row, it extracts 12 columns:

| Column (Arabic) | Meaning |
|-----------------|---------|
| رقم | Record number |
| اسم_المشروع | Project name |
| الجهات | Government entity |
| الربع_السنوي | Quarter (Q1–Q4) |
| السنة | Year |
| مكان_التنفيذ | Location of execution |
| طبيعة_المشروع | Project type |
| وصف_المشروع | Project description |
| الحالة | Status |
| مدة_التنفيذ_المتوقعة_ايام | Expected duration (days) |
| مدة_التنفيذ_المتوقعة_شهور | Expected duration (months) |
| مدة_التنفيذ_المتوقعة_سنين | Expected duration (years) |

4. **Navigates to the next page** after each read using DOM staleness detection — it waits for the table to actually reload before reading again, preventing duplicate or stale data.

5. **Stops** when all records in the range are collected, or when pages run out.

6. **Exports** the results to two files in the current directory:
   - `etimad_data_{start_record}_to_{end_record}.xlsx` — right-to-left Arabic Excel layout
   - `etimad_data_{start_record}_to_{end_record}.csv` — UTF-8 with BOM for Excel compatibility

---

## Output Example

For `start_record = 90`, `end_record = 113`:

```
Target: records 90 to 113 | Starting at page 15
Navigated to page 15
Scraped record 90
Page 15 | Records: [85, 86, 87, 88, 89, 90]
...
Total records collected: 24
Missing records: []
Saved: etimad_data_90_to_113.xlsx
Saved: etimad_data_90_to_113.csv
```
