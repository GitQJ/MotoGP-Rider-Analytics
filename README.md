# MotoGP-Rider-Analytics
MotoGP Rider Analytics: Interactive Plotly &amp; Seaborn Visualisations of Riders, Bikes and Countries (2008-2024) | Python, pandas, Plotly

Explored a Kaggle dataset of every rider who raced in any MotoGP class in 2024, with seasons 2008 to 2024, using interactive Plotly and Seaborn charts. The questions: how riders progress when they move up a class, which bikes and countries win, and how Marc Marquez's career compares.

# CONTEXT
The brief was open: pose questions on rider trajectories, bikes, countries, performance metrics and championships, and answer them visually.

# MY ROLE
I chose the questions, wrote five Python scripts, built the charts and wrote the report.

# WHAT I DID
• Cleaned the data: dropped the incomplete 2025 season and mapped bike model names to six makes
• Rider trajectories: line charts of wins, points and final rank for the MotoGP champions, with hover details and a focus view per rider
• Bikes: bar charts of wins and podiums per make, and line charts of wins and riders per make by season
• Countries: bar charts of wins, titles and podiums, plus two interactive maps
• Metrics: poles, fastest laps, and scatter plots of races entered against rank and points
• Championships: titles per rider and a season-by-season points chart for Marquez

# RESULTS
• Marquez: 8 titles (6 in MotoGP), 150 podiums (Vinales is next with 75), 94 poles and 79 fastest laps
• Honda has the most MotoGP wins in the data (61 against Ducati's 55), but Ducati has led each season since 2021 and has the most podiums (163)
• Spain leads titles (17), wins (208) and podiums (479)
• Most champions lost wins and points in their first season in a higher class
• Limit: the data only holds riders active in 2024, so historical claims are partial

# TECH STACK
Python, pandas, Plotly, seaborn, Matplotlib
