# Domestic Airfare within the U.S

A [visualization](https://xuanx1.github.io/USairfare/us_airfare_interactive_map_clean.html) of US domestic air fares from the Bureau of Transportation Statistics (BTS) between 1993 - 2025, mapped across the top 100 busiest airports and top 200 busiest airlinks in the United States.
![Screenshot 2025-10-02 222516](https://github.com/user-attachments/assets/99da5194-e337-47fd-ae23-9a3f6ef89764)

**Features**:
- **Interactive Map**: Leaflet.js-based map with gradient contours around US boundaries
- **Airport Markers**: 
  - Gradient-colored arrows sized by passenger volume (2024 data)
  - Display passenger counts and average fares below each arrow
  - Height of arrow indicates relative airport size
- **Hover Tooltips** (Airports):
  - Real T-100 passenger volume trends (1993-2024)
  - Historic air fares: Nominal vs. Inflation-adjusted (2025$)
  - Competitiveness Index based on volume, fares, and growth
  - Interactive Chart.js line charts with year-only x-axis labels
- **Hover Tooltips** (Routes):
  - Route passenger trends with real T-100 data where available
  - Fare comparison: Nominal vs. Adjusted prices
  - Distance and growth metrics



## Data Sources

- **Primary**: BTS Average Fare dataset (1993-2024)
- **T-100 Market Data**: Domestic passenger volumes by airport and route (1993-2024)
- **External** (for enhanced analysis):
  - Route distance data (calculated from coordinates)
  - Airport coordinates (comprehensive database of 100+ airports)
  - Competition metrics (calculated)
  - US GeoJSON boundaries for map visualization
- **Passenger Volume Trends**: Interactive visualization of 32 years of growth patterns (1993-2024)
- **Fare Evolution**: Side-by-side comparison of nominal vs. inflation-adjusted fares over time
- **Airport Competitiveness**: Weighted index combining volume (40%), fare affordability (30%), and growth (30%)
