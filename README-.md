# Bike Purchase Analysis

An interactive Excel dashboard exploring which customers are more likely to buy a bike, based on 1,000 customer records.

This project builds on Alex The Analyst's Excel tutorial. I extended the analysis by comparing purchase rates across customer groups rather than purchase counts only and examining how car ownership and commute distance interact in influencing purchase rates. I also modified the age group labels and redesigned the dashboard to present the findings more clearly.

![Dashboard showing all 1,000 customers](images/dashboard-overview.png)

## Project overview

The question behind this project is: **which customer groups have a higher bike purchase rate?** Knowing this could help a business decide which groups to test its marketing on first.

To explore this, I looked at:

- How purchase rate differs by car ownership
- Whether that difference changes with commute distance
- How purchase rate differs by age group and region

## Key findings

All figures are for the full, unfiltered dataset. Overall, **48.1%** (481 of 1,000 customers) bought a bike.

1. Customers owning 0–1 cars bought a bike have a higher purchasing rate than those with 2+ cars (58.9% vs 36.6%). The gap appears in all three regions.
2. Among customers with 2+ cars, the purchase rate never exceeded the overall rate at any distance. The peak was 48.1%, at 2–5 miles.
3. Customers aged 31–54 were the only group above the overall purchase rate (54.6%), compared with 35.5% for ages 25–30 and 31.2% for 55+.
4. The Pacific had the highest purchase rate (58.9%) and North America the lowest (43.3%), although North America had the most customers.

## Recommendations to test

The data shows patterns rather than causes, so I would test these ideas before acting on them.

- Run a campaign for customers who own 0–1 cars and compare the results with a similar group that does not receive it.
- Research and gather data on why customers aged 25–30 and 55+ have a lower purchase rates before targeting them.
- Trial campaigns in both Pacific (highest rate) and North America (largest customer base), each with its own control group.

## Tools

Microsoft Excel for Mac: formulas (`IF`, `AVERAGE`), PivotTables, PivotCharts, slicers and custom number formats.

## Dataset

**Source:** [Alex The Analyst, Excel Tutorial repository](https://github.com/AlexTheAnalyst/Excel-Tutorial/blob/main/Excel%20Project%20Dataset.xlsx)

**Size:** 1,026 raw rows and 13 columns; 1,000 rows after removing duplicates.

| Variable | Description |
|---|---|
| ID | Customer identifier |
| Marital Status, Gender | Customer demographics |
| Income | Customer income (currency not stated) |
| Children, Cars | Number of each |
| Education, Occupation | Education level and job category |
| Home Owner | Yes or No |
| Commute Distance | Distance band in miles |
| Region | Europe, North America or Pacific |
| Age | Age in years |
| Purchased Bike | Yes or No |

## Method

1. **Cleaning:** I kept the raw sheet unchanged, removed 26 duplicate rows, replaced coded values (such as M and S) with full labels and renamed `10+ Miles`.
2. **Transformation:** I added three columns:
   - `Age Brackets`: 25–30 years old, 31–54 years old and 55+ years old
   - `Car Group`: 0–1 cars and 2+ cars
   - `Purchase Flag`: 1 for a purchase, 0 otherwise
3. **Analysis:** I used PivotTables to compare purchase rates alongside customer counts, so that small groups would not be over-interpreted.
4. **KPIs:** customers, buyers, purchase rate, and car ownership gap (the rate for 0–1 cars minus the rate for 2+ cars, in percentage points).
5. **Dashboard:** I built charts with slicers for gender, marital status, region and education. The regional chart ignored the region slicer, so all regions stay comparable.

![Pivot table comparing car groups by commute distance](images/pivot-analysis.png)

## Interactivity

The KPI cards and charts update when a slicer is selected. The example below shows married customers only. The written insights stay the same because they describe all customers.

![Dashboard filtered to married customers](images/dashboard-married.png)

## Limitations

- The data shows differences between groups, not why they occur.
- There are no dates, sales values or costs, so trends, revenue and return on investment cannot be assessed.
- Some groups are very small. For example, only 17 customers with 0–1 cars commute more than 10 miles.
- Filtering on several fields at once creates smaller groups and less reliable rates.

## Project files

```
bike-purchase-analysis/
├── README.md
├── Bike_Purchase_Analysis.xlsx
└── images/
    ├── dashboard-overview.png
    ├── dashboard-married.png
    └── pivot-analysis.png
```

## Skills demonstrated

Data cleaning, calculated columns, PivotTable analysis, segmentation, KPI design, dashboard design and communicating findings with their limitations. My focus was on explaining the findings clearly and being honest about what the data cannot show.
