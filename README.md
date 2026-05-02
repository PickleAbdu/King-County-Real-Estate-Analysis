# King County Real Estate Analysis

A comprehensive market analysis dashboard of King County real estate sales data, built with Tableau and Excel Power Query. This project provides insights into housing market trends, price distributions, and geographic patterns across King County, Washington.

## Live Dashboard

**Interactive Tableau Dashboard:** [View on Tableau Public](https://public.tableau.com/app/profile/abdullrahman.zaki/viz/KingCountyRealEstateSalesAnalysis/Dashboard)

## Project Overview

This analysis examines housing market dynamics in King County over a 12-month period (May 2014 - May 2015). The dashboard enables users to explore average prices, property distributions, and market trends through interactive filters and visualizations.

### Key Insights

- **Average price range:** $300K - $800K across the analysis period
- **Geographic distribution:** 29 Seattle zipcodes dominate the market, with significant presence in Bellevue, Renton, and Kent
- **Property characteristics:** Majority of homes have 2-3 bedrooms and 1-3 bathrooms
- **Market volatility:** Notable price fluctuations throughout the year

## Dataset

**Source:** [Kaggle - House Sales Prediction](https://www.kaggle.com/datasets/harlfoxem/housesalesprediction)

**Data Period:** May 2014 - May 2015

**Records:** 21,060 house sales transactions

**Key Variables:**
- Price (target variable)
- Bedrooms, Bathrooms
- Square footage (living area, lot size)
- Year built
- Grade (construction quality)
- Condition
- View and waterfront status
- Geographic coordinates (latitude, longitude)
- Zipcode (mapped to city names)

## Dashboard Features

### Interactive Filters
Users can customize the analysis using the following filters (located on the left sidebar):

- **Month, Year of Date** - Select specific months within the May 2014 - May 2015 range
- **Day** - Filter by specific days of the month
- **Sqft Living** - Range slider for living area square footage (290 - 7,480 sqft)
- **Sqft Lot** - Range slider for lot size (520 - 1,651,359 sqft)
- **Yr Built** - Range slider for construction year (1800 - 2015)

### Visualizations

1. **Average Price over Time** - Line chart showing daily price trends
2. **Average Prices per City** - Map visualization with geographic price distribution across King County
3. **Distribution of Bathrooms** - Histogram showing property bathroom count distribution
4. **Distribution of Bedrooms** - Histogram showing property bedroom count distribution
5. **Prices Distribution** - Histogram displaying overall price distribution across all properties
6. **View vs Condition & Price** - Heatmap showing price variations by view quality and property condition

## Tools & Technologies

- **Visualization:** Tableau Public 2026
- **Data Processing:** Microsoft Excel with Power Query
- **Data Format:** XLSX (Excel workbook)
- **Geographic Data:** Latitude/Longitude coordinates with city-zipcode mapping

## Data Preparation

### Zipcode to City Mapping

The dataset includes 70 unique zipcode-to-city mappings for King County, including:
- Seattle (29 zipcodes)
- Bellevue (5 zipcodes)
- Kent, Renton (4 zipcodes each)
- And 11 other cities

This mapping was created to enhance geographic analysis and tooltip readability in the dashboard.

## How to Use

### Accessing the Dashboard
1. Visit the [Tableau Public link](https://public.tableau.com/app/profile/abdullrahman.zaki/viz/KingCountyRealEstateSalesAnalysis/Dashboard)
2. Use the filter panel on the left to customize your analysis
3. Hover over visualizations for detailed tooltips
4. Click on map regions for geographic drill-downs

### Filtering Tips
- Start with broad filters (month/year) then refine with property characteristics
- Use the range sliders to isolate specific property segments
- Combine multiple filters to analyze specific market segments (e.g., luxury homes built after 2010)

## Key Findings

- **Price volatility:** The market showed significant day-to-day fluctuations, with average prices ranging from $300K to $800K
- **Geographic variation:** Waterfront properties in Mercer Island and Medina command premium prices, while more affordable options exist in Kent, Federal Way, and Auburn
- **Property characteristics:** The majority of King County homes are 3-bedroom, 2-3 bathroom properties with construction year between 1970-2010
- **View impact:** Properties with excellent views and good condition command significantly higher prices across all neighborhoods

## Getting Started

### Prerequisites
- Tableau Public (free) or Tableau Desktop
- Microsoft Excel or Google Sheets (for data exploration)

### Steps
1. Clone this repository
2. Download the HouseData.xlsx file
3. Open in Excel to explore raw data or apply additional Power Query transformations
4. Open the Tableau workbook or access the live dashboard via the link above

## Author

**Abdullrahman Mohamed Zaki**
- Email: abdullrahmanzaki77@gmail.com
- LinkedIn: [linkedin.com/in/pickleabduzaki/](https://linkedin.com/in/pickleabduzaki/)
- GitHub: [@PickleAbdu](https://github.com/PickleAbdu)

## License

This project is open source and available under the MIT License.

## Acknowledgments

- Data source: [Kaggle - House Sales Prediction](https://www.kaggle.com/datasets/harlfoxem/housesalesprediction)
- King County Geographic Data
- Tableau Public for visualization platform

## Contact & Support

For questions, feedback, or collaboration opportunities, please reach out via email or LinkedIn.

---

**Last Updated:** May 2026
