# Ingest spot-check

- database: `data/engine.db`
- latest run: `20261219T073228Z-cbeb198c`
- companies in store: 77800; sampled: 10 (deterministic stride)

Every figure below is a filed observation citing its source document's period end and filed date; `current = no` marks superseded observations retained for the restatement record.

## WEST YORKSHIRE SOCIETY OF ARCHITECTS (`gb:00021805`)

- registration: `00021805` (GB), status active, incorporated 1885-11-14
- classification: ['71111'] (sic_2007)
- records: 23 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 136 filings, 0 events, 3 source documents

_No figures persisted for this company._

_No coverage facts for the latest run._

## SOCOTEC BUILDING CONTROL LIMITED (`gb:03183083`)

- registration: `03183083` (GB), status active, incorporated 1996-04-04
- classification: ['71129'] (sic_2007)
- records: 36 officers, 1 beneficial owners, 0 ownership statements, 10 security interests, 184 filings, 0 events, 3 source documents

_No figures persisted for this company._

_No coverage facts for the latest run._

## KANOOP LIMITED (`gb:04055393`)

- registration: `04055393` (GB), status active, incorporated 2000-08-18
- classification: ['62020'] (sic_2007)
- records: 5 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 70 filings, 2 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 0 | iso4217:GBP | 2025-03-31 | 2025-12-22 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | unaudited-abridged |
| cash | 744 | GBP | 2025-03-31 | 2025-12-22 | filed | yes | `core:CashBankOnHand` | unaudited-abridged |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 750 | GBP | 2025-03-31 | 2025-12-22 | filed | yes | `core:Creditors` | unaudited-abridged |
| current_assets | 755 | GBP | 2025-03-31 | 2025-12-22 | filed | yes | `core:CurrentAssets` | unaudited-abridged |
| debtors | 11 | GBP | 2025-03-31 | 2025-12-22 | filed | yes | `core:Debtors` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -95 | GBP | 2025-03-31 | 2025-12-22 | filed | yes | `core:Equity` | unaudited-abridged |
| equity | 5 | GBP | 2025-03-31 | 2025-12-22 | filed | yes | `core:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2025-03-31 | 2025-12-22 | filed | yes | `core:Equity` | unaudited-abridged |
| net_assets | 5 | GBP | 2025-03-31 | 2025-12-22 | filed | yes | `core:NetAssetsLiabilities` | unaudited-abridged |
| net_current_assets | 5 | GBP | 2025-03-31 | 2025-12-22 | filed | yes | `core:NetCurrentAssetsLiabilities` | unaudited-abridged |
| total_assets_less_current_liabilities | 5 | GBP | 2025-03-31 | 2025-12-22 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | unaudited-abridged |
| average_employees | 2 | xbrli:pure | 2024-03-31 | 2024-12-06 | filed | yes | `d:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 0 | iso4217:GBP | 2024-03-31 | 2025-12-22 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | unaudited-abridged |
| cash | 2202 | GBP | 2024-03-31 | 2025-12-22 | filed | yes | `core:CashBankOnHand` | unaudited-abridged |
| cash | 2202 | GBP | 2024-03-31 | 2024-12-06 | filed | no | `d:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 1030 | GBP | 2024-03-31 | 2024-12-06 | filed | yes | `d:Creditors` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 1030 | GBP | 2024-03-31 | 2025-12-22 | filed | yes | `core:Creditors` | unaudited-abridged |
| current_assets | 3073 | GBP | 2024-03-31 | 2025-12-22 | filed | yes | `core:CurrentAssets` | unaudited-abridged |
| current_assets | 3074 | GBP | 2024-03-31 | 2024-12-06 | filed | no | `d:CurrentAssets` | total-exemption-full |
| debtors | 871 | GBP | 2024-03-31 | 2025-12-22 | filed | yes | `core:Debtors` | unaudited-abridged |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments'}` | 872 | GBP | 2024-03-31 | 2024-12-06 | filed | yes | `d:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 1943 | GBP | 2024-03-31 | 2025-12-22 | filed | yes | `core:Equity` | unaudited-abridged |
| equity | 2044 | GBP | 2024-03-31 | 2024-12-06 | filed | no | `d:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2024-03-31 | 2025-12-22 | filed | yes | `core:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 1944 | GBP | 2024-03-31 | 2024-12-06 | filed | no | `d:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2024-03-31 | 2024-12-06 | filed | no | `d:Equity` | total-exemption-full |
| equity | 2043 | GBP | 2024-03-31 | 2025-12-22 | filed | yes | `core:Equity` | unaudited-abridged |
| net_assets | 2044 | GBP | 2024-03-31 | 2024-12-06 | filed | no | `d:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 2043 | GBP | 2024-03-31 | 2025-12-22 | filed | yes | `core:NetAssetsLiabilities` | unaudited-abridged |
| net_current_assets | 2044 | GBP | 2024-03-31 | 2024-12-06 | filed | no | `d:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 2043 | GBP | 2024-03-31 | 2025-12-22 | filed | yes | `core:NetCurrentAssetsLiabilities` | unaudited-abridged |
| total_assets_less_current_liabilities | 2044 | GBP | 2024-03-31 | 2024-12-06 | filed | no | `d:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 2043 | GBP | 2024-03-31 | 2025-12-22 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | unaudited-abridged |
| average_employees | 2 | xbrli:pure | 2023-03-31 | 2023-12-22 | filed | no | `d:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2023-03-31 | 2024-12-06 | filed | yes | `d:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 5074 | GBP | 2023-03-31 | 2024-12-06 | filed | yes | `d:CashBankOnHand` | total-exemption-full |
| cash | 5074 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `d:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 986 | GBP | 2023-03-31 | 2024-12-06 | filed | yes | `d:Creditors` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 986 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `d:Creditors` | total-exemption-full |
| current_assets | 5342 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `d:CurrentAssets` | total-exemption-full |
| current_assets | 5341 | GBP | 2023-03-31 | 2024-12-06 | filed | yes | `d:CurrentAssets` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments'}` | 268 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `d:Debtors` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments'}` | 267 | GBP | 2023-03-31 | 2024-12-06 | filed | yes | `d:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 4296 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `d:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 4296 | GBP | 2023-03-31 | 2024-12-06 | filed | yes | `d:Equity` | total-exemption-full |
| equity | 4396 | GBP | 2023-03-31 | 2024-12-06 | filed | yes | `d:Equity` | total-exemption-full |
| equity | 4396 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `d:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2023-03-31 | 2024-12-06 | filed | yes | `d:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `d:Equity` | total-exemption-full |
| net_assets | 4396 | GBP | 2023-03-31 | 2024-12-06 | filed | yes | `d:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 4396 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `d:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 4356 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `d:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 4355 | GBP | 2023-03-31 | 2024-12-06 | filed | yes | `d:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 4396 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `d:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 4396 | GBP | 2023-03-31 | 2024-12-06 | filed | yes | `d:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2022-03-31 | 2023-12-22 | filed | yes | `d:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 6527 | GBP | 2022-03-31 | 2023-12-22 | filed | yes | `d:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 897 | GBP | 2022-03-31 | 2023-12-22 | filed | yes | `d:Creditors` | total-exemption-full |
| current_assets | 7388 | GBP | 2022-03-31 | 2023-12-22 | filed | yes | `d:CurrentAssets` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments'}` | 861 | GBP | 2022-03-31 | 2023-12-22 | filed | yes | `d:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 6797 | GBP | 2022-03-31 | 2023-12-22 | filed | yes | `d:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2022-03-31 | 2023-12-22 | filed | yes | `d:Equity` | total-exemption-full |
| equity | 6897 | GBP | 2022-03-31 | 2023-12-22 | filed | yes | `d:Equity` | total-exemption-full |
| net_assets | 6897 | GBP | 2022-03-31 | 2023-12-22 | filed | yes | `d:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 6491 | GBP | 2022-03-31 | 2023-12-22 | filed | yes | `d:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 6897 | GBP | 2022-03-31 | 2023-12-22 | filed | yes | `d:TotalAssetsLessCurrentLiabilities` | total-exemption-full |

