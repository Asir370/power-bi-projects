# Business-Optimization-Dashboard
## Dashboard Link : https://app.fabric.microsoft.com/groups/412a5e43-bec9-4362-ab49-c959a2ddf9de/reports/d5b75f0f-642c-43a8-a06f-a2f95a681efb/17ac58021a6da25ee65b?experience=fabric-developer

### Problem Statement :

This dashboard is designed to help businesses optimize their operations by analyzing profitability, losses, demand, availability, and supply shortages. The key objective is to provide decision-makers with insights that can minimize financial losses, improve supply chain efficiency, and align demand with availability.

Using SQL Server as the primary data source, the dashboard highlights critical KPIs such as Total Profit, Total Loss, Average Daily Loss, Average Demand per Day, Average Availability per Day, and Total Supply Shortage. With these insights, businesses can take proactive measures to reduce operational inefficiencies.

### Steps followed :

Step 1 : Connected SQL Server as the data source.

Step 2 : Loaded transactional data into Power BI Desktop.

Step 3 : Used Power Query Editor to perform data cleaning and transformations.

Step 4 : Created calculated columns & measures using DAX to compute KPIs like Total Profit, Total Loss, Average Daily Loss, and Supply Shortage.

Step 5 : Designed interactive KPI cards for easy interpretation of metrics.

Step 6 : Added filters for Order Date and Product Name to enable drill-down analysis.

Step 7 : Designed two dashboard pages:

Page 1 : Focused on financial performance (Profit, Loss, Average Daily Loss).

Page 2 : Focused on operational efficiency (Demand, Availability, Supply Shortage).

Step 8 : Published the report to Power BI Service for sharing and collaboration.

Snapshot of Dashboard (Power BI Service)
### Page 1 – Financial Metrics
![Page 1](https://github.com/user-attachments/assets/7545bfc0-59d3-433e-9f0a-d9a51e412e9f)

### Page 2 – Operational Metrics
  ![Page 2](https://github.com/user-attachments/assets/570de5d7-f664-428a-a72f-a77e77e14ae8)

Insights

From the dashboard, the following insights can be drawn:

[1] Financial Insights

Total Profit : 301K

Total Loss : 8M

Average Daily Loss : 2.97K
→ Losses are significantly higher compared to profit, indicating the need for cost optimization.

[2] Operational Insights

Average Demand per Day : 48.65

Average Availability per Day : 24.70

Total Supply Shortage : 61K
→ Demand is nearly double compared to availability, leading to large-scale supply shortages.

[3] Key Takeaways

Businesses must optimize supply chain management to reduce shortages.

Reducing operational inefficiencies can improve profitability and minimize losses.

With demand being much higher than availability, focus should be placed on capacity planning and inventory optimization.

### Tech Stack

Data Source : SQL Server

ETL / Data Cleaning : Power Query

Visualization Tool : Power BI Desktop

Deployment : Power BI Service

### ✨ This dashboard provides a data-driven approach to business optimization, enabling faster and smarter decision-making.
