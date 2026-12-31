# Ingest spot-check

- database: `data/engine.db`
- latest run: `20261231T090049Z-fb28a365`
- companies in store: 87400; sampled: 10 (deterministic stride)

Every figure below is a filed observation citing its source document's period end and filed date; `current = no` marks superseded observations retained for the restatement record.

## WEST YORKSHIRE SOCIETY OF ARCHITECTS (`gb:00021805`)

- registration: `00021805` (GB), status active, incorporated 1885-11-14
- classification: ['71111'] (sic_2007)
- records: 23 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 136 filings, 0 events, 3 source documents

_No figures persisted for this company._

_No coverage facts for the latest run._

## ROSEDRIVE SYSTEMS LIMITED (`gb:03297608`)

- registration: `03297608` (GB), status active, incorporated 1996-12-31
- classification: ['71122'] (sic_2007)
- records: 5 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 70 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 2 | xbrli:pure | 2025-12-31 | 2026-09-14 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 149933 | GBP | 2025-12-31 | 2026-09-14 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 66805 | GBP | 2025-12-31 | 2026-09-14 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 184612 | GBP | 2025-12-31 | 2026-09-14 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 34679 | GBP | 2025-12-31 | 2026-09-14 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 118244 | GBP | 2025-12-31 | 2026-09-14 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 118345 | GBP | 2025-12-31 | 2026-09-14 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 101 | GBP | 2025-12-31 | 2026-09-14 | filed | yes | `core:Equity` | total-exemption-full |
| net_assets | 118345 | GBP | 2025-12-31 | 2026-09-14 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 117807 | GBP | 2025-12-31 | 2026-09-14 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2024-12-31 | 2025-08-06 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2024-12-31 | 2026-09-14 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 152034 | GBP | 2024-12-31 | 2026-09-14 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| cash | 152034 | GBP | 2024-12-31 | 2025-08-06 | filed | no | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 82368 | GBP | 2024-12-31 | 2025-08-06 | filed | no | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 82368 | GBP | 2024-12-31 | 2026-09-14 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 187839 | GBP | 2024-12-31 | 2025-08-06 | filed | no | `core:CurrentAssets` | total-exemption-full |
| current_assets | 187839 | GBP | 2024-12-31 | 2026-09-14 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 35805 | GBP | 2024-12-31 | 2026-09-14 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors | 35805 | GBP | 2024-12-31 | 2025-08-06 | filed | no | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 106173 | GBP | 2024-12-31 | 2026-09-14 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 101 | GBP | 2024-12-31 | 2026-09-14 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 106274 | GBP | 2024-12-31 | 2025-08-06 | filed | no | `core:Equity` | total-exemption-full |
| equity | 106274 | GBP | 2024-12-31 | 2026-09-14 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 106173 | GBP | 2024-12-31 | 2025-08-06 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 101 | GBP | 2024-12-31 | 2025-08-06 | filed | no | `core:Equity` | total-exemption-full |
| net_assets | 106274 | GBP | 2024-12-31 | 2026-09-14 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 106274 | GBP | 2024-12-31 | 2025-08-06 | filed | no | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 105471 | GBP | 2024-12-31 | 2026-09-14 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 105471 | GBP | 2024-12-31 | 2025-08-06 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2023-12-31 | 2024-07-26 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2023-12-31 | 2025-08-06 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 150793 | GBP | 2023-12-31 | 2024-07-26 | filed | no | `core:CashBankOnHand` | total-exemption-full |
| cash | 150793 | GBP | 2023-12-31 | 2025-08-06 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 77756 | GBP | 2023-12-31 | 2025-08-06 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 77756 | GBP | 2023-12-31 | 2024-07-26 | filed | no | `core:Creditors` | total-exemption-full |
| current_assets | 170049 | GBP | 2023-12-31 | 2025-08-06 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| current_assets | 170049 | GBP | 2023-12-31 | 2024-07-26 | filed | no | `core:CurrentAssets` | total-exemption-full |
| debtors | 19256 | GBP | 2023-12-31 | 2024-07-26 | filed | no | `core:Debtors` | total-exemption-full |
| debtors | 19256 | GBP | 2023-12-31 | 2025-08-06 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 92319 | GBP | 2023-12-31 | 2024-07-26 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 101 | GBP | 2023-12-31 | 2025-08-06 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 92420 | GBP | 2023-12-31 | 2024-07-26 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 101 | GBP | 2023-12-31 | 2024-07-26 | filed | no | `core:Equity` | total-exemption-full |
| equity | 92420 | GBP | 2023-12-31 | 2025-08-06 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 92319 | GBP | 2023-12-31 | 2025-08-06 | filed | yes | `core:Equity` | total-exemption-full |
| net_assets | 92420 | GBP | 2023-12-31 | 2025-08-06 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 92420 | GBP | 2023-12-31 | 2024-07-26 | filed | no | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 92293 | GBP | 2023-12-31 | 2025-08-06 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 92293 | GBP | 2023-12-31 | 2024-07-26 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2022-12-31 | 2024-07-26 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 116037 | GBP | 2022-12-31 | 2024-07-26 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 77186 | GBP | 2022-12-31 | 2024-07-26 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 161911 | GBP | 2022-12-31 | 2024-07-26 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 45874 | GBP | 2022-12-31 | 2024-07-26 | filed | yes | `core:Debtors` | total-exemption-full |
| equity | 84915 | GBP | 2022-12-31 | 2024-07-26 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 84814 | GBP | 2022-12-31 | 2024-07-26 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 101 | GBP | 2022-12-31 | 2024-07-26 | filed | yes | `core:Equity` | total-exemption-full |
| net_assets | 84915 | GBP | 2022-12-31 | 2024-07-26 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 84725 | GBP | 2022-12-31 | 2024-07-26 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |

