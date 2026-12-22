---
title: "IT Expenditure Analysis: Project Report"
---

## 1. Problem and objective

IT costs are spread across business areas, regions and cost categories. The organisation needs to see where actual spend departs from forecast and plan, so it can budget better and hold owners accountable.

## 2. Data and preparation

The source is an Excel workbook loaded with Power Query. The model holds 93,729 rows with Actual, Forecast and Plan amounts, broken down by month, business area, region, country, IT area, IT sub area and cost element. The data does not state a year or currency.

Preparation steps:

- Appended the `Data` and `Future Data` sheets. The latter supplies September to December actuals.
- Set Actual, Forecast and Plan to numeric types.
- Added `Month No` (for sorting and cumulative totals) and `Period` (Jan-Aug or Sep-Dec).
- Renamed `Date` to `Month` and `Cost element name` to `Cost Element`.
- Left missing amounts blank rather than replacing them with zero. Sums ignore blanks.
- Built a `Month` table, related one-to-many to `Spend`.

![Data model](../images/08_data_model.png)

## 3. Exploratory analysis

Spend is concentrated in the USA (732.39M of 866.41M). Labor is the largest cost element group (455.48M), followed by depreciation and amortisation (198.29M) and hardware and software (162.60M).

![Top sub groups](../images/07_top_sub_groups.png)

![Monthly trend](../images/01_monthly_trend.png)

![Cumulative](../images/02_cumulative.png)

## 4. Analytical methods

- Variance = Actual - Plan (positive means overspend). Percentage = variance / Plan.
- The same method compares Actual with Forecast, and Forecast with Plan.
- Results are segmented by region, business area, IT area and cost element, because these match who owns a budget.
- Cumulative measures show whether monthly gaps add up or cancel out.

## 5. Insights

| Measure | Amount |
|---|---|
| Actual | 866.41M |
| Forecast | 890.54M |
| Plan | 900.40M |
| Actual vs plan | -33.99M (-3.77%) |

![Region](../images/03_variance_by_region.png)

![Business area](../images/04_variance_by_business_area.png)

![IT area](../images/05_variance_by_it_area.png)

![Cost group](../images/06_variance_by_cost_group.png)

- **Regions:** the USA is 38.54M under plan and Europe 7.07M over. Germany (3.08M), the UK (2.82M) and Spain (2.67M) are the top over-spending countries.
- **IT areas:** Functional has the largest underspend (24.76M). Infrastructure is 8.20M over.
- **Depreciation and amortisation:** 20.02M under plan in total. This nets depreciation 30.32M under against amortisation 10.30M over.
- **December:** 94.56M against a plan of 73.04M. External Labor accounts for 14.48M of the 21.52M gap.
- **Labor vs shared services:** Labor is 455.48M, 10.69M (2.3%) under plan. Shared Services is only 1.46M, 2.04M (58%) under plan.
- **Europe Shared Services:** 14% (0.12M) over plan and above plan in 8 of 12 months. Monthly values swing widely, including a negative September after a high August.

## 6. Recommendations

1. Investigate Europe "Other" costs first: 7.37M (181%) over plan.
2. Review December external labor to separate year-end timing from real overrun.
3. Check whether the USA underspend is savings or delayed work before rebudgeting.
4. Check asset timing and classification behind the depreciation and amortisation variances.
5. Set plans for Africa & Asia, and for Aus and NZ hardware and software (1.68M spent, no plan).
6. Monitor Europe Shared Services, and check the August and September entries.

## 7. Data limits

- Forecast equals Actual row for row from January to June, so those months say nothing about forecast accuracy.
- Africa & Asia has actual spend (0.31M) but no plan.
- There are 2,070 repeated rows. They may be separate transactions, so check the source before removing any.
- The data contains negative amounts, probably credits or reversals.
- The Summary page text is typed in, so it does not change with slicers or refreshed data.
