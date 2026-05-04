# Uber Data Analysis - Power BI Dashboard

A comprehensive Power BI dashboard analyzing Uber ride-sharing operations in Toronto, providing insights into bookings, revenue, customer behavior, vehicle performance, and location-based analytics.

**Note:** This project uses synthesized data created for analytical and educational purposes. The dataset represents a realistic Uber operational scenario but does not reflect actual Uber ride-sharing data.

## Dashboard Overview

### Visual Dashboard Pages

The following are the six pages that comprise the complete Power BI dashboard:

**Page 1: Home Dashboard**
![Dashboard Page 1](Powerbi_exports/dashboard_page-0001.jpg)

**Page 2: Overview & Operations**
![Dashboard Page 2](Powerbi_exports/dashboard_page-0002.jpg)

**Page 3: Vehicle Performance Analysis**
![Dashboard Page 3](Powerbi_exports/dashboard_page-0003.jpg)

**Page 4: Revenue & Financial Analysis**
![Dashboard Page 4](Powerbi_exports/dashboard_page-0004.jpg)

**Page 5: Rider Customer Analytics**
![Dashboard Page 5](Powerbi_exports/dashboard_page-0005.jpg)

**Page 6: Location & Temporal Analysis**
![Dashboard Page 6](Powerbi_exports/dashboard_page-0006.jpg)

## Dashboard Overview

The dashboard consists of 6 interactive pages with detailed visualizations and KPI metrics:

| Page | Focus Area | Key Metrics |
|------|-----------|------------|
| **Home** | Landing page with navigation | Dashboard intro and page navigation |
| **Overview** | Operational metrics & trends | Bookings, revenue, distance, ratings |
| **Vehicle** | Vehicle type performance | Revenue by type, booking distribution |
| **Revenue** | Financial analysis | Revenue trends, payment methods, top customers |
| **Rider** | Customer analytics | Customer segments, payment preferences, cancellation reasons |
| **Location** | Geographic & temporal analysis | Busy areas, peak hours, distance metrics |

---

## Key Performance Indicators (KPIs)

### Global Metrics (Displayed across all pages)
- **93K** - Completed Bookings
- **57K** - Lost Bookings
- **935K** - Total Revenue
- **2.51M** - Total Distance Traveled
- **24.64** - Average Distance per Ride

### Quality Metrics
- **4.40** - Average Customer Rating (out of 5)
- **4.23** - Average Driver Rating (out of 5)

---

## Dashboard Pages and Visualizations

### Page 1: Overview Page
Main operational dashboard with comprehensive metrics:

**Booking Status Breakdown:**
- **Completed Rides** - Rides successfully completed
- **Cancelled Rides** - Rides cancelled due to various reasons
- **Incomplete Rides** - Rides that encountered issues

**Key Visualizations:**
- Monthly Bookings Trend (Area Chart) - Shows seasonality and booking patterns throughout the year
- Monthly Revenue Trend (Bar Chart) - Revenue consistency across months (~78K-80K per month)
- Revenue by Vehicle Type (Horizontal Bar Chart)
  - Uber Green: 25M (leading category)
  - UberX: 0.23M
  - Comfort: 0.17M
  - Uber Eats: 0.14M
  - Uber Black: 0.11M
  - Uber XL: 0.03M

**Location Insights:**
- **CNE Grounds** - Top Pickup Location (831 bookings)
- **Port Lands** - Top Drop-off Location (852 bookings)

### Page 2: Vehicle Page
Detailed analysis of vehicle type performance:

**Interactive Features:**
- Vehicle type filtering (Comfort, Uber Black, Uber Eats, Uber Green, Uber XL, UberX)
- Monthly revenue trends by vehicle type (Line Chart)

**Vehicle Performance Table:**
Detailed metrics for each vehicle type including:
- Customer Count
- Revenue Generated
- Booking Count
- Completed Bookings
- Average Distance
- Lost Bookings
- Completion Rate (%)

**Sample Data:**
| Vehicle | Customers | Revenue | Bookings | Completed | Avg Distance |
|---------|-----------|---------|----------|-----------|--------------|
| Uber Green | 35,958 | 252,209 | 40,271 | 25,066 | 24.71 km |
| UberX | 32,948 | 232,303 | 37,351 | 23,128 | 24.62 km |
| Comfort | 23,330 | 168,797 | 27,107 | 16,666 | 24.61 km |
| Uber Eats | 20,183 | 141,422 | 22,491 | 14,026 | 24.65 km |
| Uber Black | 16,827 | 113,108 | 18,098 | 11,247 | 24.60 km |

