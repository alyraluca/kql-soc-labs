# kql-basics

Week 1 of the KQL study plan: core KQL operators, practised on a small synthetic dataset and on public sample data.

## Operators covered

`where`, `project`, `extend`, `summarize`, `count`, `top`, `sort`, plus `getschema`, `take` and `render` for inspection and charts.

## Files

| File | Contents |
|---|---|
| [`queries.kql`](queries.kql) | Setup commands, orientation queries, exercises with comments |

## Environments

- **Log Analytics demo** (Microsoft account, no subscription): `AppRequests`, `SecurityEvent`, `Perf`. These tables exist only in the demo.
- **Azure Data Explorer free cluster**: `SecurityLogs` (created and loaded by the setup section of `queries.kql`) and the `StormEvents` sample table.

Run the setup section once on the free cluster before the `SecurityLogs` exercises. Running `.create table` again returns an error if the table already exists.

## Data

All data is synthetic and was written for this lab. No real logs, credentials or personal data are included. `StormEvents` is Microsoft's public sample data.

## Notes

- The demo environment does not save queries. Copies were kept here.
- Detections, hunts and intermediate functions (joins, `let`, `parse`, `make-series`) are in other folders.

## Status

- [x] Operators practised on synthetic data
- [x] Demo and sample-data queries

## References

- [Log Analytics tutorial](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/log-analytics-tutorial)
- [KQL query language reference](https://learn.microsoft.com/en-us/kusto/query/?view=azure-data-explorer&preserve-view=true)
- [Learn common operators](https://learn.microsoft.com/en-us/kusto/query/tutorials/learn-common-operators?view=azure-data-explorer&preserve-view=true&pivots=azuremonitor)
- [Kusto Detective Agency](https://detective.kusto.io/)