_No coverage facts for the latest run._

## SOGETI UK LIMITED (`gb:04268004`)

- registration: `04268004` (GB), status active, incorporated 2001-08-09
- classification: ['62020'] (sic_2007)
- records: 28 officers, 2 beneficial owners, 0 ownership statements, 3 security interests, 161 filings, 0 events, 3 source documents

_No figures persisted for this company._

_No coverage facts for the latest run._

## SAVAGE MINDS LIMITED (`gb:05257462`)

- registration: `05257462` (GB), status active, incorporated 2004-10-12
- classification: ['58290', '62020'] (sic_2007)
- records: 6 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 66 filings, 2 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 0.02 | xbrli:pure | 2025-10-31 | 2026-06-30 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 12253 | GBP | 2025-10-31 | 2026-06-30 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 13442 | GBP | 2025-10-31 | 2026-06-30 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 1880 | GBP | 2025-10-31 | 2026-06-30 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 0 | GBP | 2025-10-31 | 2026-06-30 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | 1880 | GBP | 2025-10-31 | 2026-06-30 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 1880 | GBP | 2025-10-31 | 2026-06-30 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 1880 | GBP | 2025-10-31 | 2026-06-30 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 0.02 | xbrli:pure | 2024-10-31 | 2026-06-30 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 2 | xbrli:pure | 2024-10-31 | 2025-06-16 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 43360 | GBP | 2024-10-31 | 2025-06-16 | filed | no | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 43360 | GBP | 2024-10-31 | 2026-06-30 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 97731 | GBP | 2024-10-31 | 2026-06-30 | filed | yes | `core:CurrentAssets` | micro-entity |
| current_assets | 97731 | GBP | 2024-10-31 | 2025-06-16 | filed | no | `core:CurrentAssets` | micro-entity |
| equity | 54578 | GBP | 2024-10-31 | 2026-06-30 | filed | yes | `core:Equity` | micro-entity |
| equity | 54578 | GBP | 2024-10-31 | 2025-06-16 | filed | no | `core:Equity` | micro-entity |
| fixed_assets | 165 | GBP | 2024-10-31 | 2026-06-30 | filed | yes | `core:FixedAssets` | micro-entity |
| fixed_assets | 165 | GBP | 2024-10-31 | 2025-06-16 | filed | no | `core:FixedAssets` | micro-entity |
| net_assets | 54578 | GBP | 2024-10-31 | 2025-06-16 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_assets | 54578 | GBP | 2024-10-31 | 2026-06-30 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 54413 | GBP | 2024-10-31 | 2025-06-16 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 54413 | GBP | 2024-10-31 | 2026-06-30 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 54578 | GBP | 2024-10-31 | 2025-06-16 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 54578 | GBP | 2024-10-31 | 2026-06-30 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 2 | xbrli:pure | 2023-10-31 | 2025-06-16 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 2 | xbrli:pure | 2023-10-31 | 2024-07-15 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 30130 | GBP | 2023-10-31 | 2024-07-15 | filed | no | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 30130 | GBP | 2023-10-31 | 2025-06-16 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 92428 | GBP | 2023-10-31 | 2024-07-15 | filed | no | `core:CurrentAssets` | micro-entity |
| current_assets | 92428 | GBP | 2023-10-31 | 2025-06-16 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 62847 | GBP | 2023-10-31 | 2025-06-16 | filed | yes | `core:Equity` | micro-entity |
| equity | 62972 | GBP | 2023-10-31 | 2024-07-15 | filed | no | `core:Equity` | micro-entity |
| fixed_assets | 632 | GBP | 2023-10-31 | 2024-07-15 | filed | no | `core:FixedAssets` | micro-entity |
| fixed_assets | 507 | GBP | 2023-10-31 | 2025-06-16 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | 62847 | GBP | 2023-10-31 | 2025-06-16 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 62340 | GBP | 2023-10-31 | 2025-06-16 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 62847 | GBP | 2023-10-31 | 2025-06-16 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 2 | xbrli:pure | 2022-10-31 | 2024-07-15 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 18628 | GBP | 2022-10-31 | 2024-07-15 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 98759 | GBP | 2022-10-31 | 2024-07-15 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 81098 | GBP | 2022-10-31 | 2024-07-15 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 925 | GBP | 2022-10-31 | 2024-07-15 | filed | yes | `core:FixedAssets` | micro-entity |

