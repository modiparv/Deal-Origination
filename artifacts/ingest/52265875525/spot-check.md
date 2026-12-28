# Ingest spot-check

- database: `data/engine.db`
- latest run: `20261228T092704Z-676794ba`
- companies in store: 85000; sampled: 10 (deterministic stride)

Every figure below is a filed observation citing its source document's period end and filed date; `current = no` marks superseded observations retained for the restatement record.

## WEST YORKSHIRE SOCIETY OF ARCHITECTS (`gb:00021805`)

- registration: `00021805` (GB), status active, incorporated 1885-11-14
- classification: ['71111'] (sic_2007)
- records: 23 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 136 filings, 0 events, 3 source documents

_No figures persisted for this company._

_No coverage facts for the latest run._

## WATERMAN INFRASTRUCTURE & ENVIRONMENT LIMITED (`gb:03269195`)

- registration: `03269195` (GB), status active, incorporated 1996-10-21
- classification: ['71122'] (sic_2007)
- records: 29 officers, 2 beneficial owners, 0 ownership statements, 6 security interests, 157 filings, 0 events, 3 source documents

_No figures persisted for this company._

_No coverage facts for the latest run._

## MOKITA LIMITED (`gb:04212683`)

- registration: `04212683` (GB), status active, incorporated 2001-05-09
- classification: ['62020'] (sic_2007)
- records: 4 officers, 4 beneficial owners, 0 ownership statements, 0 security interests, 64 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 0 | xbrli:pure | 2026-03-31 | 2026-07-08 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 25746 | GBP | 2026-03-31 | 2026-07-08 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 23218 | GBP | 2026-03-31 | 2026-07-08 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 30561 | GBP | 2026-03-31 | 2026-07-08 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 4815 | GBP | 2026-03-31 | 2026-07-08 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 7024 | GBP | 2026-03-31 | 2026-07-08 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 400 | GBP | 2026-03-31 | 2026-07-08 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 7424 | GBP | 2026-03-31 | 2026-07-08 | filed | yes | `core:Equity` | total-exemption-full |
| net_assets | 7424 | GBP | 2026-03-31 | 2026-07-08 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 7343 | GBP | 2026-03-31 | 2026-07-08 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 7452 | GBP | 2026-03-31 | 2026-07-08 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 0 | xbrli:pure | 2025-03-31 | 2026-07-08 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 0 | xbrli:pure | 2025-03-31 | 2025-06-19 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 20302 | GBP | 2025-03-31 | 2025-06-19 | filed | no | `core:CashBankOnHand` | total-exemption-full |
| cash | 20302 | GBP | 2025-03-31 | 2026-07-08 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 17755 | GBP | 2025-03-31 | 2025-06-19 | filed | no | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 17755 | GBP | 2025-03-31 | 2026-07-08 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 25340 | GBP | 2025-03-31 | 2025-06-19 | filed | no | `core:CurrentAssets` | total-exemption-full |
| current_assets | 25340 | GBP | 2025-03-31 | 2026-07-08 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 5038 | GBP | 2025-03-31 | 2026-07-08 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors | 5038 | GBP | 2025-03-31 | 2025-06-19 | filed | no | `core:Debtors` | total-exemption-full |
| equity | 7694 | GBP | 2025-03-31 | 2026-07-08 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 400 | GBP | 2025-03-31 | 2025-06-19 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 7294 | GBP | 2025-03-31 | 2025-06-19 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 7294 | GBP | 2025-03-31 | 2026-07-08 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 7694 | GBP | 2025-03-31 | 2025-06-19 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 400 | GBP | 2025-03-31 | 2026-07-08 | filed | yes | `core:Equity` | total-exemption-full |
| net_assets | 7694 | GBP | 2025-03-31 | 2025-06-19 | filed | no | `core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 7694 | GBP | 2025-03-31 | 2026-07-08 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 7585 | GBP | 2025-03-31 | 2026-07-08 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 7585 | GBP | 2025-03-31 | 2025-06-19 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 7731 | GBP | 2025-03-31 | 2025-06-19 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 7731 | GBP | 2025-03-31 | 2026-07-08 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 0 | xbrli:pure | 2024-03-31 | 2024-09-06 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 0 | xbrli:pure | 2024-03-31 | 2025-06-19 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 20644 | GBP | 2024-03-31 | 2024-09-06 | filed | no | `core:CashBankOnHand` | total-exemption-full |
| cash | 20644 | GBP | 2024-03-31 | 2025-06-19 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 17896 | GBP | 2024-03-31 | 2024-09-06 | filed | no | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 17896 | GBP | 2024-03-31 | 2025-06-19 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 26020 | GBP | 2024-03-31 | 2025-06-19 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| current_assets | 26020 | GBP | 2024-03-31 | 2024-09-06 | filed | no | `core:CurrentAssets` | total-exemption-full |
| debtors | 5376 | GBP | 2024-03-31 | 2025-06-19 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors | 5376 | GBP | 2024-03-31 | 2024-09-06 | filed | no | `core:Debtors` | total-exemption-full |
| equity | 8269 | GBP | 2024-03-31 | 2025-06-19 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 400 | GBP | 2024-03-31 | 2025-06-19 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 7869 | GBP | 2024-03-31 | 2025-06-19 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 7869 | GBP | 2024-03-31 | 2024-09-06 | filed | no | `core:Equity` | total-exemption-full |
| equity | 8269 | GBP | 2024-03-31 | 2024-09-06 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 400 | GBP | 2024-03-31 | 2024-09-06 | filed | no | `core:Equity` | total-exemption-full |
| net_assets | 8269 | GBP | 2024-03-31 | 2025-06-19 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 8269 | GBP | 2024-03-31 | 2024-09-06 | filed | no | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 8124 | GBP | 2024-03-31 | 2025-06-19 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 8124 | GBP | 2024-03-31 | 2024-09-06 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 8317 | GBP | 2024-03-31 | 2025-06-19 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 8317 | GBP | 2024-03-31 | 2024-09-06 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 0 | xbrli:pure | 2023-03-31 | 2024-09-06 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 21992 | GBP | 2023-03-31 | 2024-09-06 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 17009 | GBP | 2023-03-31 | 2024-09-06 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 27052 | GBP | 2023-03-31 | 2024-09-06 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 5060 | GBP | 2023-03-31 | 2024-09-06 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 9852 | GBP | 2023-03-31 | 2024-09-06 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 400 | GBP | 2023-03-31 | 2024-09-06 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 10252 | GBP | 2023-03-31 | 2024-09-06 | filed | yes | `core:Equity` | total-exemption-full |
| net_assets | 10252 | GBP | 2023-03-31 | 2024-09-06 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 10043 | GBP | 2023-03-31 | 2024-09-06 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 10301 | GBP | 2023-03-31 | 2024-09-06 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |

_No coverage facts for the latest run._

## PROJECT BLUEPRINT  LIMITED (`gb:05176241`)

- registration: `05176241` (GB), status active, incorporated 2004-07-12
- classification: ['62090'] (sic_2007)
- records: 5 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 63 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 1 | xbrli:pure | 2025-07-31 | 2026-04-07 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 27798 | GBP | 2025-07-31 | 2026-04-07 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 2662 | GBP | 2025-07-31 | 2026-04-07 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | -25449 | GBP | 2025-07-31 | 2026-04-07 | filed | yes | `core:Equity` | micro-entity |
| net_assets | -25449 | GBP | 2025-07-31 | 2026-04-07 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | -25136 | GBP | 2025-07-31 | 2026-04-07 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | -25136 | GBP | 2025-07-31 | 2026-04-07 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | xbrli:pure | 2024-07-31 | 2025-04-14 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 1 | xbrli:pure | 2024-07-31 | 2026-04-07 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 29443 | GBP | 2024-07-31 | 2025-04-14 | filed | no | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 29443 | GBP | 2024-07-31 | 2026-04-07 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 1326 | GBP | 2024-07-31 | 2025-04-14 | filed | no | `core:CurrentAssets` | micro-entity |
| current_assets | 1326 | GBP | 2024-07-31 | 2026-04-07 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | -28430 | GBP | 2024-07-31 | 2026-04-07 | filed | yes | `core:Equity` | micro-entity |
| equity | -28430 | GBP | 2024-07-31 | 2025-04-14 | filed | no | `core:Equity` | micro-entity |
| net_assets | -28430 | GBP | 2024-07-31 | 2025-04-14 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_assets | -28430 | GBP | 2024-07-31 | 2026-04-07 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | -28117 | GBP | 2024-07-31 | 2025-04-14 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | -28117 | GBP | 2024-07-31 | 2026-04-07 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | -28117 | GBP | 2024-07-31 | 2026-04-07 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | -28117 | GBP | 2024-07-31 | 2025-04-14 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | xbrli:pure | 2023-07-31 | 2025-04-14 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 1 | xbrli:pure | 2023-07-31 | 2024-04-19 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 27831 | GBP | 2023-07-31 | 2025-04-14 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 27831 | GBP | 2023-07-31 | 2024-04-19 | filed | no | `core:Creditors` | micro-entity |
| current_assets | 314 | GBP | 2023-07-31 | 2024-04-19 | filed | no | `core:CurrentAssets` | micro-entity |
| current_assets | 314 | GBP | 2023-07-31 | 2025-04-14 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | -27864 | GBP | 2023-07-31 | 2024-04-19 | filed | no | `core:Equity` | micro-entity |
| equity | -27864 | GBP | 2023-07-31 | 2025-04-14 | filed | yes | `core:Equity` | micro-entity |
| net_assets | -27864 | GBP | 2023-07-31 | 2024-04-19 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_assets | -27864 | GBP | 2023-07-31 | 2025-04-14 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | -27517 | GBP | 2023-07-31 | 2025-04-14 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | -27517 | GBP | 2023-07-31 | 2024-04-19 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | -27517 | GBP | 2023-07-31 | 2024-04-19 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | -27517 | GBP | 2023-07-31 | 2025-04-14 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | xbrli:pure | 2022-07-31 | 2024-04-19 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 27331 | GBP | 2022-07-31 | 2024-04-19 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 3419 | GBP | 2022-07-31 | 2024-04-19 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | -24259 | GBP | 2022-07-31 | 2024-04-19 | filed | yes | `core:Equity` | micro-entity |
| net_assets | -24259 | GBP | 2022-07-31 | 2024-04-19 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | -23912 | GBP | 2022-07-31 | 2024-04-19 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | -23912 | GBP | 2022-07-31 | 2024-04-19 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._

## CONTO LIMITED (`gb:06090491`)

- registration: `06090491` (GB), status active, incorporated 2007-02-08
- classification: ['62090'] (sic_2007)
- records: 4 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 44 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 4 | xbrli:pure | 2025-04-30 | 2025-09-04 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 5248 | GBP | 2025-04-30 | 2025-09-04 | filed | yes | `frs-core:CashBankOnHand` | total-exemption-full |
| current_assets | 94393 | GBP | 2025-04-30 | 2025-09-04 | filed | yes | `frs-core:CurrentAssets` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1000 | GBP | 2025-04-30 | 2025-09-04 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 323201 | GBP | 2025-04-30 | 2025-09-04 | filed | yes | `frs-core:Equity` | total-exemption-full |
| fixed_assets | 233238 | GBP | 2025-04-30 | 2025-09-04 | filed | yes | `frs-core:FixedAssets` | total-exemption-full |
| net_assets | 324201 | GBP | 2025-04-30 | 2025-09-04 | filed | yes | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 90963 | GBP | 2025-04-30 | 2025-09-04 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 324201 | GBP | 2025-04-30 | 2025-09-04 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 4 | xbrli:pure | 2024-04-30 | 2024-07-22 | filed | no | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 4 | xbrli:pure | 2024-04-30 | 2025-09-04 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 146046 | GBP | 2024-04-30 | 2024-07-22 | filed | no | `frs-core:CashBankOnHand` | total-exemption-full |
| cash | 146046 | GBP | 2024-04-30 | 2025-09-04 | filed | yes | `frs-core:CashBankOnHand` | total-exemption-full |
| current_assets | 316047 | GBP | 2024-04-30 | 2025-09-04 | filed | yes | `frs-core:CurrentAssets` | total-exemption-full |
| current_assets | 316047 | GBP | 2024-04-30 | 2024-07-22 | filed | no | `frs-core:CurrentAssets` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1000 | GBP | 2024-04-30 | 2024-07-22 | filed | no | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 312541 | GBP | 2024-04-30 | 2025-09-04 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1000 | GBP | 2024-04-30 | 2025-09-04 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 312541 | GBP | 2024-04-30 | 2024-07-22 | filed | no | `frs-core:Equity` | total-exemption-full |
| fixed_assets | 0 | GBP | 2024-04-30 | 2024-07-22 | filed | no | `frs-core:FixedAssets` | total-exemption-full |
| fixed_assets | 0 | GBP | 2024-04-30 | 2025-09-04 | filed | yes | `frs-core:FixedAssets` | total-exemption-full |
| net_assets | 313541 | GBP | 2024-04-30 | 2025-09-04 | filed | yes | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 313541 | GBP | 2024-04-30 | 2024-07-22 | filed | no | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 313541 | GBP | 2024-04-30 | 2025-09-04 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 313541 | GBP | 2024-04-30 | 2024-07-22 | filed | no | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 313541 | GBP | 2024-04-30 | 2024-07-22 | filed | no | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 313541 | GBP | 2024-04-30 | 2025-09-04 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2023-04-30 | 2023-06-23 | filed | no | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2023-04-30 | 2024-07-22 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 224160 | GBP | 2023-04-30 | 2023-06-23 | filed | no | `frs-core:CashBankOnHand` | total-exemption-full |
| cash | 224160 | GBP | 2023-04-30 | 2024-07-22 | filed | yes | `frs-core:CashBankOnHand` | total-exemption-full |
| current_assets | 309160 | GBP | 2023-04-30 | 2024-07-22 | filed | yes | `frs-core:CurrentAssets` | total-exemption-full |
| current_assets | 309160 | GBP | 2023-04-30 | 2023-06-23 | filed | no | `frs-core:CurrentAssets` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 308052 | GBP | 2023-04-30 | 2024-07-22 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 308052 | GBP | 2023-04-30 | 2023-06-23 | filed | no | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1000 | GBP | 2023-04-30 | 2024-07-22 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1000 | GBP | 2023-04-30 | 2023-06-23 | filed | no | `frs-core:Equity` | total-exemption-full |
| fixed_assets | 460 | GBP | 2023-04-30 | 2023-06-23 | filed | no | `frs-core:FixedAssets` | total-exemption-full |
| fixed_assets | 460 | GBP | 2023-04-30 | 2024-07-22 | filed | yes | `frs-core:FixedAssets` | total-exemption-full |
| net_assets | 309052 | GBP | 2023-04-30 | 2023-06-23 | filed | no | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 309052 | GBP | 2023-04-30 | 2024-07-22 | filed | yes | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 308592 | GBP | 2023-04-30 | 2023-06-23 | filed | no | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 308592 | GBP | 2023-04-30 | 2024-07-22 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 309052 | GBP | 2023-04-30 | 2023-06-23 | filed | no | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 309052 | GBP | 2023-04-30 | 2024-07-22 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2022-04-30 | 2023-06-23 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 310265 | GBP | 2022-04-30 | 2023-06-23 | filed | yes | `frs-core:CashBankOnHand` | total-exemption-full |
| current_assets | 310265 | GBP | 2022-04-30 | 2023-06-23 | filed | yes | `frs-core:CurrentAssets` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1000 | GBP | 2022-04-30 | 2023-06-23 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 309503 | GBP | 2022-04-30 | 2023-06-23 | filed | yes | `frs-core:Equity` | total-exemption-full |
| fixed_assets | 557 | GBP | 2022-04-30 | 2023-06-23 | filed | yes | `frs-core:FixedAssets` | total-exemption-full |
| net_assets | 310503 | GBP | 2022-04-30 | 2023-06-23 | filed | yes | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 309946 | GBP | 2022-04-30 | 2023-06-23 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 310503 | GBP | 2022-04-30 | 2023-06-23 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |

_No coverage facts for the latest run._

## ALTOBO LTD (`gb:06770424`)

- registration: `06770424` (GB), status active, incorporated 2008-12-10
- classification: ['62012', '62090', '74909'] (sic_2007)
- records: 1 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 42 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 1 | xbrli:pure | 2025-12-31 | 2026-09-23 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 12653 | GBP | 2025-12-31 | 2026-09-23 | filed | yes | `frs-core:CashBankOnHand` | total-exemption-full |
| current_assets | 13085 | GBP | 2025-12-31 | 2026-09-23 | filed | yes | `frs-core:CurrentAssets` | total-exemption-full |
| debtors | 432 | GBP | 2025-12-31 | 2026-09-23 | filed | yes | `frs-core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2025-12-31 | 2026-09-23 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 10808 | GBP | 2025-12-31 | 2026-09-23 | filed | yes | `frs-core:Equity` | total-exemption-full |
| net_assets | 10908 | GBP | 2025-12-31 | 2026-09-23 | filed | yes | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 10908 | GBP | 2025-12-31 | 2026-09-23 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 10908 | GBP | 2025-12-31 | 2026-09-23 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2024-12-31 | 2025-09-22 | filed | no | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2024-12-31 | 2026-09-23 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 77 | GBP | 2024-12-31 | 2025-09-22 | filed | no | `frs-core:CashBankOnHand` | total-exemption-full |
| cash | 77 | GBP | 2024-12-31 | 2026-09-23 | filed | yes | `frs-core:CashBankOnHand` | total-exemption-full |
| current_assets | 528 | GBP | 2024-12-31 | 2026-09-23 | filed | yes | `frs-core:CurrentAssets` | total-exemption-full |
| current_assets | 528 | GBP | 2024-12-31 | 2025-09-22 | filed | no | `frs-core:CurrentAssets` | total-exemption-full |
| debtors | 451 | GBP | 2024-12-31 | 2025-09-22 | filed | no | `frs-core:Debtors` | total-exemption-full |
| debtors | 451 | GBP | 2024-12-31 | 2026-09-23 | filed | yes | `frs-core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -7487 | GBP | 2024-12-31 | 2026-09-23 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2024-12-31 | 2026-09-23 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -7487 | GBP | 2024-12-31 | 2025-09-22 | filed | no | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2024-12-31 | 2025-09-22 | filed | no | `frs-core:Equity` | total-exemption-full |
| net_assets | -7387 | GBP | 2024-12-31 | 2026-09-23 | filed | yes | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | -7387 | GBP | 2024-12-31 | 2025-09-22 | filed | no | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | -7387 | GBP | 2024-12-31 | 2026-09-23 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | -7387 | GBP | 2024-12-31 | 2025-09-22 | filed | no | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | -7387 | GBP | 2024-12-31 | 2026-09-23 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | -7387 | GBP | 2024-12-31 | 2025-09-22 | filed | no | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2023-12-31 | 2024-09-30 | filed | no | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2023-12-31 | 2025-09-22 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 2032 | GBP | 2023-12-31 | 2025-09-22 | filed | yes | `frs-core:CashBankOnHand` | total-exemption-full |
| cash | 2032 | GBP | 2023-12-31 | 2024-09-30 | filed | no | `frs-core:CashBankOnHand` | total-exemption-full |
| current_assets | 2483 | GBP | 2023-12-31 | 2024-09-30 | filed | no | `frs-core:CurrentAssets` | total-exemption-full |
| current_assets | 2483 | GBP | 2023-12-31 | 2025-09-22 | filed | yes | `frs-core:CurrentAssets` | total-exemption-full |
| debtors | 451 | GBP | 2023-12-31 | 2024-09-30 | filed | no | `frs-core:Debtors` | total-exemption-full |
| debtors | 451 | GBP | 2023-12-31 | 2025-09-22 | filed | yes | `frs-core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2023-12-31 | 2024-09-30 | filed | no | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -5359 | GBP | 2023-12-31 | 2025-09-22 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -5359 | GBP | 2023-12-31 | 2024-09-30 | filed | no | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2023-12-31 | 2025-09-22 | filed | yes | `frs-core:Equity` | total-exemption-full |
| net_assets | -5259 | GBP | 2023-12-31 | 2025-09-22 | filed | yes | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | -5259 | GBP | 2023-12-31 | 2024-09-30 | filed | no | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | -5259 | GBP | 2023-12-31 | 2025-09-22 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | -5259 | GBP | 2023-12-31 | 2024-09-30 | filed | no | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | -5259 | GBP | 2023-12-31 | 2025-09-22 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | -5259 | GBP | 2023-12-31 | 2024-09-30 | filed | no | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2022-12-31 | 2024-09-30 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 168 | GBP | 2022-12-31 | 2024-09-30 | filed | yes | `frs-core:CashBankOnHand` | total-exemption-full |
| current_assets | 619 | GBP | 2022-12-31 | 2024-09-30 | filed | yes | `frs-core:CurrentAssets` | total-exemption-full |
| debtors | 451 | GBP | 2022-12-31 | 2024-09-30 | filed | yes | `frs-core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -7064 | GBP | 2022-12-31 | 2024-09-30 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2022-12-31 | 2024-09-30 | filed | yes | `frs-core:Equity` | total-exemption-full |
| net_assets | -6964 | GBP | 2022-12-31 | 2024-09-30 | filed | yes | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | -6964 | GBP | 2022-12-31 | 2024-09-30 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | -6964 | GBP | 2022-12-31 | 2024-09-30 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |

_No coverage facts for the latest run._

## EPYDOC LTD (`gb:07339571`)

- registration: `07339571` (GB), status active, incorporated 2010-08-09
- classification: ['62012', '74909'] (sic_2007)
- records: 11 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 114 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 1 | xbrli:pure | 2023-06-28 | 2024-03-28 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 657 | GBP | 2023-06-28 | 2024-03-28 | filed | yes | `frs-core:CashBankOnHand` | total-exemption-full |
| current_assets | 830 | GBP | 2023-06-28 | 2024-03-28 | filed | yes | `frs-core:CurrentAssets` | total-exemption-full |
| debtors | 173 | GBP | 2023-06-28 | 2024-03-28 | filed | yes | `frs-core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -4291649 | GBP | 2023-06-28 | 2024-03-28 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'SharePremium'}` | 3836405 | GBP | 2023-06-28 | 2024-03-28 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 30477 | GBP | 2023-06-28 | 2024-03-28 | filed | yes | `frs-core:Equity` | total-exemption-full |
| fixed_assets | 1828 | GBP | 2023-06-28 | 2024-03-28 | filed | yes | `frs-core:FixedAssets` | total-exemption-full |
| net_assets | -424767 | GBP | 2023-06-28 | 2024-03-28 | filed | yes | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | -426595 | GBP | 2023-06-28 | 2024-03-28 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | -424767 | GBP | 2023-06-28 | 2024-03-28 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2022-06-28 | 2024-03-28 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2022-06-28 | 2023-04-11 | filed | no | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 232 | GBP | 2022-06-28 | 2024-03-28 | filed | yes | `frs-core:CashBankOnHand` | total-exemption-full |
| cash | 232 | GBP | 2022-06-28 | 2023-04-11 | filed | no | `frs-core:CashBankOnHand` | total-exemption-full |
| current_assets | 50093 | GBP | 2022-06-28 | 2023-04-11 | filed | no | `frs-core:CurrentAssets` | total-exemption-full |
| current_assets | 50093 | GBP | 2022-06-28 | 2024-03-28 | filed | yes | `frs-core:CurrentAssets` | total-exemption-full |
| debtors | 49861 | GBP | 2022-06-28 | 2023-04-11 | filed | no | `frs-core:Debtors` | total-exemption-full |
| debtors | 49861 | GBP | 2022-06-28 | 2024-03-28 | filed | yes | `frs-core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'SharePremium'}` | 3836405 | GBP | 2022-06-28 | 2024-03-28 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -4346236 | GBP | 2022-06-28 | 2024-03-28 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'SharePremium'}` | 3836405 | GBP | 2022-06-28 | 2023-04-11 | filed | no | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 30477 | GBP | 2022-06-28 | 2024-03-28 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -4346236 | GBP | 2022-06-28 | 2023-04-11 | filed | no | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 30477 | GBP | 2022-06-28 | 2023-04-11 | filed | no | `frs-core:Equity` | total-exemption-full |
| fixed_assets | 2438 | GBP | 2022-06-28 | 2023-04-11 | filed | no | `frs-core:FixedAssets` | total-exemption-full |
| fixed_assets | 2438 | GBP | 2022-06-28 | 2024-03-28 | filed | yes | `frs-core:FixedAssets` | total-exemption-full |
| net_assets | -479354 | GBP | 2022-06-28 | 2024-03-28 | filed | yes | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | -479354 | GBP | 2022-06-28 | 2023-04-11 | filed | no | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | -481792 | GBP | 2022-06-28 | 2024-03-28 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | -481792 | GBP | 2022-06-28 | 2023-04-11 | filed | no | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | -479354 | GBP | 2022-06-28 | 2024-03-28 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | -479354 | GBP | 2022-06-28 | 2023-04-11 | filed | no | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2021-06-28 | 2022-03-29 | filed | no | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2021-06-28 | 2023-04-11 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 2985 | GBP | 2021-06-28 | 2022-03-29 | filed | no | `frs-core:CashBankOnHand` | total-exemption-full |
| cash | 2985 | GBP | 2021-06-28 | 2023-04-11 | filed | yes | `frs-core:CashBankOnHand` | total-exemption-full |
| current_assets | 30872 | GBP | 2021-06-28 | 2023-04-11 | filed | yes | `frs-core:CurrentAssets` | total-exemption-full |
| current_assets | 30872 | GBP | 2021-06-28 | 2022-03-29 | filed | no | `frs-core:CurrentAssets` | total-exemption-full |
| debtors | 27887 | GBP | 2021-06-28 | 2022-03-29 | filed | no | `frs-core:Debtors` | total-exemption-full |
| debtors | 27887 | GBP | 2021-06-28 | 2023-04-11 | filed | yes | `frs-core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -3981520 | GBP | 2021-06-28 | 2022-03-29 | filed | no | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 27816 | GBP | 2021-06-28 | 2023-04-11 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -3981520 | GBP | 2021-06-28 | 2023-04-11 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'SharePremium'}` | 3157888 | GBP | 2021-06-28 | 2023-04-11 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 27816 | GBP | 2021-06-28 | 2022-03-29 | filed | no | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'SharePremium'}` | 3157888 | GBP | 2021-06-28 | 2022-03-29 | filed | no | `frs-core:Equity` | total-exemption-full |
| fixed_assets | 3251 | GBP | 2021-06-28 | 2022-03-29 | filed | no | `frs-core:FixedAssets` | total-exemption-full |
| fixed_assets | 3251 | GBP | 2021-06-28 | 2023-04-11 | filed | yes | `frs-core:FixedAssets` | total-exemption-full |
| net_assets | -795816 | GBP | 2021-06-28 | 2023-04-11 | filed | yes | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | -795816 | GBP | 2021-06-28 | 2022-03-29 | filed | no | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | -116453 | GBP | 2021-06-28 | 2022-03-29 | filed | no | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | -116453 | GBP | 2021-06-28 | 2023-04-11 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | -113202 | GBP | 2021-06-28 | 2022-03-29 | filed | no | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | -113202 | GBP | 2021-06-28 | 2023-04-11 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2020-06-28 | 2022-03-29 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 190828 | GBP | 2020-06-28 | 2022-03-29 | filed | yes | `frs-core:CashBankOnHand` | total-exemption-full |
| current_assets | 216275 | GBP | 2020-06-28 | 2022-03-29 | filed | yes | `frs-core:CurrentAssets` | total-exemption-full |
| debtors | 25447 | GBP | 2020-06-28 | 2022-03-29 | filed | yes | `frs-core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'SharePremium'}` | 2770158 | GBP | 2020-06-28 | 2022-03-29 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 23939 | GBP | 2020-06-28 | 2022-03-29 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -3508630 | GBP | 2020-06-28 | 2022-03-29 | filed | yes | `frs-core:Equity` | total-exemption-full |
| fixed_assets | 4335 | GBP | 2020-06-28 | 2022-03-29 | filed | yes | `frs-core:FixedAssets` | total-exemption-full |
| net_assets | -714533 | GBP | 2020-06-28 | 2022-03-29 | filed | yes | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 42155 | GBP | 2020-06-28 | 2022-03-29 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 46490 | GBP | 2020-06-28 | 2022-03-29 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |

_No coverage facts for the latest run._

## DGH ENGINEERING SOLUTIONS LIMITED (`gb:07815152`)

- registration: `07815152` (GB), status active, incorporated 2011-10-19
- classification: ['71122'] (sic_2007)
- records: 2 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 46 filings, 1 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 1 | xbrli:pure | 2025-10-31 | 2025-12-02 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 2701 | GBP | 2025-10-31 | 2025-12-02 | filed | yes | `frs-core:CashBankOnHand` | total-exemption-full |
| current_assets | 8828 | GBP | 2025-10-31 | 2025-12-02 | filed | yes | `frs-core:CurrentAssets` | total-exemption-full |
| debtors | 6127 | GBP | 2025-10-31 | 2025-12-02 | filed | yes | `frs-core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2025-10-31 | 2025-12-02 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 0 | GBP | 2025-10-31 | 2025-12-02 | filed | yes | `frs-core:Equity` | total-exemption-full |
| fixed_assets | 817 | GBP | 2025-10-31 | 2025-12-02 | filed | yes | `frs-core:FixedAssets` | total-exemption-full |
| net_assets | 100 | GBP | 2025-10-31 | 2025-12-02 | filed | yes | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | -717 | GBP | 2025-10-31 | 2025-12-02 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 100 | GBP | 2025-10-31 | 2025-12-02 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2024-10-31 | 2024-12-02 | filed | no | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2024-10-31 | 2025-12-02 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 14738 | GBP | 2024-10-31 | 2025-12-02 | filed | yes | `frs-core:CashBankOnHand` | total-exemption-full |
| cash | 14738 | GBP | 2024-10-31 | 2024-12-02 | filed | no | `frs-core:CashBankOnHand` | total-exemption-full |
| current_assets | 21230 | GBP | 2024-10-31 | 2024-12-02 | filed | no | `frs-core:CurrentAssets` | total-exemption-full |
| current_assets | 21230 | GBP | 2024-10-31 | 2025-12-02 | filed | yes | `frs-core:CurrentAssets` | total-exemption-full |
| debtors | 6492 | GBP | 2024-10-31 | 2024-12-02 | filed | no | `frs-core:Debtors` | total-exemption-full |
| debtors | 6492 | GBP | 2024-10-31 | 2025-12-02 | filed | yes | `frs-core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2024-10-31 | 2025-12-02 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 693 | GBP | 2024-10-31 | 2024-12-02 | filed | no | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 693 | GBP | 2024-10-31 | 2025-12-02 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2024-10-31 | 2024-12-02 | filed | no | `frs-core:Equity` | total-exemption-full |
| fixed_assets | 1200 | GBP | 2024-10-31 | 2024-12-02 | filed | no | `frs-core:FixedAssets` | total-exemption-full |
| fixed_assets | 1200 | GBP | 2024-10-31 | 2025-12-02 | filed | yes | `frs-core:FixedAssets` | total-exemption-full |
| net_assets | 793 | GBP | 2024-10-31 | 2024-12-02 | filed | no | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 793 | GBP | 2024-10-31 | 2025-12-02 | filed | yes | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | -407 | GBP | 2024-10-31 | 2025-12-02 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | -407 | GBP | 2024-10-31 | 2024-12-02 | filed | no | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 793 | GBP | 2024-10-31 | 2025-12-02 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 793 | GBP | 2024-10-31 | 2024-12-02 | filed | no | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2023-10-31 | 2024-03-18 | filed | no | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 1 | xbrli:pure | 2023-10-31 | 2024-12-02 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 24368 | GBP | 2023-10-31 | 2024-12-02 | filed | yes | `frs-core:CashBankOnHand` | total-exemption-full |
| current_assets | 30911.45 | GBP | 2023-10-31 | 2024-03-18 | filed | no | `uk-core:CurrentAssets` | micro-entity |
| current_assets | 30911 | GBP | 2023-10-31 | 2024-12-02 | filed | yes | `frs-core:CurrentAssets` | total-exemption-full |
| debtors | 6543 | GBP | 2023-10-31 | 2024-12-02 | filed | yes | `frs-core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 2233 | GBP | 2023-10-31 | 2024-12-02 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity | 2332.73 | GBP | 2023-10-31 | 2024-03-18 | filed | yes | `uk-core:Equity` | micro-entity |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2023-10-31 | 2024-12-02 | filed | yes | `frs-core:Equity` | total-exemption-full |
| fixed_assets | 2366 | GBP | 2023-10-31 | 2024-12-02 | filed | yes | `frs-core:FixedAssets` | total-exemption-full |
| fixed_assets | 2366.55 | GBP | 2023-10-31 | 2024-03-18 | filed | no | `uk-core:FixedAssets` | micro-entity |
| net_assets | 2332.73 | GBP | 2023-10-31 | 2024-03-18 | filed | no | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_assets | 2333 | GBP | 2023-10-31 | 2024-12-02 | filed | yes | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | -20.82 | GBP | 2023-10-31 | 2024-03-18 | filed | no | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | -33 | GBP | 2023-10-31 | 2024-12-02 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 2333 | GBP | 2023-10-31 | 2024-12-02 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 2345.73 | GBP | 2023-10-31 | 2024-03-18 | filed | no | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | xbrli:pure | 2022-10-31 | 2024-03-18 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets | 28916.35 | GBP | 2022-10-31 | 2024-03-18 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| equity | 1621.04 | GBP | 2022-10-31 | 2024-03-18 | filed | yes | `uk-core:Equity` | micro-entity |
| fixed_assets | 1598.93 | GBP | 2022-10-31 | 2024-03-18 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| net_assets | 1621.04 | GBP | 2022-10-31 | 2024-03-18 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 22.11 | GBP | 2022-10-31 | 2024-03-18 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 1621.04 | GBP | 2022-10-31 | 2024-03-18 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._

