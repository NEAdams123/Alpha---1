# ⚡ Nodal Price Divergence Analyzer (PJM Interconnection)

![Python Version](https://img.shields.io/badge/python-3.9%2B-blue)
![Pandas](https://img.shields.io/badge/pandas-Data_Manipulation-150458)
![GeoPandas](https://img.shields.io/badge/geopandas-Geospatial_Analysis-success)

## 📌 Executive Summary
This project is a quantitative analysis tool designed to identify and visualize electricity price divergences across the PJM Interconnection grid. By analyzing historical Locational Marginal Prices (LMPs), this tool highlights transmission constraints and geographic patterns that lead to divergence between Hub costs and specific nodal payoffs. 

This project demonstrates the ability to ingest disparate datasets, standardize fundamental energy data, and utilize geospatial mapping to inform energy market analysis.

## 🎯 Business Use Case
In power markets, physical transmission constraints cause nodal prices to diverge from regional hubs. Understanding these geographic patterns is critical for:
* Identifying grid congestion points.
* Informing fundamental energy forecasts.
* Evaluating virtual bidding strategies and Financial Transmission Rights (FTRs).

## ⚙️ Key Features
* **Automated Data Ingestion:** Connects to [Insert ISO API, e.g., PJM Data Miner API] to pull historical Day-Ahead and Real-Time LMPs.
* **Spread Calculation Engine:** Computes the mathematical spread between the Western Hub and thousands of individual pricing nodes.
* **Geospatial Heatmapping:** Utilizes `geopandas` and `folium` to plot price divergences on a map, highlighting structural congestion corridors.
* **Data Standardization:** Cleans and normalizes disparate data into structured, time-series formats using `pandas`.

## 🛠️ Technology Stack
* **Language:** Python 3.10
* **Data Processing:** `pandas`, `numpy`
* **Geospatial & Visualization:** `geopandas`, `matplotlib`, `folium`
* **API Integration:** `requests`

## 🚀 Installation and Setup

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/yourusername/nodal-price-divergence.git](https://github.com/yourusername/nodal-price-divergence.git)
   cd nodal-price-divergence
Create a virtual environment (Recommended):

Bash
python -m venv venv
source venv/bin/activate  # On Windows use: venv\Scripts\activate
Install dependencies:

Bash
pip install -r requirements.txt
Environment Variables:
Create a .env file in the root directory and add your API credentials (if applicable):

Code snippet
PJM_API_KEY=your_api_key_here
📊 Usage
To run the primary analysis pipeline and generate the geographic heatmap:

Bash
python main.py --start_date 2023-01-01 --end_date 2023-12-31 --iso PJM
Example Output
(Note: Once you run the code, take a screenshot of your heatmap or data table and embed it here.)

Figure 1: [Insert Image: Heatmap of PJM showing red zones for high price divergence]* * 
Figure 2: [Insert Image: Time-series plot showing the spread between the Hub and a highly constrained node over a 12-month period]*

🔍 Methodology
Data Collection: Queried daily hourly pricing data for 1,000+ nodes.
Data Cleaning: Handled missing timestamps, accounted for Daylight Saving Time shifts, and standardized node naming conventions.
Analysis: Calculated the standard deviation and mean spread of each node against the hub over the specified time horizon.
Mapping: Mapped the top 50 most volatile nodes to their geographic coordinates to visualize transmission bottlenecks.

📈 Future Enhancements
Incorporate fundamental weather data (temperature/wind speeds) to analyze correlation with price spikes.
Expand analysis to include ERCOT and CAISO markets for cross-grid topology comparisons.
Implement a predictive model using scikit-learn to forecast congestion based on historical load patterns.

✉️ Contact
[Your Name] [Your LinkedIn URL] | [Your Email]

Actively seeking roles in Energy Analysis and Quantitative Strategy.
