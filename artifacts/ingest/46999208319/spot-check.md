# Ingest spot-check

- database: `data/engine.db`
- latest run: `20261202T235833Z-84cb8746`
- companies in store: 65000; sampled: 10 (deterministic stride)

Every figure below is a filed observation citing its source document's period end and filed date; `current = no` marks superseded observations retained for the restatement record.

## WEST YORKSHIRE SOCIETY OF ARCHITECTS (`gb:00021805`)

- registration: `00021805` (GB), status active, incorporated 1885-11-14
- classification: ['71111'] (sic_2007)
- records: 23 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 136 filings, 0 events, 3 source documents

_No figures persisted for this company._

_No coverage facts for the latest run._

## SILVERDOCK LIMITED (`gb:03019309`)

- registration: `03019309` (GB), status active, incorporated 1995-02-07
- classification: ['62012'] (sic_2007)
- records: 5 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 76 filings, 2 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 1 | iso4217:GBP | 2025-03-31 | 2025-06-29 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 929 | GBP | 2025-03-31 | 2025-06-29 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 12861 | GBP | 2025-03-31 | 2025-06-29 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 11932 | GBP | 2025-03-31 | 2025-06-29 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 0 | GBP | 2025-03-31 | 2025-06-29 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | 11932 | GBP | 2025-03-31 | 2025-06-29 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 11932 | GBP | 2025-03-31 | 2025-06-29 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 11932 | GBP | 2025-03-31 | 2025-06-29 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | iso4217:GBP | 2024-03-31 | 2024-12-14 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 0 | GBP | 2024-03-31 | 2024-12-14 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 0 | GBP | 2024-03-31 | 2024-12-14 | filed | no | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 1585 | GBP | 2024-03-31 | 2025-06-29 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 9526 | GBP | 2024-03-31 | 2024-12-14 | filed | no | `core:CurrentAssets` | micro-entity |
| current_assets | 9526 | GBP | 2024-03-31 | 2025-06-29 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 7941 | GBP | 2024-03-31 | 2025-06-29 | filed | yes | `core:Equity` | micro-entity |
| equity | 9626 | GBP | 2024-03-31 | 2024-12-14 | filed | no | `core:Equity` | micro-entity |
| fixed_assets | 0 | GBP | 2024-03-31 | 2025-06-29 | filed | yes | `core:FixedAssets` | micro-entity |
| fixed_assets | 0 | GBP | 2024-03-31 | 2024-12-14 | filed | no | `core:FixedAssets` | micro-entity |
| net_assets | 7941 | GBP | 2024-03-31 | 2025-06-29 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_assets | 9626 | GBP | 2024-03-31 | 2024-12-14 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 7941 | GBP | 2024-03-31 | 2025-06-29 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 9526 | GBP | 2024-03-31 | 2024-12-14 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 9626 | GBP | 2024-03-31 | 2024-12-14 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 7941 | GBP | 2024-03-31 | 2025-06-29 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 0 | iso4217:GBP | 2023-03-31 | 2023-12-22 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 0 | GBP | 2023-03-31 | 2024-12-14 | filed | yes | `core:Creditors` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 0 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 80 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 79 | GBP | 2023-03-31 | 2024-12-14 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 3935 | GBP | 2023-03-31 | 2024-12-14 | filed | yes | `core:CurrentAssets` | micro-entity |
| current_assets | 3935 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `core:CurrentAssets` | micro-entity |
| equity | 3956 | GBP | 2023-03-31 | 2024-12-14 | filed | yes | `core:Equity` | micro-entity |
| equity | 3955 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `core:Equity` | micro-entity |
| fixed_assets | 0 | GBP | 2023-03-31 | 2024-12-14 | filed | yes | `core:FixedAssets` | micro-entity |
| fixed_assets | 0 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `core:FixedAssets` | micro-entity |
| net_assets | 3956 | GBP | 2023-03-31 | 2024-12-14 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_assets | 3955 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 3856 | GBP | 2023-03-31 | 2024-12-14 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 3855 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 3955 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 3956 | GBP | 2023-03-31 | 2024-12-14 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 0 | GBP | 2022-03-31 | 2023-12-22 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 0 | GBP | 2022-03-31 | 2023-12-22 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 5049 | GBP | 2022-03-31 | 2023-12-22 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 5149 | GBP | 2022-03-31 | 2023-12-22 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 0 | GBP | 2022-03-31 | 2023-12-22 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | 5149 | GBP | 2022-03-31 | 2023-12-22 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 5049 | GBP | 2022-03-31 | 2023-12-22 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 5149 | GBP | 2022-03-31 | 2023-12-22 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._

- event restatement @ 2024-12-14: `{"superseded_document_id": "gb:03019309:doc:uL2q1iz4Lf3n2LpIvU6s6YuFi4LCGxhMypXpi6AhB2c", "restatements": [{"concept": "creditors_within_one_year", "period_end": "2023-03-31", "old_value": "80.0000", `
- event restatement @ 2025-06-29: `{"superseded_document_id": "gb:03019309:doc:uoY0XUNb4AzXp6WWu7KKjH47os4JNvDtvG2oNRfl7Ms", "restatements": [{"concept": "creditors_within_one_year", "period_end": "2024-03-31", "old_value": "0.0000", "`

## SJM DESIGNS LIMITED (`gb:03776440`)

