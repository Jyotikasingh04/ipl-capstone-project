# 🏏 IPL Capstone Project

## 📌 Overview  
The **IPL Capstone Project** is a comprehensive analysis of Indian Premier League (IPL) match data.  
The aim is to explore the dataset, generate insights about team and player performance, and summarize the tournament with **Key Performance Indicators (KPIs)**.  

This project uses **Python, Pandas, Matplotlib, and Seaborn** to clean, analyze, and visualize the dataset.  

---

## 🎯 Problem Statement  
The IPL is one of the biggest T20 cricket leagues. With hundreds of matches and players, it becomes challenging to understand:  
- Which teams perform consistently well?  
- How much does the toss impact the results?  
- Who are the best-performing players?  
- What venues favor batting or bowling sides?  

This project answers these questions through **EDA + Visualizations**.  

---

## 📂 Dataset  
- **File:** `IPL.csv`  
- **Size:** 74 rows × 20 columns  
- **Columns include:**  
  - `match_id`, `date`, `venue`, `stage`  
  - `team1`, `team2`, `match_winner`, `margin`  
  - `toss_winner`, `toss_decision`  
  - `first_ings_score`, `second_ings_score`  
  - `player_of_the_match`, `top_scorer`, `best_bowling`  

---

## 📌 Key Performance Indicators (KPIs)  

| KPI | 
|-----|
| 🏆 **Most Successful Team** 
| 💯 **Top Scorer**
| 🎖️ **Most Player of the Match Awards** 
| 🎯 **Best Bowling Performance** 
| ⚡ **Highest Winning Margin**
| 🏟️ **Most Popular Venue**
| 🥇 **Toss Impact** 

👉 (Values will be calculated from dataset in the notebook.)  

---

## 🔎 Analysis Workflow  
1. **Data Loading & Cleaning**  
   - Handled missing values  
   - Converted datatypes where necessary  

2. **Exploratory Data Analysis (EDA)**  
   - Team performance (wins/losses)  
   - Toss decision trends (bat vs field)  
   - Venue-wise match distributions  
   - Player-level stats  

3. **Visualizations**  
   - Bar charts for team & player wins  
   - Pie charts for toss decisions  
   - Count plots for Player of the Match awards    

---

## 📊 Visualizations  

Some key plots include:  
- **Team Win Count**  
- **Top Scorers Distribution**  
- **Player of the Match Frequency**  
- **Toss Decision Analysis**  
- **Winning Margin Trends**  

---

## 💡 Key Insights  
- Toss does not always guarantee victory.  
- Certain venues favor chasing teams.  
- A few players consistently dominate (both batsmen & bowlers).  
- Margin of victory varies significantly depending on pitch conditions.  

---

## 🚀 How to Run  
1. Clone this repository  
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
