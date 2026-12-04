# Ingest spot-check

- database: `data/engine.db`
- latest run: `20261204T025509Z-ddcd5bdc`
- companies in store: 65800; sampled: 10 (deterministic stride)

Every figure below is a filed observation citing its source document's period end and filed date; `current = no` marks superseded observations retained for the restatement record.

## WEST YORKSHIRE SOCIETY OF ARCHITECTS (`gb:00021805`)

- registration: `00021805` (GB), status active, incorporated 1885-11-14
- classification: ['71111'] (sic_2007)
- records: 23 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 136 filings, 0 events, 3 source documents

_No figures persisted for this company._

_No coverage facts for the latest run._

## PETER BAXTER ASSOCIATES LIMITED (`gb:03028997`)

- registration: `03028997` (GB), status active, incorporated 1995-03-03
- classification: ['71122'] (sic_2007)
- records: 5 officers, 1 beneficial owners, 0 ownership statements, 3 security interests, 82 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 7 | xbrli:pure | 2026-03-31 | 2026-09-01 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 147027 | GBP | 2026-03-31 | 2026-09-01 | filed | yes | `ns5:CashBankOnHand` | total-exemption-full |
| current_assets | 219762 | GBP | 2026-03-31 | 2026-09-01 | filed | yes | `ns5:CurrentAssets` | total-exemption-full |
| debtors | 72735 | GBP | 2026-03-31 | 2026-09-01 | filed | yes | `ns5:Debtors` | total-exemption-full |
| debtors `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear', 'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments'}` | 72735 | GBP | 2026-03-31 | 2026-09-01 | filed | yes | `ns5:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RevaluationReserve'}` | 30900 | GBP | 2026-03-31 | 2026-09-01 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 205439 | GBP | 2026-03-31 | 2026-09-01 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity | 237339 | GBP | 2026-03-31 | 2026-09-01 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1000 | GBP | 2026-03-31 | 2026-09-01 | filed | yes | `ns5:Equity` | total-exemption-full |
| net_assets | 237339 | GBP | 2026-03-31 | 2026-09-01 | filed | yes | `ns5:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 120418 | GBP | 2026-03-31 | 2026-09-01 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 245322 | GBP | 2026-03-31 | 2026-09-01 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 5 | xbrli:pure | 2025-03-31 | 2025-06-26 | filed | no | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 5 | xbrli:pure | 2025-03-31 | 2026-09-01 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 93500 | GBP | 2025-03-31 | 2026-09-01 | filed | yes | `ns5:CashBankOnHand` | total-exemption-full |
| cash | 93500 | GBP | 2025-03-31 | 2025-06-26 | filed | no | `ns5:CashBankOnHand` | total-exemption-full |
| current_assets | 248467 | GBP | 2025-03-31 | 2025-06-26 | filed | no | `ns5:CurrentAssets` | total-exemption-full |
| current_assets | 248467 | GBP | 2025-03-31 | 2026-09-01 | filed | yes | `ns5:CurrentAssets` | total-exemption-full |
| debtors | 154967 | GBP | 2025-03-31 | 2026-09-01 | filed | yes | `ns5:Debtors` | total-exemption-full |
| debtors `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear', 'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments'}` | 154967 | GBP | 2025-03-31 | 2026-09-01 | filed | yes | `ns5:Debtors` | total-exemption-full |
| debtors | 154967 | GBP | 2025-03-31 | 2025-06-26 | filed | no | `ns5:Debtors` | total-exemption-full |
| debtors `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear', 'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments'}` | 154967 | GBP | 2025-03-31 | 2025-06-26 | filed | no | `ns5:Debtors` | total-exemption-full |
| equity | 229098 | GBP | 2025-03-31 | 2025-06-26 | filed | no | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RevaluationReserve'}` | 30900 | GBP | 2025-03-31 | 2025-06-26 | filed | no | `ns5:Equity` | total-exemption-full |
| equity | 229098 | GBP | 2025-03-31 | 2026-09-01 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RevaluationReserve'}` | 30900 | GBP | 2025-03-31 | 2026-09-01 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 197198 | GBP | 2025-03-31 | 2025-06-26 | filed | no | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 197198 | GBP | 2025-03-31 | 2026-09-01 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1000 | GBP | 2025-03-31 | 2025-06-26 | filed | no | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1000 | GBP | 2025-03-31 | 2026-09-01 | filed | yes | `ns5:Equity` | total-exemption-full |
| net_assets | 229098 | GBP | 2025-03-31 | 2025-06-26 | filed | no | `ns5:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 229098 | GBP | 2025-03-31 | 2026-09-01 | filed | yes | `ns5:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 110685 | GBP | 2025-03-31 | 2025-06-26 | filed | no | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 110685 | GBP | 2025-03-31 | 2026-09-01 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 239006 | GBP | 2025-03-31 | 2025-06-26 | filed | no | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 239006 | GBP | 2025-03-31 | 2026-09-01 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 5 | xbrli:pure | 2024-03-31 | 2025-06-26 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 5 | xbrli:pure | 2024-03-31 | 2024-06-21 | filed | no | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 44854 | GBP | 2024-03-31 | 2024-06-21 | filed | no | `ns5:CashBankOnHand` | total-exemption-full |
| cash | 44854 | GBP | 2024-03-31 | 2025-06-26 | filed | yes | `ns5:CashBankOnHand` | total-exemption-full |
| current_assets | 131929 | GBP | 2024-03-31 | 2024-06-21 | filed | no | `ns5:CurrentAssets` | total-exemption-full |
| current_assets | 131929 | GBP | 2024-03-31 | 2025-06-26 | filed | yes | `ns5:CurrentAssets` | total-exemption-full |
| debtors | 87075 | GBP | 2024-03-31 | 2025-06-26 | filed | yes | `ns5:Debtors` | total-exemption-full |
| debtors | 87075 | GBP | 2024-03-31 | 2024-06-21 | filed | no | `ns5:Debtors` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 87075 | GBP | 2024-03-31 | 2024-06-21 | filed | no | `ns5:Debtors` | total-exemption-full |
| debtors `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear', 'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments'}` | 87075 | GBP | 2024-03-31 | 2025-06-26 | filed | yes | `ns5:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 138354 | GBP | 2024-03-31 | 2024-06-21 | filed | no | `ns5:Equity` | total-exemption-full |
| equity | 170254 | GBP | 2024-03-31 | 2025-06-26 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RevaluationReserve'}` | 30900 | GBP | 2024-03-31 | 2024-06-21 | filed | no | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1000 | GBP | 2024-03-31 | 2025-06-26 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity | 170254 | GBP | 2024-03-31 | 2024-06-21 | filed | no | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 138354 | GBP | 2024-03-31 | 2025-06-26 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RevaluationReserve'}` | 30900 | GBP | 2024-03-31 | 2025-06-26 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1000 | GBP | 2024-03-31 | 2024-06-21 | filed | no | `ns5:Equity` | total-exemption-full |
| net_assets | 170254 | GBP | 2024-03-31 | 2024-06-21 | filed | no | `ns5:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 170254 | GBP | 2024-03-31 | 2025-06-26 | filed | yes | `ns5:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 57765 | GBP | 2024-03-31 | 2024-06-21 | filed | no | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 57765 | GBP | 2024-03-31 | 2025-06-26 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 183755 | GBP | 2024-03-31 | 2024-06-21 | filed | no | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 183755 | GBP | 2024-03-31 | 2025-06-26 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 7 | xbrli:pure | 2023-03-31 | 2024-06-21 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 14470 | GBP | 2023-03-31 | 2024-06-21 | filed | yes | `ns5:CashBankOnHand` | total-exemption-full |
| current_assets | 82634 | GBP | 2023-03-31 | 2024-06-21 | filed | yes | `ns5:CurrentAssets` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 68164 | GBP | 2023-03-31 | 2024-06-21 | filed | yes | `ns5:Debtors` | total-exemption-full |
| debtors | 68164 | GBP | 2023-03-31 | 2024-06-21 | filed | yes | `ns5:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 94489 | GBP | 2023-03-31 | 2024-06-21 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1000 | GBP | 2023-03-31 | 2024-06-21 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity | 126389 | GBP | 2023-03-31 | 2024-06-21 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RevaluationReserve'}` | 30900 | GBP | 2023-03-31 | 2024-06-21 | filed | yes | `ns5:Equity` | total-exemption-full |
| net_assets | 126389 | GBP | 2023-03-31 | 2024-06-21 | filed | yes | `ns5:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 22658 | GBP | 2023-03-31 | 2024-06-21 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 138091 | GBP | 2023-03-31 | 2024-06-21 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |

_No coverage facts for the latest run._

## (IPC) INDUSTRIAL POWER COOLING LIMITED (`gb:03792602`)

- registration: `03792602` (GB), status active, incorporated 1999-06-21
- classification: ['71121', '71122', '72190'] (sic_2007)
- records: 8 officers, 3 beneficial owners, 0 ownership statements, 0 security interests, 114 filings, 1 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 0.01 | xbrli:pure | 2024-12-31 | 2025-09-30 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 103259 | GBP | 2024-12-31 | 2025-09-30 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 673329 | GBP | 2024-12-31 | 2025-09-30 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 563540 | GBP | 2024-12-31 | 2025-09-30 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 3896 | GBP | 2024-12-31 | 2025-09-30 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | 563540 | GBP | 2024-12-31 | 2025-09-30 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 570070 | GBP | 2024-12-31 | 2025-09-30 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 573966 | GBP | 2024-12-31 | 2025-09-30 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | xbrli:pure | 2023-12-31 | 2024-09-27 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 0.01 | xbrli:pure | 2023-12-31 | 2025-09-30 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| cash | 87399 | GBP | 2023-12-31 | 2024-09-27 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_after_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'Non-currentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 20635 | GBP | 2023-12-31 | 2024-09-27 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 75410 | GBP | 2023-12-31 | 2025-09-30 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 75410 | GBP | 2023-12-31 | 2024-09-27 | filed | no | `core:Creditors` | total-exemption-full |
| current_assets | 581388 | GBP | 2023-12-31 | 2024-09-27 | filed | no | `core:CurrentAssets` | total-exemption-full |
| current_assets | 581388 | GBP | 2023-12-31 | 2025-09-30 | filed | yes | `core:CurrentAssets` | micro-entity |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 493989 | GBP | 2023-12-31 | 2024-09-27 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors | 493989 | GBP | 2023-12-31 | 2024-09-27 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 45 | GBP | 2023-12-31 | 2024-09-27 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'CapitalRedemptionReserve'}` | 155 | GBP | 2023-12-31 | 2024-09-27 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 488689 | GBP | 2023-12-31 | 2024-09-27 | filed | no | `core:Equity` | total-exemption-full |
| equity | 489474 | GBP | 2023-12-31 | 2025-09-30 | filed | yes | `core:Equity` | micro-entity |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 488489 | GBP | 2023-12-31 | 2024-09-27 | filed | yes | `core:Equity` | total-exemption-full |
| fixed_assets | 4131 | GBP | 2023-12-31 | 2025-09-30 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | 489474 | GBP | 2023-12-31 | 2025-09-30 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_assets | 488689 | GBP | 2023-12-31 | 2024-09-27 | filed | no | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 505978 | GBP | 2023-12-31 | 2025-09-30 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 505978 | GBP | 2023-12-31 | 2024-09-27 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 510109 | GBP | 2023-12-31 | 2024-09-27 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 510109 | GBP | 2023-12-31 | 2025-09-30 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | xbrli:pure | 2022-12-31 | 2024-09-27 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2022-12-31 | 2023-09-28 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 117829 | GBP | 2022-12-31 | 2023-09-28 | filed | no | `core:CashBankOnHand` | total-exemption-full |
| cash | 117829 | GBP | 2022-12-31 | 2024-09-27 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_after_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'Non-currentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 30630 | GBP | 2022-12-31 | 2024-09-27 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_after_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'Non-currentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 30630 | GBP | 2022-12-31 | 2023-09-28 | filed | no | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 59644 | GBP | 2022-12-31 | 2024-09-27 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 59644 | GBP | 2022-12-31 | 2023-09-28 | filed | no | `core:Creditors` | total-exemption-full |
| current_assets | 638010 | GBP | 2022-12-31 | 2024-09-27 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| current_assets | 638010 | GBP | 2022-12-31 | 2023-09-28 | filed | no | `core:CurrentAssets` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 520181 | GBP | 2022-12-31 | 2023-09-28 | filed | no | `core:Debtors` | total-exemption-full |
| debtors | 520181 | GBP | 2022-12-31 | 2024-09-27 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors | 520181 | GBP | 2022-12-31 | 2023-09-28 | filed | no | `core:Debtors` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 520181 | GBP | 2022-12-31 | 2024-09-27 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 45 | GBP | 2022-12-31 | 2024-09-27 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 550146 | GBP | 2022-12-31 | 2023-09-28 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'CapitalRedemptionReserve'}` | 155 | GBP | 2022-12-31 | 2024-09-27 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 549946 | GBP | 2022-12-31 | 2024-09-27 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'CapitalRedemptionReserve'}` | 155 | GBP | 2022-12-31 | 2023-09-28 | filed | no | `core:Equity` | total-exemption-full |
| equity | 550146 | GBP | 2022-12-31 | 2024-09-27 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 549946 | GBP | 2022-12-31 | 2023-09-28 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 45 | GBP | 2022-12-31 | 2023-09-28 | filed | no | `core:Equity` | total-exemption-full |
| net_assets | 550146 | GBP | 2022-12-31 | 2023-09-28 | filed | no | `core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 550146 | GBP | 2022-12-31 | 2024-09-27 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 578366 | GBP | 2022-12-31 | 2023-09-28 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 578366 | GBP | 2022-12-31 | 2024-09-27 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 581341 | GBP | 2022-12-31 | 2023-09-28 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 581341 | GBP | 2022-12-31 | 2024-09-27 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2021-12-31 | 2023-09-28 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 146861 | GBP | 2021-12-31 | 2023-09-28 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_after_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'Non-currentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 40417 | GBP | 2021-12-31 | 2023-09-28 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 188100 | GBP | 2021-12-31 | 2023-09-28 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 689460 | GBP | 2021-12-31 | 2023-09-28 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 542599 | GBP | 2021-12-31 | 2023-09-28 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 542599 | GBP | 2021-12-31 | 2023-09-28 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 45 | GBP | 2021-12-31 | 2023-09-28 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 463956 | GBP | 2021-12-31 | 2023-09-28 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'CapitalRedemptionReserve'}` | 155 | GBP | 2021-12-31 | 2023-09-28 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 464156 | GBP | 2021-12-31 | 2023-09-28 | filed | yes | `core:Equity` | total-exemption-full |
| net_assets | 464156 | GBP | 2021-12-31 | 2023-09-28 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 501360 | GBP | 2021-12-31 | 2023-09-28 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 505327 | GBP | 2021-12-31 | 2023-09-28 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |

