# Ingest spot-check

- database: `data/engine.db`
- latest run: `20261212T163811Z-58a9d40b`
- companies in store: 72200; sampled: 10 (deterministic stride)

Every figure below is a filed observation citing its source document's period end and filed date; `current = no` marks superseded observations retained for the restatement record.

## WEST YORKSHIRE SOCIETY OF ARCHITECTS (`gb:00021805`)

- registration: `00021805` (GB), status active, incorporated 1885-11-14
- classification: ['71111'] (sic_2007)
- records: 23 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 136 filings, 0 events, 3 source documents

_No figures persisted for this company._

_No coverage facts for the latest run._

## GWP ARCHITECTURE LIMITED (`gb:03113732`)

- registration: `03113732` (GB), status active, incorporated 1995-10-13
- classification: ['71129'] (sic_2007)
- records: 6 officers, 2 beneficial owners, 0 ownership statements, 2 security interests, 118 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 15 | xbrli:pure | 2025-04-30 | 2026-01-28 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 89633 | GBP | 2025-04-30 | 2026-01-28 | filed | yes | `ns5:CashBankOnHand` | total-exemption-full |
| current_assets | 313334 | GBP | 2025-04-30 | 2026-01-28 | filed | yes | `ns5:CurrentAssets` | total-exemption-full |
| debtors | 223701 | GBP | 2025-04-30 | 2026-01-28 | filed | yes | `ns5:Debtors` | total-exemption-full |
| debtors `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear', 'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments'}` | 223701 | GBP | 2025-04-30 | 2026-01-28 | filed | yes | `ns5:Debtors` | total-exemption-full |
| equity | 122549 | GBP | 2025-04-30 | 2026-01-28 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 800 | GBP | 2025-04-30 | 2026-01-28 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'CapitalRedemptionReserve'}` | 2200 | GBP | 2025-04-30 | 2026-01-28 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 119549 | GBP | 2025-04-30 | 2026-01-28 | filed | yes | `ns5:Equity` | total-exemption-full |
| net_assets | 122549 | GBP | 2025-04-30 | 2026-01-28 | filed | yes | `ns5:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 96978 | GBP | 2025-04-30 | 2026-01-28 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 165144 | GBP | 2025-04-30 | 2026-01-28 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 14 | xbrli:pure | 2024-04-30 | 2025-01-29 | filed | no | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 14 | xbrli:pure | 2024-04-30 | 2026-01-28 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 211332 | GBP | 2024-04-30 | 2026-01-28 | filed | yes | `ns5:CashBankOnHand` | total-exemption-full |
| cash | 211332 | GBP | 2024-04-30 | 2025-01-29 | filed | no | `ns5:CashBankOnHand` | total-exemption-full |
| current_assets | 446082 | GBP | 2024-04-30 | 2026-01-28 | filed | yes | `ns5:CurrentAssets` | total-exemption-full |
| current_assets | 446082 | GBP | 2024-04-30 | 2025-01-29 | filed | no | `ns5:CurrentAssets` | total-exemption-full |
| debtors `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear', 'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments'}` | 234750 | GBP | 2024-04-30 | 2026-01-28 | filed | yes | `ns5:Debtors` | total-exemption-full |
| debtors | 234750 | GBP | 2024-04-30 | 2026-01-28 | filed | yes | `ns5:Debtors` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 234750 | GBP | 2024-04-30 | 2025-01-29 | filed | no | `ns5:Debtors` | total-exemption-full |
| debtors | 234750 | GBP | 2024-04-30 | 2025-01-29 | filed | no | `ns5:Debtors` | total-exemption-full |
| equity | 191212 | GBP | 2024-04-30 | 2026-01-28 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 188212 | GBP | 2024-04-30 | 2026-01-28 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 800 | GBP | 2024-04-30 | 2025-01-29 | filed | no | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'CapitalRedemptionReserve'}` | 2200 | GBP | 2024-04-30 | 2025-01-29 | filed | no | `ns5:Equity` | total-exemption-full |
| equity | 191212 | GBP | 2024-04-30 | 2025-01-29 | filed | no | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'CapitalRedemptionReserve'}` | 2200 | GBP | 2024-04-30 | 2026-01-28 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 188212 | GBP | 2024-04-30 | 2025-01-29 | filed | no | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 800 | GBP | 2024-04-30 | 2026-01-28 | filed | yes | `ns5:Equity` | total-exemption-full |
| net_assets | 191212 | GBP | 2024-04-30 | 2026-01-28 | filed | yes | `ns5:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 191212 | GBP | 2024-04-30 | 2025-01-29 | filed | no | `ns5:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 175608 | GBP | 2024-04-30 | 2026-01-28 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 175608 | GBP | 2024-04-30 | 2025-01-29 | filed | no | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 236601 | GBP | 2024-04-30 | 2025-01-29 | filed | no | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 236601 | GBP | 2024-04-30 | 2026-01-28 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees `{'OriginalRevisedDataDimension': 'Original'}` | 12 | xbrli:pure | 2023-04-30 | 2024-01-17 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 12 | xbrli:pure | 2023-04-30 | 2025-01-29 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash `{'OriginalRevisedDataDimension': 'Original'}` | 142312 | GBP | 2023-04-30 | 2024-01-17 | filed | yes | `ns5:CashBankOnHand` | total-exemption-full |
| cash | 142312 | GBP | 2023-04-30 | 2025-01-29 | filed | yes | `ns5:CashBankOnHand` | total-exemption-full |
| current_assets `{'OriginalRevisedDataDimension': 'Original'}` | 504285 | GBP | 2023-04-30 | 2024-01-17 | filed | yes | `ns5:CurrentAssets` | total-exemption-full |
| current_assets | 504285 | GBP | 2023-04-30 | 2025-01-29 | filed | yes | `ns5:CurrentAssets` | total-exemption-full |
| debtors `{'OriginalRevisedDataDimension': 'Original'}` | 361973 | GBP | 2023-04-30 | 2024-01-17 | filed | yes | `ns5:Debtors` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 361973 | GBP | 2023-04-30 | 2025-01-29 | filed | yes | `ns5:Debtors` | total-exemption-full |
| debtors | 361973 | GBP | 2023-04-30 | 2025-01-29 | filed | yes | `ns5:Debtors` | total-exemption-full |
| debtors `{'OriginalRevisedDataDimension': 'Original', 'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 361973 | GBP | 2023-04-30 | 2024-01-17 | filed | yes | `ns5:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'CapitalRedemptionReserve'}` | 2200 | GBP | 2023-04-30 | 2025-01-29 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 800 | GBP | 2023-04-30 | 2025-01-29 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity | 207712 | GBP | 2023-04-30 | 2025-01-29 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'OriginalRevisedDataDimension': 'Original'}` | 207712 | GBP | 2023-04-30 | 2024-01-17 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital', 'OriginalRevisedDataDimension': 'Original'}` | 800 | GBP | 2023-04-30 | 2024-01-17 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 204712 | GBP | 2023-04-30 | 2025-01-29 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'OriginalRevisedDataDimension': 'Original', 'EquityClassesDimension': 'CapitalRedemptionReserve'}` | 2200 | GBP | 2023-04-30 | 2024-01-17 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'OriginalRevisedDataDimension': 'Original', 'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 204712 | GBP | 2023-04-30 | 2024-01-17 | filed | yes | `ns5:Equity` | total-exemption-full |
| net_assets | 207712 | GBP | 2023-04-30 | 2025-01-29 | filed | yes | `ns5:NetAssetsLiabilities` | total-exemption-full |
| net_assets `{'OriginalRevisedDataDimension': 'Original'}` | 207712 | GBP | 2023-04-30 | 2024-01-17 | filed | yes | `ns5:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets `{'OriginalRevisedDataDimension': 'Original'}` | 191642 | GBP | 2023-04-30 | 2024-01-17 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 191642 | GBP | 2023-04-30 | 2025-01-29 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 263085 | GBP | 2023-04-30 | 2025-01-29 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities `{'OriginalRevisedDataDimension': 'Original'}` | 263085 | GBP | 2023-04-30 | 2024-01-17 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees `{'OriginalRevisedDataDimension': 'Original'}` | 13 | xbrli:pure | 2022-04-30 | 2024-01-17 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash `{'OriginalRevisedDataDimension': 'Original'}` | 122503 | GBP | 2022-04-30 | 2024-01-17 | filed | yes | `ns5:CashBankOnHand` | total-exemption-full |
| current_assets `{'OriginalRevisedDataDimension': 'Original'}` | 566554 | GBP | 2022-04-30 | 2024-01-17 | filed | yes | `ns5:CurrentAssets` | total-exemption-full |
| debtors `{'OriginalRevisedDataDimension': 'Original', 'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 444051 | GBP | 2022-04-30 | 2024-01-17 | filed | yes | `ns5:Debtors` | total-exemption-full |
| debtors `{'OriginalRevisedDataDimension': 'Original'}` | 444051 | GBP | 2022-04-30 | 2024-01-17 | filed | yes | `ns5:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital', 'OriginalRevisedDataDimension': 'Original'}` | 800 | GBP | 2022-04-30 | 2024-01-17 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'OriginalRevisedDataDimension': 'Original', 'EquityClassesDimension': 'CapitalRedemptionReserve'}` | 2200 | GBP | 2022-04-30 | 2024-01-17 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'OriginalRevisedDataDimension': 'Original'}` | 321880 | GBP | 2022-04-30 | 2024-01-17 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'OriginalRevisedDataDimension': 'Original', 'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 318880 | GBP | 2022-04-30 | 2024-01-17 | filed | yes | `ns5:Equity` | total-exemption-full |
| net_assets `{'OriginalRevisedDataDimension': 'Original'}` | 321880 | GBP | 2022-04-30 | 2024-01-17 | filed | yes | `ns5:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets `{'OriginalRevisedDataDimension': 'Original'}` | 263581 | GBP | 2022-04-30 | 2024-01-17 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities `{'OriginalRevisedDataDimension': 'Original'}` | 335263 | GBP | 2022-04-30 | 2024-01-17 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |

_No coverage facts for the latest run._

## GRADUATE-JOBS.COM LIMITED (`gb:03928623`)

- registration: `03928623` (GB), status active, incorporated 2000-02-18
- classification: ['62090'] (sic_2007)
- records: 16 officers, 2 beneficial owners, 0 ownership statements, 4 security interests, 116 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 1 | xbrli:pure | 2023-12-31 | 2024-07-17 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 22654 | GBP | 2023-12-31 | 2024-07-17 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 151524 | GBP | 2023-12-31 | 2024-07-17 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 461285 | GBP | 2023-12-31 | 2024-07-17 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 438631 | GBP | 2023-12-31 | 2024-07-17 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors | 438631 | GBP | 2023-12-31 | 2024-07-17 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 335297 | GBP | 2023-12-31 | 2024-07-17 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'CapitalRedemptionReserve'}` | 12 | GBP | 2023-12-31 | 2024-07-17 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 121 | GBP | 2023-12-31 | 2024-07-17 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 335430 | GBP | 2023-12-31 | 2024-07-17 | filed | yes | `core:Equity` | total-exemption-full |
| net_current_assets | 309761 | GBP | 2023-12-31 | 2024-07-17 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 335430 | GBP | 2023-12-31 | 2024-07-17 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2022-12-31 | 2024-07-17 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2022-12-31 | 2023-07-24 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 153364 | GBP | 2022-12-31 | 2023-07-24 | filed | no | `core:CashBankOnHand` | total-exemption-full |
| cash | 153364 | GBP | 2022-12-31 | 2024-07-17 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 435375 | GBP | 2022-12-31 | 2024-07-17 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 435375 | GBP | 2022-12-31 | 2023-07-24 | filed | no | `core:Creditors` | total-exemption-full |
| current_assets | 811673 | GBP | 2022-12-31 | 2024-07-17 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| current_assets | 811673 | GBP | 2022-12-31 | 2023-07-24 | filed | no | `core:CurrentAssets` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 658309 | GBP | 2022-12-31 | 2023-07-24 | filed | no | `core:Debtors` | total-exemption-full |
| debtors | 658309 | GBP | 2022-12-31 | 2024-07-17 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 658309 | GBP | 2022-12-31 | 2024-07-17 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors | 658309 | GBP | 2022-12-31 | 2023-07-24 | filed | no | `core:Debtors` | total-exemption-full |
| equity | 415339 | GBP | 2022-12-31 | 2024-07-17 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 415206 | GBP | 2022-12-31 | 2023-07-24 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'CapitalRedemptionReserve'}` | 12 | GBP | 2022-12-31 | 2023-07-24 | filed | no | `core:Equity` | total-exemption-full |
| equity | 415339 | GBP | 2022-12-31 | 2023-07-24 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 415206 | GBP | 2022-12-31 | 2024-07-17 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 121 | GBP | 2022-12-31 | 2024-07-17 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 121 | GBP | 2022-12-31 | 2023-07-24 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'CapitalRedemptionReserve'}` | 12 | GBP | 2022-12-31 | 2024-07-17 | filed | yes | `core:Equity` | total-exemption-full |
| net_assets | 415339 | GBP | 2022-12-31 | 2023-07-24 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 376298 | GBP | 2022-12-31 | 2023-07-24 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 376298 | GBP | 2022-12-31 | 2024-07-17 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 415339 | GBP | 2022-12-31 | 2023-07-24 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 415339 | GBP | 2022-12-31 | 2024-07-17 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 4 | xbrli:pure | 2021-12-31 | 2023-07-24 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 39674 | GBP | 2021-12-31 | 2023-07-24 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 254812 | GBP | 2021-12-31 | 2023-07-24 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 567766 | GBP | 2021-12-31 | 2023-07-24 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 528092 | GBP | 2021-12-31 | 2023-07-24 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors | 528092 | GBP | 2021-12-31 | 2023-07-24 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 121 | GBP | 2021-12-31 | 2023-07-24 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'CapitalRedemptionReserve'}` | 12 | GBP | 2021-12-31 | 2023-07-24 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 371019 | GBP | 2021-12-31 | 2023-07-24 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 370886 | GBP | 2021-12-31 | 2023-07-24 | filed | yes | `core:Equity` | total-exemption-full |
| net_assets | 371019 | GBP | 2021-12-31 | 2023-07-24 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 312954 | GBP | 2021-12-31 | 2023-07-24 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 374668 | GBP | 2021-12-31 | 2023-07-24 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |

_No coverage facts for the latest run._

## MAXINITY SOFTWARE LIMITED (`gb:04730041`)

- registration: `04730041` (GB), status active, incorporated 2003-04-10
- classification: ['62012'] (sic_2007)
- records: 3 officers, 3 beneficial owners, 0 ownership statements, 0 security interests, 66 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 12 | xbrli:pure | 2025-04-30 | 2025-12-12 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 497890 | GBP | 2025-04-30 | 2025-12-12 | filed | yes | `frs-core:CashBankOnHand` | total-exemption-full |
| current_assets | 736523 | GBP | 2025-04-30 | 2025-12-12 | filed | yes | `frs-core:CurrentAssets` | total-exemption-full |
| debtors | 238633 | GBP | 2025-04-30 | 2025-12-12 | filed | yes | `frs-core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 150 | GBP | 2025-04-30 | 2025-12-12 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 601899 | GBP | 2025-04-30 | 2025-12-12 | filed | yes | `frs-core:Equity` | total-exemption-full |
| fixed_assets | 29105 | GBP | 2025-04-30 | 2025-12-12 | filed | yes | `frs-core:FixedAssets` | total-exemption-full |
| net_assets | 602049 | GBP | 2025-04-30 | 2025-12-12 | filed | yes | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 572944 | GBP | 2025-04-30 | 2025-12-12 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 602049 | GBP | 2025-04-30 | 2025-12-12 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 10 | xbrli:pure | 2024-04-30 | 2025-12-12 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 10 | xbrli:pure | 2024-04-30 | 2024-10-18 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 332430 | GBP | 2024-04-30 | 2024-10-18 | filed | no | `core:CashBankOnHand` | total-exemption-full |
| cash | 332430 | GBP | 2024-04-30 | 2025-12-12 | filed | yes | `frs-core:CashBankOnHand` | total-exemption-full |
| creditors_after_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'Non-currentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 10169 | GBP | 2024-04-30 | 2024-10-18 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 150584 | GBP | 2024-04-30 | 2024-10-18 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 657591 | GBP | 2024-04-30 | 2024-10-18 | filed | no | `core:CurrentAssets` | total-exemption-full |
| current_assets | 657591 | GBP | 2024-04-30 | 2025-12-12 | filed | yes | `frs-core:CurrentAssets` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 325161 | GBP | 2024-04-30 | 2024-10-18 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors | 325161 | GBP | 2024-04-30 | 2025-12-12 | filed | yes | `frs-core:Debtors` | total-exemption-full |
| debtors | 325161 | GBP | 2024-04-30 | 2024-10-18 | filed | no | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 150 | GBP | 2024-04-30 | 2025-12-12 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 523156 | GBP | 2024-04-30 | 2024-10-18 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 150 | GBP | 2024-04-30 | 2024-10-18 | filed | no | `core:Equity` | total-exemption-full |
| equity | 523306 | GBP | 2024-04-30 | 2024-10-18 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 523156 | GBP | 2024-04-30 | 2025-12-12 | filed | yes | `frs-core:Equity` | total-exemption-full |
| fixed_assets | 26468 | GBP | 2024-04-30 | 2025-12-12 | filed | yes | `frs-core:FixedAssets` | total-exemption-full |
| net_assets | 523306 | GBP | 2024-04-30 | 2024-10-18 | filed | no | `core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 523306 | GBP | 2024-04-30 | 2025-12-12 | filed | yes | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 507007 | GBP | 2024-04-30 | 2024-10-18 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 507007 | GBP | 2024-04-30 | 2025-12-12 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 533475 | GBP | 2024-04-30 | 2024-10-18 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 533475 | GBP | 2024-04-30 | 2025-12-12 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 8 | xbrli:pure | 2023-04-30 | 2024-10-18 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 8 | xbrli:pure | 2023-04-30 | 2023-11-13 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 352208 | GBP | 2023-04-30 | 2024-10-18 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| cash | 352208 | GBP | 2023-04-30 | 2023-11-13 | filed | no | `core:CashBankOnHand` | total-exemption-full |
| creditors_after_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'Non-currentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 20338 | GBP | 2023-04-30 | 2024-10-18 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_after_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'Non-currentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 20338 | GBP | 2023-04-30 | 2023-11-13 | filed | no | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 130172 | GBP | 2023-04-30 | 2024-10-18 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 130172 | GBP | 2023-04-30 | 2023-11-13 | filed | no | `core:Creditors` | total-exemption-full |
| current_assets | 518106 | GBP | 2023-04-30 | 2024-10-18 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| current_assets | 518106 | GBP | 2023-04-30 | 2023-11-13 | filed | no | `core:CurrentAssets` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 165898 | GBP | 2023-04-30 | 2023-11-13 | filed | no | `core:Debtors` | total-exemption-full |
| debtors | 165898 | GBP | 2023-04-30 | 2023-11-13 | filed | no | `core:Debtors` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 165898 | GBP | 2023-04-30 | 2024-10-18 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors | 165898 | GBP | 2023-04-30 | 2024-10-18 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 150 | GBP | 2023-04-30 | 2023-11-13 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 383491 | GBP | 2023-04-30 | 2024-10-18 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 383641 | GBP | 2023-04-30 | 2024-10-18 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 150 | GBP | 2023-04-30 | 2024-10-18 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 383641 | GBP | 2023-04-30 | 2023-11-13 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 383491 | GBP | 2023-04-30 | 2023-11-13 | filed | no | `core:Equity` | total-exemption-full |
| net_assets | 383641 | GBP | 2023-04-30 | 2023-11-13 | filed | no | `core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 383641 | GBP | 2023-04-30 | 2024-10-18 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 387934 | GBP | 2023-04-30 | 2023-11-13 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 387934 | GBP | 2023-04-30 | 2024-10-18 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 403979 | GBP | 2023-04-30 | 2023-11-13 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 403979 | GBP | 2023-04-30 | 2024-10-18 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 8 | xbrli:pure | 2022-04-30 | 2023-11-13 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 313667 | GBP | 2022-04-30 | 2023-11-13 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_after_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'Non-currentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 30508 | GBP | 2022-04-30 | 2023-11-13 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 111267 | GBP | 2022-04-30 | 2023-11-13 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 398395 | GBP | 2022-04-30 | 2023-11-13 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 84728 | GBP | 2022-04-30 | 2023-11-13 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 84728 | GBP | 2022-04-30 | 2023-11-13 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 150 | GBP | 2022-04-30 | 2023-11-13 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 265467 | GBP | 2022-04-30 | 2023-11-13 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 265617 | GBP | 2022-04-30 | 2023-11-13 | filed | yes | `core:Equity` | total-exemption-full |
| net_assets | 265617 | GBP | 2022-04-30 | 2023-11-13 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 287128 | GBP | 2022-04-30 | 2023-11-13 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 296125 | GBP | 2022-04-30 | 2023-11-13 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |

