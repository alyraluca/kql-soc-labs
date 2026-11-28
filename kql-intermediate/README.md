# kql-intermediate

Week 2 of the Sentinel KQL study plan: time bins, percentages, lists, bucketing, `let` variables and `mv-expand`, practised on Microsoft's public `StormEvents` sample data.

## Operators and functions covered

`bin`, `bin_at`, `startofday`, `countif`, `make_set`, `array_length`, `case`, `toscalar`, `todouble`, `let`, `dynamic`, `range`, `mv-expand`, `render timechart`, `render piechart`.

## Files

| File | Contents |
|---|---|
| [`queries.kql`](queries.kql) | Six sections: time bins, percentages, lists, bucketing, `let` mapping, and an advanced window query |

## Environment

Azure Data Explorer free cluster, sample database with the `StormEvents` table. Log Analytics demo tables are not used here.

## Data

`StormEvents` is Microsoft's public sample data. No personal or real company data is used.

## Status

- [x] Time bins and charts
- [x] Percentages with `toscalar`
- [x] Lists with `make_set`
- [x] Bucketing with `case`
- [x] Mapping with `let` and `dynamic`
- [ ] Window query with `mv-expand` (run each numbered step)

## References

- [Learn common operators](https://learn.microsoft.com/en-us/kusto/query/tutorials/learn-common-operators?view=azure-data-explorer&preserve-view=true&pivots=azuremonitor)
- [KQL query language reference](https://learn.microsoft.com/en-us/kusto/query/?view=azure-data-explorer&preserve-view=true)