_No coverage facts for the latest run._

- event restatement @ 2025-09-30: `{"superseded_document_id": "gb:03792602:doc:D0882_lyvYuAxY56lrd7auGUNo9VG_h57mYKT_SvXtk", "restatements": [{"concept": "net_assets", "period_end": "2023-12-31", "old_value": "488689.0000", "new_value"`

## MBGR LIMITED (`gb:04524961`)

- registration: `04524961` (GB), status active, incorporated 2002-09-03
- classification: ['62090'] (sic_2007)
- records: 6 officers, 1 beneficial owners, 1 ownership statements, 0 security interests, 64 filings, 2 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 0 | xbrli:pure | 2025-09-30 | 2025-10-21 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets | 223.84 | GBP | 2025-09-30 | 2025-10-21 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| equity | 223.84 | GBP | 2025-09-30 | 2025-10-21 | filed | yes | `uk-core:Equity` | micro-entity |
| net_assets | 223.84 | GBP | 2025-09-30 | 2025-10-21 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 223.84 | GBP | 2025-09-30 | 2025-10-21 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 223.84 | GBP | 2025-09-30 | 2025-10-21 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 0 | iso4217:GBP | 2024-09-30 | 2025-06-12 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | dormant |
| average_employees | 0 | xbrli:pure | 2024-09-30 | 2025-10-21 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 0 | GBP | 2024-09-30 | 2025-06-12 | filed | yes | `core:Creditors` | dormant |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 0 | GBP | 2024-09-30 | 2025-06-12 | filed | yes | `core:Creditors` | dormant |
| current_assets | 204 | GBP | 2024-09-30 | 2025-10-21 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| current_assets | 202 | GBP | 2024-09-30 | 2025-06-12 | filed | no | `core:CurrentAssets` | dormant |
| equity | 204 | GBP | 2024-09-30 | 2025-06-12 | filed | no | `core:Equity` | dormant |
| equity | 204 | GBP | 2024-09-30 | 2025-10-21 | filed | yes | `uk-core:Equity` | micro-entity |
| fixed_assets | 0 | GBP | 2024-09-30 | 2025-06-12 | filed | yes | `core:FixedAssets` | dormant |
| net_assets | 204 | GBP | 2024-09-30 | 2025-06-12 | filed | no | `core:NetAssetsLiabilities` | dormant |
| net_assets | 204 | GBP | 2024-09-30 | 2025-10-21 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 204 | GBP | 2024-09-30 | 2025-10-21 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 202 | GBP | 2024-09-30 | 2025-06-12 | filed | no | `core:NetCurrentAssetsLiabilities` | dormant |
| total_assets_less_current_liabilities | 204 | GBP | 2024-09-30 | 2025-06-12 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | dormant |
| total_assets_less_current_liabilities | 204 | GBP | 2024-09-30 | 2025-10-21 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 0 | iso4217:GBP | 2023-09-30 | 2023-11-01 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | dormant |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 0 | GBP | 2023-09-30 | 2023-11-01 | filed | no | `core:Creditors` | dormant |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 0 | GBP | 2023-09-30 | 2025-06-12 | filed | yes | `core:Creditors` | dormant |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 0 | GBP | 2023-09-30 | 2023-11-01 | filed | no | `core:Creditors` | dormant |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 0 | GBP | 2023-09-30 | 2025-06-12 | filed | yes | `core:Creditors` | dormant |
| current_assets | 1353 | GBP | 2023-09-30 | 2025-06-12 | filed | yes | `core:CurrentAssets` | dormant |
| current_assets | 1353 | GBP | 2023-09-30 | 2023-11-01 | filed | no | `core:CurrentAssets` | dormant |
| equity | 1353 | GBP | 2023-09-30 | 2023-11-01 | filed | no | `core:Equity` | dormant |
| equity | 1355 | GBP | 2023-09-30 | 2025-06-12 | filed | yes | `core:Equity` | dormant |
| fixed_assets | 0 | GBP | 2023-09-30 | 2023-11-01 | filed | no | `core:FixedAssets` | dormant |
| fixed_assets | 0 | GBP | 2023-09-30 | 2025-06-12 | filed | yes | `core:FixedAssets` | dormant |
| net_assets | 1355 | GBP | 2023-09-30 | 2025-06-12 | filed | yes | `core:NetAssetsLiabilities` | dormant |
| net_assets | 1353 | GBP | 2023-09-30 | 2023-11-01 | filed | no | `core:NetAssetsLiabilities` | dormant |
| net_current_assets | 1353 | GBP | 2023-09-30 | 2023-11-01 | filed | no | `core:NetCurrentAssetsLiabilities` | dormant |
| net_current_assets | 1353 | GBP | 2023-09-30 | 2025-06-12 | filed | yes | `core:NetCurrentAssetsLiabilities` | dormant |
| total_assets_less_current_liabilities | 1353 | GBP | 2023-09-30 | 2023-11-01 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | dormant |
| total_assets_less_current_liabilities | 1355 | GBP | 2023-09-30 | 2025-06-12 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | dormant |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 0 | GBP | 2022-09-30 | 2023-11-01 | filed | yes | `core:Creditors` | dormant |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 0 | GBP | 2022-09-30 | 2023-11-01 | filed | yes | `core:Creditors` | dormant |
| current_assets | 1353 | GBP | 2022-09-30 | 2023-11-01 | filed | yes | `core:CurrentAssets` | dormant |
| equity | 1353 | GBP | 2022-09-30 | 2023-11-01 | filed | yes | `core:Equity` | dormant |
| fixed_assets | 0 | GBP | 2022-09-30 | 2023-11-01 | filed | yes | `core:FixedAssets` | dormant |
| net_assets | 1353 | GBP | 2022-09-30 | 2023-11-01 | filed | yes | `core:NetAssetsLiabilities` | dormant |
| net_current_assets | 1353 | GBP | 2022-09-30 | 2023-11-01 | filed | yes | `core:NetCurrentAssetsLiabilities` | dormant |
| total_assets_less_current_liabilities | 1353 | GBP | 2022-09-30 | 2023-11-01 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | dormant |