_No coverage facts for the latest run._

## ENLIGHTENING TECHNOLOGIES LIMITED (`gb:05552919`)

- registration: `05552919` (GB), status active, incorporated 2005-09-02
- classification: ['62090'] (sic_2007)
- records: 2 officers, 1 beneficial owners, 0 ownership statements, 2 security interests, 55 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 13 | xbrli:pure | 2025-09-30 | 2026-06-26 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | unaudited-abridged |
| cash | 140444 | GBP | 2025-09-30 | 2026-06-26 | filed | yes | `core:CashBankOnHand` | unaudited-abridged |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 11667 | GBP | 2025-09-30 | 2026-06-26 | filed | yes | `core:Creditors` | unaudited-abridged |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 105243 | GBP | 2025-09-30 | 2026-06-26 | filed | yes | `core:Creditors` | unaudited-abridged |
| current_assets | 140444 | GBP | 2025-09-30 | 2026-06-26 | filed | yes | `core:CurrentAssets` | unaudited-abridged |
| debtors | 0 | GBP | 2025-09-30 | 2026-06-26 | filed | yes | `core:Debtors` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 23434 | GBP | 2025-09-30 | 2026-06-26 | filed | yes | `core:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'RevaluationReserve'}` | 0 | GBP | 2025-09-30 | 2026-06-26 | filed | yes | `core:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'OtherReservesSubtotal'}` | 0 | GBP | 2025-09-30 | 2026-06-26 | filed | yes | `core:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'SharePremium'}` | 0 | GBP | 2025-09-30 | 2026-06-26 | filed | yes | `core:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2025-09-30 | 2026-06-26 | filed | yes | `core:Equity` | unaudited-abridged |
| equity | 23534 | GBP | 2025-09-30 | 2026-06-26 | filed | yes | `core:Equity` | unaudited-abridged |
| fixed_assets | 0 | GBP | 2025-09-30 | 2026-06-26 | filed | yes | `core:FixedAssets` | unaudited-abridged |
| net_assets | 23534 | GBP | 2025-09-30 | 2026-06-26 | filed | yes | `core:NetAssetsLiabilities` | unaudited-abridged |
| net_current_assets | 35201 | GBP | 2025-09-30 | 2026-06-26 | filed | yes | `core:NetCurrentAssetsLiabilities` | unaudited-abridged |
| total_assets_less_current_liabilities | 35201 | GBP | 2025-09-30 | 2026-06-26 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | unaudited-abridged |
| average_employees | 14 | xbrli:pure | 2024-09-30 | 2026-06-26 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | unaudited-abridged |
| cash | 82378 | GBP | 2024-09-30 | 2026-06-26 | filed | yes | `core:CashBankOnHand` | unaudited-abridged |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 21667 | GBP | 2024-09-30 | 2026-06-26 | filed | yes | `core:Creditors` | unaudited-abridged |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 57374 | GBP | 2024-09-30 | 2026-06-26 | filed | yes | `core:Creditors` | unaudited-abridged |
| current_assets | 82378 | GBP | 2024-09-30 | 2026-06-26 | filed | yes | `core:CurrentAssets` | unaudited-abridged |
| debtors | 0 | GBP | 2024-09-30 | 2026-06-26 | filed | yes | `core:Debtors` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2024-09-30 | 2026-06-26 | filed | yes | `core:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'OtherReservesSubtotal'}` | 0 | GBP | 2024-09-30 | 2026-06-26 | filed | yes | `core:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'RevaluationReserve'}` | 0 | GBP | 2024-09-30 | 2026-06-26 | filed | yes | `core:Equity` | unaudited-abridged |
| equity | 3337 | GBP | 2024-09-30 | 2026-06-26 | filed | yes | `core:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'SharePremium'}` | 0 | GBP | 2024-09-30 | 2026-06-26 | filed | yes | `core:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 3237 | GBP | 2024-09-30 | 2026-06-26 | filed | yes | `core:Equity` | unaudited-abridged |
| fixed_assets | 0 | GBP | 2024-09-30 | 2026-06-26 | filed | yes | `core:FixedAssets` | unaudited-abridged |
| net_assets | 3337 | GBP | 2024-09-30 | 2026-06-26 | filed | yes | `core:NetAssetsLiabilities` | unaudited-abridged |
| net_current_assets | 25004 | GBP | 2024-09-30 | 2026-06-26 | filed | yes | `core:NetCurrentAssetsLiabilities` | unaudited-abridged |
| total_assets_less_current_liabilities | 25004 | GBP | 2024-09-30 | 2026-06-26 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | unaudited-abridged |

