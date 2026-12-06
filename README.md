# Olympic Sports Analysis (1896–2016)

An end-to-end Exploratory Data Analysis (EDA) and Business Intelligence project analyzing Olympic Games history from 1896 to 2016. Built using PostgreSQL, Microsoft Excel, and Power BI, this project explores historical trends in athlete participation, sports and events, medal distribution, gender representation, and regional performance.

## Project Overview

This project analyzes historical Olympic data across Summer and Winter Games editions. It focuses on understanding how the Olympic Games evolved over time through participation trends, sports and event expansion, athlete demographics, medal achievements, and regional representation.

The workflow includes relational database analysis using PostgreSQL, exploratory analysis using Excel, and an interactive five-page Power BI dashboard.

## Tools & Technologies

- **Database:** PostgreSQL 18 — SQL queries, joins, aggregations, CTEs, window functions, and analytical queries.
- **Spreadsheet Analysis:** Microsoft Excel — Pivot Tables, Pivot Charts, data exploration, and summary analysis.
- **Business Intelligence:** Power BI Desktop — data modeling, relationships, DAX measures, slicers, and interactive dashboards.
- **Documentation:** MECE analytical framework and project presentation.

## Data Model (11 Normalized Tables)

The project uses 11 relational tables:

- **Fact / Bridge Tables:** games_competitor, competitor_event, games_city, person_region.
- **Dimension Tables:** games, city, sport, event, person, noc_region, medal.

The tables are connected through primary and foreign key relationships to support multi-dimensional Olympic analysis.

## MECE Breakdown & Power BI Dashboard Structure

The analysis is organized into five analytical pillars covering 18 core business questions.

### 1. Olympic Overview (Executive Summary)

**Focus:** Overall Olympic Games statistics, Summer and Winter Games distribution, historical growth, and host city analysis.

**Visuals:**
- KPI Cards — Total Games, Summer Games, Winter Games, Sports, and Events.
- Donut Chart — Games by Season.
- Column Chart — Games Distribution Across Decades.
- Bar Chart — Top 10 Host Cities.

### 2. Sports & Events (Program Analysis)

**Focus:** Sports distribution, event growth, sport-wise participation, and gender representation across events.

**Visuals:**
- Events by Season.
- Top Sports by Event Count.
- Events by Gender.
- Athlete Participation Trends Across Olympic Years.

### 3. Participants (Athlete Analysis)

**Focus:** Athlete demographics, gender distribution, age analysis, and country-wise participation.

**Visuals:**
- KPI Cards — Total Participants, Male Participants, Female Participants, and Average Age.
- Donut Chart — Participants by Gender.
- Column Chart — Athlete Age Distribution.
- Bar Chart — Top 10 Countries by Participants.

### 4. Medal Analysis (Performance Analysis)

**Focus:** Gold, Silver, and Bronze medal distribution, top-performing countries, and medal trends across Olympic editions.

**Visuals:**
- KPI Cards — Total Medals, Gold Medals, Silver Medals, and Bronze Medals.
- Bar Chart — Top 10 Countries by Gold Medals.
- Stacked Bar Chart — Medal Distribution by Sport.
- Line Chart — Medal Trends Across Olympic Years.

### 5. Regional Analysis (Geographical Analysis)

**Focus:** Regional participation, country representation, and medal achievements across regions.

**Visuals:**
- KPI Cards — Total NOCs, Participants, and Medals.
- Line Chart — Participating Regions Across Olympic Years.
- Bar Chart — Top 10 Regions by Participants.
- Stacked Bar Chart — Medal Distribution by Region.

## Key Analytical Areas

- **Global Participation:** Explore how athlete and regional participation changed across Olympic editions.
- **Sports & Events Evolution:** Analyze the growth of sports and events over time.
- **Gender Representation:** Examine male and female participation and the evolution of women's events.
- **Medal Performance:** Identify leading countries and sports based on medal achievements.
- **Regional Analysis:** Understand geographical participation and medal distribution.

## Repository Structure

```text
Olympic-Sports-Analysis/
│
├── sql/
│   └── Olympic_EDA_Queries.sql
│
├── excel/
│   └── EDA_SQL_Insights.xlsx
│
├── powerbi/
│   ├── Dashboard.pbix
│   └── Power_BI_Insights.pbix
│
├── documentation/
│   └── MECE_Breakdown.docx
│
├── presentation/
│   └── Olympic_Games_Analytics.pptx
│
└── README.md
```

## Project Outcomes

This project demonstrates practical skills in relational database analysis, exploratory data analysis, SQL-based problem solving, data modeling, DAX calculations, and interactive dashboard development.

It provides a structured analytical view of Olympic history and demonstrates how raw historical data can be transformed into meaningful insights.

## Skills Demonstrated

- PostgreSQL and Advanced SQL
- Exploratory Data Analysis (EDA)
- Microsoft Excel and Pivot Tables
- Power BI and DAX
- Data Modeling and Relationships
- Data Visualization
- Business Analysis and Storytelling