_No coverage facts for the latest run._

- event restatement @ 2025-06-16: `{"superseded_document_id": "gb:05257462:doc:UPbaDySXG3Gv3Unni36lm8qc6VRsEi9kZT5Wo4MkjSY", "restatements": [{"concept": "fixed_assets", "period_end": "2023-10-31", "old_value": "632.0000", "new_value":`
- event restatement @ 2026-06-30: `{"superseded_document_id": "gb:05257462:doc:_9q5UTiYXpmUEEq9rv7g0lFemuhSQmru4ZXu0vqgyXo", "restatements": [{"concept": "average_employees", "period_end": "2024-10-31", "old_value": "2.0000", "new_valu`

## FILEBOX LTD (`gb:06177600`)

- registration: `06177600` (GB), status active, incorporated 2007-03-21
- classification: ['62020'] (sic_2007)
- records: 3 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 45 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 0 | xbrli:pure | 2025-05-31 | 2025-10-23 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets | 13357.32 | GBP | 2025-05-31 | 2025-10-23 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| equity | -8125.35 | GBP | 2025-05-31 | 2025-10-23 | filed | yes | `uk-core:Equity` | micro-entity |
| net_assets | -8125.35 | GBP | 2025-05-31 | 2025-10-23 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | -8125.35 | GBP | 2025-05-31 | 2025-10-23 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | -8125.35 | GBP | 2025-05-31 | 2025-10-23 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 2 | xbrli:pure | 2024-05-31 | 2025-01-06 | filed | no | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 2 | xbrli:pure | 2024-05-31 | 2025-10-23 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets | 22177.9 | GBP | 2024-05-31 | 2025-01-06 | filed | no | `uk-core:CurrentAssets` | micro-entity |
| current_assets | 22177.9 | GBP | 2024-05-31 | 2025-10-23 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| equity | -4920.97 | GBP | 2024-05-31 | 2025-10-23 | filed | yes | `uk-core:Equity` | micro-entity |
| equity | -4920.97 | GBP | 2024-05-31 | 2025-01-06 | filed | no | `uk-core:Equity` | micro-entity |
| net_assets | -4920.97 | GBP | 2024-05-31 | 2025-10-23 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_assets | -4920.97 | GBP | 2024-05-31 | 2025-01-06 | filed | no | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | -4920.97 | GBP | 2024-05-31 | 2025-10-23 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | -4920.97 | GBP | 2024-05-31 | 2025-01-06 | filed | no | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | -4920.97 | GBP | 2024-05-31 | 2025-01-06 | filed | no | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | -4920.97 | GBP | 2024-05-31 | 2025-10-23 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 2 | xbrli:pure | 2023-05-31 | 2023-08-21 | filed | no | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 2 | xbrli:pure | 2023-05-31 | 2025-01-06 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets | 9708.09 | GBP | 2023-05-31 | 2023-08-21 | filed | no | `uk-core:CurrentAssets` | micro-entity |
| current_assets | 9708.09 | GBP | 2023-05-31 | 2025-01-06 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| equity | -21921.56 | GBP | 2023-05-31 | 2025-01-06 | filed | yes | `uk-core:Equity` | micro-entity |
| equity | -21921.56 | GBP | 2023-05-31 | 2023-08-21 | filed | no | `uk-core:Equity` | micro-entity |
| net_assets | -21921.56 | GBP | 2023-05-31 | 2025-01-06 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_assets | -21921.56 | GBP | 2023-05-31 | 2023-08-21 | filed | no | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | -21921.56 | GBP | 2023-05-31 | 2025-01-06 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | -21921.56 | GBP | 2023-05-31 | 2023-08-21 | filed | no | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | -21921.56 | GBP | 2023-05-31 | 2025-01-06 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | -21921.56 | GBP | 2023-05-31 | 2023-08-21 | filed | no | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 0 | xbrli:pure | 2022-05-31 | 2023-08-21 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets | 11354.65 | GBP | 2022-05-31 | 2023-08-21 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| equity | -19930.13 | GBP | 2022-05-31 | 2023-08-21 | filed | yes | `uk-core:Equity` | micro-entity |
| net_assets | -19930.13 | GBP | 2022-05-31 | 2023-08-21 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | -19930.13 | GBP | 2022-05-31 | 2023-08-21 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | -19930.13 | GBP | 2022-05-31 | 2023-08-21 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._