### Page 3: Revenue Page
Financial performance and customer payment analysis:

**Time Period Filters:**
- Month view
- Quarter view

**Revenue Analysis:**
- Monthly Revenue Trend (~70K-80K per month)
- Quarterly Revenue Comparison

**Revenue Distribution by Vehicle Type:**
- Horizontal bar chart showing Uber Green as the top revenue generator

**Payment Method Breakdown:**
- **Credit Card** - 0.52M (largest share)
- **Cash** - 0.23M
- **Uber Cash** - 0.11M
- **Debit Card** - 0.08M

**Top Customers by Revenue:**
- CA7828101: $128
- CA7186567: $104
- CA2536937: $100
- CA9494011: $99
- CA9610969: $94
- CA3446144: $93

### Page 4: Rider Page
Customer behavior and segmentation analysis:

**Customer Segmentation:**
- **First Time Riders** (48K) - New customers with no prior experience
- **Return Riders** (5,650) - Customers who completed 2 rides
- **Regular Riders** (11K) - Customers with 3+ completed rides

**Customer Trends:**
- Monthly Customer Growth Chart (10K-12.5K customers per month)
- Quarterly Customer Analysis

**Payment Method Preferences:**
- **Credit Card** - 82K customers (dominant)
- **Cash** - 19K customers
- **Uber Cash** - 12K customers
- **Debit Card** - 8K customers

**Cancellation Analysis by Reasons:**
- **Customer Related Issues** - 6,835 cancellations
- **More than Permitted People** - 6,684 cancellations
- **Other Reasons** - 29,942 cancellations
- **Personal & Car Related Issues** - 6,724 cancellations

**Customer Details Table:**
Access to detailed customer information including:
- Customer ID
- Revenue per Customer
- Completed Rides
- Lost/Cancelled Rides
- Average Distance
- Total Distance

### Page 5: Location Page
Geographic and temporal analysis:

**Busy Areas by Booking Count:**
Top 20 locations ranked by ride frequency:
- High Park: 268 bookings
- Agincourt: 260 bookings
- Port Lands: 256 bookings
- King West: 255 bookings
- Midland: 252 bookings
- CNE Grounds: 251 bookings
- Fairview Mall: 251 bookings
- Highland Crest: 250 bookings
- The Annex: 248 bookings
- Riverside: 247 bookings
- And 10+ more locations

**Busy Time Slots Analysis:**
Peak demand hours by day of week:

| Time Slot | Sun | Mon | Tue | Wed | Thu | Fri | Sat |
|-----------|-----|-----|-----|-----|-----|-----|-----|
| 09 AM - 12 PM | 684 | 681 | 666 | 670 | 678 | 682 | 668 |
| 03 PM - 06 PM | 735 | 731 | 741 | 687 | 727 | 751 | 707 |
| 06 PM - 09 PM | 856 | 886 | 895 | 828 | 868 | 828 | 899 |

**Peak Hours Insight:**
- **6 PM - 9 PM** is the busiest time period across all days (800+ bookings)
- Consistent demand pattern throughout the week
- Evening commute and nightlife drive peak demand

---

## Project Structure

```
Uber Data Analysis/
├── Dataset/
│   └── uber_toronto.xlsx          # Source data file
├── Powerbi_exports/
│   ├── dashboard_page-0001.jpg    # Home page
│   ├── dashboard_page-0002.jpg    # Overview page
│   ├── dashboard_page-0003.jpg    # Vehicle page
│   ├── dashboard_page-0004.jpg    # Revenue page
│   ├── dashboard_page-0005.jpg    # Rider page
│   └── dashboard_page-0006.jpg    # Location page
├── Images/                         # Additional imagery
└── README.md                       # This file
```

---

## Data Source and Methodology

**Source File:** `Dataset/uber_toronto.xlsx`

The synthesized dataset contains comprehensive Uber operational data structured to represent a realistic Toronto scenario, including:
- Booking transactions with timestamps
- Vehicle types and availability
- Customer and driver information
- Payment methods and amounts
- Pickup and drop-off locations
- Ride distances and durations
- Cancellation reasons
- Rating information

---

## Key Insights and Findings

### 1. **Business Performance**
- Strong completion rate with 93K completed bookings against 57K lost bookings
- Consistent monthly revenue of approximately 78K-80K
- Total revenue of 935K demonstrates solid financial performance

### 2. **Vehicle Strategy**
- Uber Green dominates revenue (25M), indicating successful eco-friendly strategy
- Traditional UberX still maintains second position (0.23M)
- Specialty services (Eats, Black, XL) represent niche market segments

