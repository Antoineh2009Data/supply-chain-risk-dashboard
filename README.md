📌 Business Problem  
A supply chain logistics company aims to improve operational efficiency by reducing delivery delays and understanding risk factors affecting shipments. This analysis explores how risk levels, shipping costs, and operational variables impact delivery performance.

🛠 Tools Used  
SQL (PostgreSQL) – Data cleaning & analysis  
Tableau – Data visualization  

🧹 Data Cleaning & Preparation  
Imported logistics dataset into PostgreSQL  
Standardized column formats and data types  
Handled missing and inconsistent values  
Created calculated fields:  
delay_flag (On Time / Minor Delay / Major Delay)  
delay_rate (based on delay threshold > 1 hour)  
Converted numerical fields for accurate analysis (e.g., shipping_costs)  
Validated dataset integrity and total record count (32,000+ rows)  

📈 Analysis Performed  
Analyzed delay distribution across risk levels  
Compared average shipping cost by risk category  
Evaluated lead time performance  
Built monthly trend analysis for shipment volume and cost  
Identified relationship between risk classification and delivery delays  

🔍 Key Insights  
High-risk shipments have the highest proportion of major delays (~47%)  
Low-risk shipments show more consistent on-time performance  
Shipping costs remain relatively stable across risk levels  
Shipment volume declines in later months, indicating possible demand shifts  
Refined delay definition improved accuracy of delay rate measurement  

💡 Business Recommendations  
Prioritize operational improvements for high-risk shipments  
Investigate root causes of major delays in high-risk categories  
Improve logistics planning and monitoring for risk-prone routes  
Implement performance tracking using delay thresholds for better accuracy  

📊 Dashboard  
👉 https://public.tableau.com/app/profile/antoine.harris2009/viz/supply_chain_dashboard_17744302351490/Dashboard1

📂 Project Files  
supply_chain_analysis.sql – SQL queries for data cleaning and analysis  
supply_chain_clean.csv – cleaned dataset  
dashboard.png – Tableau dashboard screenshot  

🚀 Outcome  
This project demonstrates the ability to clean, analyze, and visualize supply chain data using SQL and Tableau while delivering actionable insights to improve operational performance.
