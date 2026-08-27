# 📊 Olist E-Commerce Data Analysis & Power BI Dashboard

## 🎯 Overview
This project presents a comprehensive data analysis of the **Olist E-Commerce Marketplace** dataset. Using **Power BI**, the analysis focuses on identifying key revenue drivers, evaluating Year-over-Year (YoY) category performance, and understanding seasonal sales trends such as the impact of Black Friday.

---

## 📈 Dashboard Visualizations & Key Insights

### 1. Monthly Revenue Expansion & Seasonal Baseline Shift
<img width="1153" height="601" alt="slide1_montly" src="https://github.com/user-attachments/assets/daf9b904-664b-4839-ba04-adc9301c6a18" />




> **Key Takeaway:** The top 3 categories (`Health & Beauty`, `Watches & Gifts`, and `Bed/Bath/Table`) each generate over **R$ 1M+** in GMV. While `Bed/Bath/Table` drives high order volume, `Watches & Gifts` achieves similar revenue with fewer sales due to a significantly higher **Average Order Value (AOV)**.

---

### 2. Product Portfolio: Revenue Concentration & Top Categories
<img width="1149" height="648" alt="slide2_portofolio" src="https://github.com/user-attachments/assets/6bee9c33-6774-48e9-bbf2-8f6959b1a2c3" />




> **Key Takeaway:** Highlights a clear shift in consumer demand. `Watches & Gifts` surged by **+246%** YoY and `Health & Beauty` grew by **+212%** (becoming the #1 overall category in 2018). In contrast, `Cool Stuff` experienced minimal growth (**+10.6%**), losing overall market momentum.

---

### 3. YoY Category Growth: Shift Towards Beauty & Gifts in 2018
<img width="1150" height="613" alt="slide3_growth" src="https://github.com/user-attachments/assets/efb926f2-ced3-4da8-9028-5e8dc44f9c22" />




> **Key Takeaway:** Every month in 2018 doubled or tripled compared to the same month in 2017. The revenue boost from late 2017 (peaking at **R$ 0.99M** in November) permanently shifted the company's baseline, maintaining monthly revenues between **R$ 0.8M and 1.0M** throughout 2018.

---

### 4. Sales Evolution: The Black Friday Impact
<img width="1189" height="652" alt="slide4_blackfriday" src="https://github.com/user-attachments/assets/3eaa7c70-3381-4c9a-ad96-6b66d2ec6e44" />




> **Key Takeaway:** November 2017 recorded a historical peak of **7.2k+ orders**, driven by Black Friday campaigns. A single-day record of **1,147 orders** occurred on Nov 24, 2017 (~3x daily average), establishing a higher post-event plateau of **6k–7k monthly orders** in 2018.

---

## 🛠️ Tools & Technologies
* **Power BI Desktop:** Data modeling, DAX measures, custom visual design.
* **Power Query:** Data cleaning, date hierarchy structuring.
* **GitHub & Markdown:** Documentation and project presentation.

---

## 📂 Repository Structure
```text
olist-data-analysis/
│
├── images/                   <-- Screenshots of the 4 slides
│   ├── slide1_monthly.png
│   ├── slide2_portofolio.png
│   ├── slide3_growth.png
│   └── slide4_blackfriday.png
├── powerbi/
│   └── olist_analytics.pbix  <-- Power BI Report
└── README.md                 <-- Project Documentation
