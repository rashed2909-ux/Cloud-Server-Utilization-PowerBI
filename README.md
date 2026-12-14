☁️ Cloud & Server Infrastructure Utilization Dashboard (FinOps)
![Dashboard Preview](dashboard.png)

🎯 Project Overview

An interactive Power BI dashboard analyzing 1,200+ server telemetry and billing logs across multiple cloud regions and environments to track resource utilization (CPU, RAM, Uptime) and identify financial waste from idle servers (FinOps).

🛠️ Tools & Techniques Used

• Power Query (ETL): Cleaned and standardized multi-region infrastructure telemetry and cost logs.
• Data Modeling & DAX: Engineered financial and operational KPIs including Total Cloud Cost, Average CPU/RAM Utilization %, Uptime %, and Idle Server Waste (CPU < 15%).
• Data Visualization: Designed an executive FinOps dashboard featuring environment filtering (Production, Staging, Development, Testing), departmental cost allocation, and server-level waste ranking.

💡 Key Insights & Cost-Saving Recommendations

• Significant Idle Waste Identified: Out of $791.41K in total infrastructure spend, $166.77K (21.1%) is wasted on underutilized/idle servers running below 15% CPU utilization.
• Primary Waste Source: Non-production environments (Development and Testing) account for the majority of idle server costs, presenting an immediate opportunity to implement automated off-hours scheduling (auto-shutdown) to save over $120K+ annually.
• Top Spending Teams: Cybersecurity and Internal Apps lead departmental cloud expenditure, requiring rightsizing reviews.

📂 Files Included

• Server_Cloud_Dashboard.pbix: Complete Power BI report file with DAX measures and visualizations.
• Server_Cloud_Metrics.csv: Dataset containing 1,200 simulated server telemetry and cost records.