### 3. **Customer Behavior**
- Credit Card is the overwhelmingly preferred payment method (79% of payments)
- High customer satisfaction with 4.40 average rating
- Strong driver performance with 4.23 average rating
- Regular riders represent growth in customer retention

### 4. **Geographic Patterns**
- High Park is the busiest area (268 bookings)
- Consistent demand across top 20 locations (240-268 range)
- Downtown and neighborhood areas equally important

### 5. **Temporal Insights**
- Clear peak demand during evening hours (6 PM - 9 PM): 800+ bookings
- Consistent weekday/weekend patterns suggest reliable demand
- Morning and afternoon slots show moderate demand (680-740 bookings)

---

## Use Cases and Applications

This dashboard can be used for:

1. **Operations Management**
   - Monitor real-time KPIs and operational health
   - Identify peak demand periods for resource allocation
   - Track completion rates and service quality

2. **Financial Planning**
   - Revenue forecasting and trend analysis
   - Payment method optimization
   - Customer lifetime value analysis

3. **Strategic Decision Making**
   - Vehicle fleet optimization
   - Market expansion opportunities
   - Pricing strategy adjustments

4. **Customer Insights**
   - Identify high-value customer segments
   - Understand payment preferences
   - Address cancellation reasons

5. **Geographic Strategy**
   - Optimize pickup and drop-off locations
   - Surge pricing decisions
   - Regional resource deployment

---

## Dashboard Features

**Interactive Filters:**
- Time period selection (Month/Quarter)
- Vehicle type filtering
- Booking status filtering
- Payment method selection

**Visual Elements:**
- Area charts for trend analysis
- Bar and horizontal bar charts for comparisons
- Line charts for multi-series analysis
- Pie/Donut charts for compositions
- Heat maps for busy time analysis
- Detailed data tables for drill-down

**Navigation:**
- Intuitive tab-based navigation
- Consistent header with KPIs across pages
- Vehicle type icons for quick reference

---

## Technical Notes and Specifications

- Dataset represents synthesized Uber operations in Toronto for analytical purposes
- Dashboard displays comprehensive year-round performance metrics based on the synthetic dataset
- All metrics are aggregated from the source Excel dataset (uber_toronto.xlsx)
- Visualizations are created using Microsoft Power BI's native features for interactivity and drill-down capability
- Rating scales use a 5-point system (maximum 5.00)
- Distance measurements are provided in kilometers
- Revenue figures use a standardized currency unit
- Data was generated to reflect realistic operational patterns and market behavior

---

## How to Use the Dashboard

1. **Start with Overview** - Get a quick understanding of overall performance
2. **Dive into Vehicle Analytics** - Analyze performance by vehicle type
3. **Review Revenue** - Understand financial metrics and payment patterns
4. **Study Customer Behavior** - Learn about customer segments and preferences
5. **Analyze Location Data** - Identify geographic and temporal patterns
6. **Use Filters** - Customize views for specific time periods or categories

---

## Dashboard Metrics Glossary

| Term | Definition |
|------|-----------|
| **Completed Bookings** | Successfully fulfilled ride requests |
| **Lost Bookings** | Bookings cancelled or not completed |
| **Revenue** | Total earnings from all rides and services |
| **Total Distance** | Sum of all ride distances in the period |
| **Average Distance** | Mean distance per completed ride |
| **Customer Rating** | Average satisfaction score from customers |
| **Driver Rating** | Average service quality score from riders |
| **Busy Areas** | High-demand locations by booking volume |
| **Peak Hours** | Times with highest booking frequency |

---

## About This Project


- Multi-dimensional analysis across vehicles, customers, locations, and time periods
- Advanced visualizations for pattern recognition and trend identification
- Actionable insights derived from synthesized data for decision-making scenarios
- Interactive dashboard design for stakeholder engagement and exploration
- Detailed metrics tracking for performance monitoring and benchmarking

**Project Type:** Business Intelligence and Data Analytics Portfolio Project
**Data Source:** Synthetically Generated Uber Toronto Operations Data
**Visualization Tool:** Microsoft Power BI
**Dataset File:** uber_toronto.xlsx
**Project Completion Date:** May 2026

This project serves as a demonstration of data analytics, business intelligence, and visualization capabilities. The synthetic data was created to model realistic operational scenarios and market patterns that could occur in a ride-sharing platform operating in Toronto.
*For more information or updates to the dashboard, please contact the analytics team.*