- registration: `03776440` (GB), status active, incorporated 1999-05-25
- classification: ['71129'] (sic_2007)
- records: 4 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 70 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 1 | xbrli:pure | 2025-06-30 | 2025-12-19 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets | 18988 | GBP | 2025-06-30 | 2025-12-19 | filed | yes | `ns5:CurrentAssets` | micro-entity |
| equity | 5440 | GBP | 2025-06-30 | 2025-12-19 | filed | yes | `ns5:Equity` | micro-entity |
| fixed_assets | 664 | GBP | 2025-06-30 | 2025-12-19 | filed | yes | `ns5:FixedAssets` | micro-entity |
| net_current_assets | 4776 | GBP | 2025-06-30 | 2025-12-19 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 5440 | GBP | 2025-06-30 | 2025-12-19 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | xbrli:pure | 2024-06-30 | 2025-01-06 | filed | no | `ns5:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 1 | xbrli:pure | 2024-06-30 | 2025-12-19 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets | 21227 | GBP | 2024-06-30 | 2025-01-06 | filed | no | `ns5:CurrentAssets` | micro-entity |
| current_assets | 21227 | GBP | 2024-06-30 | 2025-12-19 | filed | yes | `ns5:CurrentAssets` | micro-entity |
| equity | 9125 | GBP | 2024-06-30 | 2025-01-06 | filed | no | `ns5:Equity` | micro-entity |
| equity | 9125 | GBP | 2024-06-30 | 2025-12-19 | filed | yes | `ns5:Equity` | micro-entity |
| fixed_assets | 2248 | GBP | 2024-06-30 | 2025-12-19 | filed | yes | `ns5:FixedAssets` | micro-entity |
| fixed_assets | 2248 | GBP | 2024-06-30 | 2025-01-06 | filed | no | `ns5:FixedAssets` | micro-entity |
| net_current_assets | 6877 | GBP | 2024-06-30 | 2025-12-19 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 6877 | GBP | 2024-06-30 | 2025-01-06 | filed | no | `ns5:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 9125 | GBP | 2024-06-30 | 2025-01-06 | filed | no | `ns5:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 9125 | GBP | 2024-06-30 | 2025-12-19 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees `{'OriginalRevisedDataDimension': 'Original'}` | 1 | xbrli:pure | 2023-06-30 | 2023-12-06 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 1 | xbrli:pure | 2023-06-30 | 2025-01-06 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets | 20172 | GBP | 2023-06-30 | 2025-01-06 | filed | yes | `ns5:CurrentAssets` | micro-entity |
| current_assets `{'OriginalRevisedDataDimension': 'Original'}` | 20172 | GBP | 2023-06-30 | 2023-12-06 | filed | yes | `ns5:CurrentAssets` | micro-entity |
| equity `{'OriginalRevisedDataDimension': 'Original'}` | 7701 | GBP | 2023-06-30 | 2023-12-06 | filed | yes | `ns5:Equity` | micro-entity |
| equity | 7701 | GBP | 2023-06-30 | 2025-01-06 | filed | yes | `ns5:Equity` | micro-entity |
| fixed_assets | 3596 | GBP | 2023-06-30 | 2025-01-06 | filed | yes | `ns5:FixedAssets` | micro-entity |
| fixed_assets `{'OriginalRevisedDataDimension': 'Original'}` | 3596 | GBP | 2023-06-30 | 2023-12-06 | filed | yes | `ns5:FixedAssets` | micro-entity |
| net_current_assets | 4105 | GBP | 2023-06-30 | 2025-01-06 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets `{'OriginalRevisedDataDimension': 'Original'}` | 4105 | GBP | 2023-06-30 | 2023-12-06 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 7701 | GBP | 2023-06-30 | 2025-01-06 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities `{'OriginalRevisedDataDimension': 'Original'}` | 7701 | GBP | 2023-06-30 | 2023-12-06 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees `{'OriginalRevisedDataDimension': 'Original'}` | 1 | xbrli:pure | 2022-06-30 | 2023-12-06 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets `{'OriginalRevisedDataDimension': 'Original'}` | 14064 | GBP | 2022-06-30 | 2023-12-06 | filed | yes | `ns5:CurrentAssets` | micro-entity |
| equity `{'OriginalRevisedDataDimension': 'Original'}` | 5630 | GBP | 2022-06-30 | 2023-12-06 | filed | yes | `ns5:Equity` | micro-entity |
| fixed_assets `{'OriginalRevisedDataDimension': 'Original'}` | 786 | GBP | 2022-06-30 | 2023-12-06 | filed | yes | `ns5:FixedAssets` | micro-entity |
| net_current_assets `{'OriginalRevisedDataDimension': 'Original'}` | 4844 | GBP | 2022-06-30 | 2023-12-06 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities `{'OriginalRevisedDataDimension': 'Original'}` | 5630 | GBP | 2022-06-30 | 2023-12-06 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._

## CRITICAL SPACE LIMITED (`gb:04495193`)

- registration: `04495193` (GB), status active, incorporated 2002-07-25
- classification: ['59111', '59112', '71111', '85600'] (sic_2007)
- records: 5 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 65 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 0 | xbrli:pure | 2025-08-31 | 2026-05-14 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 47311 | GBP | 2025-08-31 | 2026-05-14 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 6892 | GBP | 2025-08-31 | 2026-05-14 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | -40419 | GBP | 2025-08-31 | 2026-05-14 | filed | yes | `core:Equity` | micro-entity |
| net_assets | -40419 | GBP | 2025-08-31 | 2026-05-14 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | -40419 | GBP | 2025-08-31 | 2026-05-14 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | -40419 | GBP | 2025-08-31 | 2026-05-14 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | xbrli:pure | 2024-08-31 | 2025-04-10 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 1 | xbrli:pure | 2024-08-31 | 2026-05-14 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 47309 | GBP | 2024-08-31 | 2026-05-14 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 47309 | GBP | 2024-08-31 | 2025-04-10 | filed | no | `core:Creditors` | micro-entity |
| current_assets | 7804 | GBP | 2024-08-31 | 2026-05-14 | filed | yes | `core:CurrentAssets` | micro-entity |
| current_assets | 7804 | GBP | 2024-08-31 | 2025-04-10 | filed | no | `core:CurrentAssets` | micro-entity |
| equity | -39476 | GBP | 2024-08-31 | 2026-05-14 | filed | yes | `core:Equity` | micro-entity |
| equity | -39476 | GBP | 2024-08-31 | 2025-04-10 | filed | no | `core:Equity` | micro-entity |
| fixed_assets | 29 | GBP | 2024-08-31 | 2026-05-14 | filed | yes | `core:FixedAssets` | micro-entity |
| fixed_assets | 29 | GBP | 2024-08-31 | 2025-04-10 | filed | no | `core:FixedAssets` | micro-entity |
| net_assets | -39476 | GBP | 2024-08-31 | 2025-04-10 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_assets | -39476 | GBP | 2024-08-31 | 2026-05-14 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | -39505 | GBP | 2024-08-31 | 2025-04-10 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | -39505 | GBP | 2024-08-31 | 2026-05-14 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | -39476 | GBP | 2024-08-31 | 2026-05-14 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | -39476 | GBP | 2024-08-31 | 2025-04-10 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | xbrli:pure | 2023-08-31 | 2025-04-10 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 1 | xbrli:pure | 2023-08-31 | 2024-05-29 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 39357 | GBP | 2023-08-31 | 2025-04-10 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 39357 | GBP | 2023-08-31 | 2024-05-29 | filed | no | `core:Creditors` | micro-entity |
| current_assets | 8958 | GBP | 2023-08-31 | 2025-04-10 | filed | yes | `core:CurrentAssets` | micro-entity |
| current_assets | 8958 | GBP | 2023-08-31 | 2024-05-29 | filed | no | `core:CurrentAssets` | micro-entity |
| equity | -30325 | GBP | 2023-08-31 | 2025-04-10 | filed | yes | `core:Equity` | micro-entity |
| equity | -30325 | GBP | 2023-08-31 | 2024-05-29 | filed | no | `core:Equity` | micro-entity |
| fixed_assets | 74 | GBP | 2023-08-31 | 2024-05-29 | filed | no | `core:FixedAssets` | micro-entity |
| fixed_assets | 74 | GBP | 2023-08-31 | 2025-04-10 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | -30325 | GBP | 2023-08-31 | 2024-05-29 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_assets | -30325 | GBP | 2023-08-31 | 2025-04-10 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | -30399 | GBP | 2023-08-31 | 2024-05-29 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | -30399 | GBP | 2023-08-31 | 2025-04-10 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | -30325 | GBP | 2023-08-31 | 2025-04-10 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | -30325 | GBP | 2023-08-31 | 2024-05-29 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | xbrli:pure | 2022-08-31 | 2024-05-29 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 35102 | GBP | 2022-08-31 | 2024-05-29 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 9629 | GBP | 2022-08-31 | 2024-05-29 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | -25355 | GBP | 2022-08-31 | 2024-05-29 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 118 | GBP | 2022-08-31 | 2024-05-29 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | -25355 | GBP | 2022-08-31 | 2024-05-29 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | -25473 | GBP | 2022-08-31 | 2024-05-29 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | -25355 | GBP | 2022-08-31 | 2024-05-29 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._

## UPLANDS ENGINEERING LIMITED (`gb:05234655`)

- registration: `05234655` (GB), status active, incorporated 2004-09-17
- classification: ['25110', '25990', '71129'] (sic_2007)
- records: 12 officers, 2 beneficial owners, 0 ownership statements, 2 security interests, 100 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 58 | xbrli:pure | 2024-03-31 | 2024-12-17 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 115288 | GBP | 2024-03-31 | 2024-12-17 | filed | yes | `ns5:CashBankOnHand` | total-exemption-full |
| current_assets | 2649635 | GBP | 2024-03-31 | 2024-12-17 | filed | yes | `ns5:CurrentAssets` | total-exemption-full |
| debtors | 2478187 | GBP | 2024-03-31 | 2024-12-17 | filed | yes | `ns5:Debtors` | total-exemption-full |
| debtors `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear', 'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments'}` | 2478187 | GBP | 2024-03-31 | 2024-12-17 | filed | yes | `ns5:Debtors` | total-exemption-full |
| equity | 1401621 | GBP | 2024-03-31 | 2024-12-17 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1000 | GBP | 2024-03-31 | 2024-12-17 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 1400621 | GBP | 2024-03-31 | 2024-12-17 | filed | yes | `ns5:Equity` | total-exemption-full |
| fixed_assets | 514085 | GBP | 2024-03-31 | 2024-12-17 | filed | yes | `ns5:FixedAssets` | total-exemption-full |
| net_assets | 1401621 | GBP | 2024-03-31 | 2024-12-17 | filed | yes | `ns5:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 1008864 | GBP | 2024-03-31 | 2024-12-17 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| profit_for_period `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 407197 | GBP | 2024-03-31 | 2024-12-17 | filed | yes | `ns5:ProfitLoss` | total-exemption-full |
| total_assets_less_current_liabilities | 1522949 | GBP | 2024-03-31 | 2024-12-17 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees `{'OriginalRevisedDataDimension': 'Original'}` | 64 | xbrli:pure | 2023-03-31 | 2023-12-21 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 64 | xbrli:pure | 2023-03-31 | 2024-12-17 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash `{'OriginalRevisedDataDimension': 'Original'}` | 133985 | GBP | 2023-03-31 | 2023-12-21 | filed | yes | `ns5:CashBankOnHand` | total-exemption-full |
| cash | 133985 | GBP | 2023-03-31 | 2024-12-17 | filed | yes | `ns5:CashBankOnHand` | total-exemption-full |
| current_assets `{'OriginalRevisedDataDimension': 'Original'}` | 2709723 | GBP | 2023-03-31 | 2023-12-21 | filed | yes | `ns5:CurrentAssets` | total-exemption-full |
| current_assets | 2709723 | GBP | 2023-03-31 | 2024-12-17 | filed | yes | `ns5:CurrentAssets` | total-exemption-full |
| debtors `{'OriginalRevisedDataDimension': 'Original'}` | 2526898 | GBP | 2023-03-31 | 2023-12-21 | filed | yes | `ns5:Debtors` | total-exemption-full |
| debtors `{'OriginalRevisedDataDimension': 'Original', 'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 2526898 | GBP | 2023-03-31 | 2023-12-21 | filed | yes | `ns5:Debtors` | total-exemption-full |
| debtors `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear', 'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments'}` | 2526898 | GBP | 2023-03-31 | 2024-12-17 | filed | yes | `ns5:Debtors` | total-exemption-full |
| debtors | 2526898 | GBP | 2023-03-31 | 2024-12-17 | filed | yes | `ns5:Debtors` | total-exemption-full |
| equity `{'OriginalRevisedDataDimension': 'Original'}` | 1493741 | GBP | 2023-03-31 | 2023-12-21 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 1492741 | GBP | 2023-03-31 | 2024-12-17 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital', 'OriginalRevisedDataDimension': 'Original'}` | 1000 | GBP | 2023-03-31 | 2023-12-21 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'OriginalRevisedDataDimension': 'Original', 'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 1492741 | GBP | 2023-03-31 | 2023-12-21 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity | 1493741 | GBP | 2023-03-31 | 2024-12-17 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1000 | GBP | 2023-03-31 | 2024-12-17 | filed | yes | `ns5:Equity` | total-exemption-full |
| fixed_assets `{'OriginalRevisedDataDimension': 'Original'}` | 518090 | GBP | 2023-03-31 | 2023-12-21 | filed | yes | `ns5:FixedAssets` | total-exemption-full |
| fixed_assets | 518090 | GBP | 2023-03-31 | 2024-12-17 | filed | yes | `ns5:FixedAssets` | total-exemption-full |
| net_assets `{'OriginalRevisedDataDimension': 'Original'}` | 1493741 | GBP | 2023-03-31 | 2023-12-21 | filed | yes | `ns5:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 1493741 | GBP | 2023-03-31 | 2024-12-17 | filed | yes | `ns5:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets `{'OriginalRevisedDataDimension': 'Original'}` | 1052185 | GBP | 2023-03-31 | 2023-12-21 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 1052185 | GBP | 2023-03-31 | 2024-12-17 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| profit_for_period `{'OriginalRevisedDataDimension': 'Original', 'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 165004 | GBP | 2023-03-31 | 2023-12-21 | filed | yes | `ns5:ProfitLoss` | total-exemption-full |
| total_assets_less_current_liabilities `{'OriginalRevisedDataDimension': 'Original'}` | 1570275 | GBP | 2023-03-31 | 2023-12-21 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 1570275 | GBP | 2023-03-31 | 2024-12-17 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees `{'OriginalRevisedDataDimension': 'Original'}` | 61 | xbrli:pure | 2021-10-31 | 2023-12-21 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash `{'OriginalRevisedDataDimension': 'Original'}` | 244740 | GBP | 2021-10-31 | 2023-12-21 | filed | yes | `ns5:CashBankOnHand` | total-exemption-full |
| current_assets `{'OriginalRevisedDataDimension': 'Original'}` | 2534780 | GBP | 2021-10-31 | 2023-12-21 | filed | yes | `ns5:CurrentAssets` | total-exemption-full |
| debtors `{'OriginalRevisedDataDimension': 'Original', 'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 2246710 | GBP | 2021-10-31 | 2023-12-21 | filed | yes | `ns5:Debtors` | total-exemption-full |
| debtors `{'OriginalRevisedDataDimension': 'Original'}` | 2246710 | GBP | 2021-10-31 | 2023-12-21 | filed | yes | `ns5:Debtors` | total-exemption-full |
| equity `{'OriginalRevisedDataDimension': 'Original'}` | 1621737 | GBP | 2021-10-31 | 2023-12-21 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital', 'OriginalRevisedDataDimension': 'Original'}` | 1000 | GBP | 2021-10-31 | 2023-12-21 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'OriginalRevisedDataDimension': 'Original', 'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 1620737 | GBP | 2021-10-31 | 2023-12-21 | filed | yes | `ns5:Equity` | total-exemption-full |
| fixed_assets `{'OriginalRevisedDataDimension': 'Original'}` | 637075 | GBP | 2021-10-31 | 2023-12-21 | filed | yes | `ns5:FixedAssets` | total-exemption-full |
| net_assets `{'OriginalRevisedDataDimension': 'Original'}` | 1621737 | GBP | 2021-10-31 | 2023-12-21 | filed | yes | `ns5:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets `{'OriginalRevisedDataDimension': 'Original'}` | 1090402 | GBP | 2021-10-31 | 2023-12-21 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities `{'OriginalRevisedDataDimension': 'Original'}` | 1727477 | GBP | 2021-10-31 | 2023-12-21 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |

_No coverage facts for the latest run._

## NJSOLUTIONS.CO.UK LTD. (`gb:05945053`)

- registration: `05945053` (GB), status active, incorporated 2006-09-25
- classification: ['62020'] (sic_2007)
- records: 2 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 46 filings, 1 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 2 | xbrli:pure | 2024-12-31 | 2025-09-29 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 0 | GBP | 2024-12-31 | 2025-09-29 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 14637 | GBP | 2024-12-31 | 2025-09-29 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 16260 | GBP | 2024-12-31 | 2025-09-29 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 1623 | GBP | 2024-12-31 | 2025-09-29 | filed | yes | `core:Equity` | micro-entity |
| net_assets | 1623 | GBP | 2024-12-31 | 2025-09-29 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 1623 | GBP | 2024-12-31 | 2025-09-29 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 1623 | GBP | 2024-12-31 | 2025-09-29 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 2 | xbrli:pure | 2023-12-31 | 2024-09-12 | filed | no | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2023-12-31 | 2025-09-29 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| cash | 598 | GBP | 2023-12-31 | 2024-09-12 | filed | yes | `frs-core:CashBankOnHand` | total-exemption-full |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 0 | GBP | 2023-12-31 | 2025-09-29 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 18637 | GBP | 2023-12-31 | 2025-09-29 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 20267 | GBP | 2023-12-31 | 2024-09-12 | filed | no | `frs-core:CurrentAssets` | total-exemption-full |
| current_assets | 20267 | GBP | 2023-12-31 | 2025-09-29 | filed | yes | `core:CurrentAssets` | micro-entity |
| debtors | 19669 | GBP | 2023-12-31 | 2024-09-12 | filed | yes | `frs-core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 1580 | GBP | 2023-12-31 | 2024-09-12 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 50 | GBP | 2023-12-31 | 2024-09-12 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity | 1630 | GBP | 2023-12-31 | 2025-09-29 | filed | yes | `core:Equity` | micro-entity |
| net_assets | 1630 | GBP | 2023-12-31 | 2024-09-12 | filed | no | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 1630 | GBP | 2023-12-31 | 2025-09-29 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 1630 | GBP | 2023-12-31 | 2024-09-12 | filed | no | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 1630 | GBP | 2023-12-31 | 2025-09-29 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 1630 | GBP | 2023-12-31 | 2024-09-12 | filed | no | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 1630 | GBP | 2023-12-31 | 2025-09-29 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 2 | xbrli:pure | 2022-12-31 | 2024-09-12 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2022-12-31 | 2023-09-12 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | unaudited-abridged |
| cash | 2254 | GBP | 2022-12-31 | 2023-09-12 | filed | no | `core:CashBankOnHand` | unaudited-abridged |
| cash | 2254 | GBP | 2022-12-31 | 2024-09-12 | filed | yes | `frs-core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 13141 | GBP | 2022-12-31 | 2023-09-12 | filed | yes | `core:Creditors` | unaudited-abridged |
| current_assets | 18279 | GBP | 2022-12-31 | 2023-09-12 | filed | no | `core:CurrentAssets` | unaudited-abridged |
| current_assets | 18279 | GBP | 2022-12-31 | 2024-09-12 | filed | yes | `frs-core:CurrentAssets` | total-exemption-full |
| debtors | 16025 | GBP | 2022-12-31 | 2024-09-12 | filed | yes | `frs-core:Debtors` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments'}` | 16025 | GBP | 2022-12-31 | 2023-09-12 | filed | yes | `core:Debtors` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 4368 | GBP | 2022-12-31 | 2024-09-12 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 50 | GBP | 2022-12-31 | 2024-09-12 | filed | yes | `frs-core:Equity` | total-exemption-full |
| net_assets | 4418 | GBP | 2022-12-31 | 2024-09-12 | filed | yes | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 4418 | GBP | 2022-12-31 | 2023-09-12 | filed | no | `core:NetAssetsLiabilities` | unaudited-abridged |
| net_current_assets | 5138 | GBP | 2022-12-31 | 2023-09-12 | filed | no | `core:NetCurrentAssetsLiabilities` | unaudited-abridged |
| net_current_assets | 4418 | GBP | 2022-12-31 | 2024-09-12 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 4418 | GBP | 2022-12-31 | 2024-09-12 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 5138 | GBP | 2022-12-31 | 2023-09-12 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | unaudited-abridged |
| average_employees | 2 | xbrli:pure | 2021-12-31 | 2023-09-12 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | unaudited-abridged |
| cash | 3367 | GBP | 2021-12-31 | 2023-09-12 | filed | yes | `core:CashBankOnHand` | unaudited-abridged |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 11085 | GBP | 2021-12-31 | 2023-09-12 | filed | yes | `core:Creditors` | unaudited-abridged |
| current_assets | 22104 | GBP | 2021-12-31 | 2023-09-12 | filed | yes | `core:CurrentAssets` | unaudited-abridged |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments'}` | 18737 | GBP | 2021-12-31 | 2023-09-12 | filed | yes | `core:Debtors` | unaudited-abridged |
| net_assets | 9588 | GBP | 2021-12-31 | 2023-09-12 | filed | yes | `core:NetAssetsLiabilities` | unaudited-abridged |
| net_current_assets | 11019 | GBP | 2021-12-31 | 2023-09-12 | filed | yes | `core:NetCurrentAssetsLiabilities` | unaudited-abridged |
| total_assets_less_current_liabilities | 11088 | GBP | 2021-12-31 | 2023-09-12 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | unaudited-abridged |

_No coverage facts for the latest run._

- event restatement @ 2024-09-12: `{"superseded_document_id": "gb:05945053:doc:JgSy12i-wpeNj4RzQ-QPdEW2xC2OFiV0DprvXWaVpnM", "restatements": [{"concept": "net_current_assets", "period_end": "2022-12-31", "old_value": "5138.0000", "new_`

## BROOKE ANDERSON CONSULTING ENGINEERS LIMITED (`gb:06508938`)

- registration: `06508938` (GB), status active, incorporated 2008-02-19
- classification: ['71129'] (sic_2007)
- records: 4 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 49 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 2 | iso4217:GBP | 2026-03-31 | 2026-06-04 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 25919 | GBP | 2026-03-31 | 2026-06-04 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 35741 | GBP | 2026-03-31 | 2026-06-04 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| equity | 9852 | GBP | 2026-03-31 | 2026-06-04 | filed | yes | `uk-core:Equity` | micro-entity |
| fixed_assets | 30 | GBP | 2026-03-31 | 2026-06-04 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| net_assets | 9852 | GBP | 2026-03-31 | 2026-06-04 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 9822 | GBP | 2026-03-31 | 2026-06-04 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 9852 | GBP | 2026-03-31 | 2026-06-04 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 2 | iso4217:GBP | 2025-03-31 | 2025-07-15 | filed | no | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 2 | iso4217:GBP | 2025-03-31 | 2026-06-04 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 37260 | GBP | 2025-03-31 | 2025-07-15 | filed | no | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 37260 | GBP | 2025-03-31 | 2026-06-04 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 52493 | GBP | 2025-03-31 | 2026-06-04 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| current_assets | 52493 | GBP | 2025-03-31 | 2025-07-15 | filed | no | `uk-core:CurrentAssets` | micro-entity |
| equity | 15453 | GBP | 2025-03-31 | 2025-07-15 | filed | no | `uk-core:Equity` | micro-entity |
| equity | 15453 | GBP | 2025-03-31 | 2026-06-04 | filed | yes | `uk-core:Equity` | micro-entity |
| fixed_assets | 220 | GBP | 2025-03-31 | 2025-07-15 | filed | no | `uk-core:FixedAssets` | micro-entity |
| fixed_assets | 220 | GBP | 2025-03-31 | 2026-06-04 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| net_assets | 15453 | GBP | 2025-03-31 | 2025-07-15 | filed | no | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_assets | 15453 | GBP | 2025-03-31 | 2026-06-04 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 15233 | GBP | 2025-03-31 | 2026-06-04 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 15233 | GBP | 2025-03-31 | 2025-07-15 | filed | no | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 15453 | GBP | 2025-03-31 | 2025-07-15 | filed | no | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 15453 | GBP | 2025-03-31 | 2026-06-04 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 2 | iso4217:GBP | 2024-03-31 | 2024-08-12 | filed | no | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 2 | iso4217:GBP | 2024-03-31 | 2025-07-15 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 17400 | GBP | 2024-03-31 | 2025-07-15 | filed | yes | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 17400 | GBP | 2024-03-31 | 2024-08-12 | filed | no | `uk-core:Creditors` | micro-entity |
| current_assets | 26598 | GBP | 2024-03-31 | 2025-07-15 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| current_assets | 26598 | GBP | 2024-03-31 | 2024-08-12 | filed | no | `uk-core:CurrentAssets` | micro-entity |
| equity | 9638 | GBP | 2024-03-31 | 2025-07-15 | filed | yes | `uk-core:Equity` | micro-entity |
| equity | 9638 | GBP | 2024-03-31 | 2024-08-12 | filed | no | `uk-core:Equity` | micro-entity |
| fixed_assets | 440 | GBP | 2024-03-31 | 2025-07-15 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| fixed_assets | 440 | GBP | 2024-03-31 | 2024-08-12 | filed | no | `uk-core:FixedAssets` | micro-entity |
| net_assets | 9638 | GBP | 2024-03-31 | 2025-07-15 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_assets | 9638 | GBP | 2024-03-31 | 2024-08-12 | filed | no | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 9198 | GBP | 2024-03-31 | 2025-07-15 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 9198 | GBP | 2024-03-31 | 2024-08-12 | filed | no | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 9638 | GBP | 2024-03-31 | 2025-07-15 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 9638 | GBP | 2024-03-31 | 2024-08-12 | filed | no | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 2 | iso4217:GBP | 2023-03-31 | 2024-08-12 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 21432 | GBP | 2023-03-31 | 2024-08-12 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 42261 | GBP | 2023-03-31 | 2024-08-12 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| equity | 20968 | GBP | 2023-03-31 | 2024-08-12 | filed | yes | `uk-core:Equity` | micro-entity |
| fixed_assets | 139 | GBP | 2023-03-31 | 2024-08-12 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| net_assets | 20968 | GBP | 2023-03-31 | 2024-08-12 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 20829 | GBP | 2023-03-31 | 2024-08-12 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 20968 | GBP | 2023-03-31 | 2024-08-12 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._

## NDC HRIS SOLUTIONS LTD (`gb:06994509`)

- registration: `06994509` (GB), status active, incorporated 2009-08-19
- classification: ['62090'] (sic_2007)
- records: 1 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 47 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 1 | iso4217:GBP | 2025-08-31 | 2026-06-30 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 52747 | GBP | 2025-08-31 | 2026-06-30 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 8013 | GBP | 2025-08-31 | 2026-06-30 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| equity | 84745 | GBP | 2025-08-31 | 2026-06-30 | filed | yes | `uk-core:Equity` | micro-entity |
| fixed_assets | 129479 | GBP | 2025-08-31 | 2026-06-30 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| net_assets | 84745 | GBP | 2025-08-31 | 2026-06-30 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 44734 | GBP | 2025-08-31 | 2026-06-30 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 84745 | GBP | 2025-08-31 | 2026-06-30 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | iso4217:GBP | 2024-08-31 | 2025-05-27 | filed | no | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 1 | iso4217:GBP | 2024-08-31 | 2026-06-30 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 57499 | GBP | 2024-08-31 | 2026-06-30 | filed | yes | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 57499 | GBP | 2024-08-31 | 2025-05-27 | filed | no | `uk-core:Creditors` | micro-entity |
| current_assets | 22163 | GBP | 2024-08-31 | 2026-06-30 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| current_assets | 22163 | GBP | 2024-08-31 | 2025-05-27 | filed | no | `uk-core:CurrentAssets` | micro-entity |
| equity | 95595 | GBP | 2024-08-31 | 2026-06-30 | filed | yes | `uk-core:Equity` | micro-entity |
| equity | 95595 | GBP | 2024-08-31 | 2025-05-27 | filed | no | `uk-core:Equity` | micro-entity |
| fixed_assets | 130931 | GBP | 2024-08-31 | 2026-06-30 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| fixed_assets | 130931 | GBP | 2024-08-31 | 2025-05-27 | filed | no | `uk-core:FixedAssets` | micro-entity |
| net_assets | 95595 | GBP | 2024-08-31 | 2026-06-30 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_assets | 95595 | GBP | 2024-08-31 | 2025-05-27 | filed | no | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 35336 | GBP | 2024-08-31 | 2025-05-27 | filed | no | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 35336 | GBP | 2024-08-31 | 2026-06-30 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 95595 | GBP | 2024-08-31 | 2026-06-30 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 95595 | GBP | 2024-08-31 | 2025-05-27 | filed | no | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | iso4217:GBP | 2023-08-31 | 2024-06-29 | filed | no | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 1 | iso4217:GBP | 2023-08-31 | 2025-05-27 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 45133 | GBP | 2023-08-31 | 2025-05-27 | filed | yes | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 45133 | GBP | 2023-08-31 | 2024-06-29 | filed | no | `uk-core:Creditors` | micro-entity |
| current_assets | 11391 | GBP | 2023-08-31 | 2025-05-27 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| current_assets | 11391 | GBP | 2023-08-31 | 2024-06-29 | filed | no | `uk-core:CurrentAssets` | micro-entity |
| equity | 99609 | GBP | 2023-08-31 | 2025-05-27 | filed | yes | `uk-core:Equity` | micro-entity |
| equity | 99609 | GBP | 2023-08-31 | 2024-06-29 | filed | no | `uk-core:Equity` | micro-entity |
| fixed_assets | 133351 | GBP | 2023-08-31 | 2024-06-29 | filed | no | `uk-core:FixedAssets` | micro-entity |
| fixed_assets | 133351 | GBP | 2023-08-31 | 2025-05-27 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| net_assets | 99609 | GBP | 2023-08-31 | 2024-06-29 | filed | no | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_assets | 99609 | GBP | 2023-08-31 | 2025-05-27 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 33742 | GBP | 2023-08-31 | 2025-05-27 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 33742 | GBP | 2023-08-31 | 2024-06-29 | filed | no | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 99609 | GBP | 2023-08-31 | 2024-06-29 | filed | no | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 99609 | GBP | 2023-08-31 | 2025-05-27 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | iso4217:GBP | 2022-08-31 | 2024-06-29 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 69152 | GBP | 2022-08-31 | 2024-06-29 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 59194 | GBP | 2022-08-31 | 2024-06-29 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| equity | 126418 | GBP | 2022-08-31 | 2024-06-29 | filed | yes | `uk-core:Equity` | micro-entity |
| fixed_assets | 136376 | GBP | 2022-08-31 | 2024-06-29 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| net_assets | 126418 | GBP | 2022-08-31 | 2024-06-29 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 9958 | GBP | 2022-08-31 | 2024-06-29 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 126418 | GBP | 2022-08-31 | 2024-06-29 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._

## BOND BRYAN ARCHITECTS (HOLDINGS) LIMITED (`gb:07404797`)

- registration: `07404797` (GB), status active, incorporated 2010-10-12
- classification: ['71111'] (sic_2007)
- records: 24 officers, 0 beneficial owners, 1 ownership statements, 2 security interests, 258 filings, 1 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 0.06 | xbrli:pure | 2025-12-31 | 2026-07-21 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | group |
| average_employees `{'GroupCompanyDataDimension': 'Consolidated'}` | 1.7 | xbrli:pure | 2025-12-31 | 2026-07-21 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | group |
| cash `{'GroupCompanyDataDimension': 'Consolidated'}` | 364638 | GBP | 2025-12-31 | 2026-07-21 | filed | yes | `core:CashBankOnHand` | group |
| cash | 2132 | GBP | 2025-12-31 | 2026-07-21 | filed | yes | `core:CashBankOnHand` | group |
| creditors_after_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'Non-currentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 0 | GBP | 2025-12-31 | 2026-07-21 | filed | yes | `core:Creditors` | group |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 604160 | GBP | 2025-12-31 | 2026-07-21 | filed | yes | `core:Creditors` | group |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear', 'GroupCompanyDataDimension': 'Consolidated'}` | 2778488 | GBP | 2025-12-31 | 2026-07-21 | filed | yes | `core:Creditors` | group |
| current_assets `{'GroupCompanyDataDimension': 'Consolidated'}` | 4323402 | GBP | 2025-12-31 | 2026-07-21 | filed | yes | `core:CurrentAssets` | group |
| current_assets | 2135 | GBP | 2025-12-31 | 2026-07-21 | filed | yes | `core:CurrentAssets` | group |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear', 'GroupCompanyDataDimension': 'Consolidated'}` | 3958764 | GBP | 2025-12-31 | 2026-07-21 | filed | yes | `core:Debtors` | group |
| debtors | 3 | GBP | 2025-12-31 | 2026-07-21 | filed | yes | `core:Debtors` | group |
| equity `{'GroupCompanyDataDimension': 'Consolidated', 'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | 1953397 | GBP | 2025-12-31 | 2026-07-21 | filed | yes | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'ShareCapital', 'GroupCompanyDataDimension': 'Consolidated'}` | 36 | GBP | 2025-12-31 | 2026-07-21 | filed | yes | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 36 | GBP | 2025-12-31 | 2026-07-21 | filed | yes | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'Non-controllingInterests', 'GroupCompanyDataDimension': 'Consolidated'}` | -74772 | GBP | 2025-12-31 | 2026-07-21 | filed | yes | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'CapitalRedemptionReserve', 'GroupCompanyDataDimension': 'Consolidated'}` | 77 | GBP | 2025-12-31 | 2026-07-21 | filed | yes | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses', 'GroupCompanyDataDimension': 'Consolidated'}` | 1567973 | GBP | 2025-12-31 | 2026-07-21 | filed | yes | `core:Equity` | group |
| equity `{'GroupCompanyDataDimension': 'Consolidated'}` | 2028169 | GBP | 2025-12-31 | 2026-07-21 | filed | yes | `core:Equity` | group |
| equity | 1047976 | GBP | 2025-12-31 | 2026-07-21 | filed | yes | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 587780 | GBP | 2025-12-31 | 2026-07-21 | filed | yes | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'SharePremium', 'GroupCompanyDataDimension': 'Consolidated'}` | 460083 | GBP | 2025-12-31 | 2026-07-21 | filed | yes | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'CapitalRedemptionReserve'}` | 77 | GBP | 2025-12-31 | 2026-07-21 | filed | yes | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'SharePremium'}` | 460083 | GBP | 2025-12-31 | 2026-07-21 | filed | yes | `core:Equity` | group |
| fixed_assets `{'GroupCompanyDataDimension': 'Consolidated'}` | 497483 | GBP | 2025-12-31 | 2026-07-21 | filed | yes | `core:FixedAssets` | group |
| net_assets | 1047976 | GBP | 2025-12-31 | 2026-07-21 | filed | yes | `core:NetAssetsLiabilities` | group |
| net_assets `{'GroupCompanyDataDimension': 'Consolidated'}` | 1953397 | GBP | 2025-12-31 | 2026-07-21 | filed | yes | `core:NetAssetsLiabilities` | group |
| net_current_assets `{'GroupCompanyDataDimension': 'Consolidated'}` | 1544914 | GBP | 2025-12-31 | 2026-07-21 | filed | yes | `core:NetCurrentAssetsLiabilities` | group |
| net_current_assets | -602025 | GBP | 2025-12-31 | 2026-07-21 | filed | yes | `core:NetCurrentAssetsLiabilities` | group |
| profit_before_tax `{'GroupCompanyDataDimension': 'Consolidated'}` | 608952 | GBP | 2025-12-31 | 2026-07-21 | filed | yes | `core:ProfitLossOnOrdinaryActivitiesBeforeTax` | group |
| profit_for_period | 582712 | GBP | 2025-12-31 | 2026-07-21 | filed | yes | `core:ProfitLoss` | group |
| profit_for_period `{'GroupCompanyDataDimension': 'Consolidated'}` | 465940 | GBP | 2025-12-31 | 2026-07-21 | filed | yes | `core:ProfitLoss` | group |
| staff_costs `{'GroupCompanyDataDimension': 'Consolidated'}` | 9178947 | GBP | 2025-12-31 | 2026-07-21 | filed | yes | `core:StaffCostsEmployeeBenefitsExpense` | group |
| staff_costs | 0 | GBP | 2025-12-31 | 2026-07-21 | filed | yes | `core:StaffCostsEmployeeBenefitsExpense` | group |
| tax_charge `{'GroupCompanyDataDimension': 'Consolidated'}` | 143012 | GBP | 2025-12-31 | 2026-07-21 | filed | yes | `core:TaxTaxCreditOnProfitOrLossOnOrdinaryActivities` | group |
| total_assets_less_current_liabilities `{'GroupCompanyDataDimension': 'Consolidated'}` | 2042397 | GBP | 2025-12-31 | 2026-07-21 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | group |
| total_assets_less_current_liabilities | 1047976 | GBP | 2025-12-31 | 2026-07-21 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | group |
| average_employees | 0.07 | xbrli:pure | 2024-12-31 | 2026-07-21 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | group |
| average_employees | 7 | xbrli:pure | 2024-12-31 | 2025-06-09 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | group |
| average_employees `{'GroupCompanyDataDimension': 'Consolidated'}` | 1.71 | xbrli:pure | 2024-12-31 | 2026-07-21 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | group |
| cash `{'GroupCompanyDataDimension': 'Consolidated'}` | 780772 | GBP | 2024-12-31 | 2025-06-09 | filed | no | `core:CashBankOnHand` | group |
| cash | 6887 | GBP | 2024-12-31 | 2025-06-09 | filed | no | `core:CashBankOnHand` | group |
| cash | 6887 | GBP | 2024-12-31 | 2026-07-21 | filed | yes | `core:CashBankOnHand` | group |
| cash `{'GroupCompanyDataDimension': 'Consolidated'}` | 780772 | GBP | 2024-12-31 | 2026-07-21 | filed | yes | `core:CashBankOnHand` | group |
| creditors_after_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'Non-currentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 525860 | GBP | 2024-12-31 | 2026-07-21 | filed | yes | `core:Creditors` | group |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 994641 | GBP | 2024-12-31 | 2026-07-21 | filed | yes | `core:Creditors` | group |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear', 'GroupCompanyDataDimension': 'Consolidated'}` | 3508826 | GBP | 2024-12-31 | 2026-07-21 | filed | yes | `core:Creditors` | group |
| current_assets | 293587 | GBP | 2024-12-31 | 2026-07-21 | filed | yes | `core:CurrentAssets` | group |
| current_assets `{'GroupCompanyDataDimension': 'Consolidated'}` | 4960099 | GBP | 2024-12-31 | 2026-07-21 | filed | yes | `core:CurrentAssets` | group |
| current_assets | 293587 | GBP | 2024-12-31 | 2025-06-09 | filed | no | `core:CurrentAssets` | group |
| debtors | 286700 | GBP | 2024-12-31 | 2025-06-09 | filed | no | `core:Debtors` | group |
| debtors | 286700 | GBP | 2024-12-31 | 2026-07-21 | filed | yes | `core:Debtors` | group |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'GroupCompanyDataDimension': 'Consolidated'}` | 4179327 | GBP | 2024-12-31 | 2026-07-21 | filed | yes | `core:Debtors` | group |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 53068 | GBP | 2024-12-31 | 2025-06-09 | filed | no | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'SharePremium'}` | 369912 | GBP | 2024-12-31 | 2026-07-21 | filed | yes | `core:Equity` | group |
| equity | 423087 | GBP | 2024-12-31 | 2025-06-09 | filed | no | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses', 'GroupCompanyDataDimension': 'Consolidated'}` | 1075261 | GBP | 2024-12-31 | 2026-07-21 | filed | yes | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'SharePremium', 'GroupCompanyDataDimension': 'Consolidated'}` | 369912 | GBP | 2024-12-31 | 2025-06-09 | filed | no | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 30 | GBP | 2024-12-31 | 2025-06-09 | filed | no | `core:Equity` | group |
| equity | 423087 | GBP | 2024-12-31 | 2026-07-21 | filed | yes | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'Non-controllingInterests', 'GroupCompanyDataDimension': 'Consolidated'}` | 0 | GBP | 2024-12-31 | 2026-07-21 | filed | yes | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'CapitalRedemptionReserve', 'GroupCompanyDataDimension': 'Consolidated'}` | 77 | GBP | 2024-12-31 | 2026-07-21 | filed | yes | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 53068 | GBP | 2024-12-31 | 2026-07-21 | filed | yes | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 30 | GBP | 2024-12-31 | 2026-07-21 | filed | yes | `core:Equity` | group |
| equity `{'GroupCompanyDataDimension': 'Consolidated'}` | 1075261 | GBP | 2024-12-31 | 2025-06-09 | filed | no | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'CapitalRedemptionReserve'}` | 77 | GBP | 2024-12-31 | 2025-06-09 | filed | no | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'CapitalRedemptionReserve', 'GroupCompanyDataDimension': 'Consolidated'}` | 77 | GBP | 2024-12-31 | 2025-06-09 | filed | no | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses', 'GroupCompanyDataDimension': 'Consolidated', 'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | 1075261 | GBP | 2024-12-31 | 2025-06-09 | filed | yes | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'ShareCapital', 'GroupCompanyDataDimension': 'Consolidated'}` | 30 | GBP | 2024-12-31 | 2025-06-09 | filed | no | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'SharePremium', 'GroupCompanyDataDimension': 'Consolidated'}` | 369912 | GBP | 2024-12-31 | 2026-07-21 | filed | yes | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'SharePremium'}` | 369912 | GBP | 2024-12-31 | 2025-06-09 | filed | no | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'CapitalRedemptionReserve'}` | 77 | GBP | 2024-12-31 | 2026-07-21 | filed | yes | `core:Equity` | group |
| equity `{'GroupCompanyDataDimension': 'Consolidated'}` | 1445280 | GBP | 2024-12-31 | 2026-07-21 | filed | yes | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'ShareCapital', 'GroupCompanyDataDimension': 'Consolidated'}` | 30 | GBP | 2024-12-31 | 2026-07-21 | filed | yes | `core:Equity` | group |
| equity `{'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | 1445280 | GBP | 2024-12-31 | 2025-06-09 | filed | yes | `core:Equity` | group |
| fixed_assets `{'GroupCompanyDataDimension': 'Consolidated'}` | 658367 | GBP | 2024-12-31 | 2026-07-21 | filed | yes | `core:FixedAssets` | group |
| net_assets | 423087 | GBP | 2024-12-31 | 2026-07-21 | filed | yes | `core:NetAssetsLiabilities` | group |
| net_assets | 423087 | GBP | 2024-12-31 | 2025-06-09 | filed | no | `core:NetAssetsLiabilities` | group |
| net_assets `{'GroupCompanyDataDimension': 'Consolidated'}` | 1445280 | GBP | 2024-12-31 | 2025-06-09 | filed | no | `core:NetAssetsLiabilities` | group |
| net_assets `{'GroupCompanyDataDimension': 'Consolidated'}` | 1445280 | GBP | 2024-12-31 | 2026-07-21 | filed | yes | `core:NetAssetsLiabilities` | group |
| net_current_assets | -701054 | GBP | 2024-12-31 | 2025-06-09 | filed | no | `core:NetCurrentAssetsLiabilities` | group |
| net_current_assets `{'GroupCompanyDataDimension': 'Consolidated'}` | 1451273 | GBP | 2024-12-31 | 2026-07-21 | filed | yes | `core:NetCurrentAssetsLiabilities` | group |
| net_current_assets | -701054 | GBP | 2024-12-31 | 2026-07-21 | filed | yes | `core:NetCurrentAssetsLiabilities` | group |
| profit_before_tax `{'GroupCompanyDataDimension': 'Consolidated'}` | 539423 | GBP | 2024-12-31 | 2026-07-21 | filed | yes | `core:ProfitLossOnOrdinaryActivitiesBeforeTax` | group |
| profit_for_period | 1367178 | GBP | 2024-12-31 | 2026-07-21 | filed | yes | `core:ProfitLoss` | group |
| profit_for_period | 1367178 | GBP | 2024-12-31 | 2025-06-09 | filed | no | `core:ProfitLoss` | group |
| profit_for_period `{'GroupCompanyDataDimension': 'Consolidated'}` | 501267 | GBP | 2024-12-31 | 2025-06-09 | filed | no | `core:ProfitLoss` | group |
| profit_for_period `{'GroupCompanyDataDimension': 'Consolidated'}` | 501267 | GBP | 2024-12-31 | 2026-07-21 | filed | yes | `core:ProfitLoss` | group |
| staff_costs | 0 | GBP | 2024-12-31 | 2025-06-09 | filed | no | `core:StaffCostsEmployeeBenefitsExpense` | group |
| staff_costs | 0 | GBP | 2024-12-31 | 2026-07-21 | filed | yes | `core:StaffCostsEmployeeBenefitsExpense` | group |
| staff_costs `{'GroupCompanyDataDimension': 'Consolidated'}` | 8185472 | GBP | 2024-12-31 | 2025-06-09 | filed | no | `core:StaffCostsEmployeeBenefitsExpense` | group |
| staff_costs `{'GroupCompanyDataDimension': 'Consolidated'}` | 8185472 | GBP | 2024-12-31 | 2026-07-21 | filed | yes | `core:StaffCostsEmployeeBenefitsExpense` | group |
| tax_charge `{'GroupCompanyDataDimension': 'Consolidated'}` | 38156 | GBP | 2024-12-31 | 2026-07-21 | filed | yes | `core:TaxTaxCreditOnProfitOrLossOnOrdinaryActivities` | group |
| tax_charge `{'GroupCompanyDataDimension': 'Consolidated'}` | 38156 | GBP | 2024-12-31 | 2025-06-09 | filed | no | `core:TaxTaxCreditOnProfitOrLossOnOrdinaryActivities` | group |
| total_assets_less_current_liabilities `{'GroupCompanyDataDimension': 'Consolidated'}` | 2109640 | GBP | 2024-12-31 | 2026-07-21 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | group |
| total_assets_less_current_liabilities | 948947 | GBP | 2024-12-31 | 2026-07-21 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | group |
| total_assets_less_current_liabilities | 948947 | GBP | 2024-12-31 | 2025-06-09 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | group |
| total_assets_less_current_liabilities `{'GroupCompanyDataDimension': 'Consolidated'}` | 658367 | GBP | 2024-12-31 | 2025-06-09 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | group |
| average_employees | 7 | xbrli:pure | 2023-12-31 | 2024-05-08 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | group |
| average_employees | 7 | xbrli:pure | 2023-12-31 | 2025-06-09 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | group |
| cash | 598 | GBP | 2023-12-31 | 2025-06-09 | filed | yes | `core:CashBankOnHand` | group |
| cash | 598 | GBP | 2023-12-31 | 2024-05-08 | filed | no | `core:CashBankOnHand` | group |
| cash `{'GroupCompanyDataDimension': 'Consolidated'}` | 1340787 | GBP | 2023-12-31 | 2025-06-09 | filed | yes | `core:CashBankOnHand` | group |
| current_assets | 601 | GBP | 2023-12-31 | 2024-05-08 | filed | no | `core:CurrentAssets` | group |
| current_assets | 601 | GBP | 2023-12-31 | 2025-06-09 | filed | yes | `core:CurrentAssets` | group |
| debtors | 3 | GBP | 2023-12-31 | 2024-05-08 | filed | no | `core:Debtors` | group |
| debtors | 3 | GBP | 2023-12-31 | 2025-06-09 | filed | yes | `core:Debtors` | group |
| equity `{'EquityClassesDimension': 'SharePremium'}` | 369912 | GBP | 2023-12-31 | 2025-06-09 | filed | no | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'SharePremium'}` | 369912 | GBP | 2023-12-31 | 2024-05-08 | filed | no | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses', 'GroupCompanyDataDimension': 'Consolidated'}` | 1929321 | GBP | 2023-12-31 | 2026-07-21 | filed | yes | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'SharePremium', 'GroupCompanyDataDimension': 'Consolidated'}` | 369912 | GBP | 2023-12-31 | 2024-05-08 | filed | no | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 41217 | GBP | 2023-12-31 | 2024-05-08 | filed | no | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'SharePremium', 'GroupCompanyDataDimension': 'Consolidated'}` | 369912 | GBP | 2023-12-31 | 2026-07-21 | filed | yes | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 41217 | GBP | 2023-12-31 | 2026-07-21 | filed | yes | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses', 'GroupCompanyDataDimension': 'Consolidated'}` | 1929321 | GBP | 2023-12-31 | 2024-05-08 | filed | no | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'ShareCapital', 'GroupCompanyDataDimension': 'Consolidated'}` | 39 | GBP | 2023-12-31 | 2025-06-09 | filed | no | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'CapitalRedemptionReserve'}` | 68 | GBP | 2023-12-31 | 2026-07-21 | filed | yes | `core:Equity` | group |
| equity `{'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | 2299340 | GBP | 2023-12-31 | 2025-06-09 | filed | yes | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 39 | GBP | 2023-12-31 | 2026-07-21 | filed | yes | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'ShareCapital', 'GroupCompanyDataDimension': 'Consolidated'}` | 39 | GBP | 2023-12-31 | 2024-05-08 | filed | no | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'SharePremium'}` | 369912 | GBP | 2023-12-31 | 2026-07-21 | filed | yes | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'SharePremium', 'GroupCompanyDataDimension': 'Consolidated'}` | 369912 | GBP | 2023-12-31 | 2025-06-09 | filed | no | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses', 'GroupCompanyDataDimension': 'Consolidated', 'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | 1929321 | GBP | 2023-12-31 | 2025-06-09 | filed | yes | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 41217 | GBP | 2023-12-31 | 2025-06-09 | filed | no | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'CapitalRedemptionReserve'}` | 68 | GBP | 2023-12-31 | 2025-06-09 | filed | no | `core:Equity` | group |
| equity | 411236 | GBP | 2023-12-31 | 2025-06-09 | filed | yes | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 39 | GBP | 2023-12-31 | 2024-05-08 | filed | no | `core:Equity` | group |
| equity | 411236 | GBP | 2023-12-31 | 2024-05-08 | filed | no | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'CapitalRedemptionReserve', 'GroupCompanyDataDimension': 'Consolidated'}` | 68 | GBP | 2023-12-31 | 2024-05-08 | filed | no | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'CapitalRedemptionReserve'}` | 68 | GBP | 2023-12-31 | 2024-05-08 | filed | no | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'ShareCapital', 'GroupCompanyDataDimension': 'Consolidated'}` | 39 | GBP | 2023-12-31 | 2026-07-21 | filed | yes | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'CapitalRedemptionReserve', 'GroupCompanyDataDimension': 'Consolidated'}` | 68 | GBP | 2023-12-31 | 2026-07-21 | filed | yes | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 39 | GBP | 2023-12-31 | 2025-06-09 | filed | no | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses', 'GroupCompanyDataDimension': 'Consolidated'}` | 1929321 | GBP | 2023-12-31 | 2025-06-09 | filed | no | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'CapitalRedemptionReserve', 'GroupCompanyDataDimension': 'Consolidated'}` | 68 | GBP | 2023-12-31 | 2025-06-09 | filed | no | `core:Equity` | group |
| net_assets | 411236 | GBP | 2023-12-31 | 2024-05-08 | filed | no | `core:NetAssetsLiabilities` | group |
| net_assets | 411236 | GBP | 2023-12-31 | 2025-06-09 | filed | yes | `core:NetAssetsLiabilities` | group |
| net_assets `{'GroupCompanyDataDimension': 'Consolidated'}` | 2299340 | GBP | 2023-12-31 | 2025-06-09 | filed | yes | `core:NetAssetsLiabilities` | group |
| net_current_assets | -961904 | GBP | 2023-12-31 | 2025-06-09 | filed | yes | `core:NetCurrentAssetsLiabilities` | group |
| profit_for_period `{'GroupCompanyDataDimension': 'Consolidated'}` | 1435025 | GBP | 2023-12-31 | 2024-05-08 | filed | no | `core:ProfitLoss` | group |
| profit_for_period | 1725390 | GBP | 2023-12-31 | 2024-05-08 | filed | no | `core:ProfitLoss` | group |
| profit_for_period `{'GroupCompanyDataDimension': 'Consolidated'}` | 1435025 | GBP | 2023-12-31 | 2025-06-09 | filed | yes | `core:ProfitLoss` | group |
| profit_for_period | 1725390 | GBP | 2023-12-31 | 2025-06-09 | filed | yes | `core:ProfitLoss` | group |
| staff_costs `{'GroupCompanyDataDimension': 'Consolidated'}` | 6148793 | GBP | 2023-12-31 | 2025-06-09 | filed | yes | `core:StaffCostsEmployeeBenefitsExpense` | group |
| staff_costs | 0 | GBP | 2023-12-31 | 2025-06-09 | filed | yes | `core:StaffCostsEmployeeBenefitsExpense` | group |
| staff_costs `{'GroupCompanyDataDimension': 'Consolidated'}` | 6148793 | GBP | 2023-12-31 | 2024-05-08 | filed | no | `core:StaffCostsEmployeeBenefitsExpense` | group |
| staff_costs | 0 | GBP | 2023-12-31 | 2024-05-08 | filed | no | `core:StaffCostsEmployeeBenefitsExpense` | group |
| tax_charge `{'GroupCompanyDataDimension': 'Consolidated'}` | 553365 | GBP | 2023-12-31 | 2024-05-08 | filed | no | `core:TaxTaxCreditOnProfitOrLossOnOrdinaryActivities` | group |
| tax_charge `{'GroupCompanyDataDimension': 'Consolidated'}` | 553365 | GBP | 2023-12-31 | 2025-06-09 | filed | yes | `core:TaxTaxCreditOnProfitOrLossOnOrdinaryActivities` | group |
| total_assets_less_current_liabilities `{'GroupCompanyDataDimension': 'Consolidated'}` | 659762 | GBP | 2023-12-31 | 2025-06-09 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | group |
| total_assets_less_current_liabilities | 688096 | GBP | 2023-12-31 | 2025-06-09 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | group |
| average_employees | 8 | xbrli:pure | 2022-12-31 | 2024-05-08 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | group |
| cash | 4097 | GBP | 2022-12-31 | 2024-05-08 | filed | yes | `core:CashBankOnHand` | group |
| current_assets | 4100 | GBP | 2022-12-31 | 2024-05-08 | filed | yes | `core:CurrentAssets` | group |
| debtors | 3 | GBP | 2022-12-31 | 2024-05-08 | filed | yes | `core:Debtors` | group |
| equity `{'EquityClassesDimension': 'CapitalRedemptionReserve', 'GroupCompanyDataDimension': 'Consolidated'}` | 50 | GBP | 2022-12-31 | 2025-06-09 | filed | yes | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'SharePremium', 'GroupCompanyDataDimension': 'Consolidated'}` | 209982 | GBP | 2022-12-31 | 2025-06-09 | filed | yes | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'SharePremium', 'GroupCompanyDataDimension': 'Consolidated'}` | 209982 | GBP | 2022-12-31 | 2024-05-08 | filed | no | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 45 | GBP | 2022-12-31 | 2024-05-08 | filed | no | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'SharePremium'}` | 209982 | GBP | 2022-12-31 | 2024-05-08 | filed | no | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'ShareCapital', 'GroupCompanyDataDimension': 'Consolidated'}` | 45 | GBP | 2022-12-31 | 2025-06-09 | filed | yes | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -34132 | GBP | 2022-12-31 | 2024-05-08 | filed | no | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'CapitalRedemptionReserve'}` | 50 | GBP | 2022-12-31 | 2024-05-08 | filed | no | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'CapitalRedemptionReserve', 'GroupCompanyDataDimension': 'Consolidated'}` | 50 | GBP | 2022-12-31 | 2024-05-08 | filed | no | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'ShareCapital', 'GroupCompanyDataDimension': 'Consolidated'}` | 45 | GBP | 2022-12-31 | 2024-05-08 | filed | no | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -34132 | GBP | 2022-12-31 | 2025-06-09 | filed | yes | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses', 'GroupCompanyDataDimension': 'Consolidated'}` | 2144337 | GBP | 2022-12-31 | 2025-06-09 | filed | yes | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 45 | GBP | 2022-12-31 | 2025-06-09 | filed | yes | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'CapitalRedemptionReserve'}` | 50 | GBP | 2022-12-31 | 2025-06-09 | filed | yes | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses', 'GroupCompanyDataDimension': 'Consolidated'}` | 2144337 | GBP | 2022-12-31 | 2024-05-08 | filed | no | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'SharePremium'}` | 209982 | GBP | 2022-12-31 | 2025-06-09 | filed | yes | `core:Equity` | group |
| net_assets | 175945 | GBP | 2022-12-31 | 2024-05-08 | filed | yes | `core:NetAssetsLiabilities` | group |
| profit_for_period | -73159 | GBP | 2022-12-31 | 2024-05-08 | filed | yes | `core:ProfitLoss` | group |
| profit_for_period `{'GroupCompanyDataDimension': 'Consolidated'}` | 291744 | GBP | 2022-12-31 | 2024-05-08 | filed | yes | `core:ProfitLoss` | group |
| staff_costs | 0 | GBP | 2022-12-31 | 2024-05-08 | filed | yes | `core:StaffCostsEmployeeBenefitsExpense` | group |
| staff_costs `{'GroupCompanyDataDimension': 'Consolidated'}` | 5469696 | GBP | 2022-12-31 | 2024-05-08 | filed | yes | `core:StaffCostsEmployeeBenefitsExpense` | group |
| tax_charge `{'GroupCompanyDataDimension': 'Consolidated'}` | -59700 | GBP | 2022-12-31 | 2024-05-08 | filed | yes | `core:TaxTaxCreditOnProfitOrLossOnOrdinaryActivities` | group |
| equity `{'EquityClassesDimension': 'SharePremium', 'GroupCompanyDataDimension': 'Consolidated'}` | 209982 | GBP | 2021-12-31 | 2024-05-08 | filed | yes | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 39027 | GBP | 2021-12-31 | 2024-05-08 | filed | yes | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 45 | GBP | 2021-12-31 | 2024-05-08 | filed | yes | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses', 'GroupCompanyDataDimension': 'Consolidated'}` | 1852593 | GBP | 2021-12-31 | 2024-05-08 | filed | yes | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'SharePremium'}` | 209982 | GBP | 2021-12-31 | 2024-05-08 | filed | yes | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'CapitalRedemptionReserve', 'GroupCompanyDataDimension': 'Consolidated'}` | 50 | GBP | 2021-12-31 | 2024-05-08 | filed | yes | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'CapitalRedemptionReserve'}` | 50 | GBP | 2021-12-31 | 2024-05-08 | filed | yes | `core:Equity` | group |
| equity `{'EquityClassesDimension': 'ShareCapital', 'GroupCompanyDataDimension': 'Consolidated'}` | 45 | GBP | 2021-12-31 | 2024-05-08 | filed | yes | `core:Equity` | group |

