# Marketing-Campaign-Analysis-Using-Python
Author: Oishika Bose

Tool Used: Python

📌 **Project Overview**

This project analyzes large-scale marketing campaign data to evaluate performance across channels, audience segments, and companies. The goal is to identify high ROI drivers, optimize marketing spend, and improve campaign efficiency using data-driven insights.

❗ **Problem Statement**

Businesses invest heavily in marketing campaigns but face key challenges:

Lack of clarity on best-performing channels

Difficulty identifying high ROI campaigns

Inefficient cost vs performance trade-offs

Key Questions:
Which campaigns are most effective?

Which channel & audience combinations perform best?

How can cost be optimized to maximize ROI?

🎯 **Objectives**

**Analyze campaign performance across**:

Channels

Companies

Audience segments

**Identify:**

High ROI drivers

Cost-efficient campaigns

**Build key KPIs:**

ROI

CTR (Click Through Rate)

CPC (Cost Per Click)

Conversion Rate

Provide actionable business recommendations

📂 **Dataset**

Source: Kaggle

Size: ~200,000 campaigns

**Key Features:**

Impressions, Clicks, Cost

Conversion Rate

Audience demographics

Channel & Campaign Type

Date & Location


🛠️ **Tech Stack**

Python

**Libraries Used:**

Pandas → Data manipulation

NumPy → Numerical computations

Matplotlib → Data visualization

Seaborn → Statistical visualization

🔍 **Data Analysis Workflow**

1. **Data Loading & Inspection**

Loaded dataset using Pandas

Checked structure using:

.head(), .tail()

.info()

.describe()

2. **Data Cleaning**

Converted data types:

Acquisition Cost → Float

Duration → Integer

Date → Datetime

No missing values or duplicates found

3. **Feature Engineering**

Created key metrics:

CTR = Clicks / Impressions

CPC = Cost / Clicks

Engagement Rate

Cost per Conversion

Campaign Efficiency Score

**Additional features:**

Month, Year, Day

ROI Categories (Low, Medium, High)

📈 **Key KPIs**

KPI	Value	Insight

Total Campaigns	200,000	Large dataset

Avg ROI	5.002	Moderate profitability

Avg Conversion Rate	0.08	Low (typical marketing trend)

Total Clicks	109M	High engagement

Total Impressions	1.1B	Strong reach

Avg Acquisition Cost	₹12,504	Moderate spend

📊 **Key Insights**

🔹 Channel Performance

Facebook & Website → Highest ROI

Instagram → Lowest ROI

Website → Most cost-efficient (lowest CPC)

🔹 Audience Insights

Men (25–34) → Highest ROI

Men (18–24) → Lowest ROI

🔹 Campaign Performance

Display campaigns → Highest engagement

Influencer campaigns → Lowest engagement

🔹 Cost vs ROI

Weak correlation → Increasing cost does NOT increase ROI

🔹 Geographic Insights

Miami & Los Angeles → High ROI

New York → Lowest ROI

🔹 Correlation Analysis

Conversion Rate vs ROI → Strong relationship (~0.63)

Clicks vs Impressions → Strong funnel correlation (~0.73)

Most variables → Weak correlation → Multi-factor dependency

🔹 Seasonality

Stable ROI across months

September → Slight peak

March/June/July → Slight dips

🧠 **Key Business Takeaways**

Campaign performance is stable but not optimized

High reach does NOT translate into high conversions

Audience targeting is a major ROI driver

Cost alone does not improve performance

Marketing effectiveness depends on multiple combined factors

🚀 **Recommendations**

Focus on high ROI channels → Facebook & Website

Optimize conversion funnels to improve low conversion rates

Target high-performing audience → Men (25–34)

Reduce spending on high CPC channels

Personalize campaigns using data insights

Scale campaigns in high-performing locations (Miami, LA)

Improve campaign efficiency using combined metrics

📌 **Conclusion**

Marketing campaigns show consistent performance across variables, but optimization opportunities exist in audience targeting, conversion strategies, and cost 
efficiency. A data-driven approach can significantly enhance ROI and campaign effectiveness.
