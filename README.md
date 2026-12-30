## CodSoft Data Science & Analytics Internship (`CODSOFT_TASKNO`)

![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib%20%26%20Seaborn-Visualization-orange)
![BeautifulSoup](https://img.shields.io/badge/Web%20Scraping-BeautifulSoup4-green)

This repository contains my end-to-end **Data Science & Analytics** internship projects completed in Python (JupyterLab). The projects cover data cleaning, exploratory data analysis (EDA), customer/audience segmentation, and automated web scraping with pricing analysis.

---

## Project Overview

| Task | Module | Key Focus | Output Artifacts |
| :--- | :--- | :--- | :--- |
| **Task 1** | Data Cleaning & Preprocessing | Handling missing values, fixing misplaced fields, parsing dates & durations on `netflix_titles.csv` | `netflix_titles_cleaned.csv` |
| **Task 2** | Exploratory Data Analysis (EDA) | Descriptive statistics, genre & country distributions, release-to-addition lag, and anomaly detection | `netflix_eda_report.md` |
| **Task 4** | Customer & Audience Segmentation | Geographic & age-tier segmentation, growth trends (2015–2021), and market matrix heatmap | `Task4_Customer_Segmentation_Report.png` |
| **Task 5** | Web Scraping & Pricing Analysis | Scraping product catalogs from `books.toscrape.com`, price tiering, rating spread, and visual reporting | `scraped_products_clean.csv`, `scraped_products_clean.xlsx`, `Task5_Web_Scraping_Report.png` |

---

## Key Highlights & Results

### 1. Data Cleaning (`netflix_titles.csv`)
* Started with **8,807 rows × 12 columns** and **0 exact duplicates**.
* Fixed **3 misplaced entries** where duration values appeared in the `rating` column.
* Handled missing values across `director` (2,634), `cast` (825), `country` (831), `rating` (4), and `duration` (3), and dropped **10 rows** with missing `date_added`.
* Engineered new features: `year_added`, `duration_num`, and `duration_unit`.
* Exported the cleaned dataset as `netflix_titles_cleaned.csv` with a final shape of **8,797 rows × 15 columns**.

### 2. Exploratory Data Analysis (EDA)
* **Catalog Split:** **69.69% Movies** (6,131) and **30.31% TV Shows** (2,666).
* **Growth Trajectory:** Additions peaked in **2019** (1,424 Movies, 592 TV Shows), followed by 2020 (1,284 Movies, 595 TV Shows) and 2021 (993 Movies, 505 TV Shows).
* **Top Markets & Ratings:** Led by the **United States** (2,812), **India** (972), and the **United Kingdom** (418). Mature audiences dominate via `TV-MA` (3,205) and `TV-14` (2,157).
* **Top Genres:** *International Movies* (2,752), *Dramas* (2,427), *Comedies* (1,674), and *International TV Shows* (1,350).
* **Freshness Lag:** TV Shows have a median release-to-Netflix lag of **0.0 years** (mean 2.30 years), compared to **2.0 years** (mean 5.73 years) for Movies.
* **Outliers & Anomalies:** Movies average **99.58 mins** (range: 3–312 mins); TV Shows average **1.75 seasons** (max: 17 seasons for *Grey's Anatomy*). Identified **14 rows** where `year_added < release_year`.

### 3. Customer & Audience Segmentation (Task 4)
* Analyzed **7,887 valid records** after mapping content ratings to age tiers and filtering unknown primary countries.
* **Format Breakdown:** 5,609 Movies and 2,278 TV Shows.
* **Audience Tiers:** Adults (**3,722**), Teens (**2,412**), Older Kids / Family (**1,054**), and Kids (**699**).
* **Top 5 Most Valuable Segments:**
  1. United States – Adults (**1,523**)
  2. United States – Teens (**801**)
  3. India – Teens (**568**)
  4. United States – Older Kids / Family (**485**)
  5. United States – Kids (**362**)
* Generated a 4-panel dashboard (`Task4_Customer_Segmentation_Report.png`) covering top markets, age distribution, consumption growth, and a market-by-age heatmap.

### 4. Web Scraping & Pricing Analysis (Task 5)
* Scraped **100 unique products** across 5 pages of `https://books.toscrape.com` using `requests` and `BeautifulSoup4`.
* **Pricing Metrics:** Average price **£34.56** | Median price **£34.78** | Average rating **2.93 / 5.0**.
* **Price Tiers:** Premium (>£40): **40**, Mid-Range (£20–£40): **34**, Budget (<£20): **26**.
* Exported clean outputs to CSV/Excel and saved a 4-panel visual report (`Task5_Web_Scraping_Report.png`).

---

## Tech Stack

* **Language:** Python 3.12
* **Data Manipulation:** `pandas`
* **Visualization:** `matplotlib`, `seaborn`
* **Web Scraping:** `requests`, `beautifulsoup4`
* **Spreadsheet Export:** `openpyxl`
* **Environment:** JupyterLab

---

## Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com/maheshyadav938099-wq/CODSOFT_TASKNO.git
   cd CODSOFT_TASKNO
   ```

2. **Install dependencies:**
   ```bash
   pip install requests beautifulsoup4 pandas matplotlib seaborn openpyxl
   ```

3. **Run the notebooks:**
   Open JupyterLab (`jupyter lab`) and execute each task notebook in order.

---

## Author

**G. T. Mahesh**  
GitHub: [@maheshyadav938099-wq](https://github.com/maheshyadav938099-wq)