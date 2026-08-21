# DXB Global Connectivity: Dubai International Airport Route Analysis

## 📌 Overview
A Tableau dashboard analyzing Dubai International Airport's (DXB) global flight route 
network — covering destination reach, airline market share, and route density across 
239+ destinations worldwide.

## ❓ Business Question
How extensive is DXB's global route network, which airlines dominate it, and which 
destinations and regions are most strongly connected to Dubai?

## 📊 Dataset
- **Source:** [Airline Routes (92k+) and Airports (9k+) Dataset - Kaggle](https://www.kaggle.com/datasets/moonnectar/airline-routes-92k-and-airports-10k-dataset)
- **Scope:** Filtered to all routes departing from DXB (Dubai International Airport)
- **Fields:** Airline ID, Departure Airport, Destination Airport, Airport Name, Latitude, Longitude

## 🛠️ Tools Used
Tableau Public (Relationships/Joins, Geographic Mapping, Groups, Calculated Fields)

## 🔍 Approach
1. Joined a global routes dataset with an airports dataset (twice — once for departure 
   coordinates, once for destination coordinates) using Tableau relationships
2. Filtered the combined dataset to isolate all routes originating from DXB
3. Built a world map visualizing every DXB destination, sized by route frequency
4. Analyzed top destinations by airline count and total route volume
5. Identified the top airlines operating out of DXB by route count
6. Grouped smaller airlines into an "Other" category to build a clean market share view
7. Built KPI summaries for total destinations and total airlines served

## 💡 Key Insights
- DXB connects to 239+ unique destinations across the network sampled, reflecting its role 
  as one of the world's busiest international hub airports
- [Fill in: top destination by airline count, e.g. "London (LHR) is served by the most 
  airlines from DXB"]
- [Fill in: top airline by route volume, e.g. "flydubai (FZ) and Emirates (EK) operate 
  the largest share of DXB's route network"]
- For context: DXB handled a record 95.2 million passengers in 2025, with India, Saudi 
  Arabia, and the UK ranking among its top source markets

## 📷 Dashboard Preview
![Dashboard Screenshot](dxb_dashboard_preview.png)

## 👤 About
Built by Deepthi R.S. — Data Analyst | SQL, Power BI, Excel, Tableau  
[LinkedIn](https://www.linkedin.com/in/deepthi1227)
