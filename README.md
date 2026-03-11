# ⚪ Real Madrid CF: Season Performance Dashboard (2025/26)

Interactive data visualization project built with **Tableau** analyzing Real Madrid's performance during the **2025/2026 season**.

---

# 📊 Project Overview
This dashboard analyzes Real Madrid's tactical and statistical performance using match-level data. The goal is to provide insights into scoring efficiency, opponent vulnerability, and disciplinary behavior across home and away fixtures.

The dashboard focuses on:

- Key Performance Indicators (KPIs)
- Goal distribution
- Shot accuracy and conversion
- Opponent analysis
- Discipline metrics

---

# 🖥 Final Interactive Dashboard

*(Insert dashboard screenshot here)*


![Dashboard](p1.png)


Description:

The final dashboard provides a full overview of Real Madrid's season including:

- Total Goals
- Shot Accuracy
- Home vs Away performance
- Disciplinary statistics

Interactive filters allow users to explore performance by opponent and match location.

---

# ⚽ Tactical Analysis: Goals vs Opponent

![Dashboard](p5.png)

Description:

This visualization highlights which teams conceded the most goals against Real Madrid and helps identify opponents most vulnerable to Madrid's attack.

---

# 💾 Dataset

The project uses cleaned match statistics datasets for **Real Madrid 2025/2026 season analysis**.

## 📂 Available Data Files

### Main Dataset

Contains the original match statistics before filtering.

Download file:
[SP1.csv](SP1.csv)

---

### Away Matches Dataset

Filtered dataset containing **matches where Real Madrid played away**.

Download file:
[awayR.csv](awayR.csv)

---

### Home Matches Dataset

Filtered dataset containing **matches where Real Madrid played at home**.

Download file:
[homeR.csv](homeR.csv)

---

## 📊 Dataset Description

The datasets include match-level statistics such as:

* Home Team
* Away Team
* Full Time Goals
* Half Time Goals
* Shots
* Shots on Target
* Corners
* Fouls
* Yellow Cards
* Red Cards
* Match Location (Home / Away)

These datasets were used to analyze:

* Goal scoring performance
* Shot efficiency
* Opponent vulnerability
* Disciplinary statistics

## Data Sources

**Match Results**  
Full-time and half-time scores for all league fixtures.

**Match Events**  
Detailed records including:

- Shots
- Corners
- Fouls
- Yellow Cards
- Red Cards

**Venue Context**  
Matches are categorized as:

- Home (Santiago Bernabéu)
- Away Matches

This allows analysis of location-based performance.



# 🛠 Methodology

## Data Cleaning
Missing values were handled using:

```tableau
ZN()
```

This ensures NULL values do not affect aggregations.

## Feature Engineering
New calculated fields were created including:

- Shot Conversion Rate
- Total Madrid Goals

## Visualization
The dashboard uses:

- Dark theme UI
- KPI indicators
- Interactive filters
- Treemap and comparison charts

# 📌 Future Improvements

Several improvements can enhance the analytical depth and usability of the dashboard using the current dataset.

### Performance Analysis

* Add deeper analysis comparing **Home vs Away performance**, including goals scored, shots, and shot accuracy.
* Create visualizations to analyze **goal distribution between first half and second half matches**.

### Opponent Analysis

* Expand opponent analysis to identify:

  * Teams conceding the most goals to Real Madrid.
  * Teams limiting Real Madrid’s shooting accuracy.
  * Defensive performance against different opponents.

### Shooting Efficiency

* Add advanced views comparing:

  * **Total shots vs shots on target**
  * **Shot conversion rate vs total goals**
* Introduce ranking charts for teams based on shooting efficiency.

### Discipline Analysis

* Improve disciplinary insights by comparing:

  * **Yellow vs Red cards**
  * **Discipline in Home vs Away matches**
* Add charts showing which matches had the highest disciplinary actions.

### Match Insights

* Introduce filters to explore performance by:

  * Opponent team
  * Match location (Home / Away)
  * Match results (Win / Draw / Loss)

### Dashboard Usability

* Improve interactivity using **dynamic filters and highlight actions**.
* Optimize layout to better emphasize **KPIs such as Wins, Total Goals, and Shot Accuracy**.

### Deployment

* Publish the dashboard on **Tableau Public** to make the analysis accessible online.


# 👨‍💻 Author

**Moaz Asharf**  
Data Visualization Enthusiast


# ⭐ Project Goal

The purpose of this project is to demonstrate practical skills in:

- Data Cleaning
- Data Visualization
- Tableau Dashboard Design
- Sports Analytics