## PROFESSIONAL CARE AGENCY LIMITED (`gb:06859713`)

- registration: `06859713` (GB), status active, incorporated 2009-03-26
- classification: ['86101'] (sic_2007)
- records: 1 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 44 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 0 | iso4217:GBP | 2023-03-31 | 2023-12-24 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 1258 | GBP | 2023-03-31 | 2023-12-24 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 1063 | GBP | 2023-03-31 | 2023-12-24 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| equity | 195 | GBP | 2023-03-31 | 2023-12-24 | filed | yes | `uk-core:Equity` | micro-entity |
| net_assets | 195 | GBP | 2023-03-31 | 2023-12-24 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 195 | GBP | 2023-03-31 | 2023-12-24 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 195 | GBP | 2023-03-31 | 2023-12-24 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 0 | iso4217:GBP | 2022-03-31 | 2023-12-24 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 1258 | GBP | 2022-03-31 | 2023-12-24 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 1063 | GBP | 2022-03-31 | 2023-12-24 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| equity | 195 | GBP | 2022-03-31 | 2023-12-24 | filed | yes | `uk-core:Equity` | micro-entity |
| net_assets | 195 | GBP | 2022-03-31 | 2023-12-24 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 195 | GBP | 2022-03-31 | 2023-12-24 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 195 | GBP | 2022-03-31 | 2023-12-24 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._

## DECENTSERVICES LTD (`gb:07425851`)

