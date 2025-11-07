# IPL Match Analytics & Data Visualization using Tableau
An interactive Tableau project analyzing IPL (Indian Premier League) data from 2008–2019. The dashboard uncovers insights about top-performing players, team trends, and match dynamics across venues and seasons.

## 🔗 Tableau Dashboard
Explore the live dashboard here:  
[Tableau Public - IPL Analytics Dashboard](https://public.tableau.com/app/profile/raviteja.buchaiahgari/viz/Group47FinalProject1/Dashboard1)

## 📊 Data Sources
The data for this project was taken from [Kaggle - IPL Dataset](https://www.kaggle.com/datasets/nowke9/ipldata).  
- **match_data.csv** – Ball-by-ball level data of IPL matches from 2008–2019  
- **match_info_data.csv** – Match-level summary including results, teams, and venues  

## 🧹 Data Preprocessing
Performed basic cleaning and formatting before visualizing:
- Replaced `NULL` values in *Byes*, *LegByes*, *Wides*, and *NoBalls* columns with `0`  
- Removed irrelevant columns such as `cricsheetID`, `other_wicket_type`, `player_dismissed`, etc.  
- Filled missing city names with “Dubai” using calculated fields  
- Converted date columns into proper date formats  
- Hidden unused fields for a cleaner Tableau data model  

## 📈 Key Analysis & Visualizations
The Tableau dashboard includes multiple views answering these analytical questions:
1. **Top 10 Run Scorers per Season** 
2. **Top 10 Wicket Takers per Season** 
3. **Most 'Man of the Match' Awards per Season** 
4. **Top Run Scorers for a Team at a Venue** 
5. **Top Wicket Takers for a Team at a Venue** 
6. **Match Wins Based on Toss Outcome** 
7. **Player Strike Rate Across Seasons** 
8. **Extra Runs Conceded by Bowlers per Season** 
9. **Team Wins Across Venues** 
10. **Match Performance Comparison** 

## ⚙️ Interactivity
The dashboard includes several dynamic controls:
- **Season Filter** → Switch between IPL years (2008–2019)  
- **Team & Venue Filters** → Analyze venue-specific performance  
- **Player Filter** → View strike rate or extras for specific players  
- **Match ID Filter** → Compare two teams' performances in any match  

These interactive parameters enable a smooth exploration experience for coaches, analysts, and fans.

## 💡 Insights
- Identified top-performing players each season  
- Measured the impact of toss decisions on match outcomes  
- Highlighted team-specific venue advantages  
- Compared batting strike rates and bowling efficiency across years  

## 🧰 Tools & Technologies
- **Tableau Public** — Dashboard creation and visualization  
- **Python** — Data cleaning and preprocessing  


## 👤 Author
**Ravi Teja Buchaiahgari**  
📊 Tableau Public: [Raviteja Buchaiahgari](https://public.tableau.com/app/profile/raviteja.buchaiahgari)  
📧 Email: rbuchaia@asu.edu  

> *This project was originally developed during my coursework at Arizona State University. This repository represents my individual implementation, extension, and publication of the project.*

