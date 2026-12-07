# Najd Hospitality – Hotel Performance Analytics

## Project Overview

Najd Hospitality is a hotel performance analytics project focused on analyzing hotel booking and room revenue data for a Saudi hotel chain during 2024–2025.

The project uses SQL and Microsoft Power BI to explore hotel performance, booking trends, revenue patterns, distribution channels, and guest behavior, transforming raw data into actionable business insights to support management decision-making.

## Business Objectives

- Evaluate overall hotel revenue and financial performance.
- Analyze room nights sold and Average Daily Rate (ADR).
- Identify seasonal revenue and booking patterns across cities.
- Evaluate booking channel performance, commissions, and cancellations.
- Understand guest nationalities, segments, and booking behavior.
- Identify business opportunities and areas for improvement.

## Dataset Overview

The project consists of four main tables:

| Table | Description |
|---|---|
| Bookings | Booking details, dates, status, room revenue, and booking value |
| Hotels | Hotel information, city, province, star rating, and capacity |
| Room_Types | Room categories, rate multipliers, and guest capacity |
| Guests | Guest nationality, segment, and loyalty tier |

**Data Period:** 2024–2025  
**Currency:** Saudi Riyal (SAR)

## Tools & Technologies

- SQL
- Microsoft Power BI
- Power Query
- DAX
- Data Cleaning & Transformation
- Data Modeling
- Exploratory Data Analysis (EDA)
- Data Visualization
- Business Intelligence

## Project Workflow

1. **Data Understanding:** Explored the dataset structure and relationships between the four tables.
2. **Data Quality Assessment:** Identified inconsistent text formatting, unnecessary columns, and data type issues.
3. **Data Cleaning & Preparation:** Standardized text values, applied Trim and Clean, renamed columns, and adjusted data types.
4. **Data Modeling:** Prepared the data model for analysis and reporting.
5. **KPI Development:** Created business measures using DAX.
6. **Exploratory Data Analysis:** Investigated hotel performance, seasonality, booking channels, and guest behavior.
7. **Dashboard Development:** Built an interactive Power BI dashboard to communicate findings and support business decisions.

## Key Performance Indicators (KPIs)

- Total Room Revenue
- Room Nights Sold
- Average Daily Rate (ADR)
- Revenue Growth %
- Cancellation Rate
- Total Commission Paid
- Lost Booking Value
- Average Booking Lead Time

## Dashboard Preview

### 1. Executive Overview

![Executive Overview](Dashboard_Visuals/OverView.png)

### 2. Seasonality Analysis

![Seasonality Analysis](Dashboard_Visuals/Seasonality%20Analysis.png)

### 3. Booking Channels Analysis

![Channels Analysis](Dashboard_Visuals/Channels%20Analysis.png)

### 4. Guests & Booking Behaviour

![Guests and Booking Behaviour](Dashboard_Visuals/Guests%20%26%20Booking%20Behaviour.png)

## Key Business Insights

- **Revenue Growth:** Total room revenue reached SAR 128.88M, with 12.48% growth in 2025 compared to 2024.
- **Hotel Performance:** Najd Makkah Haram View generated the highest room revenue, approximately SAR 36M.
- **Seasonality:** Makkah recorded its highest monthly room revenue in March 2025, reaching approximately SAR 3.46M.
- **Booking Channels:** Booking.com contributed the largest share of 2025 room revenue at 28.47%.
- **Commissions & Lost Value:** Total commission paid reached SAR 6.27M, while lost booking value reached SAR 14.11M.
- **Guest Segments:** Religious and Leisure guests were the leading revenue-generating segments.
- **Booking Behaviour:** Average booking lead time was higher in Makkah (51.79 days) than in Riyadh (13.30 days).

## Business Recommendations

- Monitor revenue growth, room nights sold, and ADR together to understand business performance.
- Use seasonal demand patterns to improve pricing, staffing, and room availability planning.
- Evaluate booking channels based on revenue contribution, commissions, and cancellation rates.
- Investigate cancelled and no-show bookings to identify opportunities to reduce lost booking value.
- Develop targeted marketing strategies based on guest segments, nationalities, and booking behavior.

## Project Files

| File | Description |
|---|---|
| `Database.sql` | SQL database script |
| `Dashboard.pbix` | Interactive Power BI dashboard |
| `Project_Documentation.docx` | Detailed project documentation |
| `Business_Insight.docx` | Business insights and recommendations |
| `Dashboard_Visuals/` | Dashboard screenshots |

## Conclusion

This project demonstrates how SQL and Power BI can be used to analyze hotel operations, monitor business performance, identify revenue opportunities, and translate data into meaningful insights for management decision-making.