- registration: `07425851` (GB), status active, incorporated 2010-11-01
- classification: ['62090', '78200', '81100', '81210'] (sic_2007)
- records: 2 officers, 1 beneficial owners, 0 ownership statements, 1 security interests, 45 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 6 | xbrli:pure | 2025-11-30 | 2026-02-10 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 1400 | GBP | 2025-11-30 | 2026-02-10 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 2803 | GBP | 2025-11-30 | 2026-02-10 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 74672 | GBP | 2025-11-30 | 2026-02-10 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 70469 | GBP | 2025-11-30 | 2026-02-10 | filed | yes | `core:Equity` | micro-entity |
| net_assets | 70469 | GBP | 2025-11-30 | 2026-02-10 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 71869 | GBP | 2025-11-30 | 2026-02-10 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 71869 | GBP | 2025-11-30 | 2026-02-10 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 6 | xbrli:pure | 2024-11-30 | 2025-02-11 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 6 | xbrli:pure | 2024-11-30 | 2026-02-10 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 4200 | GBP | 2024-11-30 | 2026-02-10 | filed | yes | `core:Creditors` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 4200 | GBP | 2024-11-30 | 2025-02-11 | filed | no | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 23790 | GBP | 2024-11-30 | 2025-02-11 | filed | no | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 23790 | GBP | 2024-11-30 | 2026-02-10 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 121527 | GBP | 2024-11-30 | 2026-02-10 | filed | yes | `core:CurrentAssets` | micro-entity |
| current_assets | 121527 | GBP | 2024-11-30 | 2025-02-11 | filed | no | `core:CurrentAssets` | micro-entity |
| equity | 94460 | GBP | 2024-11-30 | 2026-02-10 | filed | yes | `core:Equity` | micro-entity |
| equity | 94460 | GBP | 2024-11-30 | 2025-02-11 | filed | no | `core:Equity` | micro-entity |
| fixed_assets | 923 | GBP | 2024-11-30 | 2025-02-11 | filed | no | `core:FixedAssets` | micro-entity |
| fixed_assets | 923 | GBP | 2024-11-30 | 2026-02-10 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | 94460 | GBP | 2024-11-30 | 2026-02-10 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_assets | 94460 | GBP | 2024-11-30 | 2025-02-11 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 97737 | GBP | 2024-11-30 | 2026-02-10 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 97737 | GBP | 2024-11-30 | 2025-02-11 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 98660 | GBP | 2024-11-30 | 2025-02-11 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 98660 | GBP | 2024-11-30 | 2026-02-10 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 6 | xbrli:pure | 2023-11-30 | 2024-02-15 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 6 | xbrli:pure | 2023-11-30 | 2025-02-11 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 7000 | GBP | 2023-11-30 | 2024-02-15 | filed | no | `core:Creditors` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 7000 | GBP | 2023-11-30 | 2025-02-11 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 26229 | GBP | 2023-11-30 | 2025-02-11 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 26229 | GBP | 2023-11-30 | 2024-02-15 | filed | no | `core:Creditors` | micro-entity |
| current_assets | 102067 | GBP | 2023-11-30 | 2024-02-15 | filed | no | `core:CurrentAssets` | micro-entity |
| current_assets | 102067 | GBP | 2023-11-30 | 2025-02-11 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 70684 | GBP | 2023-11-30 | 2025-02-11 | filed | yes | `core:Equity` | micro-entity |
| equity | 70684 | GBP | 2023-11-30 | 2024-02-15 | filed | no | `core:Equity` | micro-entity |
| fixed_assets | 1846 | GBP | 2023-11-30 | 2024-02-15 | filed | no | `core:FixedAssets` | micro-entity |
| fixed_assets | 1846 | GBP | 2023-11-30 | 2025-02-11 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | 70684 | GBP | 2023-11-30 | 2024-02-15 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_assets | 70684 | GBP | 2023-11-30 | 2025-02-11 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 75838 | GBP | 2023-11-30 | 2025-02-11 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 75838 | GBP | 2023-11-30 | 2024-02-15 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 77684 | GBP | 2023-11-30 | 2024-02-15 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 77684 | GBP | 2023-11-30 | 2025-02-11 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 4 | xbrli:pure | 2022-11-30 | 2024-02-15 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 9632 | GBP | 2022-11-30 | 2024-02-15 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 18798 | GBP | 2022-11-30 | 2024-02-15 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 56709 | GBP | 2022-11-30 | 2024-02-15 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 28237 | GBP | 2022-11-30 | 2024-02-15 | filed | yes | `core:Equity` | micro-entity |
| net_assets | 28237 | GBP | 2022-11-30 | 2024-02-15 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 37911 | GBP | 2022-11-30 | 2024-02-15 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 37911 | GBP | 2022-11-30 | 2024-02-15 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._

## LOOKOUT PRODUCTIONS LTD (`gb:07910873`)

