# Ingest spot-check

- database: `data/engine.db`
- latest run: `20261229T091212Z-0daa0795`
- companies in store: 85800; sampled: 10 (deterministic stride)

Every figure below is a filed observation citing its source document's period end and filed date; `current = no` marks superseded observations retained for the restatement record.

## WEST YORKSHIRE SOCIETY OF ARCHITECTS (`gb:00021805`)

- registration: `00021805` (GB), status active, incorporated 1885-11-14
- classification: ['71111'] (sic_2007)
- records: 23 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 136 filings, 0 events, 3 source documents

_No figures persisted for this company._

_No coverage facts for the latest run._

## KANTARA LIMITED (`gb:03277266`)

- registration: `03277266` (GB), status active, incorporated 1996-11-12
- classification: ['62090'] (sic_2007)
- records: 3 officers, 1 beneficial owners, 1 ownership statements, 0 security interests, 85 filings, 1 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 1 | iso4217:GBP | 2024-11-30 | 2025-08-31 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 0 | GBP | 2024-11-30 | 2025-08-31 | filed | yes | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 45024 | GBP | 2024-11-30 | 2025-08-31 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 182 | GBP | 2024-11-30 | 2025-08-31 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| equity | 43143 | GBP | 2024-11-30 | 2025-08-31 | filed | yes | `uk-core:Equity` | micro-entity |
| fixed_assets | 1699 | GBP | 2024-11-30 | 2025-08-31 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| net_assets | 43143 | GBP | 2024-11-30 | 2025-08-31 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 44842 | GBP | 2024-11-30 | 2025-08-31 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 43143 | GBP | 2024-11-30 | 2025-08-31 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | iso4217:GBP | 2023-11-30 | 2024-08-30 | filed | no | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 1 | iso4217:GBP | 2023-11-30 | 2025-08-31 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 0 | GBP | 2023-11-30 | 2024-08-30 | filed | no | `uk-core:Creditors` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 0 | GBP | 2023-11-30 | 2025-08-31 | filed | yes | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 50649 | GBP | 2023-11-30 | 2024-08-30 | filed | no | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 50649 | GBP | 2023-11-30 | 2025-08-31 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 218 | GBP | 2023-11-30 | 2025-08-31 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| current_assets | 218 | GBP | 2023-11-30 | 2024-08-30 | filed | no | `uk-core:CurrentAssets` | micro-entity |
| equity | 47883 | GBP | 2023-11-30 | 2025-08-31 | filed | yes | `uk-core:Equity` | micro-entity |
| equity | 47883 | GBP | 2023-11-30 | 2024-08-30 | filed | no | `uk-core:Equity` | micro-entity |
| fixed_assets | 2548 | GBP | 2023-11-30 | 2025-08-31 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| fixed_assets | 2548 | GBP | 2023-11-30 | 2024-08-30 | filed | no | `uk-core:FixedAssets` | micro-entity |
| net_assets | 47883 | GBP | 2023-11-30 | 2025-08-31 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_assets | 47883 | GBP | 2023-11-30 | 2024-08-30 | filed | no | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 50431 | GBP | 2023-11-30 | 2025-08-31 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 50431 | GBP | 2023-11-30 | 2024-08-30 | filed | no | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 47883 | GBP | 2023-11-30 | 2024-08-30 | filed | no | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 47883 | GBP | 2023-11-30 | 2025-08-31 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | iso4217:GBP | 2022-11-30 | 2023-08-31 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 1 | iso4217:GBP | 2022-11-30 | 2024-08-30 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 0 | GBP | 2022-11-30 | 2023-08-31 | filed | no | `core:Creditors` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 0 | GBP | 2022-11-30 | 2024-08-30 | filed | yes | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 51358 | GBP | 2022-11-30 | 2023-08-31 | filed | no | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 51358 | GBP | 2022-11-30 | 2024-08-30 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 4695 | GBP | 2022-11-30 | 2024-08-30 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| current_assets | 4695 | GBP | 2022-11-30 | 2023-08-31 | filed | no | `core:CurrentAssets` | micro-entity |
| equity | 45995 | GBP | 2022-11-30 | 2024-08-30 | filed | yes | `uk-core:Equity` | micro-entity |
| equity | -45995 | GBP | 2022-11-30 | 2023-08-31 | filed | no | `core:Equity` | micro-entity |
| fixed_assets | 668 | GBP | 2022-11-30 | 2024-08-30 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| fixed_assets | 668 | GBP | 2022-11-30 | 2023-08-31 | filed | no | `core:FixedAssets` | micro-entity |
| net_assets | -45995 | GBP | 2022-11-30 | 2023-08-31 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_assets | 45995 | GBP | 2022-11-30 | 2024-08-30 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | -46663 | GBP | 2022-11-30 | 2023-08-31 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 46663 | GBP | 2022-11-30 | 2024-08-30 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 45995 | GBP | 2022-11-30 | 2024-08-30 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | -45995 | GBP | 2022-11-30 | 2023-08-31 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 0 | GBP | 2021-11-30 | 2023-08-31 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 53054 | GBP | 2021-11-30 | 2023-08-31 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 462 | GBP | 2021-11-30 | 2023-08-31 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | -51590 | GBP | 2021-11-30 | 2023-08-31 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 1002 | GBP | 2021-11-30 | 2023-08-31 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | -51590 | GBP | 2021-11-30 | 2023-08-31 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | -52592 | GBP | 2021-11-30 | 2023-08-31 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | -51590 | GBP | 2021-11-30 | 2023-08-31 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._