- event restatement @ 2024-12-02: `{"superseded_document_id": "gb:07815152:doc:nYdXZXx0REStf1qRyCBtc2cCf8hZ7uFM-M3YDR_9qdE", "restatements": [{"concept": "fixed_assets", "period_end": "2023-10-31", "old_value": "2366.5500", "new_value"`

## URG (SOUTH EAST) LIMITED (`gb:08278463`)

- registration: `08278463` (GB), status active, incorporated 2012-11-02
- classification: ['71111', '71112'] (sic_2007)
- records: 3 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 32 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 6 | xbrli:pure | 2025-10-31 | 2026-10-24 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 11278 | GBP | 2025-10-31 | 2026-10-24 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 107020 | GBP | 2025-10-31 | 2026-10-24 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | -103635 | GBP | 2025-10-31 | 2026-10-24 | filed | yes | `core:Equity` | micro-entity |
| net_assets | -103635 | GBP | 2025-10-31 | 2026-10-24 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 95742 | GBP | 2025-10-31 | 2026-10-24 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 95742 | GBP | 2025-10-31 | 2026-10-24 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 6 | iso4217:GBP | 2024-10-31 | 2025-07-29 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 204649 | GBP | 2024-10-31 | 2025-07-29 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 9098 | GBP | 2024-10-31 | 2026-10-24 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 9098 | GBP | 2024-10-31 | 2025-07-29 | filed | no | `core:Creditors` | micro-entity |
| current_assets | 91138 | GBP | 2024-10-31 | 2026-10-24 | filed | yes | `core:CurrentAssets` | micro-entity |
| current_assets | 91138 | GBP | 2024-10-31 | 2025-07-29 | filed | no | `core:CurrentAssets` | micro-entity |
| equity | -122609 | GBP | 2024-10-31 | 2025-07-29 | filed | no | `core:Equity` | micro-entity |
| equity | -122609 | GBP | 2024-10-31 | 2026-10-24 | filed | yes | `core:Equity` | micro-entity |
| net_assets | -122609 | GBP | 2024-10-31 | 2026-10-24 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_assets | -122609 | GBP | 2024-10-31 | 2025-07-29 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 82040 | GBP | 2024-10-31 | 2026-10-24 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 82040 | GBP | 2024-10-31 | 2025-07-29 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 82040 | GBP | 2024-10-31 | 2026-10-24 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 82040 | GBP | 2024-10-31 | 2025-07-29 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 6 | iso4217:GBP | 2023-10-31 | 2024-07-31 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 178302 | GBP | 2023-10-31 | 2025-07-29 | filed | yes | `core:Creditors` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 178302 | GBP | 2023-10-31 | 2024-07-31 | filed | no | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 12142 | GBP | 2023-10-31 | 2024-07-31 | filed | no | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 12142 | GBP | 2023-10-31 | 2025-07-29 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 66333 | GBP | 2023-10-31 | 2024-07-31 | filed | no | `core:CurrentAssets` | micro-entity |
| current_assets | 66333 | GBP | 2023-10-31 | 2025-07-29 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | -124111 | GBP | 2023-10-31 | 2024-07-31 | filed | no | `core:Equity` | micro-entity |
| equity | -124111 | GBP | 2023-10-31 | 2025-07-29 | filed | yes | `core:Equity` | micro-entity |
| net_assets | -124111 | GBP | 2023-10-31 | 2025-07-29 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_assets | -124111 | GBP | 2023-10-31 | 2024-07-31 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 54191 | GBP | 2023-10-31 | 2024-07-31 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 54191 | GBP | 2023-10-31 | 2025-07-29 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 54191 | GBP | 2023-10-31 | 2025-07-29 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 54191 | GBP | 2023-10-31 | 2024-07-31 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 159989 | GBP | 2022-10-31 | 2024-07-31 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 10031 | GBP | 2022-10-31 | 2024-07-31 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 68968 | GBP | 2022-10-31 | 2024-07-31 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | -101052 | GBP | 2022-10-31 | 2024-07-31 | filed | yes | `core:Equity` | micro-entity |
| net_assets | -101052 | GBP | 2022-10-31 | 2024-07-31 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 58937 | GBP | 2022-10-31 | 2024-07-31 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 58937 | GBP | 2022-10-31 | 2024-07-31 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._

