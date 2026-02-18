# T20 World Cup Data Analytics Project

## Project Overview
This project provides a data-driven solution to select the "Best 11" cricket team from the 2022 T20 World Cup. The workflow encompasses the entire data lifecycle: automated web scraping, data cleaning with Python, and interactive dashboarding in Power BI to evaluate player performance against specific role-based KPIs.

## Technical Stack
* **Data Collection:** Bright Data (Web Scraping with JavaScript)
* **Data Processing:** Python, Pandas, Jupyter Notebook
* **Visualization:** Power BI Desktop
* **Data Source:** ESPN Cricinfo

---

## Project Architecture

### 1. Data Collection
Web scraping was utilized to extract raw datasets from ESPN Cricinfo. The scraping logic was built using JavaScript-based collectors to gather:
* **Match Summary:** Results, venues, and dates.
* **Batting Statistics:** Individual player runs, balls faced, and strike rates.
* **Bowling Statistics:** Wickets, economy rates, and dot ball counts.
* **Player Metadata:** Descriptive info such as batting/bowling styles and player roles.

### 2. Data Cleaning and Transformation
Raw JSON data was processed using Python and Pandas. Key transformations included:
* **Flattening:** Converting nested JSON records into flat CSV structures.
* **Data Sanitization:** Cleaning player names by removing non-alphanumeric characters and markers like `(c)` or `†`.
* **Feature Engineering:** * Created `match_id` to enable relational mapping between tables.
    * Derived `Out/Not Out` status from dismissal strings.
    * Calculated boundary runs (4s and 6s) as separate metrics.

### 3. Data Modeling
A Star Schema was implemented in Power BI to optimize performance:
* **Fact Tables:** Batting and Bowling summaries.
* **Dimension Tables:** Player details and Match results.
* **Relationships:** Established one-to-many relationships using `match_id` and `player_name`.

### 4. DAX and Visualization
Custom DAX measures were created to define player value:
* **Batting Metrics:** Total Runs, Strike Rate, Average, and Boundary %.
* **Bowling Metrics:** Economy, Bowling Strike Rate, and Dot Ball %.
* **Selection Logic:** Dynamic filters were applied to identify top performers per role.

---

## Role Selection Criteria
The "Best 11" were selected based on the following logic:

| Role | Metric | Benchmark |
| :--- | :--- | :--- |
| **Openers** | Strike Rate / Average | SR > 140, Avg > 30 |
| **Anchors** | Average / Balls Faced | Avg > 40, SR > 125 |
| **Finishers** | Strike Rate | SR > 150, Avg > 25 |
| **All-Rounders** | Combined SR & Economy | Bat SR > 140, Econ < 7.0 |
| **Fast Bowlers** | Bowling Strike Rate | BSR < 16, Econ < 7.5 |

---

## Repository Structure
* `/Data_Collection`: JavaScript scraping scripts.
* `/t20_data_preprocessing`: Jupyter Notebooks for data cleaning.
* `/t20_csv_files`: Final CSV files used for analysis.
* `/Cricket-Best-11.pbix`: The .pbix Power BI project file.

## How to Run
1. **Python Setup:** Ensure Pandas is installed to run the preprocessing notebooks.
2. **Dashboard:** Open the `.pbix` file in Power BI Desktop to view the interactive player analysis and final team selection.

## Credits
* Data Source: ESPN Cricinfo.
* Project based on the Codebasics data analytics series.
