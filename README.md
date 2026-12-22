# IT Expenditure Analysis (Power BI)

An interactive dashboard comparing **actual, forecast and planned** IT spend by business area, region, IT area and cost element.

**Question:** how can the organisation monitor and optimise IT spend?

## Headline results

| Actual | Forecast | Plan | Actual vs plan |
|---|---|---|---|
| 866.41M | 890.54M | 900.40M | **-33.99M (-3.77%)** |

- The USA is 38.54M under plan, while Europe is 7.07M over.
- Europe "Other" costs are 7.37M (181%) over plan.
- January to August ran 55.57M under plan. September to December ran 21.59M over.
- December is 21.52M (29%) over plan, with External Labor contributing 14.48M.

![Monthly trend](images/01_monthly_trend.png)

![Variance by region](images/03_variance_by_region.png)

![Variance by cost element group](images/06_variance_by_cost_group.png)

> The images are charts recreated in Python from the data in the Power BI model. They are not screenshots of the dashboard.

## Dashboard pages

| Page | What it answers |
|---|---|
| Overview | Are we on budget? KPI cards, monthly comparison, forecast vs plan by business area |
| Where | Which business areas, regions and countries deviate? |
| Cost drivers | How do labor and shared services compare with plan? |
| Distribution | Where does the money go? Treemap and donut |
| Trends | How do monthly and cumulative spend move? Top 5 over-spending countries |
| IT Areas | Which IT areas are over or under plan? |
| Summary | Findings, data limits and recommendations (fixed text) |

Slicers for Region, Business Area (used as "department") and Month are on the analysis pages.

## Data model

![Data model](images/08_data_model.png)

93,729 rows, 7 business areas, 6 regions, 32 countries, 5 IT areas.

## Open the report

1. Install Power BI Desktop (a recent version).
2. Open `powerbi/it_expenditure_analysis.pbix`. The data is stored inside the file.
3. To refresh, you need `IT Expenditure dataset.xlsx` (not included) with the sheets `Data` and `Future Data`. Change the file path in Power Query.

## Repository

```
├── README.md
├── powerbi/   Power BI report
├── docs/      Project report (Markdown and Word) and DAX measures
└── images/    Charts and data model diagram
```

Full write-up: [docs/Project_Report.md](docs/Project_Report.md) · [DAX measures](docs/DAX_Measures.md)