_No coverage facts for the latest run._

- event restatement @ 2026-07-21: `{"superseded_document_id": "gb:07404797:doc:MJa7r3p2Wy-aUXnc6og0tHGuT03BvXncFS83Cn2szZw", "restatements": [{"concept": "total_assets_less_current_liabilities", "period_end": "2024-12-31", "old_value":`

## PROFESSIONAL CONSULTANTS CERTIFICATE LTD (`gb:07763351`)

- registration: `07763351` (GB), status active, incorporated 2011-09-06
- classification: ['71111'] (sic_2007)
- records: 3 officers, 2 beneficial owners, 0 ownership statements, 2 security interests, 66 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 26 | xbrli:pure | 2026-03-31 | 2026-08-11 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 1600701 | GBP | 2026-03-31 | 2026-08-11 | filed | yes | `ns5:CashBankOnHand` | total-exemption-full |
| current_assets | 2799411 | GBP | 2026-03-31 | 2026-08-11 | filed | yes | `ns5:CurrentAssets` | total-exemption-full |
| debtors `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear', 'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments'}` | 1198710 | GBP | 2026-03-31 | 2026-08-11 | filed | yes | `ns5:Debtors` | total-exemption-full |
| debtors | 1198710 | GBP | 2026-03-31 | 2026-08-11 | filed | yes | `ns5:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 200 | GBP | 2026-03-31 | 2026-08-11 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 2364640 | GBP | 2026-03-31 | 2026-08-11 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity | 2364840 | GBP | 2026-03-31 | 2026-08-11 | filed | yes | `ns5:Equity` | total-exemption-full |
| net_assets | 2364840 | GBP | 2026-03-31 | 2026-08-11 | filed | yes | `ns5:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 2344594 | GBP | 2026-03-31 | 2026-08-11 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 2371589 | GBP | 2026-03-31 | 2026-08-11 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 22 | xbrli:pure | 2025-03-31 | 2025-10-06 | filed | no | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 22 | xbrli:pure | 2025-03-31 | 2026-08-11 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 1263224 | GBP | 2025-03-31 | 2025-10-06 | filed | no | `ns5:CashBankOnHand` | total-exemption-full |
| cash | 1263224 | GBP | 2025-03-31 | 2026-08-11 | filed | yes | `ns5:CashBankOnHand` | total-exemption-full |
| current_assets | 2409267 | GBP | 2025-03-31 | 2026-08-11 | filed | yes | `ns5:CurrentAssets` | total-exemption-full |
| current_assets | 2409267 | GBP | 2025-03-31 | 2025-10-06 | filed | no | `ns5:CurrentAssets` | total-exemption-full |
| debtors | 1146043 | GBP | 2025-03-31 | 2025-10-06 | filed | no | `ns5:Debtors` | total-exemption-full |
| debtors | 1146043 | GBP | 2025-03-31 | 2026-08-11 | filed | yes | `ns5:Debtors` | total-exemption-full |
| debtors `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear', 'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments'}` | 1146043 | GBP | 2025-03-31 | 2026-08-11 | filed | yes | `ns5:Debtors` | total-exemption-full |
| debtors `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear', 'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments'}` | 1146043 | GBP | 2025-03-31 | 2025-10-06 | filed | no | `ns5:Debtors` | total-exemption-full |
| equity | 1959577 | GBP | 2025-03-31 | 2026-08-11 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 200 | GBP | 2025-03-31 | 2026-08-11 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity | 1959577 | GBP | 2025-03-31 | 2025-10-06 | filed | no | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 200 | GBP | 2025-03-31 | 2025-10-06 | filed | no | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 1959377 | GBP | 2025-03-31 | 2026-08-11 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 1959377 | GBP | 2025-03-31 | 2025-10-06 | filed | no | `ns5:Equity` | total-exemption-full |
| net_assets | 1959577 | GBP | 2025-03-31 | 2026-08-11 | filed | yes | `ns5:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 1959577 | GBP | 2025-03-31 | 2025-10-06 | filed | no | `ns5:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 1949693 | GBP | 2025-03-31 | 2025-10-06 | filed | no | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 1949693 | GBP | 2025-03-31 | 2026-08-11 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 1961772 | GBP | 2025-03-31 | 2026-08-11 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 1961772 | GBP | 2025-03-31 | 2025-10-06 | filed | no | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 24 | xbrli:pure | 2024-03-31 | 2025-10-06 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 24 | xbrli:pure | 2024-03-31 | 2024-07-12 | filed | no | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 1135411 | GBP | 2024-03-31 | 2024-07-12 | filed | no | `ns5:CashBankOnHand` | total-exemption-full |
| cash | 1135411 | GBP | 2024-03-31 | 2025-10-06 | filed | yes | `ns5:CashBankOnHand` | total-exemption-full |
| current_assets | 2088737 | GBP | 2024-03-31 | 2024-07-12 | filed | no | `ns5:CurrentAssets` | total-exemption-full |
| current_assets | 2088737 | GBP | 2024-03-31 | 2025-10-06 | filed | yes | `ns5:CurrentAssets` | total-exemption-full |
| debtors | 953326 | GBP | 2024-03-31 | 2024-07-12 | filed | no | `ns5:Debtors` | total-exemption-full |
| debtors `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear', 'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments'}` | 953326 | GBP | 2024-03-31 | 2025-10-06 | filed | yes | `ns5:Debtors` | total-exemption-full |
| debtors | 953326 | GBP | 2024-03-31 | 2025-10-06 | filed | yes | `ns5:Debtors` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 953326 | GBP | 2024-03-31 | 2024-07-12 | filed | no | `ns5:Debtors` | total-exemption-full |
| equity | 1701180 | GBP | 2024-03-31 | 2024-07-12 | filed | no | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 1700980 | GBP | 2024-03-31 | 2025-10-06 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity | 1701180 | GBP | 2024-03-31 | 2025-10-06 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 200 | GBP | 2024-03-31 | 2025-10-06 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 1700980 | GBP | 2024-03-31 | 2024-07-12 | filed | no | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 200 | GBP | 2024-03-31 | 2024-07-12 | filed | no | `ns5:Equity` | total-exemption-full |
| net_assets | 1701180 | GBP | 2024-03-31 | 2025-10-06 | filed | yes | `ns5:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 1701180 | GBP | 2024-03-31 | 2024-07-12 | filed | no | `ns5:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 1685620 | GBP | 2024-03-31 | 2024-07-12 | filed | no | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 1685620 | GBP | 2024-03-31 | 2025-10-06 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 1704707 | GBP | 2024-03-31 | 2025-10-06 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 1704707 | GBP | 2024-03-31 | 2024-07-12 | filed | no | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 22 | xbrli:pure | 2023-03-31 | 2024-07-12 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 1493691 | GBP | 2023-03-31 | 2024-07-12 | filed | yes | `ns5:CashBankOnHand` | total-exemption-full |
| current_assets | 2121942 | GBP | 2023-03-31 | 2024-07-12 | filed | yes | `ns5:CurrentAssets` | total-exemption-full |
| debtors | 628251 | GBP | 2023-03-31 | 2024-07-12 | filed | yes | `ns5:Debtors` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 628251 | GBP | 2023-03-31 | 2024-07-12 | filed | yes | `ns5:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 200 | GBP | 2023-03-31 | 2024-07-12 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 1624283 | GBP | 2023-03-31 | 2024-07-12 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity | 1624483 | GBP | 2023-03-31 | 2024-07-12 | filed | yes | `ns5:Equity` | total-exemption-full |
| net_assets | 1624483 | GBP | 2023-03-31 | 2024-07-12 | filed | yes | `ns5:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 1600449 | GBP | 2023-03-31 | 2024-07-12 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 1630120 | GBP | 2023-03-31 | 2024-07-12 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |

_No coverage facts for the latest run._