_No coverage facts for the latest run._

- event restatement @ 2025-06-12: `{"superseded_document_id": "gb:04524961:doc:mzbGeWlHc2hVh6DnMa4hajpoysuKu8C19bPgl1ZIm5I", "restatements": [{"concept": "total_assets_less_current_liabilities", "period_end": "2023-09-30", "old_value":`
- event restatement @ 2025-10-21: `{"superseded_document_id": "gb:04524961:doc:jFqOT0j1gBGAw8ZnG8OVFSnqSwFukqyYAGqys2zapF8", "restatements": [{"concept": "current_assets", "period_end": "2024-09-30", "old_value": "202.0000", "new_value`

## AER SUPPORT LIMITED (`gb:05269766`)

- registration: `05269766` (GB), status active, incorporated 2004-10-26
- classification: ['62090'] (sic_2007)
- records: 4 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 67 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 0 | xbrli:pure | 2025-10-31 | 2026-08-24 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets | 16782 | GBP | 2025-10-31 | 2026-08-24 | filed | yes | `frs-core:CurrentAssets` | micro-entity |
| equity | 5469 | GBP | 2025-10-31 | 2026-08-24 | filed | yes | `frs-core:Equity` | micro-entity |
| fixed_assets | 353 | GBP | 2025-10-31 | 2026-08-24 | filed | yes | `frs-core:FixedAssets` | micro-entity |
| net_assets | 5469 | GBP | 2025-10-31 | 2026-08-24 | filed | yes | `frs-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 8499 | GBP | 2025-10-31 | 2026-08-24 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 8852 | GBP | 2025-10-31 | 2026-08-24 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | xbrli:pure | 2024-10-31 | 2026-08-24 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 1 | xbrli:pure | 2024-10-31 | 2025-07-29 | filed | no | `frs-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets | 15263 | GBP | 2024-10-31 | 2025-07-29 | filed | no | `frs-core:CurrentAssets` | micro-entity |
| current_assets | 15263 | GBP | 2024-10-31 | 2026-08-24 | filed | yes | `frs-core:CurrentAssets` | micro-entity |
| equity | 174 | GBP | 2024-10-31 | 2025-07-29 | filed | no | `frs-core:Equity` | micro-entity |
| equity | 174 | GBP | 2024-10-31 | 2026-08-24 | filed | yes | `frs-core:Equity` | micro-entity |
| fixed_assets | 65 | GBP | 2024-10-31 | 2026-08-24 | filed | yes | `frs-core:FixedAssets` | micro-entity |
| fixed_assets | 65 | GBP | 2024-10-31 | 2025-07-29 | filed | no | `frs-core:FixedAssets` | micro-entity |
| net_assets | 174 | GBP | 2024-10-31 | 2025-07-29 | filed | no | `frs-core:NetAssetsLiabilities` | micro-entity |
| net_assets | 174 | GBP | 2024-10-31 | 2026-08-24 | filed | yes | `frs-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 8130 | GBP | 2024-10-31 | 2025-07-29 | filed | no | `frs-core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 8130 | GBP | 2024-10-31 | 2026-08-24 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 8195 | GBP | 2024-10-31 | 2025-07-29 | filed | no | `frs-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 8195 | GBP | 2024-10-31 | 2026-08-24 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 2 | xbrli:pure | 2023-10-31 | 2025-07-29 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 2 | xbrli:pure | 2023-10-31 | 2024-07-30 | filed | no | `frs-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets | 27859 | GBP | 2023-10-31 | 2025-07-29 | filed | yes | `frs-core:CurrentAssets` | micro-entity |
| current_assets | 27859 | GBP | 2023-10-31 | 2024-07-30 | filed | no | `frs-core:CurrentAssets` | micro-entity |
| equity | 111 | GBP | 2023-10-31 | 2024-07-30 | filed | no | `frs-core:Equity` | micro-entity |
| equity | 111 | GBP | 2023-10-31 | 2025-07-29 | filed | yes | `frs-core:Equity` | micro-entity |
| fixed_assets | 86 | GBP | 2023-10-31 | 2024-07-30 | filed | no | `frs-core:FixedAssets` | micro-entity |
| fixed_assets | 86 | GBP | 2023-10-31 | 2025-07-29 | filed | yes | `frs-core:FixedAssets` | micro-entity |
| net_assets | 111 | GBP | 2023-10-31 | 2025-07-29 | filed | yes | `frs-core:NetAssetsLiabilities` | micro-entity |
| net_assets | 111 | GBP | 2023-10-31 | 2024-07-30 | filed | no | `frs-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 14286 | GBP | 2023-10-31 | 2024-07-30 | filed | no | `frs-core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 14286 | GBP | 2023-10-31 | 2025-07-29 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 14372 | GBP | 2023-10-31 | 2025-07-29 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 14372 | GBP | 2023-10-31 | 2024-07-30 | filed | no | `frs-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 2 | xbrli:pure | 2022-10-31 | 2024-07-30 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets | 26580 | GBP | 2022-10-31 | 2024-07-30 | filed | yes | `frs-core:CurrentAssets` | micro-entity |
| equity | 100 | GBP | 2022-10-31 | 2024-07-30 | filed | yes | `frs-core:Equity` | micro-entity |
| fixed_assets | 94 | GBP | 2022-10-31 | 2024-07-30 | filed | yes | `frs-core:FixedAssets` | micro-entity |
| net_assets | 100 | GBP | 2022-10-31 | 2024-07-30 | filed | yes | `frs-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 17731 | GBP | 2022-10-31 | 2024-07-30 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 17825 | GBP | 2022-10-31 | 2024-07-30 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._