- registration: `07910873` (GB), status active, incorporated 2012-01-16
- classification: ['62090'] (sic_2007)
- records: 3 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 43 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 2 | xbrli:pure | 2025-03-31 | 2025-12-25 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets | 27985 | GBP | 2025-03-31 | 2025-12-25 | filed | yes | `ns5:CurrentAssets` | micro-entity |
| equity | 18035 | GBP | 2025-03-31 | 2025-12-25 | filed | yes | `ns5:Equity` | micro-entity |
| fixed_assets | 21300 | GBP | 2025-03-31 | 2025-12-25 | filed | yes | `ns5:FixedAssets` | micro-entity |
| net_assets | 18035 | GBP | 2025-03-31 | 2025-12-25 | filed | yes | `ns5:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 35 | GBP | 2025-03-31 | 2025-12-25 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 21335 | GBP | 2025-03-31 | 2025-12-25 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 2 | xbrli:pure | 2024-03-31 | 2025-12-25 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 2 | xbrli:pure | 2024-03-31 | 2024-12-18 | filed | no | `ns5:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets | 37127 | GBP | 2024-03-31 | 2024-12-18 | filed | no | `ns5:CurrentAssets` | micro-entity |
| current_assets | 37127 | GBP | 2024-03-31 | 2025-12-25 | filed | yes | `ns5:CurrentAssets` | micro-entity |
| equity | 24753 | GBP | 2024-03-31 | 2024-12-18 | filed | no | `ns5:Equity` | micro-entity |
| equity | 24753 | GBP | 2024-03-31 | 2025-12-25 | filed | yes | `ns5:Equity` | micro-entity |
| fixed_assets | 22246 | GBP | 2024-03-31 | 2024-12-18 | filed | no | `ns5:FixedAssets` | micro-entity |
| fixed_assets | 22246 | GBP | 2024-03-31 | 2025-12-25 | filed | yes | `ns5:FixedAssets` | micro-entity |
| net_assets | 24753 | GBP | 2024-03-31 | 2025-12-25 | filed | yes | `ns5:NetAssetsLiabilities` | micro-entity |
| net_assets | 24753 | GBP | 2024-03-31 | 2024-12-18 | filed | no | `ns5:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 9051 | GBP | 2024-03-31 | 2025-12-25 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 9051 | GBP | 2024-03-31 | 2024-12-18 | filed | no | `ns5:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 31297 | GBP | 2024-03-31 | 2025-12-25 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 31297 | GBP | 2024-03-31 | 2024-12-18 | filed | no | `ns5:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees `{'OriginalRevisedDataDimension': 'Original'}` | 2 | xbrli:pure | 2023-03-31 | 2023-10-27 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 2 | xbrli:pure | 2023-03-31 | 2024-12-18 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets `{'OriginalRevisedDataDimension': 'Original'}` | 85764 | GBP | 2023-03-31 | 2023-10-27 | filed | yes | `ns5:CurrentAssets` | micro-entity |
| current_assets | 85764 | GBP | 2023-03-31 | 2024-12-18 | filed | yes | `ns5:CurrentAssets` | micro-entity |
| equity | 44816 | GBP | 2023-03-31 | 2024-12-18 | filed | yes | `ns5:Equity` | micro-entity |
| equity `{'OriginalRevisedDataDimension': 'Original'}` | 39451 | GBP | 2023-03-31 | 2023-10-27 | filed | yes | `ns5:Equity` | micro-entity |
| fixed_assets `{'OriginalRevisedDataDimension': 'Original'}` | 22149 | GBP | 2023-03-31 | 2023-10-27 | filed | yes | `ns5:FixedAssets` | micro-entity |
| fixed_assets | 22149 | GBP | 2023-03-31 | 2024-12-18 | filed | yes | `ns5:FixedAssets` | micro-entity |
| net_assets `{'OriginalRevisedDataDimension': 'Original'}` | 39451 | GBP | 2023-03-31 | 2023-10-27 | filed | yes | `ns5:NetAssetsLiabilities` | micro-entity |
| net_assets | 44816 | GBP | 2023-03-31 | 2024-12-18 | filed | yes | `ns5:NetAssetsLiabilities` | micro-entity |
| net_current_assets `{'OriginalRevisedDataDimension': 'Original'}` | 26670 | GBP | 2023-03-31 | 2023-10-27 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 32036 | GBP | 2023-03-31 | 2024-12-18 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities `{'OriginalRevisedDataDimension': 'Original'}` | 48819 | GBP | 2023-03-31 | 2023-10-27 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 54185 | GBP | 2023-03-31 | 2024-12-18 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees `{'OriginalRevisedDataDimension': 'Original'}` | 2 | xbrli:pure | 2022-03-31 | 2023-10-27 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets `{'OriginalRevisedDataDimension': 'Original'}` | 47885 | GBP | 2022-03-31 | 2023-10-27 | filed | yes | `ns5:CurrentAssets` | micro-entity |
| equity `{'OriginalRevisedDataDimension': 'Original'}` | 19457 | GBP | 2022-03-31 | 2023-10-27 | filed | yes | `ns5:Equity` | micro-entity |
| fixed_assets `{'OriginalRevisedDataDimension': 'Original'}` | 23738 | GBP | 2022-03-31 | 2023-10-27 | filed | yes | `ns5:FixedAssets` | micro-entity |
| net_assets `{'OriginalRevisedDataDimension': 'Original'}` | 19457 | GBP | 2022-03-31 | 2023-10-27 | filed | yes | `ns5:NetAssetsLiabilities` | micro-entity |
| net_current_assets `{'OriginalRevisedDataDimension': 'Original'}` | 8175 | GBP | 2022-03-31 | 2023-10-27 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities `{'OriginalRevisedDataDimension': 'Original'}` | 31913 | GBP | 2022-03-31 | 2023-10-27 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._

## ACW SOLUTIONS LTD (`gb:08377716`)

- registration: `08377716` (GB), status active, incorporated 2013-01-28
- classification: ['62020'] (sic_2007)
- records: 2 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 33 filings, 1 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 0.02 | xbrli:pure | 2025-03-31 | 2025-12-05 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 84655 | GBP | 2025-03-31 | 2025-12-05 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 39360 | GBP | 2025-03-31 | 2025-12-05 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 97064 | GBP | 2025-03-31 | 2025-12-05 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 12409 | GBP | 2025-03-31 | 2025-12-05 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors | 12409 | GBP | 2025-03-31 | 2025-12-05 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 62236 | GBP | 2025-03-31 | 2025-12-05 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2025-03-31 | 2025-12-05 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 62336 | GBP | 2025-03-31 | 2025-12-05 | filed | yes | `core:Equity` | total-exemption-full |
| net_current_assets | 57704 | GBP | 2025-03-31 | 2025-12-05 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 62336 | GBP | 2025-03-31 | 2025-12-05 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2024-03-31 | 2024-11-05 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 0.02 | xbrli:pure | 2024-03-31 | 2025-12-05 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 20345 | GBP | 2024-03-31 | 2024-11-05 | filed | no | `core:CashBankOnHand` | total-exemption-full |
| cash | 20345 | GBP | 2024-03-31 | 2025-12-05 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 25278 | GBP | 2024-03-31 | 2024-11-05 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 25278 | GBP | 2024-03-31 | 2025-12-05 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 67250 | GBP | 2024-03-31 | 2024-11-05 | filed | no | `core:CurrentAssets` | total-exemption-full |
| current_assets | 67250 | GBP | 2024-03-31 | 2025-12-05 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 46905 | GBP | 2024-03-31 | 2025-12-05 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors | 46905 | GBP | 2024-03-31 | 2024-11-05 | filed | no | `core:Debtors` | total-exemption-full |
| debtors | 46905 | GBP | 2024-03-31 | 2025-12-05 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 46905 | GBP | 2024-03-31 | 2024-11-05 | filed | no | `core:Debtors` | total-exemption-full |
| equity | 42725 | GBP | 2024-03-31 | 2025-12-05 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 42625 | GBP | 2024-03-31 | 2024-11-05 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2024-03-31 | 2024-11-05 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2024-03-31 | 2025-12-05 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 42625 | GBP | 2024-03-31 | 2025-12-05 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 42725 | GBP | 2024-03-31 | 2024-11-05 | filed | no | `core:Equity` | total-exemption-full |
| net_current_assets | 41972 | GBP | 2024-03-31 | 2025-12-05 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 41972 | GBP | 2024-03-31 | 2024-11-05 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 42725 | GBP | 2024-03-31 | 2025-12-05 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 42725 | GBP | 2024-03-31 | 2024-11-05 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2023-03-31 | 2024-11-05 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 103446 | GBP | 2023-03-31 | 2024-11-05 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 70971 | GBP | 2023-03-31 | 2024-11-05 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 115291 | GBP | 2023-03-31 | 2024-11-05 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 11845 | GBP | 2023-03-31 | 2024-11-05 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors | 11845 | GBP | 2023-03-31 | 2024-11-05 | filed | yes | `core:Debtors` | total-exemption-full |
| equity | 45552 | GBP | 2023-03-31 | 2024-11-05 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2023-03-31 | 2024-11-05 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 45452 | GBP | 2023-03-31 | 2024-11-05 | filed | yes | `core:Equity` | total-exemption-full |
| net_current_assets | 44320 | GBP | 2023-03-31 | 2024-11-05 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 45552 | GBP | 2023-03-31 | 2024-11-05 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |

_No coverage facts for the latest run._

- event restatement @ 2025-12-05: `{"superseded_document_id": "gb:08377716:doc:TpLEzxWPTN3Qb2ueYjO6hHpRKCimmnaDkRiHI7XBHZg", "restatements": [{"concept": "average_employees", "period_end": "2024-03-31", "old_value": "2.0000", "new_valu`

## PARNITHA BUSINESS LIMITED (`gb:08820818`)

- registration: `08820818` (GB), status active, incorporated 2013-12-19
- classification: ['62020'] (sic_2007)
- records: 1 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 41 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 1 | xbrli:pure | 2025-12-31 | 2026-09-30 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 27910 | GBP | 2025-12-31 | 2026-09-30 | filed | yes | `frs-core:CashBankOnHand` | total-exemption-full |
| current_assets | 27910 | GBP | 2025-12-31 | 2026-09-30 | filed | yes | `frs-core:CurrentAssets` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1 | GBP | 2025-12-31 | 2026-09-30 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 17731 | GBP | 2025-12-31 | 2026-09-30 | filed | yes | `frs-core:Equity` | total-exemption-full |
| fixed_assets | 10875 | GBP | 2025-12-31 | 2026-09-30 | filed | yes | `frs-core:FixedAssets` | total-exemption-full |
| net_assets | 17732 | GBP | 2025-12-31 | 2026-09-30 | filed | yes | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 17690 | GBP | 2025-12-31 | 2026-09-30 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 28565 | GBP | 2025-12-31 | 2026-09-30 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2024-12-31 | 2026-09-30 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 1 | iso4217:GBP | 2024-12-31 | 2025-09-24 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| cash | 89881 | GBP | 2024-12-31 | 2026-09-30 | filed | yes | `frs-core:CashBankOnHand` | total-exemption-full |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 20930 | GBP | 2024-12-31 | 2025-09-24 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 50728 | GBP | 2024-12-31 | 2025-09-24 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 89881 | GBP | 2024-12-31 | 2026-09-30 | filed | yes | `frs-core:CurrentAssets` | total-exemption-full |
| current_assets | 89881 | GBP | 2024-12-31 | 2025-09-24 | filed | no | `core:CurrentAssets` | micro-entity |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1 | GBP | 2024-12-31 | 2026-09-30 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 31202 | GBP | 2024-12-31 | 2026-09-30 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity | 31203 | GBP | 2024-12-31 | 2025-09-24 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 12980 | GBP | 2024-12-31 | 2025-09-24 | filed | no | `core:FixedAssets` | micro-entity |
| fixed_assets | 12980 | GBP | 2024-12-31 | 2026-09-30 | filed | yes | `frs-core:FixedAssets` | total-exemption-full |
| net_assets | 31203 | GBP | 2024-12-31 | 2025-09-24 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_assets | 31203 | GBP | 2024-12-31 | 2026-09-30 | filed | yes | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 39153 | GBP | 2024-12-31 | 2025-09-24 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 39153 | GBP | 2024-12-31 | 2026-09-30 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 52133 | GBP | 2024-12-31 | 2025-09-24 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 52133 | GBP | 2024-12-31 | 2026-09-30 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 31588 | GBP | 2023-12-31 | 2025-09-24 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 68779 | GBP | 2023-12-31 | 2025-09-24 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 97893 | GBP | 2023-12-31 | 2025-09-24 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 15359 | GBP | 2023-12-31 | 2025-09-24 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 17833 | GBP | 2023-12-31 | 2025-09-24 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | 15359 | GBP | 2023-12-31 | 2025-09-24 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 29114 | GBP | 2023-12-31 | 2025-09-24 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 46947 | GBP | 2023-12-31 | 2025-09-24 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._
