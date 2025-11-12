# Mytek E‑commerce Analysis

This repository contains a small data engineering + analysis workflow for scraping, gathering, cleaning, and reporting product data from the Mytek online store. It includes Jupyter notebooks used to collect and prepare the data, cleaned CSVs ready for analysis, Power BI reports (.pbix) and a presentation.

The goal of this project is:
- to gather product information from Mytek,
- to clean and consolidate multiple scraped datasets,
- to produce dashboards and KPIs for e-commerce performance and product inventory, and
- to share a reproducible pipeline (notebooks + datasets) for further analysis.

---

Table of contents
- Repository structure
- Quick start (run locally)
- Notebooks (what each does)
- Data files (what they contain)
- Visualizations & reports
- Recommendations (Git, LFS, .gitignore)
- Contributing
- License & Contact

---

Repository structure (top-level)
- .ipynb_checkpoints/  
- Key-success-metrics-for-ecommerce.png
- Mytek analysis.pbix
- Presentation1.png
- Presentation1.pptx
- Presentation1/ (folder)
- Top-kpis-for-ecommerce.png
- data cleaning.ipynb
- data exporting.pbix
- data structuring with power query.png
- data.csv
- data_before_cleaning.csv
- gathering data.ipynb
- mytek scrapingvy cat.ipynb
- mytek_products.csv
- mytek_products_all_categories.csv
- mytek_products_another_categories.csv
- mytek_products_cleaned.csv
- search.txt

(If you add or move files, update this README accordingly.)

---

Quick start (run locally)

1. Clone the repository
   - SSH:
     git clone git@github.com:MohamedAminBrahmi/Summer_Intern_Mytek_Analysis.git
   - HTTPS:
     git clone https://github.com/MohamedAminBrahmi/Summer_Intern_Mytek_Analysis.git

2. Create and activate a Python virtual environment (recommended)
   - Windows (PowerShell):
     python -m venv .venv
     .\.venv\Scripts\Activate.ps1
   - macOS / Linux:
     python3 -m venv .venv
     source .venv/bin/activate

3. Install typical Python dependencies (not all may be required depending on the notebook)
   pip install jupyter pandas numpy requests beautifulsoup4 lxml openpyxl matplotlib seaborn notebook

   Note: If you produce a requirements.txt for this repo, replace the pip command with:
   pip install -r requirements.txt

4. Launch Jupyter Notebook / Lab and open the notebooks:
   jupyter notebook
   - Open and run:
     - gathering data.ipynb (data collection / scraping)
     - mytek scrapingvy cat.ipynb (category scraper / additional scraping)
     - data cleaning.ipynb (cleaning & merging)
   - After cleaning, use or open data.csv / mytek_products_cleaned.csv for analysis.

5. Power BI reports
   - Open the .pbix files (Mytek analysis.pbix, data exporting.pbix) in Power BI Desktop to view dashboards and visualizations produced from the cleaned CSVs.

---

Notebooks — purpose & recommended run order

1. gathering data.ipynb
   - Short notebook used to demonstrate basic data gathering; run this first if you want a light check of the pipeline.

2. mytek scrapingvy cat.ipynb
   - Main scraping notebook. This collects product details from Mytek categories and writes raw CSV output (several CSVs are present in the repo).
   - Requirements: requests/beautifulsoup4 (or Selenium if used by the notebook). Check the first cells for exact imports.

3. data cleaning.ipynb
   - Cleans and combines the collected CSV files. Produces:
     - data_before_cleaning.csv (raw)
     - data.csv (cleaned / processed)
     - mytek_products_cleaned.csv (structured product dataset)
   - Run this to reproduce the cleaned datasets used for dashboards.

Notes:
- Open each notebook and run the cells sequentially. The notebooks contain explanatory text and code comments.
- If a notebook depends on local credentials or custom configuration, check the top cells and adjust paths and variables.

---

Data files — summary

- data_before_cleaning.csv
  - Raw collected data snapshot (pre-cleaning). Useful for traceability.

- data.csv
  - Processed dataset (cleaner, normalized). Intended to be the primary dataset for analysis.

- mytek_products*.csv
  - Several CSVs from different scraping runs or categories:
    - mytek_products.csv
    - mytek_products_all_categories.csv
    - mytek_products_another_categories.csv
    - mytek_products_cleaned.csv (consolidated and cleaned)

- search.txt
  - Short notes or search queries used during the scraping stage.

File sizes in this repo are moderate (CSV files are a few hundred KB — ~1 MB), so they are okay to store directly in Git. If you plan to keep larger binaries or export versions, consider Git LFS.

---

Visualizations & reports

- Mytek analysis.pbix
  - Power BI report containing dashboards and KPIs based on the cleaned product data.

- data exporting.pbix
  - Power BI file that demonstrates data export or reporting flows.

- Presentation1.pptx / Presentation1/
  - Slide deck(s) summarizing the analysis and key findings (for stakeholder presentation).

- Images
  - Key-success-metrics-for-ecommerce.png
  - Top-kpis-for-ecommerce.png
  - data structuring with power query.png
  - Presentation1.png

---

Recommendations & best practices

- Tracking large binaries
  - If you add bigger Power BI files, videos or data dumps > 50–100 MB, enable Git LFS:
    git lfs install
    git lfs track "*.pbix"
    git add .gitattributes
    git commit -m "Track pbix with Git LFS"

- Suggested .gitignore (example — create this file if not present)
  ```
  # Jupyter / Python
  .ipynb_checkpoints/
  __pycache__/
  *.pyc

  # Virtual env
  .venv/
  venv/

  # OS
  .DS_Store
  Thumbs.db
  ```

- Reproducibility
  - Consider adding a `requirements.txt` or `environment.yml` (conda) with pinned package versions to ensure reproducible runs:
    pip freeze > requirements.txt
  - If any notebook uses secrets/keys (none should be committed), keep them in environment variables or a `.env` file ignored by git.

- Notebook cleanliness
  - If you plan to publish the repo, consider clearing large output cells from notebooks before committing, or convert notebooks to `.py` scripts for production code using `nbconvert`.

---

How to cite / reuse
- Feel free to reuse the notebooks and data for learning or to extend the scraping and analysis.
- If using the code in your own project, please keep author attribution.

Contributing
- Open an issue or pull request for improvements.
- Suggested small contributions:
  - Add requirements.txt
  - Add a Conda environment file
  - Make a small script to run the pipeline end-to-end (scrape -> clean -> export)

License
- Add your preferred license file (e.g., MIT). If you want, add a LICENSE file; otherwise clarify intended license here.

Contact
- MohamedAminBrahmi — repository owner (see your GitHub profile for contact details)

---

Thanks for building this — the notebooks and PBIX files make a nice end-to-end demo of scraping, cleaning and reporting. If you want, I can:
- generate a concise requirements.txt based on the notebooks,
- create a small CONTRIBUTING.md and LICENSE (MIT) draft,
- or prepare and open a PR that adds this README to your repo (I can do the push for you if you want me to — tell me whether to create a new branch or commit directly to main).