## APOCRYPHA LIMITED (`gb:05983905`)

- registration: `05983905` (GB), status active, incorporated 2006-10-31
- classification: ['62012', '62020'] (sic_2007)
- records: 2 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 41 filings, 1 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 1 | iso4217:GBP | 2025-10-31 | 2026-07-26 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| equity | 100 | GBP | 2025-10-31 | 2026-07-26 | filed | yes | `uk-core:Equity` | micro-entity |
| net_assets | 100 | GBP | 2025-10-31 | 2026-07-26 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 100 | GBP | 2025-10-31 | 2026-07-26 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | iso4217:GBP | 2024-10-31 | 2026-07-26 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 1 | iso4217:GBP | 2024-10-31 | 2025-07-20 | filed | no | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| equity | 100 | GBP | 2024-10-31 | 2026-07-26 | filed | yes | `uk-core:Equity` | micro-entity |
| equity | 100 | GBP | 2024-10-31 | 2025-07-20 | filed | no | `uk-core:Equity` | micro-entity |
| net_assets | 100 | GBP | 2024-10-31 | 2026-07-26 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_assets | 100 | GBP | 2024-10-31 | 2025-07-20 | filed | no | `uk-core:NetAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 100 | GBP | 2024-10-31 | 2026-07-26 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 100 | GBP | 2024-10-31 | 2025-07-20 | filed | no | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | iso4217:GBP | 2023-10-31 | 2025-07-20 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 1 | iso4217:GBP | 2023-10-31 | 2024-06-24 | filed | no | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 0 | GBP | 2023-10-31 | 2024-06-24 | filed | yes | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 0 | GBP | 2023-10-31 | 2024-06-24 | filed | yes | `uk-core:Creditors` | micro-entity |
| equity | 2680 | GBP | 2023-10-31 | 2024-06-24 | filed | no | `uk-core:Equity` | micro-entity |
| equity | 100 | GBP | 2023-10-31 | 2025-07-20 | filed | yes | `uk-core:Equity` | micro-entity |
| net_assets | 100 | GBP | 2023-10-31 | 2025-07-20 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_assets | 2680 | GBP | 2023-10-31 | 2024-06-24 | filed | no | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 0 | GBP | 2023-10-31 | 2024-06-24 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 100 | GBP | 2023-10-31 | 2024-06-24 | filed | no | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 100 | GBP | 2023-10-31 | 2025-07-20 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | iso4217:GBP | 2022-10-31 | 2024-06-24 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 0 | GBP | 2022-10-31 | 2024-06-24 | filed | yes | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 0 | GBP | 2022-10-31 | 2024-06-24 | filed | yes | `uk-core:Creditors` | micro-entity |
| equity | 2250 | GBP | 2022-10-31 | 2024-06-24 | filed | yes | `uk-core:Equity` | micro-entity |
| net_assets | 2250 | GBP | 2022-10-31 | 2024-06-24 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 0 | GBP | 2022-10-31 | 2024-06-24 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 100 | GBP | 2022-10-31 | 2024-06-24 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._

- event restatement @ 2025-07-20: `{"superseded_document_id": "gb:05983905:doc:3xRU1yRVn8sY-lO7jA0i22gg62Yqj0SIuLH8AKD7UJs", "restatements": [{"concept": "net_assets", "period_end": "2023-10-31", "old_value": "2680.0000", "new_value": `

## LANLINK LIMITED (`gb:06544857`)

- registration: `06544857` (GB), status active, incorporated 2008-03-26
- classification: ['62020'] (sic_2007)
- records: 2 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 38 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 1 | xbrli:pure | 2025-03-31 | 2026-03-20 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 2 | GBP | 2025-03-31 | 2026-03-20 | filed | yes | `frs-core:CashBankOnHand` | total-exemption-full |
| current_assets | 112415 | GBP | 2025-03-31 | 2026-03-20 | filed | yes | `frs-core:CurrentAssets` | total-exemption-full |
| debtors | 112413 | GBP | 2025-03-31 | 2026-03-20 | filed | yes | `frs-core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 81942 | GBP | 2025-03-31 | 2026-03-20 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 4 | GBP | 2025-03-31 | 2026-03-20 | filed | yes | `frs-core:Equity` | total-exemption-full |
| net_assets | 81946 | GBP | 2025-03-31 | 2026-03-20 | filed | yes | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 81946 | GBP | 2025-03-31 | 2026-03-20 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 81946 | GBP | 2025-03-31 | 2026-03-20 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2024-03-31 | 2026-03-20 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2024-03-31 | 2025-03-31 | filed | no | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 2 | GBP | 2024-03-31 | 2026-03-20 | filed | yes | `frs-core:CashBankOnHand` | total-exemption-full |
| cash | 2 | GBP | 2024-03-31 | 2025-03-31 | filed | no | `frs-core:CashBankOnHand` | total-exemption-full |
| current_assets | 108824 | GBP | 2024-03-31 | 2025-03-31 | filed | no | `frs-core:CurrentAssets` | total-exemption-full |
| current_assets | 108824 | GBP | 2024-03-31 | 2026-03-20 | filed | yes | `frs-core:CurrentAssets` | total-exemption-full |
| debtors | 108822 | GBP | 2024-03-31 | 2025-03-31 | filed | no | `frs-core:Debtors` | total-exemption-full |
| debtors | 108822 | GBP | 2024-03-31 | 2026-03-20 | filed | yes | `frs-core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 4 | GBP | 2024-03-31 | 2026-03-20 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 80736 | GBP | 2024-03-31 | 2025-03-31 | filed | no | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 4 | GBP | 2024-03-31 | 2025-03-31 | filed | no | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 80736 | GBP | 2024-03-31 | 2026-03-20 | filed | yes | `frs-core:Equity` | total-exemption-full |
| net_assets | 80740 | GBP | 2024-03-31 | 2026-03-20 | filed | yes | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 80740 | GBP | 2024-03-31 | 2025-03-31 | filed | no | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 80740 | GBP | 2024-03-31 | 2026-03-20 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 80740 | GBP | 2024-03-31 | 2025-03-31 | filed | no | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 80740 | GBP | 2024-03-31 | 2025-03-31 | filed | no | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 80740 | GBP | 2024-03-31 | 2026-03-20 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2023-03-31 | 2025-03-31 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2023-03-31 | 2023-12-21 | filed | no | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 1 | GBP | 2023-03-31 | 2025-03-31 | filed | yes | `frs-core:CashBankOnHand` | total-exemption-full |
| cash | 1 | GBP | 2023-03-31 | 2023-12-21 | filed | no | `frs-core:CashBankOnHand` | total-exemption-full |
| current_assets | 91088 | GBP | 2023-03-31 | 2023-12-21 | filed | no | `frs-core:CurrentAssets` | total-exemption-full |
| current_assets | 91088 | GBP | 2023-03-31 | 2025-03-31 | filed | yes | `frs-core:CurrentAssets` | total-exemption-full |
| debtors | 91087 | GBP | 2023-03-31 | 2025-03-31 | filed | yes | `frs-core:Debtors` | total-exemption-full |
| debtors | 91087 | GBP | 2023-03-31 | 2023-12-21 | filed | no | `frs-core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 90460 | GBP | 2023-03-31 | 2025-03-31 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 4 | GBP | 2023-03-31 | 2023-12-21 | filed | no | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 4 | GBP | 2023-03-31 | 2025-03-31 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 90460 | GBP | 2023-03-31 | 2023-12-21 | filed | no | `frs-core:Equity` | total-exemption-full |
| net_assets | 90464 | GBP | 2023-03-31 | 2025-03-31 | filed | yes | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 90464 | GBP | 2023-03-31 | 2023-12-21 | filed | no | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 90464 | GBP | 2023-03-31 | 2025-03-31 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 90464 | GBP | 2023-03-31 | 2023-12-21 | filed | no | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 90464 | GBP | 2023-03-31 | 2025-03-31 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 90464 | GBP | 2023-03-31 | 2023-12-21 | filed | no | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2022-03-31 | 2023-12-21 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 5 | GBP | 2022-03-31 | 2023-12-21 | filed | yes | `frs-core:CashBankOnHand` | total-exemption-full |
| current_assets | 100788 | GBP | 2022-03-31 | 2023-12-21 | filed | yes | `frs-core:CurrentAssets` | total-exemption-full |
| debtors | 100783 | GBP | 2022-03-31 | 2023-12-21 | filed | yes | `frs-core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 4 | GBP | 2022-03-31 | 2023-12-21 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 99571 | GBP | 2022-03-31 | 2023-12-21 | filed | yes | `frs-core:Equity` | total-exemption-full |
| net_assets | 99575 | GBP | 2022-03-31 | 2023-12-21 | filed | yes | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 99575 | GBP | 2022-03-31 | 2023-12-21 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 99575 | GBP | 2022-03-31 | 2023-12-21 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |

_No coverage facts for the latest run._

## WEST FIELDS CONSULTING LTD (`gb:07034050`)

- registration: `07034050` (GB), status active, incorporated 2009-09-29
- classification: ['62020'] (sic_2007)
- records: 2 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 39 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 2 | xbrli:pure | 2025-09-30 | 2025-12-24 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets | 101965 | GBP | 2025-09-30 | 2025-12-24 | filed | yes | `ns5:CurrentAssets` | micro-entity |
| equity | 63894 | GBP | 2025-09-30 | 2025-12-24 | filed | yes | `ns5:Equity` | micro-entity |
| fixed_assets | 11198 | GBP | 2025-09-30 | 2025-12-24 | filed | yes | `ns5:FixedAssets` | micro-entity |
| net_current_assets | 52696 | GBP | 2025-09-30 | 2025-12-24 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 63894 | GBP | 2025-09-30 | 2025-12-24 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 2 | xbrli:pure | 2024-09-30 | 2025-01-08 | filed | no | `ns5:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 2 | xbrli:pure | 2024-09-30 | 2025-12-24 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets | 120965 | GBP | 2024-09-30 | 2025-01-08 | filed | no | `ns5:CurrentAssets` | micro-entity |
| current_assets | 120965 | GBP | 2024-09-30 | 2025-12-24 | filed | yes | `ns5:CurrentAssets` | micro-entity |
| equity | 64981 | GBP | 2024-09-30 | 2025-01-08 | filed | no | `ns5:Equity` | micro-entity |
| equity | 64981 | GBP | 2024-09-30 | 2025-12-24 | filed | yes | `ns5:Equity` | micro-entity |
| fixed_assets | 9857 | GBP | 2024-09-30 | 2025-12-24 | filed | yes | `ns5:FixedAssets` | micro-entity |
| fixed_assets | 9857 | GBP | 2024-09-30 | 2025-01-08 | filed | no | `ns5:FixedAssets` | micro-entity |
| net_current_assets | 55124 | GBP | 2024-09-30 | 2025-12-24 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 55124 | GBP | 2024-09-30 | 2025-01-08 | filed | no | `ns5:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 64981 | GBP | 2024-09-30 | 2025-01-08 | filed | no | `ns5:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 64981 | GBP | 2024-09-30 | 2025-12-24 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | xbrli:pure | 2023-09-30 | 2025-01-08 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 1 | xbrli:pure | 2023-09-30 | 2024-06-29 | filed | no | `ns5:AverageNumberEmployeesDuringPeriod` | unaudited-abridged |
| cash | 26195 | GBP | 2023-09-30 | 2024-06-29 | filed | yes | `ns5:CashBankOnHand` | unaudited-abridged |
| current_assets | 42277 | GBP | 2023-09-30 | 2025-01-08 | filed | yes | `ns5:CurrentAssets` | micro-entity |
| current_assets | 42277 | GBP | 2023-09-30 | 2024-06-29 | filed | no | `ns5:CurrentAssets` | unaudited-abridged |
| debtors | 16082 | GBP | 2023-09-30 | 2024-06-29 | filed | yes | `ns5:Debtors` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 2 | GBP | 2023-09-30 | 2024-06-29 | filed | yes | `ns5:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 23235 | GBP | 2023-09-30 | 2024-06-29 | filed | yes | `ns5:Equity` | unaudited-abridged |
| equity | 23237 | GBP | 2023-09-30 | 2024-06-29 | filed | no | `ns5:Equity` | unaudited-abridged |
| equity | 23237 | GBP | 2023-09-30 | 2025-01-08 | filed | yes | `ns5:Equity` | micro-entity |
| fixed_assets | 13929 | GBP | 2023-09-30 | 2025-01-08 | filed | yes | `ns5:FixedAssets` | micro-entity |
| net_current_assets | 9308 | GBP | 2023-09-30 | 2024-06-29 | filed | no | `ns5:NetCurrentAssetsLiabilities` | unaudited-abridged |
| net_current_assets | 9308 | GBP | 2023-09-30 | 2025-01-08 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 23237 | GBP | 2023-09-30 | 2025-01-08 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 23237 | GBP | 2023-09-30 | 2024-06-29 | filed | no | `ns5:TotalAssetsLessCurrentLiabilities` | unaudited-abridged |
| average_employees | 1 | xbrli:pure | 2022-09-30 | 2024-06-29 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | unaudited-abridged |
| cash | 41475 | GBP | 2022-09-30 | 2024-06-29 | filed | yes | `ns5:CashBankOnHand` | unaudited-abridged |
| current_assets | 67293 | GBP | 2022-09-30 | 2024-06-29 | filed | yes | `ns5:CurrentAssets` | unaudited-abridged |
| debtors | 25818 | GBP | 2022-09-30 | 2024-06-29 | filed | yes | `ns5:Debtors` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 55554 | GBP | 2022-09-30 | 2024-06-29 | filed | yes | `ns5:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 2 | GBP | 2022-09-30 | 2024-06-29 | filed | yes | `ns5:Equity` | unaudited-abridged |
| equity | 55556 | GBP | 2022-09-30 | 2024-06-29 | filed | yes | `ns5:Equity` | unaudited-abridged |
| net_current_assets | 37622 | GBP | 2022-09-30 | 2024-06-29 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | unaudited-abridged |
| total_assets_less_current_liabilities | 55556 | GBP | 2022-09-30 | 2024-06-29 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | unaudited-abridged |

_No coverage facts for the latest run._

## SANDGATE SYSTEMS LIMITED (`gb:07442104`)

- registration: `07442104` (GB), status active, incorporated 2010-11-17
- classification: ['62020'] (sic_2007)
- records: 18 officers, 4 beneficial owners, 0 ownership statements, 0 security interests, 95 filings, 0 events, 3 source documents

_No figures persisted for this company._

_No coverage facts for the latest run._

## AG ARCHITECTURE LIMITED (`gb:07802907`)

- registration: `07802907` (GB), status active, incorporated 2011-10-10
- classification: ['71111'] (sic_2007)
- records: 1 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 31 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 2 | iso4217:GBP | 2026-10-31 | 2026-11-18 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 3407 | GBP | 2026-10-31 | 2026-11-18 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 5309 | GBP | 2026-10-31 | 2026-11-18 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| equity | 3826 | GBP | 2026-10-31 | 2026-11-18 | filed | yes | `uk-core:Equity` | micro-entity |
| fixed_assets | 1924 | GBP | 2026-10-31 | 2026-11-18 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| net_assets | 3826 | GBP | 2026-10-31 | 2026-11-18 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 1902 | GBP | 2026-10-31 | 2026-11-18 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 3826 | GBP | 2026-10-31 | 2026-11-18 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 2 | iso4217:GBP | 2025-10-31 | 2025-11-21 | filed | no | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 2 | iso4217:GBP | 2025-10-31 | 2026-11-18 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 2452 | GBP | 2025-10-31 | 2025-11-21 | filed | no | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 2452 | GBP | 2025-10-31 | 2026-11-18 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 2554 | GBP | 2025-10-31 | 2025-11-21 | filed | no | `uk-core:CurrentAssets` | micro-entity |
| current_assets | 2554 | GBP | 2025-10-31 | 2026-11-18 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| equity | 2193 | GBP | 2025-10-31 | 2025-11-21 | filed | no | `uk-core:Equity` | micro-entity |
| equity | 2193 | GBP | 2025-10-31 | 2026-11-18 | filed | yes | `uk-core:Equity` | micro-entity |
| fixed_assets | 2091 | GBP | 2025-10-31 | 2025-11-21 | filed | no | `uk-core:FixedAssets` | micro-entity |
| fixed_assets | 2091 | GBP | 2025-10-31 | 2026-11-18 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| net_assets | 2193 | GBP | 2025-10-31 | 2026-11-18 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_assets | 2193 | GBP | 2025-10-31 | 2025-11-21 | filed | no | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 102 | GBP | 2025-10-31 | 2026-11-18 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 102 | GBP | 2025-10-31 | 2025-11-21 | filed | no | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 2193 | GBP | 2025-10-31 | 2026-11-18 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 2193 | GBP | 2025-10-31 | 2025-11-21 | filed | no | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 2 | iso4217:GBP | 2024-10-31 | 2024-12-04 | filed | no | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 2 | iso4217:GBP | 2024-10-31 | 2025-11-21 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 12327 | GBP | 2024-10-31 | 2025-11-21 | filed | yes | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 12327 | GBP | 2024-10-31 | 2024-12-04 | filed | no | `uk-core:Creditors` | micro-entity |
| current_assets | 12456 | GBP | 2024-10-31 | 2024-12-04 | filed | no | `uk-core:CurrentAssets` | micro-entity |
| current_assets | 12456 | GBP | 2024-10-31 | 2025-11-21 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| equity | 2402 | GBP | 2024-10-31 | 2025-11-21 | filed | yes | `uk-core:Equity` | micro-entity |
| equity | 2402 | GBP | 2024-10-31 | 2024-12-04 | filed | no | `uk-core:Equity` | micro-entity |
| fixed_assets | 2273 | GBP | 2024-10-31 | 2025-11-21 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| fixed_assets | 2273 | GBP | 2024-10-31 | 2024-12-04 | filed | no | `uk-core:FixedAssets` | micro-entity |
| net_assets | 2402 | GBP | 2024-10-31 | 2024-12-04 | filed | no | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_assets | 2402 | GBP | 2024-10-31 | 2025-11-21 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 129 | GBP | 2024-10-31 | 2025-11-21 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 129 | GBP | 2024-10-31 | 2024-12-04 | filed | no | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 2402 | GBP | 2024-10-31 | 2025-11-21 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 2402 | GBP | 2024-10-31 | 2024-12-04 | filed | no | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 2 | iso4217:GBP | 2023-10-31 | 2024-12-04 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 9979 | GBP | 2023-10-31 | 2024-12-04 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 828 | GBP | 2023-10-31 | 2024-12-04 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| equity | 6680 | GBP | 2023-10-31 | 2024-12-04 | filed | yes | `uk-core:Equity` | micro-entity |
| fixed_assets | 2471 | GBP | 2023-10-31 | 2024-12-04 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| net_assets | 6680 | GBP | 2023-10-31 | 2024-12-04 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 9151 | GBP | 2023-10-31 | 2024-12-04 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 6680 | GBP | 2023-10-31 | 2024-12-04 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._
