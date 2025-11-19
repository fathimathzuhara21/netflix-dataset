# Netflix Titles Data Analysis

## Project Overview

This project performs an Exploratory Data Analysis (EDA) on the **Netflix Titles Dataset**. The goal is to understand content trends such as the distribution of Movies and TV Shows, rating categories, release patterns, genres, and overall viewing catalogue characteristics.

The dataset contains information like title, director, cast, country, rating, release year, duration, and more. This analysis converts raw data into meaningful insights using Python, pandas, matplotlib, and seaborn.

---

## Dataset Description

Key columns used in the analysis:

* **type** – Movie or TV Show
* **title** – Name of the content
* **director** – Director of the content (if available)
* **cast** – Actors in the content
* **country** – Country of production
* **date_added** – Date content was added to Netflix
* **release_year** – Original release year
* **rating** – Age-based rating (TV-MA, PG, R, etc.)
* **duration** – Runtime (Movies) / Number of seasons (TV Shows)
* **listed_in** – Genre/category
* **description** – Short summary

---

## Data Cleaning & Preparation

Steps performed before analysis:

1. Handled missing values in `director`, `cast`, `country`, and `rating` columns.
2. Converted the `date_added` column into a proper **datetime** format.
3. Extracted new columns such as:

   * **Year Added**
   * **Month Added**
   * **Content Duration (numeric)**
4. Split `listed_in` into multiple genres for multi-label analysis.
5. Removed duplicate rows.

---

## Data Analysis & Visualization

### 1. Count of Type (Movies vs TV Shows)

* **Insight:**Netflix has significantly more Movies compared to TV Shows, with Movies being more than double.
* **Visualization:** 
![Count of Type (Movies vs TV Shows)]( imgs/1.png)
### 2. Rating Distribution

* **Insight:** Most titles are rated **TV-MA**, followed by **TV-14** and **R**.
* **Visualization:** 
![Rating Distribution](imgs/2.png)
### 3. Relation between Type and Rating

* **Insight:** This comparison shows how Movies and TV Shows differ across rating categories:

TV-MA is the most common rating for both Movies and TV Shows.

Movies dominate in categories such as PG-13, R, PG, and TV-14.

TV Shows have a stronger presence in children-friendly categories like TV-Y, TV-Y7, and TV-PG.
* **Visualization:**
![Relation between Type and Rating](imgs/3.png)
### 4. Movies vs TV Shows (Pie Chart)

* **Insight:** This pie chart clearly shows the proportion of Movies and TV Shows on Netflix.
Movies make up the majority of the content, while TV Shows represent a smaller share.
* **Visualization:** 
![Movies vs TV Shows (Pie Chart)](imgs/4.png)
### 5. Distribution by Release Year

* **Insight:This histogram shows how many Netflix titles were released each year.
A clear spike can be observed in recent years, indicating rapid content production and acquisitions.
* **Visualization: 
![Distribution by Release Year](imgs/5.png)

---

## Recommendations for Netflix

1. **Increase Regional Content:** Countries like India and Japan show increasing popularity; adding more regional content can boost engagement.
2. **Balance Movie/Series Ratio:** As TV Shows grow in demand, Netflix can consider increasing original series production.
3. **Improve Family-Friendly Content:** Ratings show fewer Kids/Family titles; expanding this category can attract younger audiences.
4. **Genre Optimization:** Trending genres like Dramas and International content can be prioritized for future acquisitions.

---

## Project Files

* `netflix.ipynb` – Full analysis notebook
* `README.md` – Project overview (this file)
* Dataset: `netflix_titles.csv` (from Kaggle)

---

## Conclusion

This analysis helps understand Netflix’s content library characteristics, release patterns, and rating distribution. Visual insights reveal broader trends that can assist in platform strategy, content planning, and viewer engagement improvement.

If you'd like, I can add **images**, **graphs**, or a more stylish README with icons and tables.
