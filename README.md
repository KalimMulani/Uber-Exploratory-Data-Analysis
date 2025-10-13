# 🚖 Uber Exploratory Data Analysis (EDA)

## 📘 Project Overview
This project performs an in-depth **Exploratory Data Analysis (EDA)** on Uber ride data to identify trends, patterns, and insights related to ride demand, customer behavior, and operational efficiency.  
It combines **Python-based data analysis** and **Power BI visualization** to provide both analytical and business intelligence perspectives.

---

## 🎯 Objectives
- Understand trip distributions and ride frequency over time  
- Identify patterns in **pickup times, ride distances, and locations**  
- Detect peak hours, weekday vs weekend trends, and demand clusters  
- Visualize insights through **interactive Power BI dashboards**  
- Prepare cleaned and structured data for future modeling or prediction tasks  

---

## 🧩 Project Structure
```
Uber-Exploratory-Data-Analysis-main/
│
├── Cleaned_Data.csv            # Processed and cleaned Uber ride dataset
├── ncr_ride_bookings.csv       # Raw dataset (original ride booking data)
├── uber_eda.ipynb              # Jupyter Notebook for full data exploration
├── Uber_Dashboard.pbix         # Power BI dashboard visualization
└── .ipynb_checkpoints/         # Auto-saved notebook checkpoint
```

---

## 🧠 Key Steps in Analysis

### 1. Data Cleaning
- Removed duplicates and handled missing values  
- Converted date-time columns into standard formats  
- Extracted new features like **hour**, **day**, **month**, and **weekday/weekend**  

### 2. Exploratory Data Analysis
- **Univariate Analysis:** Distributions of ride counts, distances, and fares  
- **Bivariate Analysis:** Correlation between time, distance, and ride frequency  
- **Temporal Trends:** Hourly, daily, and monthly ride patterns  
- **Geospatial Insights:** Identified popular pickup zones (using lat-long if available)  

### 3. Data Visualization
- Created visualizations using:
  - **Matplotlib & Seaborn** in Jupyter Notebook  
  - **Power BI Dashboard (Uber_Dashboard.pbix)** for business-level insights  

---

## ⚙️ Technologies Used
| Category | Tools / Libraries |
|-----------|------------------|
| Language | Python 3.x |
| Data Handling | pandas, numpy |
| Visualization | matplotlib, seaborn, Power BI |
| IDE | Jupyter Notebook |
| Dashboarding | Power BI Desktop |

---

## 📊 Sample Insights
- **Peak Demand:** Higher ride requests observed during morning and evening rush hours.  
- **Day-wise Trend:** Fridays and weekends show increased booking volumes.  
- **Geographical Clusters:** Certain city zones show consistent ride density.  
- **Seasonality:** Monthly fluctuations in ride activity hint at event or weather impacts.  

---

## 📁 Datasets
- **ncr_ride_bookings.csv** → Raw data used for analysis.  
- **Cleaned_Data.csv** → Final version after cleaning and preprocessing steps.

---

## 📈 Power BI Dashboard
The **Uber_Dashboard.pbix** file provides interactive insights including:
- Hourly ride demand visualization  
- Location-based heatmaps  
- Fare distribution analysis  
- Comparison of raw vs cleaned data metrics  

To open:
1. Install **Power BI Desktop** (from Microsoft Store or official site).  
2. Open `Uber_Dashboard.pbix` file.  
3. Interact with visuals and filters to explore insights.

### Uber_Dashboard (Power BI)  
![Uber_Dashboard Screenshot1](1.png) 
---
![Uber_Dashboard Screenshot2](2.png)
---
![Uber_Dashboard Screenshot3](3.png) 
---
![Uber_Dashboard Screenshot4](4.png) 
---
![Uber_Dashboard Screenshot5](5.png) 


---

## 🚀 How to Run the Project
1. Clone or download this repository  
2. Open `uber_eda.ipynb` in **Jupyter Notebook** or **JupyterLab**  
3. Run the cells sequentially to:
   - Load datasets  
   - Clean and preprocess data  
   - Perform EDA and generate visualizations  

```bash
pip install pandas numpy matplotlib seaborn
jupyter notebook uber_eda.ipynb
```

---

## 🧩 Future Enhancements
- Predictive modeling for **ride demand forecasting**  
- Integration with **real-time Uber API data**  
- Enhanced **geospatial analysis** using `folium` or `plotly`  

---

## 🏁 Conclusion
Through this EDA, valuable insights into Uber ride behavior were extracted, providing a data-driven foundation for operational decisions and customer experience improvements.