## THEY THAT DO LTD (`gb:08726899`)

- registration: `08726899` (GB), status active, incorporated 2013-10-10
- classification: ['62090'] (sic_2007)
- records: 1 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 28 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 1 | xbrli:pure | 2026-03-31 | 2026-12-09 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 13129 | GBP | 2026-03-31 | 2026-12-09 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 35479 | GBP | 2026-03-31 | 2026-12-09 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 22111 | GBP | 2026-03-31 | 2026-12-09 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 1011 | GBP | 2026-03-31 | 2026-12-09 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | 22111 | GBP | 2026-03-31 | 2026-12-09 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 22350 | GBP | 2026-03-31 | 2026-12-09 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 23361 | GBP | 2026-03-31 | 2026-12-09 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | xbrli:pure | 2025-03-31 | 2025-12-19 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 1 | xbrli:pure | 2025-03-31 | 2026-12-09 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 8986 | GBP | 2025-03-31 | 2026-12-09 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 8986 | GBP | 2025-03-31 | 2025-12-19 | filed | no | `core:Creditors` | micro-entity |
| current_assets | 30422 | GBP | 2025-03-31 | 2026-12-09 | filed | yes | `core:CurrentAssets` | micro-entity |
| current_assets | 30422 | GBP | 2025-03-31 | 2025-12-19 | filed | no | `core:CurrentAssets` | micro-entity |
| equity | 20704 | GBP | 2025-03-31 | 2025-12-19 | filed | no | `core:Equity` | micro-entity |
| equity | 20704 | GBP | 2025-03-31 | 2026-12-09 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 518 | GBP | 2025-03-31 | 2026-12-09 | filed | yes | `core:FixedAssets` | micro-entity |
| fixed_assets | 518 | GBP | 2025-03-31 | 2025-12-19 | filed | no | `core:FixedAssets` | micro-entity |
| net_assets | 20704 | GBP | 2025-03-31 | 2026-12-09 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_assets | 20704 | GBP | 2025-03-31 | 2025-12-19 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 21436 | GBP | 2025-03-31 | 2025-12-19 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 21436 | GBP | 2025-03-31 | 2026-12-09 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 21954 | GBP | 2025-03-31 | 2025-12-19 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 21954 | GBP | 2025-03-31 | 2026-12-09 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | xbrli:pure | 2024-03-31 | 2024-12-20 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 1 | xbrli:pure | 2024-03-31 | 2025-12-19 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 10633 | GBP | 2024-03-31 | 2024-12-20 | filed | no | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 10633 | GBP | 2024-03-31 | 2025-12-19 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 24130 | GBP | 2024-03-31 | 2025-12-19 | filed | yes | `core:CurrentAssets` | micro-entity |
| current_assets | 24130 | GBP | 2024-03-31 | 2024-12-20 | filed | no | `core:CurrentAssets` | micro-entity |
| equity | 13803 | GBP | 2024-03-31 | 2024-12-20 | filed | no | `core:Equity` | micro-entity |
| equity | 13803 | GBP | 2024-03-31 | 2025-12-19 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 1556 | GBP | 2024-03-31 | 2024-12-20 | filed | no | `core:FixedAssets` | micro-entity |
| fixed_assets | 1556 | GBP | 2024-03-31 | 2025-12-19 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | 13803 | GBP | 2024-03-31 | 2025-12-19 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_assets | 13803 | GBP | 2024-03-31 | 2024-12-20 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 13497 | GBP | 2024-03-31 | 2025-12-19 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 13497 | GBP | 2024-03-31 | 2024-12-20 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 15053 | GBP | 2024-03-31 | 2025-12-19 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 15053 | GBP | 2024-03-31 | 2024-12-20 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | xbrli:pure | 2023-03-31 | 2024-12-20 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 14266 | GBP | 2023-03-31 | 2024-12-20 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 37178 | GBP | 2023-03-31 | 2024-12-20 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 23903 | GBP | 2023-03-31 | 2024-12-20 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 2649 | GBP | 2023-03-31 | 2024-12-20 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | 23903 | GBP | 2023-03-31 | 2024-12-20 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 22912 | GBP | 2023-03-31 | 2024-12-20 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 25561 | GBP | 2023-03-31 | 2024-12-20 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._
