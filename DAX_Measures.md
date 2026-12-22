# DAX measures

```dax
Total Actual = SUM(Spend[Actual])
Total Plan = SUM(Spend[Plan])
Total Forecast = SUM(Spend[Forecast])
Var vs Plan = [Total Actual] - [Total Plan]
Var vs Plan % = DIVIDE([Var vs Plan], [Total Plan])
Var vs Forecast = [Total Actual] - [Total Forecast]
Var vs Forecast % = DIVIDE([Var vs Forecast], [Total Forecast])
Forecast vs Plan = [Total Forecast] - [Total Plan]
Forecast vs Plan % = DIVIDE([Forecast vs Plan], [Total Plan])
Internal Labor Actual = CALCULATE([Total Actual], Spend[Cost Element Sub Group] = "Internal Labor")
Shared Services Actual = CALCULATE([Total Actual], Spend[Cost Element Group] = "Shared Services")
Cumulative Actual = CALCULATE([Total Actual], FILTER(ALL(Month[Month], Month[Month No]), Month[Month No] <= MAX(Month[Month No])))
Actual vs Forecast % = DIVIDE([Total Actual] - [Total Forecast], [Total Forecast])
Status = IF([Var vs Plan] > 0, "Over plan", "Under plan")
Cumulative Plan = CALCULATE([Total Plan], FILTER(ALL(Month[Month], Month[Month No]), Month[Month No] <= MAX(Month[Month No])))
```

## Month table

```dax
Month = DISTINCT(SELECTCOLUMNS(Spend, "Month", Spend[Month], "Month No", Spend[Month No], "Period", Spend[Period]))
```
