# IPL Data Analysis Project

## Overview
This project provides a comprehensive exploratory data analysis (EDA) of the Indian Premier League (IPL) dataset using Python. The analysis focuses on uncovering trends and patterns related to team performances, match dynamics, and player statistics.

## Dataset
* `matches.csv`: Contains match-level information, including venues, toss decisions, winners, and season details.
* `deliveries.csv`: Contains ball-by-ball data, providing detailed records of runs scored, wickets taken, and dismissal types.

## Tools & Libraries
* **Language:** Python
* **Data Manipulation:** Pandas, NumPy
* **Visualization:** Matplotlib, Seaborn

## Key Analysis Performed
* **Data Cleaning & Standardization:** Standardized team names (e.g., merging "Royal Challengers Bengaluru" into "Royal Challengers Bangalore") and handled missing values in city and D/L method columns.
* **Match Insights:** Analyzed season-wise match frequency and the impact of toss decisions on match outcomes.
* **Team Performance:** Calculated success ratios to determine team consistency across different seasons.
* **Player Performance:** Evaluated top-scoring batsmen (based on total runs and strike rates) and leading wicket-takers (considering economy rates).

## Detailed Insights & Visualizations

### 1. Team Dominance and Success Rates
* **Most Trophies (Pie Chart):** Chennai Super Kings and Mumbai Indians are the most successful franchises, securing 5 titles each. Kolkata Knight Riders follows with 3 titles.
* **Winning Ratios (Bar Plot):** Gujarat Titans hold the highest winning ratio at 1.33 (wins relative to matches played as team 1). Mumbai Indians and Delhi Capitals follow closely, both maintaining a winning ratio of 1.17.

### 2. Top Batsmen and Run Accumulation
* **Most Runs (Bar Plot):** Virat Kohli leads the all-time run-scorers with 8,014 runs. Shikhar Dhawan (6,769 runs) and Rohit Sharma (6,630 runs) follow.
* **Highest Individual Scores:** Chris Gayle holds the record with a monumental 175 runs off just 69 balls (strike rate of 253.62). Brendon McCullum (158 off 77) and Quinton de Kock (140 off 71) rank second and third.
* **Strike Rate (Scatter Plot):** Used to visually compare these top-performing batsmen against their calculated strike rates, highlighting explosive hitters.

### 3. Bowling Mastery and Economy
* **Best Bowling Figures (Line Plot):** Tracks the all-time highest wicket-takers. Yuzvendra Chahal leads with 205 wickets, followed by Piyush Chawla (192) and Dwayne Bravo (183).
* **Bowling Economy (Scatter Plot):** Among top wicket-takers, Lasith Malinga boasts the most economical rate at 3.41. Yuzvendra Chahal (3.80) and Jasprit Bumrah (3.81) are also highly economical.
* **Single-Match Performances:** Adam Zampa, Sohail Tanvir, and Alzarri Joseph hold the best single-match bowling figures in the dataset, each taking 6 wickets in a single match.