_No coverage facts for the latest run._

## SAPERE SOFTWARE LIMITED (`gb:06269897`)

- registration: `06269897` (GB), status active, incorporated 2007-06-05
- classification: ['62012'] (sic_2007)
- records: 4 officers, 3 beneficial owners, 0 ownership statements, 0 security interests, 84 filings, 1 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 7 | iso4217:GBP | 2025-06-30 | 2026-03-17 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 10761 | GBP | 2025-06-30 | 2026-03-17 | filed | yes | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 118291 | GBP | 2025-06-30 | 2026-03-17 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 266656 | GBP | 2025-06-30 | 2026-03-17 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| equity | 161462 | GBP | 2025-06-30 | 2026-03-17 | filed | yes | `uk-core:Equity` | micro-entity |
| fixed_assets | 23858 | GBP | 2025-06-30 | 2026-03-17 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| net_assets | 161462 | GBP | 2025-06-30 | 2026-03-17 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 148365 | GBP | 2025-06-30 | 2026-03-17 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 172223 | GBP | 2025-06-30 | 2026-03-17 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 8 | iso4217:GBP | 2024-06-30 | 2025-02-07 | filed | no | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 8 | iso4217:GBP | 2024-06-30 | 2026-03-17 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 47994 | GBP | 2024-06-30 | 2026-03-17 | filed | yes | `uk-core:Creditors` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 47994 | GBP | 2024-06-30 | 2025-02-07 | filed | no | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 112803 | GBP | 2024-06-30 | 2025-02-07 | filed | no | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 112803 | GBP | 2024-06-30 | 2026-03-17 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 214072 | GBP | 2024-06-30 | 2026-03-17 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| current_assets | 214072 | GBP | 2024-06-30 | 2025-02-07 | filed | no | `uk-core:CurrentAssets` | micro-entity |
| equity | 140318 | GBP | 2024-06-30 | 2025-02-07 | filed | no | `uk-core:Equity` | micro-entity |
| equity | 140318 | GBP | 2024-06-30 | 2026-03-17 | filed | yes | `uk-core:Equity` | micro-entity |
| fixed_assets | 87043 | GBP | 2024-06-30 | 2026-03-17 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| fixed_assets | 87043 | GBP | 2024-06-30 | 2025-02-07 | filed | no | `uk-core:FixedAssets` | micro-entity |
| net_assets | 140318 | GBP | 2024-06-30 | 2026-03-17 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_assets | 140318 | GBP | 2024-06-30 | 2025-02-07 | filed | no | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 101269 | GBP | 2024-06-30 | 2026-03-17 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 101269 | GBP | 2024-06-30 | 2025-02-07 | filed | no | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 188312 | GBP | 2024-06-30 | 2026-03-17 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 188312 | GBP | 2024-06-30 | 2025-02-07 | filed | no | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 6 | iso4217:GBP | 2023-06-30 | 2024-03-11 | filed | no | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 6 | iso4217:GBP | 2023-06-30 | 2025-02-07 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 74804 | GBP | 2023-06-30 | 2025-02-07 | filed | yes | `uk-core:Creditors` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 74804 | GBP | 2023-06-30 | 2024-03-11 | filed | no | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 100158 | GBP | 2023-06-30 | 2024-03-11 | filed | no | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 100158 | GBP | 2023-06-30 | 2025-02-07 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 524535 | GBP | 2023-06-30 | 2025-02-07 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| current_assets | 424535 | GBP | 2023-06-30 | 2024-03-11 | filed | no | `uk-core:CurrentAssets` | micro-entity |
| equity | 474922 | GBP | 2023-06-30 | 2025-02-07 | filed | yes | `uk-core:Equity` | micro-entity |
| equity | 374922 | GBP | 2023-06-30 | 2024-03-11 | filed | no | `uk-core:Equity` | micro-entity |
| fixed_assets | 125349 | GBP | 2023-06-30 | 2025-02-07 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| fixed_assets | 125349 | GBP | 2023-06-30 | 2024-03-11 | filed | no | `uk-core:FixedAssets` | micro-entity |
| net_assets | 474922 | GBP | 2023-06-30 | 2025-02-07 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_assets | 374922 | GBP | 2023-06-30 | 2024-03-11 | filed | no | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 324377 | GBP | 2023-06-30 | 2024-03-11 | filed | no | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 424377 | GBP | 2023-06-30 | 2025-02-07 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 549726 | GBP | 2023-06-30 | 2025-02-07 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 449726 | GBP | 2023-06-30 | 2024-03-11 | filed | no | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 5 | iso4217:GBP | 2022-06-30 | 2024-03-11 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 0 | GBP | 2022-06-30 | 2024-03-11 | filed | yes | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 112610 | GBP | 2022-06-30 | 2024-03-11 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 409787 | GBP | 2022-06-30 | 2024-03-11 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| equity | 309739 | GBP | 2022-06-30 | 2024-03-11 | filed | yes | `uk-core:Equity` | micro-entity |
| fixed_assets | 11772 | GBP | 2022-06-30 | 2024-03-11 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| net_assets | 309739 | GBP | 2022-06-30 | 2024-03-11 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 297177 | GBP | 2022-06-30 | 2024-03-11 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 309739 | GBP | 2022-06-30 | 2024-03-11 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._