_No coverage facts for the latest run._

- event restatement @ 2024-12-06: `{"superseded_document_id": "gb:04055393:doc:DQJd02htYyA2-zwdf9MuUZ5x3p6FwsXQY3LncioTVOA", "restatements": [{"concept": "debtors", "period_end": "2023-03-31", "old_value": "268.0000", "new_value": "267`
- event restatement @ 2025-12-22: `{"superseded_document_id": "gb:04055393:doc:1K_lrRZ6Wjz0OV8y39KqK7EKhhzUGHRzqQkOYF5rbXM", "restatements": [{"concept": "current_assets", "period_end": "2024-03-31", "old_value": "3074.0000", "new_valu`

## AMAYA CARE HOMES (MAESTEG) LIMITED (`gb:04935691`)

- registration: `04935691` (GB), status active, incorporated 2003-10-17
- classification: ['86102', '87300'] (sic_2007)
- records: 5 officers, 2 beneficial owners, 0 ownership statements, 12 security interests, 93 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 86 | xbrli:pure | 2024-03-31 | 2024-12-18 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | small |
| cash | 345221 | GBP | 2024-03-31 | 2024-12-18 | filed | yes | `core:CashBankOnHand` | small |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 625426 | GBP | 2024-03-31 | 2024-12-18 | filed | yes | `core:Creditors` | small |
| current_assets | 498613 | GBP | 2024-03-31 | 2024-12-18 | filed | yes | `core:CurrentAssets` | small |
| debtors | 153392 | GBP | 2024-03-31 | 2024-12-18 | filed | yes | `core:Debtors` | small |
| equity | 2960487 | GBP | 2024-03-31 | 2024-12-18 | filed | yes | `core:Equity` | small |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 849912 | GBP | 2024-03-31 | 2024-12-18 | filed | yes | `core:Equity` | small |
| equity `{'EquityClassesDimension': 'RevaluationReserve'}` | 2110574 | GBP | 2024-03-31 | 2024-12-18 | filed | yes | `core:Equity` | small |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1 | GBP | 2024-03-31 | 2024-12-18 | filed | yes | `core:Equity` | small |
| fixed_assets | 3670300 | GBP | 2024-03-31 | 2024-12-18 | filed | yes | `core:FixedAssets` | small |
| net_assets | 2960487 | GBP | 2024-03-31 | 2024-12-18 | filed | yes | `core:NetAssetsLiabilities` | small |
| net_current_assets | -126813 | GBP | 2024-03-31 | 2024-12-18 | filed | yes | `core:NetCurrentAssetsLiabilities` | small |
| total_assets_less_current_liabilities | 3543487 | GBP | 2024-03-31 | 2024-12-18 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | small |
| average_employees | 81 | xbrli:pure | 2023-03-31 | 2023-12-12 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 81 | xbrli:pure | 2023-03-31 | 2024-12-18 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | small |
| cash | 319640 | GBP | 2023-03-31 | 2024-12-18 | filed | yes | `core:CashBankOnHand` | small |
| cash | 319640 | GBP | 2023-03-31 | 2023-12-12 | filed | no | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 1103206 | GBP | 2023-03-31 | 2024-12-18 | filed | yes | `core:Creditors` | small |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 1103206 | GBP | 2023-03-31 | 2023-12-12 | filed | no | `core:Creditors` | total-exemption-full |
| current_assets | 576417 | GBP | 2023-03-31 | 2023-12-12 | filed | no | `core:CurrentAssets` | total-exemption-full |
| current_assets | 576417 | GBP | 2023-03-31 | 2024-12-18 | filed | yes | `core:CurrentAssets` | small |
| debtors | 256777 | GBP | 2023-03-31 | 2023-12-12 | filed | no | `core:Debtors` | total-exemption-full |
| debtors | 256777 | GBP | 2023-03-31 | 2024-12-18 | filed | yes | `core:Debtors` | small |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1 | GBP | 2023-03-31 | 2024-12-18 | filed | yes | `core:Equity` | small |
| equity | 2679224 | GBP | 2023-03-31 | 2023-12-12 | filed | no | `core:Equity` | total-exemption-full |
| equity | 2679224 | GBP | 2023-03-31 | 2024-12-18 | filed | yes | `core:Equity` | small |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1 | GBP | 2023-03-31 | 2023-12-12 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RevaluationReserve'}` | 2110574 | GBP | 2023-03-31 | 2023-12-12 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 568649 | GBP | 2023-03-31 | 2023-12-12 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 568649 | GBP | 2023-03-31 | 2024-12-18 | filed | yes | `core:Equity` | small |
| equity `{'EquityClassesDimension': 'RevaluationReserve'}` | 2110574 | GBP | 2023-03-31 | 2024-12-18 | filed | yes | `core:Equity` | small |
| fixed_assets | 3731271 | GBP | 2023-03-31 | 2024-12-18 | filed | yes | `core:FixedAssets` | small |
| fixed_assets | 3731271 | GBP | 2023-03-31 | 2023-12-12 | filed | no | `core:FixedAssets` | total-exemption-full |
| net_assets | 2679224 | GBP | 2023-03-31 | 2023-12-12 | filed | no | `core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 2679224 | GBP | 2023-03-31 | 2024-12-18 | filed | yes | `core:NetAssetsLiabilities` | small |
| net_current_assets | -526789 | GBP | 2023-03-31 | 2024-12-18 | filed | yes | `core:NetCurrentAssetsLiabilities` | small |
| net_current_assets | -526789 | GBP | 2023-03-31 | 2023-12-12 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 3204482 | GBP | 2023-03-31 | 2024-12-18 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | small |
| total_assets_less_current_liabilities | 3204482 | GBP | 2023-03-31 | 2023-12-12 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 82 | xbrli:pure | 2022-03-31 | 2023-12-12 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 256861 | GBP | 2022-03-31 | 2023-12-12 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 1500000 | GBP | 2022-03-31 | 2023-12-12 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 434307 | GBP | 2022-03-31 | 2023-12-12 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 673108 | GBP | 2022-03-31 | 2023-12-12 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 416247 | GBP | 2022-03-31 | 2023-12-12 | filed | yes | `core:Debtors` | total-exemption-full |
| equity | 2093619 | GBP | 2022-03-31 | 2023-12-12 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -143018 | GBP | 2022-03-31 | 2023-12-12 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RevaluationReserve'}` | 2236636 | GBP | 2022-03-31 | 2023-12-12 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1 | GBP | 2022-03-31 | 2023-12-12 | filed | yes | `core:Equity` | total-exemption-full |
| fixed_assets | 3754014 | GBP | 2022-03-31 | 2023-12-12 | filed | yes | `core:FixedAssets` | total-exemption-full |
| net_assets | 2093619 | GBP | 2022-03-31 | 2023-12-12 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 238801 | GBP | 2022-03-31 | 2023-12-12 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 3992815 | GBP | 2022-03-31 | 2023-12-12 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |

_No coverage facts for the latest run._

## ANALYTICS SEO LIMITED (`gb:05796620`)

- registration: `05796620` (GB), status active, incorporated 2006-04-26
- classification: ['62090'] (sic_2007)
- records: 7 officers, 3 beneficial owners, 0 ownership statements, 0 security interests, 77 filings, 1 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 4 | xbrli:pure | 2025-09-30 | 2026-03-28 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | unaudited-abridged |
| cash | 246665 | GBP | 2025-09-30 | 2026-03-28 | filed | yes | `core:CashBankOnHand` | unaudited-abridged |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 0 | GBP | 2025-09-30 | 2026-03-28 | filed | yes | `core:Creditors` | unaudited-abridged |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 267830 | GBP | 2025-09-30 | 2026-03-28 | filed | yes | `core:Creditors` | unaudited-abridged |
| current_assets | 340216 | GBP | 2025-09-30 | 2026-03-28 | filed | yes | `core:CurrentAssets` | unaudited-abridged |
| debtors | 93551 | GBP | 2025-09-30 | 2026-03-28 | filed | yes | `core:Debtors` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -1153251 | GBP | 2025-09-30 | 2026-03-28 | filed | yes | `core:Equity` | unaudited-abridged |
| equity | 74869 | GBP | 2025-09-30 | 2026-03-28 | filed | yes | `core:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'SharePremium'}` | 1226523 | GBP | 2025-09-30 | 2026-03-28 | filed | yes | `core:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1597 | GBP | 2025-09-30 | 2026-03-28 | filed | yes | `core:Equity` | unaudited-abridged |
| fixed_assets | 2483 | GBP | 2025-09-30 | 2026-03-28 | filed | yes | `core:FixedAssets` | unaudited-abridged |
| net_assets | 74869 | GBP | 2025-09-30 | 2026-03-28 | filed | yes | `core:NetAssetsLiabilities` | unaudited-abridged |
| net_current_assets | 72386 | GBP | 2025-09-30 | 2026-03-28 | filed | yes | `core:NetCurrentAssetsLiabilities` | unaudited-abridged |
| total_assets_less_current_liabilities | 74869 | GBP | 2025-09-30 | 2026-03-28 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | unaudited-abridged |
| average_employees | 4 | xbrli:pure | 2024-09-30 | 2026-03-28 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | unaudited-abridged |
| average_employees | 4 | iso4217:GBP | 2024-09-30 | 2025-06-07 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| cash | 145832 | GBP | 2024-09-30 | 2026-03-28 | filed | yes | `core:CashBankOnHand` | unaudited-abridged |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 6667 | GBP | 2024-09-30 | 2026-03-28 | filed | yes | `core:Creditors` | unaudited-abridged |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 6667 | GBP | 2024-09-30 | 2025-06-07 | filed | no | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 192679 | GBP | 2024-09-30 | 2026-03-28 | filed | yes | `core:Creditors` | unaudited-abridged |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 192679 | GBP | 2024-09-30 | 2025-06-07 | filed | no | `uk-core:Creditors` | micro-entity |
| current_assets | 214631 | GBP | 2024-09-30 | 2025-06-07 | filed | no | `uk-core:CurrentAssets` | micro-entity |
| current_assets | 214631 | GBP | 2024-09-30 | 2026-03-28 | filed | yes | `core:CurrentAssets` | unaudited-abridged |
| debtors | 68799 | GBP | 2024-09-30 | 2026-03-28 | filed | yes | `core:Debtors` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -1209833 | GBP | 2024-09-30 | 2026-03-28 | filed | yes | `core:Equity` | unaudited-abridged |
| equity | 18287 | GBP | 2024-09-30 | 2025-06-07 | filed | no | `uk-core:Equity` | micro-entity |
| equity `{'EquityClassesDimension': 'SharePremium'}` | 1226523 | GBP | 2024-09-30 | 2026-03-28 | filed | yes | `core:Equity` | unaudited-abridged |
| equity | 18287 | GBP | 2024-09-30 | 2026-03-28 | filed | yes | `core:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1597 | GBP | 2024-09-30 | 2026-03-28 | filed | yes | `core:Equity` | unaudited-abridged |
| fixed_assets | 3002 | GBP | 2024-09-30 | 2026-03-28 | filed | yes | `core:FixedAssets` | unaudited-abridged |
| fixed_assets | 3002 | GBP | 2024-09-30 | 2025-06-07 | filed | no | `uk-core:FixedAssets` | micro-entity |
| net_assets | 18287 | GBP | 2024-09-30 | 2026-03-28 | filed | yes | `core:NetAssetsLiabilities` | unaudited-abridged |
| net_assets | 18287 | GBP | 2024-09-30 | 2025-06-07 | filed | no | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 21952 | GBP | 2024-09-30 | 2026-03-28 | filed | yes | `core:NetCurrentAssetsLiabilities` | unaudited-abridged |
| net_current_assets | 21952 | GBP | 2024-09-30 | 2025-06-07 | filed | no | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 24954 | GBP | 2024-09-30 | 2025-06-07 | filed | no | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 24954 | GBP | 2024-09-30 | 2026-03-28 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | unaudited-abridged |
| average_employees | 4 | xbrli:pure | 2023-09-30 | 2024-06-02 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | unaudited-abridged |
| average_employees | 4 | iso4217:GBP | 2023-09-30 | 2025-06-07 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| cash | 67607 | GBP | 2023-09-30 | 2024-06-02 | filed | yes | `core:CashBankOnHand` | unaudited-abridged |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 16667 | GBP | 2023-09-30 | 2025-06-07 | filed | yes | `uk-core:Creditors` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 16667 | GBP | 2023-09-30 | 2024-06-02 | filed | no | `core:Creditors` | unaudited-abridged |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 217961 | GBP | 2023-09-30 | 2024-06-02 | filed | no | `core:Creditors` | unaudited-abridged |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 217961 | GBP | 2023-09-30 | 2025-06-07 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 221700 | GBP | 2023-09-30 | 2024-06-02 | filed | no | `core:CurrentAssets` | unaudited-abridged |
| current_assets | 221700 | GBP | 2023-09-30 | 2025-06-07 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| debtors | 154093 | GBP | 2023-09-30 | 2024-06-02 | filed | yes | `core:Debtors` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'SharePremium'}` | 1226523 | GBP | 2023-09-30 | 2024-06-02 | filed | yes | `core:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1597 | GBP | 2023-09-30 | 2024-06-02 | filed | yes | `core:Equity` | unaudited-abridged |
| equity | 12751 | GBP | 2023-09-30 | 2025-06-07 | filed | yes | `uk-core:Equity` | micro-entity |
| equity | -12751 | GBP | 2023-09-30 | 2024-06-02 | filed | no | `core:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -1240871 | GBP | 2023-09-30 | 2024-06-02 | filed | yes | `core:Equity` | unaudited-abridged |
| fixed_assets | 177 | GBP | 2023-09-30 | 2025-06-07 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| fixed_assets | 177 | GBP | 2023-09-30 | 2024-06-02 | filed | no | `core:FixedAssets` | unaudited-abridged |
| net_assets | 12751 | GBP | 2023-09-30 | 2025-06-07 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_assets | -12751 | GBP | 2023-09-30 | 2024-06-02 | filed | no | `core:NetAssetsLiabilities` | unaudited-abridged |
| net_current_assets | 3739 | GBP | 2023-09-30 | 2024-06-02 | filed | no | `core:NetCurrentAssetsLiabilities` | unaudited-abridged |
| net_current_assets | 3739 | GBP | 2023-09-30 | 2025-06-07 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 3916 | GBP | 2023-09-30 | 2025-06-07 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 3916 | GBP | 2023-09-30 | 2024-06-02 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | unaudited-abridged |
| average_employees | 6 | xbrli:pure | 2022-09-30 | 2024-06-02 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | unaudited-abridged |
| cash | 74934 | GBP | 2022-09-30 | 2024-06-02 | filed | yes | `core:CashBankOnHand` | unaudited-abridged |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 26667 | GBP | 2022-09-30 | 2024-06-02 | filed | yes | `core:Creditors` | unaudited-abridged |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 229538 | GBP | 2022-09-30 | 2024-06-02 | filed | yes | `core:Creditors` | unaudited-abridged |
| current_assets | 220576 | GBP | 2022-09-30 | 2024-06-02 | filed | yes | `core:CurrentAssets` | unaudited-abridged |
| debtors | 145642 | GBP | 2022-09-30 | 2024-06-02 | filed | yes | `core:Debtors` | unaudited-abridged |
| equity | -35311 | GBP | 2022-09-30 | 2024-06-02 | filed | yes | `core:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -1263431 | GBP | 2022-09-30 | 2024-06-02 | filed | yes | `core:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'SharePremium'}` | 1226523 | GBP | 2022-09-30 | 2024-06-02 | filed | yes | `core:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1597 | GBP | 2022-09-30 | 2024-06-02 | filed | yes | `core:Equity` | unaudited-abridged |
| fixed_assets | 318 | GBP | 2022-09-30 | 2024-06-02 | filed | yes | `core:FixedAssets` | unaudited-abridged |
| net_assets | -35311 | GBP | 2022-09-30 | 2024-06-02 | filed | yes | `core:NetAssetsLiabilities` | unaudited-abridged |
| net_current_assets | -8962 | GBP | 2022-09-30 | 2024-06-02 | filed | yes | `core:NetCurrentAssetsLiabilities` | unaudited-abridged |
| total_assets_less_current_liabilities | -8644 | GBP | 2022-09-30 | 2024-06-02 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | unaudited-abridged |

_No coverage facts for the latest run._

- event restatement @ 2025-06-07: `{"superseded_document_id": "gb:05796620:doc:OlpTf262xNL8Ca_sXqCW5fE5SMBj9Xo2JBozrxpD1Ok", "restatements": [{"concept": "net_assets", "period_end": "2023-09-30", "old_value": "-12751.0000", "new_value"`

## ENGASOL LIMITED (`gb:06500035`)

- registration: `06500035` (GB), status active, incorporated 2008-02-11
- classification: ['71122'] (sic_2007)
- records: 2 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 39 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 2 | iso4217:GBP | 2025-03-31 | 2025-12-29 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 35074 | GBP | 2025-03-31 | 2025-12-29 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 54486 | GBP | 2025-03-31 | 2025-12-29 | filed | yes | `core:CurrentAssets` | micro-entity |
| depreciation_amortisation | 509 | GBP | 2025-03-31 | 2025-12-29 | filed | yes | `core:DepreciationAmortisationImpairmentExpense` | micro-entity |
| equity | 19966 | GBP | 2025-03-31 | 2025-12-29 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 554 | GBP | 2025-03-31 | 2025-12-29 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | 19966 | GBP | 2025-03-31 | 2025-12-29 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 19412 | GBP | 2025-03-31 | 2025-12-29 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| profit_for_period | -6138 | GBP | 2025-03-31 | 2025-12-29 | filed | yes | `core:ProfitLoss` | micro-entity |
| revenue | 134160 | GBP | 2025-03-31 | 2025-12-29 | filed | yes | `core:TurnoverRevenue` | micro-entity |
| staff_costs | 96030 | GBP | 2025-03-31 | 2025-12-29 | filed | yes | `core:StaffCostsEmployeeBenefitsExpense` | micro-entity |
| total_assets_less_current_liabilities | 19966 | GBP | 2025-03-31 | 2025-12-29 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 2 | iso4217:GBP | 2024-03-31 | 2025-02-03 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 30000 | GBP | 2024-03-31 | 2025-02-03 | filed | no | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 30000 | GBP | 2024-03-31 | 2025-12-29 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 55357 | GBP | 2024-03-31 | 2025-02-03 | filed | no | `uk-core:CurrentAssets` | micro-entity |
| current_assets | 55357 | GBP | 2024-03-31 | 2025-12-29 | filed | yes | `core:CurrentAssets` | micro-entity |
| depreciation_amortisation | 1938 | GBP | 2024-03-31 | 2025-12-29 | filed | yes | `core:DepreciationAmortisationImpairmentExpense` | micro-entity |
| equity | 26104 | GBP | 2024-03-31 | 2025-12-29 | filed | yes | `core:Equity` | micro-entity |
| equity | 26104 | GBP | 2024-03-31 | 2025-02-03 | filed | no | `uk-core:Equity` | micro-entity |
| fixed_assets | 747 | GBP | 2024-03-31 | 2025-02-03 | filed | no | `uk-core:FixedAssets` | micro-entity |
| fixed_assets | 747 | GBP | 2024-03-31 | 2025-12-29 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | 26104 | GBP | 2024-03-31 | 2025-12-29 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_assets | 26104 | GBP | 2024-03-31 | 2025-02-03 | filed | no | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 25357 | GBP | 2024-03-31 | 2025-12-29 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 25357 | GBP | 2024-03-31 | 2025-02-03 | filed | no | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| profit_for_period | 415 | GBP | 2024-03-31 | 2025-12-29 | filed | yes | `core:ProfitLoss` | micro-entity |
| revenue | 125525 | GBP | 2024-03-31 | 2025-12-29 | filed | yes | `core:TurnoverRevenue` | micro-entity |
| staff_costs | 86239 | GBP | 2024-03-31 | 2025-12-29 | filed | yes | `core:StaffCostsEmployeeBenefitsExpense` | micro-entity |
| total_assets_less_current_liabilities | 26104 | GBP | 2024-03-31 | 2025-12-29 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 26104 | GBP | 2024-03-31 | 2025-02-03 | filed | no | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 2 | iso4217:GBP | 2023-03-31 | 2023-12-30 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 2 | iso4217:GBP | 2023-03-31 | 2025-02-03 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 39112 | GBP | 2023-03-31 | 2023-12-30 | filed | no | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 39112 | GBP | 2023-03-31 | 2025-02-03 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 47963 | GBP | 2023-03-31 | 2025-02-03 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| current_assets | 47963 | GBP | 2023-03-31 | 2023-12-30 | filed | no | `core:CurrentAssets` | micro-entity |
| depreciation_amortisation | 2338 | GBP | 2023-03-31 | 2023-12-30 | filed | yes | `core:DepreciationAmortisationImpairmentExpense` | micro-entity |
| equity | 10717 | GBP | 2023-03-31 | 2023-12-30 | filed | no | `core:Equity` | micro-entity |
| equity | 10717 | GBP | 2023-03-31 | 2025-02-03 | filed | yes | `uk-core:Equity` | micro-entity |
| fixed_assets | 1866 | GBP | 2023-03-31 | 2025-02-03 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| fixed_assets | 1866 | GBP | 2023-03-31 | 2023-12-30 | filed | no | `core:FixedAssets` | micro-entity |
| net_assets | 10717 | GBP | 2023-03-31 | 2025-02-03 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_assets | 10717 | GBP | 2023-03-31 | 2023-12-30 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 8851 | GBP | 2023-03-31 | 2023-12-30 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 8851 | GBP | 2023-03-31 | 2025-02-03 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| profit_for_period | 3438 | GBP | 2023-03-31 | 2023-12-30 | filed | yes | `core:ProfitLoss` | micro-entity |
| revenue | 98800 | GBP | 2023-03-31 | 2023-12-30 | filed | yes | `core:TurnoverRevenue` | micro-entity |
| staff_costs | 74386 | GBP | 2023-03-31 | 2023-12-30 | filed | yes | `core:StaffCostsEmployeeBenefitsExpense` | micro-entity |
| total_assets_less_current_liabilities | 10717 | GBP | 2023-03-31 | 2023-12-30 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 10717 | GBP | 2023-03-31 | 2025-02-03 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 21960 | GBP | 2022-03-31 | 2023-12-30 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 33894 | GBP | 2022-03-31 | 2023-12-30 | filed | yes | `core:CurrentAssets` | micro-entity |
| depreciation_amortisation | 2150 | GBP | 2022-03-31 | 2023-12-30 | filed | yes | `core:DepreciationAmortisationImpairmentExpense` | micro-entity |
| equity | 12606 | GBP | 2022-03-31 | 2023-12-30 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 672 | GBP | 2022-03-31 | 2023-12-30 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | 12606 | GBP | 2022-03-31 | 2023-12-30 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 11934 | GBP | 2022-03-31 | 2023-12-30 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| profit_for_period | 5503 | GBP | 2022-03-31 | 2023-12-30 | filed | yes | `core:ProfitLoss` | micro-entity |
| revenue | 57876 | GBP | 2022-03-31 | 2023-12-30 | filed | yes | `core:TurnoverRevenue` | micro-entity |
| staff_costs | 43163 | GBP | 2022-03-31 | 2023-12-30 | filed | yes | `core:StaffCostsEmployeeBenefitsExpense` | micro-entity |
| total_assets_less_current_liabilities | 12606 | GBP | 2022-03-31 | 2023-12-30 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._

## WUDL LIMITED (`gb:07071846`)

- registration: `07071846` (GB), status active, incorporated 2009-11-10
- classification: ['71129'] (sic_2007)
- records: 1 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 40 filings, 1 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 2 | xbrli:pure | 2025-01-31 | 2025-07-29 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 16433 | GBP | 2025-01-31 | 2025-07-29 | filed | yes | `ns5:CashBankOnHand` | total-exemption-full |
| current_assets | 44094 | GBP | 2025-01-31 | 2025-07-29 | filed | yes | `ns5:CurrentAssets` | total-exemption-full |
| debtors `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear', 'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments'}` | 24661 | GBP | 2025-01-31 | 2025-07-29 | filed | yes | `ns5:Debtors` | total-exemption-full |
| debtors | 24661 | GBP | 2025-01-31 | 2025-07-29 | filed | yes | `ns5:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 2 | GBP | 2025-01-31 | 2025-07-29 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 16530 | GBP | 2025-01-31 | 2025-07-29 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity | 16532 | GBP | 2025-01-31 | 2025-07-29 | filed | yes | `ns5:Equity` | total-exemption-full |
| net_assets | 16532 | GBP | 2025-01-31 | 2025-07-29 | filed | yes | `ns5:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 14690 | GBP | 2025-01-31 | 2025-07-29 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 16772 | GBP | 2025-01-31 | 2025-07-29 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2024-01-31 | 2025-07-29 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2024-01-31 | 2024-06-25 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| cash | 56684 | GBP | 2024-01-31 | 2025-07-29 | filed | yes | `ns5:CashBankOnHand` | total-exemption-full |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 30720 | GBP | 2024-01-31 | 2024-06-25 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 26225 | GBP | 2024-01-31 | 2024-06-25 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 62009 | GBP | 2024-01-31 | 2024-06-25 | filed | no | `core:CurrentAssets` | micro-entity |
| current_assets | 73409 | GBP | 2024-01-31 | 2025-07-29 | filed | yes | `ns5:CurrentAssets` | total-exemption-full |
| debtors `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear', 'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments'}` | 13725 | GBP | 2024-01-31 | 2025-07-29 | filed | yes | `ns5:Debtors` | total-exemption-full |
| debtors | 13725 | GBP | 2024-01-31 | 2025-07-29 | filed | yes | `ns5:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 17277 | GBP | 2024-01-31 | 2025-07-29 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity | 17279 | GBP | 2024-01-31 | 2025-07-29 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 2 | GBP | 2024-01-31 | 2025-07-29 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity | 17279 | GBP | 2024-01-31 | 2024-06-25 | filed | no | `core:Equity` | micro-entity |
| fixed_assets | 815 | GBP | 2024-01-31 | 2024-06-25 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | 17279 | GBP | 2024-01-31 | 2025-07-29 | filed | yes | `ns5:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 17279 | GBP | 2024-01-31 | 2024-06-25 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 47184 | GBP | 2024-01-31 | 2024-06-25 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 51748 | GBP | 2024-01-31 | 2025-07-29 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 47999 | GBP | 2024-01-31 | 2024-06-25 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 52563 | GBP | 2024-01-31 | 2025-07-29 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2023-01-31 | 2023-08-18 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 1 | xbrli:pure | 2023-01-31 | 2024-06-25 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 31200 | GBP | 2023-01-31 | 2023-08-18 | filed | no | `core:Creditors` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 31200 | GBP | 2023-01-31 | 2024-06-25 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 61797 | GBP | 2023-01-31 | 2024-06-25 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 61797 | GBP | 2023-01-31 | 2023-08-18 | filed | no | `core:Creditors` | micro-entity |
| current_assets | 119373 | GBP | 2023-01-31 | 2023-08-18 | filed | no | `core:CurrentAssets` | micro-entity |
| current_assets | 119373 | GBP | 2023-01-31 | 2024-06-25 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 27052 | GBP | 2023-01-31 | 2023-08-18 | filed | no | `core:Equity` | micro-entity |
| equity | 27052 | GBP | 2023-01-31 | 2024-06-25 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 676 | GBP | 2023-01-31 | 2024-06-25 | filed | yes | `core:FixedAssets` | micro-entity |
| fixed_assets | 676 | GBP | 2023-01-31 | 2023-08-18 | filed | no | `core:FixedAssets` | micro-entity |
| net_assets | 27052 | GBP | 2023-01-31 | 2024-06-25 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_assets | 27052 | GBP | 2023-01-31 | 2023-08-18 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 57576 | GBP | 2023-01-31 | 2023-08-18 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 57576 | GBP | 2023-01-31 | 2024-06-25 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 58252 | GBP | 2023-01-31 | 2023-08-18 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 58252 | GBP | 2023-01-31 | 2024-06-25 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | xbrli:pure | 2022-01-31 | 2023-08-18 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 31680 | GBP | 2022-01-31 | 2023-08-18 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 24479 | GBP | 2022-01-31 | 2023-08-18 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 50360 | GBP | 2022-01-31 | 2023-08-18 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | -5224 | GBP | 2022-01-31 | 2023-08-18 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 58 | GBP | 2022-01-31 | 2023-08-18 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | -5224 | GBP | 2022-01-31 | 2023-08-18 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 26398 | GBP | 2022-01-31 | 2023-08-18 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 26456 | GBP | 2022-01-31 | 2023-08-18 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._

- event restatement @ 2025-07-29: `{"superseded_document_id": "gb:07071846:doc:_5tyHEgUpgIOxNBdwxyWaBh1smKGpnmiuvmdJO8v660", "restatements": [{"concept": "current_assets", "period_end": "2024-01-31", "old_value": "62009.0000", "new_val`

## VCONNECT SOLUTIONS LIMITED (`gb:07541810`)

- registration: `07541810` (GB), status active, incorporated 2011-02-24
- classification: ['62020'] (sic_2007)
- records: 2 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 47 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 0 | xbrli:pure | 2025-03-31 | 2025-12-30 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 6889 | GBP | 2025-03-31 | 2025-12-30 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 2208 | GBP | 2025-03-31 | 2025-12-30 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 6343 | GBP | 2025-03-31 | 2025-12-30 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 2446 | GBP | 2025-03-31 | 2025-12-30 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 308 | GBP | 2025-03-31 | 2025-12-30 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | 2446 | GBP | 2025-03-31 | 2025-12-30 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 4135 | GBP | 2025-03-31 | 2025-12-30 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 4443 | GBP | 2025-03-31 | 2025-12-30 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 0 | xbrli:pure | 2024-03-31 | 2024-12-09 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 0 | xbrli:pure | 2024-03-31 | 2025-12-30 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 8597 | GBP | 2024-03-31 | 2025-12-30 | filed | yes | `core:Creditors` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 8597 | GBP | 2024-03-31 | 2024-12-09 | filed | no | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 2397 | GBP | 2024-03-31 | 2024-12-09 | filed | no | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 2397 | GBP | 2024-03-31 | 2025-12-30 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 9325 | GBP | 2024-03-31 | 2025-12-30 | filed | yes | `core:CurrentAssets` | micro-entity |
| current_assets | 9325 | GBP | 2024-03-31 | 2024-12-09 | filed | no | `core:CurrentAssets` | micro-entity |
| equity | 1293 | GBP | 2024-03-31 | 2024-12-09 | filed | no | `core:Equity` | micro-entity |
| equity | 1293 | GBP | 2024-03-31 | 2025-12-30 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 376 | GBP | 2024-03-31 | 2025-12-30 | filed | yes | `core:FixedAssets` | micro-entity |
| fixed_assets | 376 | GBP | 2024-03-31 | 2024-12-09 | filed | no | `core:FixedAssets` | micro-entity |
| net_assets | 1293 | GBP | 2024-03-31 | 2025-12-30 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_assets | 1293 | GBP | 2024-03-31 | 2024-12-09 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 6928 | GBP | 2024-03-31 | 2025-12-30 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 6928 | GBP | 2024-03-31 | 2024-12-09 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 7304 | GBP | 2024-03-31 | 2024-12-09 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 7304 | GBP | 2024-03-31 | 2025-12-30 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 0 | xbrli:pure | 2023-03-31 | 2024-12-09 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 0 | xbrli:pure | 2023-03-31 | 2023-12-27 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | unaudited-abridged |
| cash | 14575 | GBP | 2023-03-31 | 2023-12-27 | filed | yes | `core:CashBankOnHand` | unaudited-abridged |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 12581 | GBP | 2023-03-31 | 2024-12-09 | filed | yes | `core:Creditors` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 12581 | GBP | 2023-03-31 | 2023-12-27 | filed | no | `core:Creditors` | unaudited-abridged |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 2478 | GBP | 2023-03-31 | 2024-12-09 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 2478 | GBP | 2023-03-31 | 2023-12-27 | filed | no | `core:Creditors` | unaudited-abridged |
| current_assets | 14597 | GBP | 2023-03-31 | 2024-12-09 | filed | yes | `core:CurrentAssets` | micro-entity |
| current_assets | 14597 | GBP | 2023-03-31 | 2023-12-27 | filed | no | `core:CurrentAssets` | unaudited-abridged |
| debtors `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 22 | GBP | 2023-03-31 | 2023-12-27 | filed | yes | `core:Debtors` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2023-03-31 | 2023-12-27 | filed | yes | `core:Equity` | unaudited-abridged |
| equity | 3 | GBP | 2023-03-31 | 2024-12-09 | filed | yes | `core:Equity` | micro-entity |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 103 | GBP | 2023-03-31 | 2023-12-27 | filed | yes | `core:Equity` | unaudited-abridged |
| equity | 3 | GBP | 2023-03-31 | 2023-12-27 | filed | no | `core:Equity` | unaudited-abridged |
| fixed_assets | 459 | GBP | 2023-03-31 | 2024-12-09 | filed | yes | `core:FixedAssets` | micro-entity |
| fixed_assets | 459 | GBP | 2023-03-31 | 2023-12-27 | filed | no | `core:FixedAssets` | unaudited-abridged |
| net_assets | 3 | GBP | 2023-03-31 | 2024-12-09 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_assets | 3 | GBP | 2023-03-31 | 2023-12-27 | filed | no | `core:NetAssetsLiabilities` | unaudited-abridged |
| net_current_assets | 12119 | GBP | 2023-03-31 | 2024-12-09 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 12119 | GBP | 2023-03-31 | 2023-12-27 | filed | no | `core:NetCurrentAssetsLiabilities` | unaudited-abridged |
| total_assets_less_current_liabilities | 12578 | GBP | 2023-03-31 | 2024-12-09 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 12578 | GBP | 2023-03-31 | 2023-12-27 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | unaudited-abridged |
| average_employees | 1 | xbrli:pure | 2022-03-31 | 2023-12-27 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | unaudited-abridged |
| cash | 19510 | GBP | 2022-03-31 | 2023-12-27 | filed | yes | `core:CashBankOnHand` | unaudited-abridged |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 16813 | GBP | 2022-03-31 | 2023-12-27 | filed | yes | `core:Creditors` | unaudited-abridged |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 30 | GBP | 2022-03-31 | 2023-12-27 | filed | yes | `core:Creditors` | unaudited-abridged |
| current_assets | 19879 | GBP | 2022-03-31 | 2023-12-27 | filed | yes | `core:CurrentAssets` | unaudited-abridged |
| debtors `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 369 | GBP | 2022-03-31 | 2023-12-27 | filed | yes | `core:Debtors` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2022-03-31 | 2023-12-27 | filed | yes | `core:Equity` | unaudited-abridged |
| equity | 3596 | GBP | 2022-03-31 | 2023-12-27 | filed | yes | `core:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 3496 | GBP | 2022-03-31 | 2023-12-27 | filed | yes | `core:Equity` | unaudited-abridged |
| fixed_assets | 560 | GBP | 2022-03-31 | 2023-12-27 | filed | yes | `core:FixedAssets` | unaudited-abridged |
| net_assets | 3596 | GBP | 2022-03-31 | 2023-12-27 | filed | yes | `core:NetAssetsLiabilities` | unaudited-abridged |
| net_current_assets | 19849 | GBP | 2022-03-31 | 2023-12-27 | filed | yes | `core:NetCurrentAssetsLiabilities` | unaudited-abridged |
| total_assets_less_current_liabilities | 20409 | GBP | 2022-03-31 | 2023-12-27 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | unaudited-abridged |

_No coverage facts for the latest run._

## TIME TRAVEL SOFTWARE LIMITED (`gb:07969545`)

- registration: `07969545` (GB), status active, incorporated 2012-02-29
- classification: ['55300', '62012'] (sic_2007)
- records: 1 officers, 1 beneficial owners, 0 ownership statements, 3 security interests, 49 filings, 1 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 2 | iso4217:GBP | 2025-02-28 | 2026-01-02 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 199437 | GBP | 2025-02-28 | 2026-01-02 | filed | yes | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 372589 | GBP | 2025-02-28 | 2026-01-02 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 1644 | GBP | 2025-02-28 | 2026-01-02 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| equity | 73213 | GBP | 2025-02-28 | 2026-01-02 | filed | yes | `uk-core:Equity` | micro-entity |
| fixed_assets | 524772 | GBP | 2025-02-28 | 2026-01-02 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| net_assets | 73213 | GBP | 2025-02-28 | 2026-01-02 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 370945 | GBP | 2025-02-28 | 2026-01-02 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 153827 | GBP | 2025-02-28 | 2026-01-02 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 2 | iso4217:GBP | 2024-02-29 | 2026-01-02 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 1 | xbrli:pure | 2024-02-29 | 2024-11-28 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'Non-currentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 211514 | GBP | 2024-02-29 | 2024-11-28 | filed | yes | `core:Creditors` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 211514 | GBP | 2024-02-29 | 2026-01-02 | filed | yes | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 322649 | GBP | 2024-02-29 | 2024-11-28 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 322649 | GBP | 2024-02-29 | 2026-01-02 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 2076 | GBP | 2024-02-29 | 2026-01-02 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| current_assets | 2076 | GBP | 2024-02-29 | 2024-11-28 | filed | no | `core:CurrentAssets` | micro-entity |
| equity | -46035 | GBP | 2024-02-29 | 2024-11-28 | filed | no | `core:Equity` | micro-entity |
| equity | 46035 | GBP | 2024-02-29 | 2026-01-02 | filed | yes | `uk-core:Equity` | micro-entity |
| fixed_assets | 515358 | GBP | 2024-02-29 | 2024-11-28 | filed | no | `core:FixedAssets` | micro-entity |
| fixed_assets | 515358 | GBP | 2024-02-29 | 2026-01-02 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| net_assets | 46035 | GBP | 2024-02-29 | 2026-01-02 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_assets | -46035 | GBP | 2024-02-29 | 2024-11-28 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | -320573 | GBP | 2024-02-29 | 2024-11-28 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 320573 | GBP | 2024-02-29 | 2026-01-02 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 194785 | GBP | 2024-02-29 | 2024-11-28 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 194785 | GBP | 2024-02-29 | 2026-01-02 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | xbrli:pure | 2023-02-28 | 2023-11-30 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 1 | xbrli:pure | 2023-02-28 | 2024-11-28 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'Non-currentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 270805 | GBP | 2023-02-28 | 2024-11-28 | filed | yes | `core:Creditors` | micro-entity |
| creditors_after_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'Non-currentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 270805 | GBP | 2023-02-28 | 2023-11-30 | filed | no | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 224554 | GBP | 2023-02-28 | 2024-11-28 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 224554 | GBP | 2023-02-28 | 2023-11-30 | filed | no | `core:Creditors` | micro-entity |
| current_assets | 1306 | GBP | 2023-02-28 | 2023-11-30 | filed | no | `core:CurrentAssets` | micro-entity |
| current_assets | 1306 | GBP | 2023-02-28 | 2024-11-28 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 4166 | GBP | 2023-02-28 | 2023-11-30 | filed | no | `core:Equity` | micro-entity |
| equity | 4166 | GBP | 2023-02-28 | 2024-11-28 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 527091 | GBP | 2023-02-28 | 2023-11-30 | filed | no | `core:FixedAssets` | micro-entity |
| fixed_assets | 527091 | GBP | 2023-02-28 | 2024-11-28 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | 4166 | GBP | 2023-02-28 | 2023-11-30 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_assets | 4166 | GBP | 2023-02-28 | 2024-11-28 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | -223248 | GBP | 2023-02-28 | 2024-11-28 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | -223248 | GBP | 2023-02-28 | 2023-11-30 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 303843 | GBP | 2023-02-28 | 2024-11-28 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 303843 | GBP | 2023-02-28 | 2023-11-30 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | xbrli:pure | 2022-02-28 | 2023-11-30 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'Non-currentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 421207 | GBP | 2022-02-28 | 2023-11-30 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 45421 | GBP | 2022-02-28 | 2023-11-30 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 179 | GBP | 2022-02-28 | 2023-11-30 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 16288 | GBP | 2022-02-28 | 2023-11-30 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 504549 | GBP | 2022-02-28 | 2023-11-30 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | 16288 | GBP | 2022-02-28 | 2023-11-30 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | -45242 | GBP | 2022-02-28 | 2023-11-30 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 459307 | GBP | 2022-02-28 | 2023-11-30 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._

- event restatement @ 2026-01-02: `{"superseded_document_id": "gb:07969545:doc:rViqOWShhvZo6lG_-1Io_wp7srsvgsCe5YXe9gZ6PYM", "restatements": [{"concept": "net_current_assets", "period_end": "2024-02-29", "old_value": "-320573.0000", "n`

## ROOTED SUPPORT LIMITED (`gb:08386524`)

- registration: `08386524` (GB), status active, incorporated 2013-02-04
- classification: ['62030'] (sic_2007)
- records: 1 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 31 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 0 | iso4217:GBP | 2026-02-28 | 2026-11-14 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 0 | GBP | 2026-02-28 | 2026-11-14 | filed | yes | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 0 | GBP | 2026-02-28 | 2026-11-14 | filed | yes | `uk-core:Creditors` | micro-entity |
| equity | 0 | GBP | 2026-02-28 | 2026-11-14 | filed | yes | `uk-core:Equity` | micro-entity |
| fixed_assets | 0 | GBP | 2026-02-28 | 2026-11-14 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| net_assets | 0 | GBP | 2026-02-28 | 2026-11-14 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 0 | GBP | 2026-02-28 | 2026-11-14 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 0 | GBP | 2026-02-28 | 2026-11-14 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 0 | iso4217:GBP | 2025-02-28 | 2025-10-29 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | dormant |
| average_employees | 0 | iso4217:GBP | 2025-02-28 | 2026-11-14 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 0 | GBP | 2025-02-28 | 2026-11-14 | filed | yes | `uk-core:Creditors` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 0 | GBP | 2025-02-28 | 2025-10-29 | filed | no | `core:Creditors` | dormant |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 0 | GBP | 2025-02-28 | 2025-10-29 | filed | no | `core:Creditors` | dormant |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 0 | GBP | 2025-02-28 | 2026-11-14 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 0 | GBP | 2025-02-28 | 2025-10-29 | filed | yes | `core:CurrentAssets` | dormant |
| equity | 0 | GBP | 2025-02-28 | 2026-11-14 | filed | yes | `uk-core:Equity` | micro-entity |
| equity | 0 | GBP | 2025-02-28 | 2025-10-29 | filed | no | `core:Equity` | dormant |
| fixed_assets | 0 | GBP | 2025-02-28 | 2025-10-29 | filed | no | `core:FixedAssets` | dormant |
| fixed_assets | 0 | GBP | 2025-02-28 | 2026-11-14 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| net_assets | 0 | GBP | 2025-02-28 | 2025-10-29 | filed | no | `core:NetAssetsLiabilities` | dormant |
| net_assets | 0 | GBP | 2025-02-28 | 2026-11-14 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 0 | GBP | 2025-02-28 | 2025-10-29 | filed | no | `core:NetCurrentAssetsLiabilities` | dormant |
| net_current_assets | 0 | GBP | 2025-02-28 | 2026-11-14 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 0 | GBP | 2025-02-28 | 2025-10-29 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | dormant |
| total_assets_less_current_liabilities | 0 | GBP | 2025-02-28 | 2026-11-14 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 0 | iso4217:GBP | 2024-02-29 | 2024-11-03 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | dormant |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 0 | GBP | 2024-02-29 | 2024-11-03 | filed | no | `core:Creditors` | dormant |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 0 | GBP | 2024-02-29 | 2025-10-29 | filed | yes | `core:Creditors` | dormant |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 0 | GBP | 2024-02-29 | 2025-10-29 | filed | yes | `core:Creditors` | dormant |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 0 | GBP | 2024-02-29 | 2024-11-03 | filed | no | `core:Creditors` | dormant |
| current_assets | 0 | GBP | 2024-02-29 | 2025-10-29 | filed | yes | `core:CurrentAssets` | dormant |
| current_assets | 0 | GBP | 2024-02-29 | 2024-11-03 | filed | no | `core:CurrentAssets` | dormant |
| equity | 0 | GBP | 2024-02-29 | 2025-10-29 | filed | yes | `core:Equity` | dormant |
| equity | 0 | GBP | 2024-02-29 | 2024-11-03 | filed | no | `core:Equity` | dormant |
| fixed_assets | 0 | GBP | 2024-02-29 | 2025-10-29 | filed | yes | `core:FixedAssets` | dormant |
| fixed_assets | 0 | GBP | 2024-02-29 | 2024-11-03 | filed | no | `core:FixedAssets` | dormant |
| net_assets | 0 | GBP | 2024-02-29 | 2025-10-29 | filed | yes | `core:NetAssetsLiabilities` | dormant |
| net_assets | 0 | GBP | 2024-02-29 | 2024-11-03 | filed | no | `core:NetAssetsLiabilities` | dormant |
| net_current_assets | 0 | GBP | 2024-02-29 | 2025-10-29 | filed | yes | `core:NetCurrentAssetsLiabilities` | dormant |
| net_current_assets | 0 | GBP | 2024-02-29 | 2024-11-03 | filed | no | `core:NetCurrentAssetsLiabilities` | dormant |
| total_assets_less_current_liabilities | 0 | GBP | 2024-02-29 | 2024-11-03 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | dormant |
| total_assets_less_current_liabilities | 0 | GBP | 2024-02-29 | 2025-10-29 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | dormant |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 0 | GBP | 2023-02-28 | 2024-11-03 | filed | yes | `core:Creditors` | dormant |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 0 | GBP | 2023-02-28 | 2024-11-03 | filed | yes | `core:Creditors` | dormant |
| current_assets | 0 | GBP | 2023-02-28 | 2024-11-03 | filed | yes | `core:CurrentAssets` | dormant |
| equity | 0 | GBP | 2023-02-28 | 2024-11-03 | filed | yes | `core:Equity` | dormant |
| fixed_assets | 0 | GBP | 2023-02-28 | 2024-11-03 | filed | yes | `core:FixedAssets` | dormant |
| net_assets | 0 | GBP | 2023-02-28 | 2024-11-03 | filed | yes | `core:NetAssetsLiabilities` | dormant |
| net_current_assets | 0 | GBP | 2023-02-28 | 2024-11-03 | filed | yes | `core:NetCurrentAssetsLiabilities` | dormant |
| total_assets_less_current_liabilities | 0 | GBP | 2023-02-28 | 2024-11-03 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | dormant |

_No coverage facts for the latest run._