- event restatement @ 2024-08-30: `{"superseded_document_id": "gb:03277266:doc:_mK3kQrzEZ7NUhc-1tga8h0i6Arns2leYhM8gDhnPIE", "restatements": [{"concept": "net_current_assets", "period_end": "2022-11-30", "old_value": "-46663.0000", "ne`

## JLB-IT SERVICES LIMITED (`gb:04230208`)

- registration: `04230208` (GB), status active, incorporated 2001-06-07
- classification: ['62020'] (sic_2007)
- records: 4 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 68 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 0 | xbrli:pure | 2025-06-30 | 2026-03-31 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets | 215 | GBP | 2025-06-30 | 2026-03-31 | filed | yes | `ns5:CurrentAssets` | micro-entity |
| equity | -394 | GBP | 2025-06-30 | 2026-03-31 | filed | yes | `ns5:Equity` | micro-entity |
| net_current_assets | -394 | GBP | 2025-06-30 | 2026-03-31 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | -394 | GBP | 2025-06-30 | 2026-03-31 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 0 | xbrli:pure | 2024-06-30 | 2026-03-31 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 0 | xbrli:pure | 2024-06-30 | 2025-03-31 | filed | no | `ns5:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets | 215 | GBP | 2024-06-30 | 2025-03-31 | filed | no | `ns5:CurrentAssets` | micro-entity |
| current_assets | 215 | GBP | 2024-06-30 | 2026-03-31 | filed | yes | `ns5:CurrentAssets` | micro-entity |
| equity | -394 | GBP | 2024-06-30 | 2025-03-31 | filed | no | `ns5:Equity` | micro-entity |
| equity | -394 | GBP | 2024-06-30 | 2026-03-31 | filed | yes | `ns5:Equity` | micro-entity |
| net_current_assets | -394 | GBP | 2024-06-30 | 2025-03-31 | filed | no | `ns5:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | -394 | GBP | 2024-06-30 | 2026-03-31 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | -394 | GBP | 2024-06-30 | 2026-03-31 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | -394 | GBP | 2024-06-30 | 2025-03-31 | filed | no | `ns5:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 0 | xbrli:pure | 2023-06-30 | 2025-03-31 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees `{'OriginalRevisedDataDimension': 'Original'}` | 0 | xbrli:pure | 2023-06-30 | 2024-03-19 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets | 215 | GBP | 2023-06-30 | 2025-03-31 | filed | yes | `ns5:CurrentAssets` | micro-entity |
| current_assets `{'OriginalRevisedDataDimension': 'Original'}` | 215 | GBP | 2023-06-30 | 2024-03-19 | filed | yes | `ns5:CurrentAssets` | micro-entity |
| equity `{'OriginalRevisedDataDimension': 'Original'}` | -394 | GBP | 2023-06-30 | 2024-03-19 | filed | yes | `ns5:Equity` | micro-entity |
| equity | -394 | GBP | 2023-06-30 | 2025-03-31 | filed | yes | `ns5:Equity` | micro-entity |
| net_current_assets | -394 | GBP | 2023-06-30 | 2025-03-31 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets `{'OriginalRevisedDataDimension': 'Original'}` | -394 | GBP | 2023-06-30 | 2024-03-19 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | -394 | GBP | 2023-06-30 | 2025-03-31 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities `{'OriginalRevisedDataDimension': 'Original'}` | -394 | GBP | 2023-06-30 | 2024-03-19 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees `{'OriginalRevisedDataDimension': 'Original'}` | 1 | xbrli:pure | 2022-06-30 | 2024-03-19 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets `{'OriginalRevisedDataDimension': 'Original'}` | 215 | GBP | 2022-06-30 | 2024-03-19 | filed | yes | `ns5:CurrentAssets` | micro-entity |
| equity `{'OriginalRevisedDataDimension': 'Original'}` | -394 | GBP | 2022-06-30 | 2024-03-19 | filed | yes | `ns5:Equity` | micro-entity |
| net_current_assets `{'OriginalRevisedDataDimension': 'Original'}` | -394 | GBP | 2022-06-30 | 2024-03-19 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities `{'OriginalRevisedDataDimension': 'Original'}` | -394 | GBP | 2022-06-30 | 2024-03-19 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._

## INFOSTRIVE TECHNOLOGIES LIMITED (`gb:05201142`)

- registration: `05201142` (GB), status active, incorporated 2004-08-09
- classification: ['62020'] (sic_2007)
- records: 2 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 65 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 2 | xbrli:pure | 2025-08-31 | 2026-05-27 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 24059 | GBP | 2025-08-31 | 2026-05-27 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 11275 | GBP | 2025-08-31 | 2026-05-27 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 60 | GBP | 2025-08-31 | 2026-05-27 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | -35724 | GBP | 2025-08-31 | 2026-05-27 | filed | yes | `core:Equity` | micro-entity |
| net_assets | -35724 | GBP | 2025-08-31 | 2026-05-27 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | -11215 | GBP | 2025-08-31 | 2026-05-27 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | -11215 | GBP | 2025-08-31 | 2026-05-27 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 2 | xbrli:pure | 2024-08-31 | 2025-05-14 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 29161 | GBP | 2024-08-31 | 2025-05-14 | filed | no | `core:Creditors` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 29161 | GBP | 2024-08-31 | 2026-05-27 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 5813 | GBP | 2024-08-31 | 2026-05-27 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 5813 | GBP | 2024-08-31 | 2025-05-14 | filed | no | `core:Creditors` | micro-entity |
| equity | -35224 | GBP | 2024-08-31 | 2025-05-14 | filed | no | `core:Equity` | micro-entity |
| equity | -35224 | GBP | 2024-08-31 | 2026-05-27 | filed | yes | `core:Equity` | micro-entity |
| net_assets | -35224 | GBP | 2024-08-31 | 2026-05-27 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_assets | -35224 | GBP | 2024-08-31 | 2025-05-14 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | -5813 | GBP | 2024-08-31 | 2025-05-14 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | -5813 | GBP | 2024-08-31 | 2026-05-27 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | -5813 | GBP | 2024-08-31 | 2026-05-27 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | -5813 | GBP | 2024-08-31 | 2025-05-14 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 2 | xbrli:pure | 2023-08-31 | 2024-02-22 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 17011 | GBP | 2023-08-31 | 2025-05-14 | filed | yes | `core:Creditors` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 17011 | GBP | 2023-08-31 | 2024-02-22 | filed | no | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 17577 | GBP | 2023-08-31 | 2024-02-22 | filed | no | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 17577 | GBP | 2023-08-31 | 2025-05-14 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 1188 | GBP | 2023-08-31 | 2025-05-14 | filed | yes | `core:CurrentAssets` | micro-entity |
| current_assets | 1188 | GBP | 2023-08-31 | 2024-02-22 | filed | no | `core:CurrentAssets` | micro-entity |
| equity | -33400 | GBP | 2023-08-31 | 2024-02-22 | filed | no | `core:Equity` | micro-entity |
| equity | -33400 | GBP | 2023-08-31 | 2025-05-14 | filed | yes | `core:Equity` | micro-entity |
| net_assets | -33400 | GBP | 2023-08-31 | 2025-05-14 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_assets | -33400 | GBP | 2023-08-31 | 2024-02-22 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | -16389 | GBP | 2023-08-31 | 2025-05-14 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | -16389 | GBP | 2023-08-31 | 2024-02-22 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | -16389 | GBP | 2023-08-31 | 2024-02-22 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | -16389 | GBP | 2023-08-31 | 2025-05-14 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 21894 | GBP | 2022-08-31 | 2024-02-22 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 22971 | GBP | 2022-08-31 | 2024-02-22 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 19982 | GBP | 2022-08-31 | 2024-02-22 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | -24853 | GBP | 2022-08-31 | 2024-02-22 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 280 | GBP | 2022-08-31 | 2024-02-22 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | -24853 | GBP | 2022-08-31 | 2024-02-22 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | -2989 | GBP | 2022-08-31 | 2024-02-22 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | -2709 | GBP | 2022-08-31 | 2024-02-22 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._

## LOCOMATRIX LIMITED (`gb:06131032`)

- registration: `06131032` (GB), status active, incorporated 2007-02-28
- classification: ['62011'] (sic_2007)
- records: 2 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 41 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 1 | xbrli:pure | 2025-02-28 | 2025-11-24 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 1916 | GBP | 2025-02-28 | 2025-11-24 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 129835 | GBP | 2025-02-28 | 2025-11-24 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 19524 | GBP | 2025-02-28 | 2025-11-24 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 17608 | GBP | 2025-02-28 | 2025-11-24 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | -110311 | GBP | 2025-02-28 | 2025-11-24 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses', 'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | -110411 | GBP | 2025-02-28 | 2025-11-24 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital', 'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | 100 | GBP | 2025-02-28 | 2025-11-24 | filed | yes | `core:Equity` | total-exemption-full |
| net_assets | -110311 | GBP | 2025-02-28 | 2025-11-24 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | -110311 | GBP | 2025-02-28 | 2025-11-24 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2024-02-29 | 2025-11-24 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2024-02-29 | 2024-11-28 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 1799 | GBP | 2024-02-29 | 2025-11-24 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| cash | 1799 | GBP | 2024-02-29 | 2024-11-28 | filed | no | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 124162 | GBP | 2024-02-29 | 2024-11-28 | filed | no | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 124162 | GBP | 2024-02-29 | 2025-11-24 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 17582 | GBP | 2024-02-29 | 2024-11-28 | filed | no | `core:CurrentAssets` | total-exemption-full |
| current_assets | 17582 | GBP | 2024-02-29 | 2025-11-24 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 15783 | GBP | 2024-02-29 | 2025-11-24 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors | 15783 | GBP | 2024-02-29 | 2024-11-28 | filed | no | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses', 'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | -106680 | GBP | 2024-02-29 | 2025-11-24 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital', 'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | 100 | GBP | 2024-02-29 | 2025-11-24 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital', 'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | 100 | GBP | 2024-02-29 | 2024-11-28 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | -106580 | GBP | 2024-02-29 | 2024-11-28 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | -106580 | GBP | 2024-02-29 | 2025-11-24 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses', 'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | -106680 | GBP | 2024-02-29 | 2024-11-28 | filed | no | `core:Equity` | total-exemption-full |
| net_assets | -106580 | GBP | 2024-02-29 | 2025-11-24 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | -106580 | GBP | 2024-02-29 | 2024-11-28 | filed | no | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | -106580 | GBP | 2024-02-29 | 2024-11-28 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | -106580 | GBP | 2024-02-29 | 2025-11-24 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2023-02-28 | 2024-02-25 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2023-02-28 | 2024-11-28 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 1354 | GBP | 2023-02-28 | 2024-11-28 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| cash | 1354 | GBP | 2023-02-28 | 2024-02-25 | filed | no | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 121771 | GBP | 2023-02-28 | 2024-02-25 | filed | no | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 121771 | GBP | 2023-02-28 | 2024-11-28 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 15564 | GBP | 2023-02-28 | 2024-02-25 | filed | no | `core:CurrentAssets` | total-exemption-full |
| current_assets | 15564 | GBP | 2023-02-28 | 2024-11-28 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 14210 | GBP | 2023-02-28 | 2024-11-28 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors | 14210 | GBP | 2023-02-28 | 2024-02-25 | filed | no | `core:Debtors` | total-exemption-full |
| equity `{'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | -106207 | GBP | 2023-02-28 | 2024-11-28 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | -106207 | GBP | 2023-02-28 | 2024-02-25 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital', 'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | 100 | GBP | 2023-02-28 | 2024-11-28 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital', 'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | 100 | GBP | 2023-02-28 | 2024-02-25 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses', 'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | -106307 | GBP | 2023-02-28 | 2024-11-28 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses', 'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | -106307 | GBP | 2023-02-28 | 2024-02-25 | filed | no | `core:Equity` | total-exemption-full |
| net_assets | -106207 | GBP | 2023-02-28 | 2024-11-28 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | -106207 | GBP | 2023-02-28 | 2024-02-25 | filed | no | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | -106207 | GBP | 2023-02-28 | 2024-02-25 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | -106207 | GBP | 2023-02-28 | 2024-11-28 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2022-02-28 | 2024-02-25 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 1977 | GBP | 2022-02-28 | 2024-02-25 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 115816 | GBP | 2022-02-28 | 2024-02-25 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 14146 | GBP | 2022-02-28 | 2024-02-25 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 12169 | GBP | 2022-02-28 | 2024-02-25 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | -101670 | GBP | 2022-02-28 | 2024-02-25 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses', 'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | -101770 | GBP | 2022-02-28 | 2024-02-25 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital', 'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | 100 | GBP | 2022-02-28 | 2024-02-25 | filed | yes | `core:Equity` | total-exemption-full |
| net_assets | -101670 | GBP | 2022-02-28 | 2024-02-25 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | -101670 | GBP | 2022-02-28 | 2024-02-25 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |

_No coverage facts for the latest run._

## JOHN REED ASSOCIATES LIMITED (`gb:06797514`)

- registration: `06797514` (GB), status active, incorporated 2009-01-21
- classification: ['62012', '62020', '70229'] (sic_2007)
- records: 2 officers, 1 beneficial owners, 1 ownership statements, 0 security interests, 44 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 1 | xbrli:pure | 2025-06-30 | 2026-03-24 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 16897 | GBP | 2025-06-30 | 2026-03-24 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 182661 | GBP | 2025-06-30 | 2026-03-24 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 151559 | GBP | 2025-06-30 | 2026-03-24 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 5323 | GBP | 2025-06-30 | 2026-03-24 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | 151559 | GBP | 2025-06-30 | 2026-03-24 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 165764 | GBP | 2025-06-30 | 2026-03-24 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 171087 | GBP | 2025-06-30 | 2026-03-24 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | xbrli:pure | 2024-06-30 | 2025-03-24 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 1 | xbrli:pure | 2024-06-30 | 2026-03-24 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 16603 | GBP | 2024-06-30 | 2026-03-24 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 16603 | GBP | 2024-06-30 | 2025-03-24 | filed | no | `core:Creditors` | micro-entity |
| current_assets | 153187 | GBP | 2024-06-30 | 2026-03-24 | filed | yes | `core:CurrentAssets` | micro-entity |
| current_assets | 153187 | GBP | 2024-06-30 | 2025-03-24 | filed | no | `core:CurrentAssets` | micro-entity |
| equity | 122453 | GBP | 2024-06-30 | 2025-03-24 | filed | no | `core:Equity` | micro-entity |
| equity | 122453 | GBP | 2024-06-30 | 2026-03-24 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 5297 | GBP | 2024-06-30 | 2025-03-24 | filed | no | `core:FixedAssets` | micro-entity |
| fixed_assets | 5297 | GBP | 2024-06-30 | 2026-03-24 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | 122453 | GBP | 2024-06-30 | 2025-03-24 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_assets | 122453 | GBP | 2024-06-30 | 2026-03-24 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 136584 | GBP | 2024-06-30 | 2025-03-24 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 136584 | GBP | 2024-06-30 | 2026-03-24 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 141881 | GBP | 2024-06-30 | 2026-03-24 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 141881 | GBP | 2024-06-30 | 2025-03-24 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | xbrli:pure | 2023-06-30 | 2024-03-27 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 1 | xbrli:pure | 2023-06-30 | 2025-03-24 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 26028 | GBP | 2023-06-30 | 2025-03-24 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 26028 | GBP | 2023-06-30 | 2024-03-27 | filed | no | `core:Creditors` | micro-entity |
| current_assets | 144849 | GBP | 2023-06-30 | 2025-03-24 | filed | yes | `core:CurrentAssets` | micro-entity |
| current_assets | 144849 | GBP | 2023-06-30 | 2024-03-27 | filed | no | `core:CurrentAssets` | micro-entity |
| equity | 106480 | GBP | 2023-06-30 | 2024-03-27 | filed | no | `core:Equity` | micro-entity |
| equity | 106480 | GBP | 2023-06-30 | 2025-03-24 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 7007 | GBP | 2023-06-30 | 2024-03-27 | filed | no | `core:FixedAssets` | micro-entity |
| fixed_assets | 7007 | GBP | 2023-06-30 | 2025-03-24 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | 106480 | GBP | 2023-06-30 | 2024-03-27 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_assets | 106480 | GBP | 2023-06-30 | 2025-03-24 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 118821 | GBP | 2023-06-30 | 2024-03-27 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 118821 | GBP | 2023-06-30 | 2025-03-24 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 125828 | GBP | 2023-06-30 | 2025-03-24 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 125828 | GBP | 2023-06-30 | 2024-03-27 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | xbrli:pure | 2022-06-30 | 2024-03-27 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 25521 | GBP | 2022-06-30 | 2024-03-27 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 108989 | GBP | 2022-06-30 | 2024-03-27 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 87577 | GBP | 2022-06-30 | 2024-03-27 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 8679 | GBP | 2022-06-30 | 2024-03-27 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | 87577 | GBP | 2022-06-30 | 2024-03-27 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 97998 | GBP | 2022-06-30 | 2024-03-27 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 106677 | GBP | 2022-06-30 | 2024-03-27 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._

## SANCO INTEGRATED SERVICES LIMITED (`gb:07368753`)

- registration: `07368753` (GB), status active, incorporated 2010-09-08
- classification: ['62020'] (sic_2007)
- records: 2 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 44 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 0 | xbrli:pure | 2025-09-30 | 2026-06-22 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 49 | GBP | 2025-09-30 | 2026-06-22 | filed | yes | `ns5:CashBankOnHand` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1 | GBP | 2025-09-30 | 2026-06-22 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity | -8989 | GBP | 2025-09-30 | 2026-06-22 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -8990 | GBP | 2025-09-30 | 2026-06-22 | filed | yes | `ns5:Equity` | total-exemption-full |
| net_current_assets | -9132 | GBP | 2025-09-30 | 2026-06-22 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | -8989 | GBP | 2025-09-30 | 2026-06-22 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 0 | xbrli:pure | 2024-09-30 | 2025-06-27 | filed | no | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 0 | xbrli:pure | 2024-09-30 | 2026-06-22 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 83 | GBP | 2024-09-30 | 2026-06-22 | filed | yes | `ns5:CashBankOnHand` | total-exemption-full |
| cash | 83 | GBP | 2024-09-30 | 2025-06-27 | filed | no | `ns5:CashBankOnHand` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1 | GBP | 2024-09-30 | 2025-06-27 | filed | no | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -8896 | GBP | 2024-09-30 | 2026-06-22 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity | -8895 | GBP | 2024-09-30 | 2026-06-22 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity | -8895 | GBP | 2024-09-30 | 2025-06-27 | filed | no | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -8896 | GBP | 2024-09-30 | 2025-06-27 | filed | no | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1 | GBP | 2024-09-30 | 2026-06-22 | filed | yes | `ns5:Equity` | total-exemption-full |
| net_current_assets | -9038 | GBP | 2024-09-30 | 2025-06-27 | filed | no | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | -9038 | GBP | 2024-09-30 | 2026-06-22 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | -8895 | GBP | 2024-09-30 | 2026-06-22 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | -8895 | GBP | 2024-09-30 | 2025-06-27 | filed | no | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 0 | xbrli:pure | 2023-09-30 | 2025-06-27 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 0 | xbrli:pure | 2023-09-30 | 2024-06-21 | filed | no | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 285 | GBP | 2023-09-30 | 2025-06-27 | filed | yes | `ns5:CashBankOnHand` | total-exemption-full |
| cash | 285 | GBP | 2023-09-30 | 2024-06-21 | filed | no | `ns5:CashBankOnHand` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1 | GBP | 2023-09-30 | 2025-06-27 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -8802 | GBP | 2023-09-30 | 2025-06-27 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity | -8801 | GBP | 2023-09-30 | 2025-06-27 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1 | GBP | 2023-09-30 | 2024-06-21 | filed | no | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -8802 | GBP | 2023-09-30 | 2024-06-21 | filed | no | `ns5:Equity` | total-exemption-full |
| equity | -8801 | GBP | 2023-09-30 | 2024-06-21 | filed | no | `ns5:Equity` | total-exemption-full |
| net_current_assets | -8944 | GBP | 2023-09-30 | 2024-06-21 | filed | no | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | -8944 | GBP | 2023-09-30 | 2025-06-27 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | -8801 | GBP | 2023-09-30 | 2024-06-21 | filed | no | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | -8801 | GBP | 2023-09-30 | 2025-06-27 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 0 | xbrli:pure | 2022-09-30 | 2024-06-21 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 801 | GBP | 2022-09-30 | 2024-06-21 | filed | yes | `ns5:CashBankOnHand` | total-exemption-full |
| equity | -8728 | GBP | 2022-09-30 | 2024-06-21 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -8729 | GBP | 2022-09-30 | 2024-06-21 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1 | GBP | 2022-09-30 | 2024-06-21 | filed | yes | `ns5:Equity` | total-exemption-full |
| net_current_assets | -8871 | GBP | 2022-09-30 | 2024-06-21 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | -8728 | GBP | 2022-09-30 | 2024-06-21 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |

_No coverage facts for the latest run._

## SLEDGEHAMMER GAMES UK LIMITED (`gb:07847880`)

- registration: `07847880` (GB), status active, incorporated 2011-11-15
- classification: ['62011'] (sic_2007)
- records: 6 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 49 filings, 0 events, 3 source documents

_No figures persisted for this company._

_No coverage facts for the latest run._

## SPACE-M LTD (`gb:08312537`)

- registration: `08312537` (GB), status active, incorporated 2012-11-29
- classification: ['71111'] (sic_2007)
- records: 1 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 31 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 1 | xbrli:pure | 2025-11-30 | 2026-01-28 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 46171 | GBP | 2025-11-30 | 2026-01-28 | filed | yes | `frs-core:CashBankOnHand` | total-exemption-full |
| current_assets | 46171 | GBP | 2025-11-30 | 2026-01-28 | filed | yes | `frs-core:CurrentAssets` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 12 | GBP | 2025-11-30 | 2026-01-28 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 41940 | GBP | 2025-11-30 | 2026-01-28 | filed | yes | `frs-core:Equity` | total-exemption-full |
| fixed_assets | 3801 | GBP | 2025-11-30 | 2026-01-28 | filed | yes | `frs-core:FixedAssets` | total-exemption-full |
| net_assets | 41952 | GBP | 2025-11-30 | 2026-01-28 | filed | yes | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 38873 | GBP | 2025-11-30 | 2026-01-28 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 42674 | GBP | 2025-11-30 | 2026-01-28 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2024-11-30 | 2026-01-28 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2024-11-30 | 2025-05-09 | filed | no | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 49455 | GBP | 2024-11-30 | 2026-01-28 | filed | yes | `frs-core:CashBankOnHand` | total-exemption-full |
| cash | 49455 | GBP | 2024-11-30 | 2025-05-09 | filed | no | `frs-core:CashBankOnHand` | total-exemption-full |
| current_assets | 49455 | GBP | 2024-11-30 | 2025-05-09 | filed | no | `frs-core:CurrentAssets` | total-exemption-full |
| current_assets | 49455 | GBP | 2024-11-30 | 2026-01-28 | filed | yes | `frs-core:CurrentAssets` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 12 | GBP | 2024-11-30 | 2026-01-28 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 38919 | GBP | 2024-11-30 | 2026-01-28 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 12 | GBP | 2024-11-30 | 2025-05-09 | filed | no | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 38919 | GBP | 2024-11-30 | 2025-05-09 | filed | no | `frs-core:Equity` | total-exemption-full |
| fixed_assets | 373 | GBP | 2024-11-30 | 2025-05-09 | filed | no | `frs-core:FixedAssets` | total-exemption-full |
| fixed_assets | 373 | GBP | 2024-11-30 | 2026-01-28 | filed | yes | `frs-core:FixedAssets` | total-exemption-full |
| net_assets | 38931 | GBP | 2024-11-30 | 2026-01-28 | filed | yes | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 38931 | GBP | 2024-11-30 | 2025-05-09 | filed | no | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 38629 | GBP | 2024-11-30 | 2026-01-28 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 38629 | GBP | 2024-11-30 | 2025-05-09 | filed | no | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 39002 | GBP | 2024-11-30 | 2025-05-09 | filed | no | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 39002 | GBP | 2024-11-30 | 2026-01-28 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2023-11-30 | 2025-05-09 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2023-11-30 | 2024-02-23 | filed | no | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 35629 | GBP | 2023-11-30 | 2024-02-23 | filed | no | `frs-core:CashBankOnHand` | total-exemption-full |
| cash | 35629 | GBP | 2023-11-30 | 2025-05-09 | filed | yes | `frs-core:CashBankOnHand` | total-exemption-full |
| current_assets | 35629 | GBP | 2023-11-30 | 2024-02-23 | filed | no | `frs-core:CurrentAssets` | total-exemption-full |
| current_assets | 35629 | GBP | 2023-11-30 | 2025-05-09 | filed | yes | `frs-core:CurrentAssets` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 12 | GBP | 2023-11-30 | 2025-05-09 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 27733 | GBP | 2023-11-30 | 2024-02-23 | filed | no | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 12 | GBP | 2023-11-30 | 2024-02-23 | filed | no | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 27733 | GBP | 2023-11-30 | 2025-05-09 | filed | yes | `frs-core:Equity` | total-exemption-full |
| fixed_assets | 2942 | GBP | 2023-11-30 | 2025-05-09 | filed | yes | `frs-core:FixedAssets` | total-exemption-full |
| fixed_assets | 2942 | GBP | 2023-11-30 | 2024-02-23 | filed | no | `frs-core:FixedAssets` | total-exemption-full |
| net_assets | 27745 | GBP | 2023-11-30 | 2025-05-09 | filed | yes | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 27745 | GBP | 2023-11-30 | 2024-02-23 | filed | no | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 25362 | GBP | 2023-11-30 | 2024-02-23 | filed | no | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 25362 | GBP | 2023-11-30 | 2025-05-09 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 28304 | GBP | 2023-11-30 | 2025-05-09 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 28304 | GBP | 2023-11-30 | 2024-02-23 | filed | no | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2022-11-30 | 2024-02-23 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 10623 | GBP | 2022-11-30 | 2024-02-23 | filed | yes | `frs-core:CashBankOnHand` | total-exemption-full |
| current_assets | 10623 | GBP | 2022-11-30 | 2024-02-23 | filed | yes | `frs-core:CurrentAssets` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 12 | GBP | 2022-11-30 | 2024-02-23 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 8663 | GBP | 2022-11-30 | 2024-02-23 | filed | yes | `frs-core:Equity` | total-exemption-full |
| fixed_assets | 1156 | GBP | 2022-11-30 | 2024-02-23 | filed | yes | `frs-core:FixedAssets` | total-exemption-full |
| net_assets | 8675 | GBP | 2022-11-30 | 2024-02-23 | filed | yes | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 7751 | GBP | 2022-11-30 | 2024-02-23 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 8907 | GBP | 2022-11-30 | 2024-02-23 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |

_No coverage facts for the latest run._

## BM STUDIOS LIMITED (`gb:08750405`)

- registration: `08750405` (GB), status active, incorporated 2013-10-28
- classification: ['62090'] (sic_2007)
- records: 2 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 39 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 1 | xbrli:pure | 2025-10-30 | 2026-07-30 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 298 | GBP | 2025-10-30 | 2026-07-30 | filed | yes | `core:Creditors` | micro-entity |
| equity | -298 | GBP | 2025-10-30 | 2026-07-30 | filed | yes | `core:Equity` | micro-entity |
| net_assets | -298 | GBP | 2025-10-30 | 2026-07-30 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | -298 | GBP | 2025-10-30 | 2026-07-30 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | -298 | GBP | 2025-10-30 | 2026-07-30 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | xbrli:pure | 2024-10-30 | 2026-07-30 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 1 | xbrli:pure | 2024-10-30 | 2025-07-02 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | -1 | GBP | 2024-10-30 | 2026-07-30 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | -1 | GBP | 2024-10-30 | 2025-07-02 | filed | no | `core:Creditors` | micro-entity |
| equity | 1 | GBP | 2024-10-30 | 2025-07-02 | filed | no | `core:Equity` | micro-entity |
| equity | 1 | GBP | 2024-10-30 | 2026-07-30 | filed | yes | `core:Equity` | micro-entity |
| net_assets | 1 | GBP | 2024-10-30 | 2025-07-02 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_assets | 1 | GBP | 2024-10-30 | 2026-07-30 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 1 | GBP | 2024-10-30 | 2025-07-02 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 1 | GBP | 2024-10-30 | 2026-07-30 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 1 | GBP | 2024-10-30 | 2026-07-30 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 1 | GBP | 2024-10-30 | 2025-07-02 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | xbrli:pure | 2023-10-30 | 2024-08-16 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 1 | xbrli:pure | 2023-10-30 | 2025-07-02 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | -1 | GBP | 2023-10-30 | 2025-07-02 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | -1 | GBP | 2023-10-30 | 2024-08-16 | filed | no | `core:Creditors` | micro-entity |
| equity | 1 | GBP | 2023-10-30 | 2024-08-16 | filed | no | `core:Equity` | micro-entity |
| equity | 1 | GBP | 2023-10-30 | 2025-07-02 | filed | yes | `core:Equity` | micro-entity |
| net_assets | 1 | GBP | 2023-10-30 | 2024-08-16 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_assets | 1 | GBP | 2023-10-30 | 2025-07-02 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 1 | GBP | 2023-10-30 | 2025-07-02 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 1 | GBP | 2023-10-30 | 2024-08-16 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 1 | GBP | 2023-10-30 | 2024-08-16 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 1 | GBP | 2023-10-30 | 2025-07-02 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | xbrli:pure | 2022-10-30 | 2024-08-16 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | -1 | GBP | 2022-10-30 | 2024-08-16 | filed | yes | `core:Creditors` | micro-entity |
| equity | 1 | GBP | 2022-10-30 | 2024-08-16 | filed | yes | `core:Equity` | micro-entity |
| net_assets | 1 | GBP | 2022-10-30 | 2024-08-16 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 1 | GBP | 2022-10-30 | 2024-08-16 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 1 | GBP | 2022-10-30 | 2024-08-16 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._