- event restatement @ 2025-02-07: `{"superseded_document_id": "gb:06269897:doc:_2WNWMndfd3AR6RxOBoj7gRdqvYFm-1PvDksWlFRkV8", "restatements": [{"concept": "current_assets", "period_end": "2023-06-30", "old_value": "424535.0000", "new_va`

## COLLINS INSPECTION LIMITED (`gb:06833235`)

- registration: `06833235` (GB), status active, incorporated 2009-03-02
- classification: ['71129'] (sic_2007)
- records: 1 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 50 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 2 | xbrli:pure | 2022-05-31 | 2023-05-02 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| creditors_after_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'Non-currentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 132670 | GBP | 2022-05-31 | 2023-05-02 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 93063 | GBP | 2022-05-31 | 2023-05-02 | filed | yes | `core:Creditors` | total-exemption-full |
| debtors | 182984 | GBP | 2022-05-31 | 2023-05-02 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 182984 | GBP | 2022-05-31 | 2023-05-02 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -42660 | GBP | 2022-05-31 | 2023-05-02 | filed | yes | `core:Equity` | total-exemption-full |
| equity | -42460 | GBP | 2022-05-31 | 2023-05-02 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 200 | GBP | 2022-05-31 | 2023-05-02 | filed | yes | `core:Equity` | total-exemption-full |
| net_assets | -42460 | GBP | 2022-05-31 | 2023-05-02 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 89921 | GBP | 2022-05-31 | 2023-05-02 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 90210 | GBP | 2022-05-31 | 2023-05-02 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2021-05-31 | 2023-05-02 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2021-05-31 | 2022-05-31 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 0 | GBP | 2021-05-31 | 2022-05-31 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_after_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'Non-currentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 159882 | GBP | 2021-05-31 | 2023-05-02 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_after_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'Non-currentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 159882 | GBP | 2021-05-31 | 2022-05-31 | filed | no | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 89084 | GBP | 2021-05-31 | 2023-05-02 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 89084 | GBP | 2021-05-31 | 2022-05-31 | filed | no | `core:Creditors` | total-exemption-full |
| current_assets | 228074 | GBP | 2021-05-31 | 2022-05-31 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 228074 | GBP | 2021-05-31 | 2022-05-31 | filed | no | `core:Debtors` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 228074 | GBP | 2021-05-31 | 2022-05-31 | filed | no | `core:Debtors` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 228074 | GBP | 2021-05-31 | 2023-05-02 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors | 228074 | GBP | 2021-05-31 | 2023-05-02 | filed | yes | `core:Debtors` | total-exemption-full |
| equity | -20507 | GBP | 2021-05-31 | 2022-05-31 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 200 | GBP | 2021-05-31 | 2023-05-02 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -20707 | GBP | 2021-05-31 | 2022-05-31 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 200 | GBP | 2021-05-31 | 2022-05-31 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -20707 | GBP | 2021-05-31 | 2023-05-02 | filed | yes | `core:Equity` | total-exemption-full |
| equity | -20507 | GBP | 2021-05-31 | 2023-05-02 | filed | yes | `core:Equity` | total-exemption-full |
| net_assets | -20507 | GBP | 2021-05-31 | 2023-05-02 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | -20507 | GBP | 2021-05-31 | 2022-05-31 | filed | no | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 138990 | GBP | 2021-05-31 | 2022-05-31 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 138990 | GBP | 2021-05-31 | 2023-05-02 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 139375 | GBP | 2021-05-31 | 2022-05-31 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 139375 | GBP | 2021-05-31 | 2023-05-02 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2020-05-31 | 2021-08-12 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2020-05-31 | 2022-05-31 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 21716 | GBP | 2020-05-31 | 2021-08-12 | filed | no | `core:CashBankOnHand` | total-exemption-full |
| cash | 21716 | GBP | 2020-05-31 | 2022-05-31 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_after_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'Non-currentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 167830 | GBP | 2020-05-31 | 2021-08-12 | filed | no | `core:Creditors` | total-exemption-full |
| creditors_after_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'Non-currentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 167830 | GBP | 2020-05-31 | 2022-05-31 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 72923 | GBP | 2020-05-31 | 2021-08-12 | filed | no | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 72923 | GBP | 2020-05-31 | 2022-05-31 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 240274 | GBP | 2020-05-31 | 2021-08-12 | filed | no | `core:CurrentAssets` | total-exemption-full |
| current_assets | 240274 | GBP | 2020-05-31 | 2022-05-31 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 218558 | GBP | 2020-05-31 | 2021-08-12 | filed | no | `core:Debtors` | total-exemption-full |
| debtors | 218558 | GBP | 2020-05-31 | 2022-05-31 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors | 218558 | GBP | 2020-05-31 | 2021-08-12 | filed | no | `core:Debtors` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 218558 | GBP | 2020-05-31 | 2022-05-31 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -165 | GBP | 2020-05-31 | 2022-05-31 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 35 | GBP | 2020-05-31 | 2022-05-31 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 200 | GBP | 2020-05-31 | 2021-08-12 | filed | no | `core:Equity` | total-exemption-full |
| equity | 35 | GBP | 2020-05-31 | 2021-08-12 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 200 | GBP | 2020-05-31 | 2022-05-31 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -165 | GBP | 2020-05-31 | 2021-08-12 | filed | no | `core:Equity` | total-exemption-full |
| net_assets | 35 | GBP | 2020-05-31 | 2021-08-12 | filed | no | `core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 35 | GBP | 2020-05-31 | 2022-05-31 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 167351 | GBP | 2020-05-31 | 2021-08-12 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 167351 | GBP | 2020-05-31 | 2022-05-31 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 167865 | GBP | 2020-05-31 | 2021-08-12 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 167865 | GBP | 2020-05-31 | 2022-05-31 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2019-05-31 | 2021-08-12 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 0 | GBP | 2019-05-31 | 2021-08-12 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_after_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'Non-currentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 174345 | GBP | 2019-05-31 | 2021-08-12 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 61388 | GBP | 2019-05-31 | 2021-08-12 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 235720 | GBP | 2019-05-31 | 2021-08-12 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 235720 | GBP | 2019-05-31 | 2021-08-12 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 235720 | GBP | 2019-05-31 | 2021-08-12 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 200 | GBP | 2019-05-31 | 2021-08-12 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 672 | GBP | 2019-05-31 | 2021-08-12 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 472 | GBP | 2019-05-31 | 2021-08-12 | filed | yes | `core:Equity` | total-exemption-full |
| net_assets | 672 | GBP | 2019-05-31 | 2021-08-12 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 174332 | GBP | 2019-05-31 | 2021-08-12 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 175017 | GBP | 2019-05-31 | 2021-08-12 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |

_No coverage facts for the latest run._

## JOHNSTONTEK LIMITED (`gb:07311979`)

- registration: `07311979` (GB), status active, incorporated 2010-07-12
- classification: ['47910', '62012', '63110'] (sic_2007)
- records: 3 officers, 3 beneficial owners, 0 ownership statements, 0 security interests, 39 filings, 1 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 0.01 | xbrli:pure | 2025-04-30 | 2026-01-22 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 73 | GBP | 2025-04-30 | 2026-01-22 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 7251 | GBP | 2025-04-30 | 2026-01-22 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 6985 | GBP | 2025-04-30 | 2026-01-22 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 6912 | GBP | 2025-04-30 | 2026-01-22 | filed | yes | `core:Debtors` | total-exemption-full |
| equity | -266 | GBP | 2025-04-30 | 2026-01-22 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -366 | GBP | 2025-04-30 | 2026-01-22 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2025-04-30 | 2026-01-22 | filed | yes | `core:Equity` | total-exemption-full |
| net_assets | -266 | GBP | 2025-04-30 | 2026-01-22 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | -266 | GBP | 2025-04-30 | 2026-01-22 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | -266 | GBP | 2025-04-30 | 2026-01-22 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 0.01 | xbrli:pure | 2024-07-31 | 2026-01-22 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2024-07-31 | 2025-04-16 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 1571 | GBP | 2024-07-31 | 2026-01-22 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| cash | 1571 | GBP | 2024-07-31 | 2025-04-16 | filed | no | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 18323 | GBP | 2024-07-31 | 2025-04-16 | filed | no | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 18323 | GBP | 2024-07-31 | 2026-01-22 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 18057 | GBP | 2024-07-31 | 2026-01-22 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| current_assets | 18057 | GBP | 2024-07-31 | 2025-04-16 | filed | no | `core:CurrentAssets` | total-exemption-full |
| debtors | 16486 | GBP | 2024-07-31 | 2026-01-22 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors | 16486 | GBP | 2024-07-31 | 2025-04-16 | filed | no | `core:Debtors` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 16486 | GBP | 2024-07-31 | 2025-04-16 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 1951 | GBP | 2024-07-31 | 2025-04-16 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 1951 | GBP | 2024-07-31 | 2026-01-22 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 2051 | GBP | 2024-07-31 | 2026-01-22 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2024-07-31 | 2025-04-16 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2024-07-31 | 2026-01-22 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 2051 | GBP | 2024-07-31 | 2025-04-16 | filed | no | `core:Equity` | total-exemption-full |
| net_assets | 2051 | GBP | 2024-07-31 | 2026-01-22 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 2051 | GBP | 2024-07-31 | 2025-04-16 | filed | no | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | -266 | GBP | 2024-07-31 | 2026-01-22 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | -266 | GBP | 2024-07-31 | 2025-04-16 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 2823 | GBP | 2024-07-31 | 2026-01-22 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 2823 | GBP | 2024-07-31 | 2025-04-16 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2023-07-31 | 2025-04-16 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 15942 | GBP | 2023-07-31 | 2025-04-16 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 18119 | GBP | 2023-07-31 | 2025-04-16 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 31513 | GBP | 2023-07-31 | 2025-04-16 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 15571 | GBP | 2023-07-31 | 2025-04-16 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors | 15571 | GBP | 2023-07-31 | 2025-04-16 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2023-07-31 | 2025-04-16 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 19068 | GBP | 2023-07-31 | 2025-04-16 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 18968 | GBP | 2023-07-31 | 2025-04-16 | filed | yes | `core:Equity` | total-exemption-full |
| net_assets | 19068 | GBP | 2023-07-31 | 2025-04-16 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 13394 | GBP | 2023-07-31 | 2025-04-16 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 20960 | GBP | 2023-07-31 | 2025-04-16 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |

_No coverage facts for the latest run._

- event restatement @ 2026-01-22: `{"superseded_document_id": "gb:07311979:doc:yT9r-QxTTQsQR8zIdOtHtndCj2DkW9W3wjWh_ZHoyrw", "restatements": [{"concept": "average_employees", "period_end": "2024-07-31", "old_value": "1.0000", "new_valu`

## MCHALE CONSULTING LTD (`gb:07723665`)

- registration: `07723665` (GB), status active, incorporated 2011-08-01
- classification: ['62020'] (sic_2007)
- records: 1 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 34 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 1 | xbrli:pure | 2025-07-31 | 2025-12-08 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets | 9601 | GBP | 2025-07-31 | 2025-12-08 | filed | yes | `frs-core:CurrentAssets` | micro-entity |
| equity | -568 | GBP | 2025-07-31 | 2025-12-08 | filed | yes | `frs-core:Equity` | micro-entity |
| fixed_assets | 1176 | GBP | 2025-07-31 | 2025-12-08 | filed | yes | `frs-core:FixedAssets` | micro-entity |
| net_assets | -568 | GBP | 2025-07-31 | 2025-12-08 | filed | yes | `frs-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | -1641 | GBP | 2025-07-31 | 2025-12-08 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | -465 | GBP | 2025-07-31 | 2025-12-08 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | xbrli:pure | 2024-07-31 | 2025-12-08 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 1 | xbrli:pure | 2024-07-31 | 2025-03-25 | filed | no | `frs-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets | 14017 | GBP | 2024-07-31 | 2025-03-25 | filed | no | `frs-core:CurrentAssets` | micro-entity |
| current_assets | 14017 | GBP | 2024-07-31 | 2025-12-08 | filed | yes | `frs-core:CurrentAssets` | micro-entity |
| equity | 9887 | GBP | 2024-07-31 | 2025-12-08 | filed | yes | `frs-core:Equity` | micro-entity |
| equity | 9887 | GBP | 2024-07-31 | 2025-03-25 | filed | no | `frs-core:Equity` | micro-entity |
| fixed_assets | 1162 | GBP | 2024-07-31 | 2025-03-25 | filed | no | `frs-core:FixedAssets` | micro-entity |
| fixed_assets | 1162 | GBP | 2024-07-31 | 2025-12-08 | filed | yes | `frs-core:FixedAssets` | micro-entity |
| net_assets | 9887 | GBP | 2024-07-31 | 2025-12-08 | filed | yes | `frs-core:NetAssetsLiabilities` | micro-entity |
| net_assets | 9887 | GBP | 2024-07-31 | 2025-03-25 | filed | no | `frs-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 8828 | GBP | 2024-07-31 | 2025-12-08 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 8828 | GBP | 2024-07-31 | 2025-03-25 | filed | no | `frs-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 9990 | GBP | 2024-07-31 | 2025-03-25 | filed | no | `frs-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 9990 | GBP | 2024-07-31 | 2025-12-08 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | xbrli:pure | 2023-07-31 | 2025-03-25 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 1 | xbrli:pure | 2023-07-31 | 2023-11-29 | filed | no | `frs-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets | 22725 | GBP | 2023-07-31 | 2025-03-25 | filed | yes | `frs-core:CurrentAssets` | micro-entity |
| current_assets | 22725 | GBP | 2023-07-31 | 2023-11-29 | filed | no | `frs-core:CurrentAssets` | micro-entity |
| equity | 6887 | GBP | 2023-07-31 | 2023-11-29 | filed | no | `frs-core:Equity` | micro-entity |
| equity | 6887 | GBP | 2023-07-31 | 2025-03-25 | filed | yes | `frs-core:Equity` | micro-entity |
| fixed_assets | 400 | GBP | 2023-07-31 | 2023-11-29 | filed | no | `frs-core:FixedAssets` | micro-entity |
| fixed_assets | 400 | GBP | 2023-07-31 | 2025-03-25 | filed | yes | `frs-core:FixedAssets` | micro-entity |
| net_assets | 6887 | GBP | 2023-07-31 | 2025-03-25 | filed | yes | `frs-core:NetAssetsLiabilities` | micro-entity |
| net_assets | 6887 | GBP | 2023-07-31 | 2023-11-29 | filed | no | `frs-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 6590 | GBP | 2023-07-31 | 2025-03-25 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 6590 | GBP | 2023-07-31 | 2023-11-29 | filed | no | `frs-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 6990 | GBP | 2023-07-31 | 2023-11-29 | filed | no | `frs-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 6990 | GBP | 2023-07-31 | 2025-03-25 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | xbrli:pure | 2022-07-31 | 2023-11-29 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets | 13930 | GBP | 2022-07-31 | 2023-11-29 | filed | yes | `frs-core:CurrentAssets` | micro-entity |
| equity | 994 | GBP | 2022-07-31 | 2023-11-29 | filed | yes | `frs-core:Equity` | micro-entity |
| fixed_assets | 533 | GBP | 2022-07-31 | 2023-11-29 | filed | yes | `frs-core:FixedAssets` | micro-entity |
| net_assets | 994 | GBP | 2022-07-31 | 2023-11-29 | filed | yes | `frs-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 558 | GBP | 2022-07-31 | 2023-11-29 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 1091 | GBP | 2022-07-31 | 2023-11-29 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._

## LEVI ALEXANDRA SYSTEMS LTD (`gb:08119103`)

- registration: `08119103` (GB), status active, incorporated 2012-06-26
- classification: ['62020'] (sic_2007)
- records: 1 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 20 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 1 | iso4217:GBP | 2020-06-30 | 2021-04-09 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 7307 | GBP | 2020-06-30 | 2021-04-09 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 4098 | GBP | 2020-06-30 | 2021-04-09 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| equity | 7 | GBP | 2020-06-30 | 2021-04-09 | filed | yes | `uk-core:Equity` | micro-entity |
| fixed_assets | 3216 | GBP | 2020-06-30 | 2021-04-09 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| net_assets | 7 | GBP | 2020-06-30 | 2021-04-09 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 3209 | GBP | 2020-06-30 | 2021-04-09 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 7 | GBP | 2020-06-30 | 2021-04-09 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | iso4217:GBP | 2019-06-30 | 2021-04-09 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 6182 | GBP | 2019-06-30 | 2020-01-27 | filed | no | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 6182 | GBP | 2019-06-30 | 2021-04-09 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 3049 | GBP | 2019-06-30 | 2021-04-09 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| current_assets | 3049 | GBP | 2019-06-30 | 2020-01-27 | filed | no | `uk-core:CurrentAssets` | micro-entity |
| equity | 112 | GBP | 2019-06-30 | 2021-04-09 | filed | yes | `uk-core:Equity` | micro-entity |
| equity | 112 | GBP | 2019-06-30 | 2020-01-27 | filed | no | `uk-core:Equity` | micro-entity |
| fixed_assets | 3245 | GBP | 2019-06-30 | 2021-04-09 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| fixed_assets | 3245 | GBP | 2019-06-30 | 2020-01-27 | filed | no | `uk-core:FixedAssets` | micro-entity |
| net_assets | 112 | GBP | 2019-06-30 | 2021-04-09 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_assets | 112 | GBP | 2019-06-30 | 2020-01-27 | filed | no | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 3133 | GBP | 2019-06-30 | 2021-04-09 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 3133 | GBP | 2019-06-30 | 2020-01-27 | filed | no | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 112 | GBP | 2019-06-30 | 2020-01-27 | filed | no | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 112 | GBP | 2019-06-30 | 2021-04-09 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 4063 | GBP | 2018-06-30 | 2019-03-19 | filed | no | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 4063 | GBP | 2018-06-30 | 2020-01-27 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 1475 | GBP | 2018-06-30 | 2020-01-27 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| current_assets | 1475 | GBP | 2018-06-30 | 2019-03-19 | filed | no | `uk-core:CurrentAssets` | micro-entity |
| equity | 697 | GBP | 2018-06-30 | 2019-03-19 | filed | no | `uk-core:Equity` | micro-entity |
| equity | 697 | GBP | 2018-06-30 | 2020-01-27 | filed | yes | `uk-core:Equity` | micro-entity |
| fixed_assets | 3285 | GBP | 2018-06-30 | 2019-03-19 | filed | no | `uk-core:FixedAssets` | micro-entity |
| fixed_assets | 3285 | GBP | 2018-06-30 | 2020-01-27 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| net_assets | 697 | GBP | 2018-06-30 | 2020-01-27 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_assets | 697 | GBP | 2018-06-30 | 2019-03-19 | filed | no | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 2588 | GBP | 2018-06-30 | 2019-03-19 | filed | no | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 2588 | GBP | 2018-06-30 | 2020-01-27 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 697 | GBP | 2018-06-30 | 2020-01-27 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 697 | GBP | 2018-06-30 | 2019-03-19 | filed | no | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 6603 | GBP | 2017-06-30 | 2019-03-19 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 7461 | GBP | 2017-06-30 | 2019-03-19 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| equity | 4195 | GBP | 2017-06-30 | 2019-03-19 | filed | yes | `uk-core:Equity` | micro-entity |
| fixed_assets | 3337 | GBP | 2017-06-30 | 2019-03-19 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| net_assets | 4195 | GBP | 2017-06-30 | 2019-03-19 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 858 | GBP | 2017-06-30 | 2019-03-19 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 4195 | GBP | 2017-06-30 | 2019-03-19 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._
