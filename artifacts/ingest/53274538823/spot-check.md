# Ingest spot-check

- database: `data/engine.db`
- latest run: `20270102T085119Z-f57de092`
- companies in store: 89000; sampled: 10 (deterministic stride)

Every figure below is a filed observation citing its source document's period end and filed date; `current = no` marks superseded observations retained for the restatement record.

## WEST YORKSHIRE SOCIETY OF ARCHITECTS (`gb:00021805`)

- registration: `00021805` (GB), status active, incorporated 1885-11-14
- classification: ['71111'] (sic_2007)
- records: 23 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 136 filings, 0 events, 3 source documents

_No figures persisted for this company._

_No coverage facts for the latest run._

## L.H.J. SOLUTIONS LIMITED (`gb:03317082`)

- registration: `03317082` (GB), status active, incorporated 1997-02-12
- classification: ['71122', '71200'] (sic_2007)
- records: 3 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 67 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 2 | xbrli:pure | 2025-03-31 | 2025-11-25 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 28272 | GBP | 2025-03-31 | 2025-11-25 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| current_assets | 33570 | GBP | 2025-03-31 | 2025-11-25 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 5298 | GBP | 2025-03-31 | 2025-11-25 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 22259 | GBP | 2025-03-31 | 2025-11-25 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 22359 | GBP | 2025-03-31 | 2025-11-25 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2025-03-31 | 2025-11-25 | filed | yes | `core:Equity` | total-exemption-full |
| net_current_assets | 18659 | GBP | 2025-03-31 | 2025-11-25 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| profit_for_period | 35895 | GBP | 2025-03-31 | 2025-11-25 | filed | yes | `core:ProfitLoss` | total-exemption-full |
| profit_for_period `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 35895 | GBP | 2025-03-31 | 2025-11-25 | filed | yes | `core:ProfitLoss` | total-exemption-full |
| total_assets_less_current_liabilities | 22359 | GBP | 2025-03-31 | 2025-11-25 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2024-03-31 | 2025-11-25 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2024-03-31 | 2024-11-25 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 21850 | GBP | 2024-03-31 | 2024-11-25 | filed | no | `core:CashBankOnHand` | total-exemption-full |
| cash | 21850 | GBP | 2024-03-31 | 2025-11-25 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 18966 | GBP | 2024-03-31 | 2024-11-25 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 28905 | GBP | 2024-03-31 | 2025-11-25 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| current_assets | 28905 | GBP | 2024-03-31 | 2024-11-25 | filed | no | `core:CurrentAssets` | total-exemption-full |
| debtors | 7055 | GBP | 2024-03-31 | 2024-11-25 | filed | no | `core:Debtors` | total-exemption-full |
| debtors | 7055 | GBP | 2024-03-31 | 2025-11-25 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 7055 | GBP | 2024-03-31 | 2024-11-25 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 14764 | GBP | 2024-03-31 | 2024-11-25 | filed | no | `core:Equity` | total-exemption-full |
| equity | 14864 | GBP | 2024-03-31 | 2024-11-25 | filed | no | `core:Equity` | total-exemption-full |
| equity | 14864 | GBP | 2024-03-31 | 2025-11-25 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 14764 | GBP | 2024-03-31 | 2025-11-25 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2024-03-31 | 2024-11-25 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2024-03-31 | 2025-11-25 | filed | yes | `core:Equity` | total-exemption-full |
| net_current_assets | 9939 | GBP | 2024-03-31 | 2024-11-25 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 9939 | GBP | 2024-03-31 | 2025-11-25 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| profit_for_period `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 47598 | GBP | 2024-03-31 | 2024-11-25 | filed | no | `core:ProfitLoss` | total-exemption-full |
| profit_for_period | 47598 | GBP | 2024-03-31 | 2025-11-25 | filed | yes | `core:ProfitLoss` | total-exemption-full |
| profit_for_period `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 47598 | GBP | 2024-03-31 | 2025-11-25 | filed | yes | `core:ProfitLoss` | total-exemption-full |
| profit_for_period | 47598 | GBP | 2024-03-31 | 2024-11-25 | filed | no | `core:ProfitLoss` | total-exemption-full |
| total_assets_less_current_liabilities | 14864 | GBP | 2024-03-31 | 2024-11-25 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 14864 | GBP | 2024-03-31 | 2025-11-25 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2023-03-31 | 2023-12-07 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2023-03-31 | 2024-11-25 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 22399 | GBP | 2023-03-31 | 2023-12-07 | filed | no | `core:CashBankOnHand` | total-exemption-full |
| cash | 22399 | GBP | 2023-03-31 | 2024-11-25 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 21367 | GBP | 2023-03-31 | 2024-11-25 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 21367 | GBP | 2023-03-31 | 2023-12-07 | filed | no | `core:Creditors` | total-exemption-full |
| current_assets | 29228 | GBP | 2023-03-31 | 2023-12-07 | filed | no | `core:CurrentAssets` | total-exemption-full |
| current_assets | 29228 | GBP | 2023-03-31 | 2024-11-25 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 6829 | GBP | 2023-03-31 | 2023-12-07 | filed | no | `core:Debtors` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 6829 | GBP | 2023-03-31 | 2024-11-25 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors | 6829 | GBP | 2023-03-31 | 2024-11-25 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 6829 | GBP | 2023-03-31 | 2023-12-07 | filed | no | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2023-03-31 | 2023-12-07 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2023-03-31 | 2024-11-25 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 13666 | GBP | 2023-03-31 | 2024-11-25 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 13666 | GBP | 2023-03-31 | 2023-12-07 | filed | no | `core:Equity` | total-exemption-full |
| equity | 13766 | GBP | 2023-03-31 | 2024-11-25 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2023-03-31 | 2025-11-25 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 13666 | GBP | 2023-03-31 | 2025-11-25 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 13766 | GBP | 2023-03-31 | 2023-12-07 | filed | no | `core:Equity` | total-exemption-full |
| equity | 13766 | GBP | 2023-03-31 | 2025-11-25 | filed | yes | `core:Equity` | total-exemption-full |
| net_current_assets | 7861 | GBP | 2023-03-31 | 2023-12-07 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 7861 | GBP | 2023-03-31 | 2024-11-25 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| profit_for_period `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 53195 | GBP | 2023-03-31 | 2024-11-25 | filed | yes | `core:ProfitLoss` | total-exemption-full |
| profit_for_period | 53195 | GBP | 2023-03-31 | 2024-11-25 | filed | yes | `core:ProfitLoss` | total-exemption-full |
| profit_for_period | 53195 | GBP | 2023-03-31 | 2023-12-07 | filed | no | `core:ProfitLoss` | total-exemption-full |
| profit_for_period `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 53195 | GBP | 2023-03-31 | 2023-12-07 | filed | no | `core:ProfitLoss` | total-exemption-full |
| total_assets_less_current_liabilities | 13766 | GBP | 2023-03-31 | 2024-11-25 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 13766 | GBP | 2023-03-31 | 2023-12-07 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2022-03-31 | 2023-12-07 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 5758 | GBP | 2022-03-31 | 2023-12-07 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 9733 | GBP | 2022-03-31 | 2023-12-07 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 15588 | GBP | 2022-03-31 | 2023-12-07 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 8270 | GBP | 2022-03-31 | 2023-12-07 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors | 8270 | GBP | 2022-03-31 | 2023-12-07 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2022-03-31 | 2023-12-07 | filed | no | `core:Equity` | total-exemption-full |
| equity | 10571 | GBP | 2022-03-31 | 2024-11-25 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 10471 | GBP | 2022-03-31 | 2023-12-07 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2022-03-31 | 2024-11-25 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 10471 | GBP | 2022-03-31 | 2024-11-25 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 10571 | GBP | 2022-03-31 | 2023-12-07 | filed | no | `core:Equity` | total-exemption-full |
| net_current_assets | 5855 | GBP | 2022-03-31 | 2023-12-07 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| profit_for_period `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 21761 | GBP | 2022-03-31 | 2023-12-07 | filed | yes | `core:ProfitLoss` | total-exemption-full |
| profit_for_period | 21761 | GBP | 2022-03-31 | 2023-12-07 | filed | yes | `core:ProfitLoss` | total-exemption-full |
| total_assets_less_current_liabilities | 10571 | GBP | 2022-03-31 | 2023-12-07 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2021-03-31 | 2023-12-07 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 9077 | GBP | 2021-03-31 | 2023-12-07 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 8977 | GBP | 2021-03-31 | 2023-12-07 | filed | yes | `core:Equity` | total-exemption-full |

_No coverage facts for the latest run._

## SWAPZ LIMITED (`gb:04304506`)

- registration: `04304506` (GB), status active, incorporated 2001-10-15
- classification: ['62090'] (sic_2007)
- records: 5 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 72 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 0 | iso4217:GBP | 2025-10-31 | 2026-07-27 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 11297 | GBP | 2025-10-31 | 2026-07-27 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 26612 | GBP | 2025-10-31 | 2026-07-27 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| equity | 115314 | GBP | 2025-10-31 | 2026-07-27 | filed | yes | `uk-core:Equity` | micro-entity |
| net_assets | 115314 | GBP | 2025-10-31 | 2026-07-27 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 15315 | GBP | 2025-10-31 | 2026-07-27 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 115314 | GBP | 2025-10-31 | 2026-07-27 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 0 | iso4217:GBP | 2024-10-31 | 2025-07-25 | filed | no | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 0 | iso4217:GBP | 2024-10-31 | 2026-07-27 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 8134 | GBP | 2024-10-31 | 2025-07-25 | filed | no | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 8134 | GBP | 2024-10-31 | 2026-07-27 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 28726 | GBP | 2024-10-31 | 2025-07-25 | filed | no | `uk-core:CurrentAssets` | micro-entity |
| current_assets | 28726 | GBP | 2024-10-31 | 2026-07-27 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| equity | 120591 | GBP | 2024-10-31 | 2025-07-25 | filed | no | `uk-core:Equity` | micro-entity |
| equity | 120591 | GBP | 2024-10-31 | 2026-07-27 | filed | yes | `uk-core:Equity` | micro-entity |
| net_assets | 120591 | GBP | 2024-10-31 | 2026-07-27 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_assets | 120591 | GBP | 2024-10-31 | 2025-07-25 | filed | no | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 20592 | GBP | 2024-10-31 | 2026-07-27 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 20592 | GBP | 2024-10-31 | 2025-07-25 | filed | no | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 120591 | GBP | 2024-10-31 | 2025-07-25 | filed | no | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 120591 | GBP | 2024-10-31 | 2026-07-27 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | xbrli:pure | 2023-10-31 | 2024-10-28 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 0 | iso4217:GBP | 2023-10-31 | 2025-07-25 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 4652 | GBP | 2023-10-31 | 2024-10-28 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 4652 | GBP | 2023-10-31 | 2025-07-25 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 33168 | GBP | 2023-10-31 | 2025-07-25 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| current_assets | 33168 | GBP | 2023-10-31 | 2024-10-28 | filed | no | `core:CurrentAssets` | micro-entity |
| equity | 128515 | GBP | 2023-10-31 | 2025-07-25 | filed | yes | `uk-core:Equity` | micro-entity |
| equity | 128515 | GBP | 2023-10-31 | 2024-10-28 | filed | no | `core:Equity` | micro-entity |
| net_assets | 128515 | GBP | 2023-10-31 | 2025-07-25 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 28516 | GBP | 2023-10-31 | 2025-07-25 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 128515 | GBP | 2023-10-31 | 2025-07-25 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | xbrli:pure | 2022-10-31 | 2024-10-28 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 7697 | GBP | 2022-10-31 | 2024-10-28 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 53130 | GBP | 2022-10-31 | 2024-10-28 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 145432 | GBP | 2022-10-31 | 2024-10-28 | filed | yes | `core:Equity` | micro-entity |

_No coverage facts for the latest run._

## ALISHA LIMITED (`gb:05312143`)

- registration: `05312143` (GB), status active, incorporated 2004-12-14
- classification: ['62090'] (sic_2007)
- records: 4 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 57 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 0 | iso4217:GBP | 2025-03-31 | 2025-12-24 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 60823 | GBP | 2025-03-31 | 2025-12-24 | filed | yes | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 300 | GBP | 2025-03-31 | 2025-12-24 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 11451 | GBP | 2025-03-31 | 2025-12-24 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| equity | 45516 | GBP | 2025-03-31 | 2025-12-24 | filed | yes | `uk-core:Equity` | micro-entity |
| fixed_assets | 4156 | GBP | 2025-03-31 | 2025-12-24 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| net_assets | 45516 | GBP | 2025-03-31 | 2025-12-24 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 11151 | GBP | 2025-03-31 | 2025-12-24 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 15307 | GBP | 2025-03-31 | 2025-12-24 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 0 | iso4217:GBP | 2024-03-31 | 2024-12-27 | filed | no | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 0 | iso4217:GBP | 2024-03-31 | 2025-12-24 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 67761 | GBP | 2024-03-31 | 2025-12-24 | filed | yes | `uk-core:Creditors` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 67761 | GBP | 2024-03-31 | 2024-12-27 | filed | no | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 1000 | GBP | 2024-03-31 | 2024-12-27 | filed | no | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 1000 | GBP | 2024-03-31 | 2025-12-24 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 29077 | GBP | 2024-03-31 | 2025-12-24 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| current_assets | 29077 | GBP | 2024-03-31 | 2024-12-27 | filed | no | `uk-core:CurrentAssets` | micro-entity |
| equity | 34143 | GBP | 2024-03-31 | 2025-12-24 | filed | yes | `uk-core:Equity` | micro-entity |
| equity | 34143 | GBP | 2024-03-31 | 2024-12-27 | filed | no | `uk-core:Equity` | micro-entity |
| fixed_assets | 5541 | GBP | 2024-03-31 | 2024-12-27 | filed | no | `uk-core:FixedAssets` | micro-entity |
| fixed_assets | 5541 | GBP | 2024-03-31 | 2025-12-24 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| net_assets | 34143 | GBP | 2024-03-31 | 2024-12-27 | filed | no | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_assets | 34143 | GBP | 2024-03-31 | 2025-12-24 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 28077 | GBP | 2024-03-31 | 2025-12-24 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 28077 | GBP | 2024-03-31 | 2024-12-27 | filed | no | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 33618 | GBP | 2024-03-31 | 2025-12-24 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 33618 | GBP | 2024-03-31 | 2024-12-27 | filed | no | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 0 | iso4217:GBP | 2023-03-31 | 2024-12-27 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 0 | iso4217:GBP | 2023-03-31 | 2023-12-31 | filed | no | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 55573 | GBP | 2023-03-31 | 2023-12-31 | filed | no | `uk-core:Creditors` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 55573 | GBP | 2023-03-31 | 2024-12-27 | filed | yes | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 1000 | GBP | 2023-03-31 | 2023-12-31 | filed | no | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 1000 | GBP | 2023-03-31 | 2024-12-27 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 29077 | GBP | 2023-03-31 | 2024-12-27 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| current_assets | 29077 | GBP | 2023-03-31 | 2023-12-31 | filed | no | `uk-core:CurrentAssets` | micro-entity |
| equity | 20108 | GBP | 2023-03-31 | 2024-12-27 | filed | yes | `uk-core:Equity` | micro-entity |
| equity | 20108 | GBP | 2023-03-31 | 2023-12-31 | filed | no | `uk-core:Equity` | micro-entity |
| fixed_assets | 7388 | GBP | 2023-03-31 | 2023-12-31 | filed | no | `uk-core:FixedAssets` | micro-entity |
| fixed_assets | 7388 | GBP | 2023-03-31 | 2024-12-27 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| net_assets | 20108 | GBP | 2023-03-31 | 2024-12-27 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_assets | 20108 | GBP | 2023-03-31 | 2023-12-31 | filed | no | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 28077 | GBP | 2023-03-31 | 2024-12-27 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 28077 | GBP | 2023-03-31 | 2023-12-31 | filed | no | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 35465 | GBP | 2023-03-31 | 2024-12-27 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 35465 | GBP | 2023-03-31 | 2023-12-31 | filed | no | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 0 | iso4217:GBP | 2022-03-31 | 2023-12-31 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 56028 | GBP | 2022-03-31 | 2023-12-31 | filed | yes | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 1000 | GBP | 2022-03-31 | 2023-12-31 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 52126 | GBP | 2022-03-31 | 2023-12-31 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| equity | 1 | GBP | 2022-03-31 | 2023-12-31 | filed | yes | `uk-core:Equity` | micro-entity |
| fixed_assets | 4903 | GBP | 2022-03-31 | 2023-12-31 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| net_assets | 1 | GBP | 2022-03-31 | 2023-12-31 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 51126 | GBP | 2022-03-31 | 2023-12-31 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 56029 | GBP | 2022-03-31 | 2023-12-31 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._

## GR HOLDCO LTD (`gb:06226376`)

- registration: `06226376` (GB), status active, incorporated 2007-04-25
- classification: ['62020', '70229'] (sic_2007)
- records: 3 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 56 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 0 | xbrli:pure | 2026-03-31 | 2026-08-07 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 12079 | GBP | 2026-03-31 | 2026-08-07 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 28395 | GBP | 2026-03-31 | 2026-08-07 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 16316 | GBP | 2026-03-31 | 2026-08-07 | filed | yes | `core:Equity` | micro-entity |
| net_assets | 16316 | GBP | 2026-03-31 | 2026-08-07 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 16316 | GBP | 2026-03-31 | 2026-08-07 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 16316 | GBP | 2026-03-31 | 2026-08-07 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 0 | iso4217:GBP | 2025-03-31 | 2025-07-10 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 12021 | GBP | 2025-03-31 | 2026-08-07 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 12021 | GBP | 2025-03-31 | 2025-07-10 | filed | no | `core:Creditors` | micro-entity |
| current_assets | 23003 | GBP | 2025-03-31 | 2026-08-07 | filed | yes | `core:CurrentAssets` | micro-entity |
| current_assets | 23003 | GBP | 2025-03-31 | 2025-07-10 | filed | no | `core:CurrentAssets` | micro-entity |
| equity | 10982 | GBP | 2025-03-31 | 2025-07-10 | filed | no | `core:Equity` | micro-entity |
| equity | 10982 | GBP | 2025-03-31 | 2026-08-07 | filed | yes | `core:Equity` | micro-entity |
| net_assets | 10982 | GBP | 2025-03-31 | 2026-08-07 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_assets | 10982 | GBP | 2025-03-31 | 2025-07-10 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 10982 | GBP | 2025-03-31 | 2026-08-07 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 10982 | GBP | 2025-03-31 | 2025-07-10 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 10982 | GBP | 2025-03-31 | 2025-07-10 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 10982 | GBP | 2025-03-31 | 2026-08-07 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 0 | iso4217:GBP | 2024-03-31 | 2024-07-08 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 21248 | GBP | 2024-03-31 | 2024-07-08 | filed | no | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 21248 | GBP | 2024-03-31 | 2025-07-10 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 30724 | GBP | 2024-03-31 | 2024-07-08 | filed | no | `core:CurrentAssets` | micro-entity |
| current_assets | 30724 | GBP | 2024-03-31 | 2025-07-10 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 9476 | GBP | 2024-03-31 | 2025-07-10 | filed | yes | `core:Equity` | micro-entity |
| equity | 9476 | GBP | 2024-03-31 | 2024-07-08 | filed | no | `core:Equity` | micro-entity |
| net_assets | 9476 | GBP | 2024-03-31 | 2024-07-08 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_assets | 9476 | GBP | 2024-03-31 | 2025-07-10 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 9476 | GBP | 2024-03-31 | 2025-07-10 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 9476 | GBP | 2024-03-31 | 2024-07-08 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 9476 | GBP | 2024-03-31 | 2024-07-08 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 9476 | GBP | 2024-03-31 | 2025-07-10 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 2066 | GBP | 2023-03-31 | 2024-07-08 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 6983 | GBP | 2023-03-31 | 2024-07-08 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 4917 | GBP | 2023-03-31 | 2024-07-08 | filed | yes | `core:Equity` | micro-entity |
| net_assets | 4917 | GBP | 2023-03-31 | 2024-07-08 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 4917 | GBP | 2023-03-31 | 2024-07-08 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 4917 | GBP | 2023-03-31 | 2024-07-08 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._

## NETSCRIPER LIMITED (`gb:06915709`)

- registration: `06915709` (GB), status active, incorporated 2009-05-27
- classification: ['62090'] (sic_2007)
- records: 1 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 42 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 2 | xbrli:pure | 2025-05-31 | 2026-02-26 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets | 7904 | GBP | 2025-05-31 | 2026-02-26 | filed | yes | `frs-core:CurrentAssets` | micro-entity |
| equity | 2433 | GBP | 2025-05-31 | 2026-02-26 | filed | yes | `frs-core:Equity` | micro-entity |
| fixed_assets | -65 | GBP | 2025-05-31 | 2026-02-26 | filed | yes | `frs-core:FixedAssets` | micro-entity |
| net_assets | 2433 | GBP | 2025-05-31 | 2026-02-26 | filed | yes | `frs-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 2498 | GBP | 2025-05-31 | 2026-02-26 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 2433 | GBP | 2025-05-31 | 2026-02-26 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | xbrli:pure | 2024-05-31 | 2026-02-26 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 1 | xbrli:pure | 2024-05-31 | 2025-02-27 | filed | no | `frs-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets | 3335 | GBP | 2024-05-31 | 2025-02-27 | filed | no | `frs-core:CurrentAssets` | micro-entity |
| current_assets | 3335 | GBP | 2024-05-31 | 2026-02-26 | filed | yes | `frs-core:CurrentAssets` | micro-entity |
| equity | -2482 | GBP | 2024-05-31 | 2026-02-26 | filed | yes | `frs-core:Equity` | micro-entity |
| equity | -2482 | GBP | 2024-05-31 | 2025-02-27 | filed | no | `frs-core:Equity` | micro-entity |
| fixed_assets | -657 | GBP | 2024-05-31 | 2026-02-26 | filed | yes | `frs-core:FixedAssets` | micro-entity |
| fixed_assets | -657 | GBP | 2024-05-31 | 2025-02-27 | filed | no | `frs-core:FixedAssets` | micro-entity |
| net_assets | -2482 | GBP | 2024-05-31 | 2026-02-26 | filed | yes | `frs-core:NetAssetsLiabilities` | micro-entity |
| net_assets | -2482 | GBP | 2024-05-31 | 2025-02-27 | filed | no | `frs-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | -1825 | GBP | 2024-05-31 | 2026-02-26 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | -1825 | GBP | 2024-05-31 | 2025-02-27 | filed | no | `frs-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | -2482 | GBP | 2024-05-31 | 2025-02-27 | filed | no | `frs-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | -2482 | GBP | 2024-05-31 | 2026-02-26 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 0 | xbrli:pure | 2023-05-31 | 2025-02-27 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets | 1182 | GBP | 2023-05-31 | 2025-02-27 | filed | yes | `frs-core:CurrentAssets` | micro-entity |
| equity | -5780 | GBP | 2023-05-31 | 2025-02-27 | filed | yes | `frs-core:Equity` | micro-entity |
| fixed_assets | -653 | GBP | 2023-05-31 | 2025-02-27 | filed | yes | `frs-core:FixedAssets` | micro-entity |
| net_assets | -5780 | GBP | 2023-05-31 | 2025-02-27 | filed | yes | `frs-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | -5127 | GBP | 2023-05-31 | 2025-02-27 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | -5780 | GBP | 2023-05-31 | 2025-02-27 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._

## RIYASH MEDICAL LIMITED (`gb:07480243`)

- registration: `07480243` (GB), status active, incorporated 2010-12-31
- classification: ['86101'] (sic_2007)
- records: 5 officers, 3 beneficial owners, 0 ownership statements, 0 security interests, 43 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 0 | xbrli:pure | 2025-12-31 | 2026-08-17 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 9834 | GBP | 2025-12-31 | 2026-08-17 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 16290 | GBP | 2025-12-31 | 2026-08-17 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 307883 | GBP | 2025-12-31 | 2026-08-17 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 298049 | GBP | 2025-12-31 | 2026-08-17 | filed | yes | `core:Debtors` | total-exemption-full |
| equity | 291593 | GBP | 2025-12-31 | 2026-08-17 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2025-12-31 | 2026-08-17 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 291493 | GBP | 2025-12-31 | 2026-08-17 | filed | yes | `core:Equity` | total-exemption-full |
| net_assets | 291593 | GBP | 2025-12-31 | 2026-08-17 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 291593 | GBP | 2025-12-31 | 2026-08-17 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 291593 | GBP | 2025-12-31 | 2026-08-17 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 0 | xbrli:pure | 2024-12-31 | 2025-08-01 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 250 | GBP | 2024-12-31 | 2026-08-17 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| cash | 250 | GBP | 2024-12-31 | 2025-08-01 | filed | no | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 29703 | GBP | 2024-12-31 | 2025-08-01 | filed | no | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 29703 | GBP | 2024-12-31 | 2026-08-17 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 283166 | GBP | 2024-12-31 | 2025-08-01 | filed | no | `core:CurrentAssets` | total-exemption-full |
| current_assets | 283166 | GBP | 2024-12-31 | 2026-08-17 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 282916 | GBP | 2024-12-31 | 2025-08-01 | filed | no | `core:Debtors` | total-exemption-full |
| debtors | 282916 | GBP | 2024-12-31 | 2026-08-17 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2024-12-31 | 2026-08-17 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2024-12-31 | 2025-08-01 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 253363 | GBP | 2024-12-31 | 2025-08-01 | filed | no | `core:Equity` | total-exemption-full |
| equity | 253463 | GBP | 2024-12-31 | 2026-08-17 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 253463 | GBP | 2024-12-31 | 2025-08-01 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 253363 | GBP | 2024-12-31 | 2026-08-17 | filed | yes | `core:Equity` | total-exemption-full |
| net_assets | 253463 | GBP | 2024-12-31 | 2026-08-17 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 253463 | GBP | 2024-12-31 | 2025-08-01 | filed | no | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 253463 | GBP | 2024-12-31 | 2026-08-17 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 253463 | GBP | 2024-12-31 | 2025-08-01 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 253463 | GBP | 2024-12-31 | 2026-08-17 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 253463 | GBP | 2024-12-31 | 2025-08-01 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| cash | 38610 | GBP | 2023-12-31 | 2025-08-01 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 52220 | GBP | 2023-12-31 | 2025-08-01 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 225311 | GBP | 2023-12-31 | 2025-08-01 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 186701 | GBP | 2023-12-31 | 2025-08-01 | filed | yes | `core:Debtors` | total-exemption-full |
| equity | 173091 | GBP | 2023-12-31 | 2025-08-01 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 172991 | GBP | 2023-12-31 | 2025-08-01 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2023-12-31 | 2025-08-01 | filed | yes | `core:Equity` | total-exemption-full |
| net_assets | 173091 | GBP | 2023-12-31 | 2025-08-01 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 173091 | GBP | 2023-12-31 | 2025-08-01 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 173091 | GBP | 2023-12-31 | 2025-08-01 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |

_No coverage facts for the latest run._

## BLACK CAT ANALYTICS LIMITED (`gb:07971776`)

- registration: `07971776` (GB), status active, incorporated 2012-03-01
- classification: ['62020', '86220'] (sic_2007)
- records: 1 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 32 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 1 | iso4217:GBP | 2026-03-31 | 2026-05-08 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 0 | GBP | 2026-03-31 | 2026-05-08 | filed | yes | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 0 | GBP | 2026-03-31 | 2026-05-08 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 0 | GBP | 2026-03-31 | 2026-05-08 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| equity | 1 | GBP | 2026-03-31 | 2026-05-08 | filed | yes | `uk-core:Equity` | micro-entity |
| fixed_assets | 0 | GBP | 2026-03-31 | 2026-05-08 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| net_assets | 1 | GBP | 2026-03-31 | 2026-05-08 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 0 | GBP | 2026-03-31 | 2026-05-08 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 1 | GBP | 2026-03-31 | 2026-05-08 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | iso4217:GBP | 2025-03-31 | 2025-04-07 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 1 | iso4217:GBP | 2025-03-31 | 2026-05-08 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 0 | GBP | 2025-03-31 | 2025-04-07 | filed | no | `core:Creditors` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 0 | GBP | 2025-03-31 | 2026-05-08 | filed | yes | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 0 | GBP | 2025-03-31 | 2025-04-07 | filed | no | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 0 | GBP | 2025-03-31 | 2026-05-08 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 0 | GBP | 2025-03-31 | 2025-04-07 | filed | no | `core:CurrentAssets` | micro-entity |
| current_assets | 0 | GBP | 2025-03-31 | 2026-05-08 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| depreciation_amortisation | 0 | GBP | 2025-03-31 | 2025-04-07 | filed | yes | `core:DepreciationAmortisationImpairmentExpense` | micro-entity |
| equity | 1 | GBP | 2025-03-31 | 2026-05-08 | filed | yes | `uk-core:Equity` | micro-entity |
| equity | 1 | GBP | 2025-03-31 | 2025-04-07 | filed | no | `core:Equity` | micro-entity |
| fixed_assets | 0 | GBP | 2025-03-31 | 2026-05-08 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| fixed_assets | 0 | GBP | 2025-03-31 | 2025-04-07 | filed | no | `core:FixedAssets` | micro-entity |
| net_assets | 1 | GBP | 2025-03-31 | 2026-05-08 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_assets | 1 | GBP | 2025-03-31 | 2025-04-07 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 0 | GBP | 2025-03-31 | 2025-04-07 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 0 | GBP | 2025-03-31 | 2026-05-08 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| profit_for_period | 6250 | GBP | 2025-03-31 | 2025-04-07 | filed | yes | `core:ProfitLoss` | micro-entity |
| revenue | 6250 | GBP | 2025-03-31 | 2025-04-07 | filed | yes | `core:TurnoverRevenue` | micro-entity |
| staff_costs | 0 | GBP | 2025-03-31 | 2025-04-07 | filed | yes | `core:StaffCostsEmployeeBenefitsExpense` | micro-entity |
| total_assets_less_current_liabilities | 1 | GBP | 2025-03-31 | 2026-05-08 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 1 | GBP | 2025-03-31 | 2025-04-07 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | iso4217:GBP | 2024-03-31 | 2024-10-25 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | dormant |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 0 | GBP | 2024-03-31 | 2024-10-25 | filed | no | `core:Creditors` | dormant |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 0 | GBP | 2024-03-31 | 2025-04-07 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 0 | GBP | 2024-03-31 | 2024-10-25 | filed | no | `core:Creditors` | dormant |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 0 | GBP | 2024-03-31 | 2025-04-07 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 0 | GBP | 2024-03-31 | 2024-10-25 | filed | no | `core:CurrentAssets` | dormant |
| current_assets | 0 | GBP | 2024-03-31 | 2025-04-07 | filed | yes | `core:CurrentAssets` | micro-entity |
| depreciation_amortisation | 0 | GBP | 2024-03-31 | 2025-04-07 | filed | yes | `core:DepreciationAmortisationImpairmentExpense` | micro-entity |
| equity | 1 | GBP | 2024-03-31 | 2024-10-25 | filed | no | `core:Equity` | dormant |
| equity | 1 | GBP | 2024-03-31 | 2025-04-07 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 0 | GBP | 2024-03-31 | 2024-10-25 | filed | no | `core:FixedAssets` | dormant |
| fixed_assets | 0 | GBP | 2024-03-31 | 2025-04-07 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | 1 | GBP | 2024-03-31 | 2024-10-25 | filed | no | `core:NetAssetsLiabilities` | dormant |
| net_assets | 1 | GBP | 2024-03-31 | 2025-04-07 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 0 | GBP | 2024-03-31 | 2024-10-25 | filed | no | `core:NetCurrentAssetsLiabilities` | dormant |
| net_current_assets | 0 | GBP | 2024-03-31 | 2025-04-07 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| profit_for_period | 0 | GBP | 2024-03-31 | 2025-04-07 | filed | yes | `core:ProfitLoss` | micro-entity |
| revenue | 0 | GBP | 2024-03-31 | 2025-04-07 | filed | yes | `core:TurnoverRevenue` | micro-entity |
| staff_costs | 0 | GBP | 2024-03-31 | 2025-04-07 | filed | yes | `core:StaffCostsEmployeeBenefitsExpense` | micro-entity |
| total_assets_less_current_liabilities | 1 | GBP | 2024-03-31 | 2025-04-07 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 1 | GBP | 2024-03-31 | 2024-10-25 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | dormant |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 0 | GBP | 2023-03-31 | 2024-10-25 | filed | yes | `core:Creditors` | dormant |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 0 | GBP | 2023-03-31 | 2024-10-25 | filed | yes | `core:Creditors` | dormant |
| current_assets | 0 | GBP | 2023-03-31 | 2024-10-25 | filed | yes | `core:CurrentAssets` | dormant |
| equity | 1 | GBP | 2023-03-31 | 2024-10-25 | filed | yes | `core:Equity` | dormant |
| fixed_assets | 0 | GBP | 2023-03-31 | 2024-10-25 | filed | yes | `core:FixedAssets` | dormant |
| net_assets | 1 | GBP | 2023-03-31 | 2024-10-25 | filed | yes | `core:NetAssetsLiabilities` | dormant |
| net_current_assets | 0 | GBP | 2023-03-31 | 2024-10-25 | filed | yes | `core:NetCurrentAssetsLiabilities` | dormant |
| total_assets_less_current_liabilities | 1 | GBP | 2023-03-31 | 2024-10-25 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | dormant |

_No coverage facts for the latest run._

## DATAWEB BUSINESS SERVICES LIMITED (`gb:08444080`)

- registration: `08444080` (GB), status active, incorporated 2013-03-14
- classification: ['62090'] (sic_2007)
- records: 3 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 37 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 2 | iso4217:GBP | 2026-03-31 | 2026-09-02 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 39359 | GBP | 2026-03-31 | 2026-09-02 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 55787 | GBP | 2026-03-31 | 2026-09-02 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| equity | 29842 | GBP | 2026-03-31 | 2026-09-02 | filed | yes | `uk-core:Equity` | micro-entity |
| fixed_assets | 13414 | GBP | 2026-03-31 | 2026-09-02 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| net_assets | 29842 | GBP | 2026-03-31 | 2026-09-02 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 16428 | GBP | 2026-03-31 | 2026-09-02 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 29842 | GBP | 2026-03-31 | 2026-09-02 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 2 | iso4217:GBP | 2025-03-31 | 2026-09-02 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 2 | iso4217:GBP | 2025-03-31 | 2025-08-20 | filed | no | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 43239 | GBP | 2025-03-31 | 2025-08-20 | filed | no | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 43239 | GBP | 2025-03-31 | 2026-09-02 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 68675 | GBP | 2025-03-31 | 2025-08-20 | filed | no | `uk-core:CurrentAssets` | micro-entity |
| current_assets | 68675 | GBP | 2025-03-31 | 2026-09-02 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| equity | 26486 | GBP | 2025-03-31 | 2025-08-20 | filed | no | `uk-core:Equity` | micro-entity |
| equity | 26486 | GBP | 2025-03-31 | 2026-09-02 | filed | yes | `uk-core:Equity` | micro-entity |
| fixed_assets | 1050 | GBP | 2025-03-31 | 2026-09-02 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| fixed_assets | 1050 | GBP | 2025-03-31 | 2025-08-20 | filed | no | `uk-core:FixedAssets` | micro-entity |
| net_assets | 26486 | GBP | 2025-03-31 | 2025-08-20 | filed | no | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_assets | 26486 | GBP | 2025-03-31 | 2026-09-02 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 25436 | GBP | 2025-03-31 | 2025-08-20 | filed | no | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 25436 | GBP | 2025-03-31 | 2026-09-02 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 26486 | GBP | 2025-03-31 | 2026-09-02 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 26486 | GBP | 2025-03-31 | 2025-08-20 | filed | no | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 2 | iso4217:GBP | 2024-03-31 | 2024-07-07 | filed | no | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 2 | iso4217:GBP | 2024-03-31 | 2025-08-20 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 38766 | GBP | 2024-03-31 | 2025-08-20 | filed | yes | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 38766 | GBP | 2024-03-31 | 2024-07-07 | filed | no | `uk-core:Creditors` | micro-entity |
| current_assets | 55208 | GBP | 2024-03-31 | 2025-08-20 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| current_assets | 55208 | GBP | 2024-03-31 | 2024-07-07 | filed | no | `uk-core:CurrentAssets` | micro-entity |
| equity | 17718 | GBP | 2024-03-31 | 2024-07-07 | filed | no | `uk-core:Equity` | micro-entity |
| equity | 17718 | GBP | 2024-03-31 | 2025-08-20 | filed | yes | `uk-core:Equity` | micro-entity |
| fixed_assets | 1276 | GBP | 2024-03-31 | 2024-07-07 | filed | no | `uk-core:FixedAssets` | micro-entity |
| fixed_assets | 1276 | GBP | 2024-03-31 | 2025-08-20 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| net_assets | 17718 | GBP | 2024-03-31 | 2025-08-20 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_assets | 17718 | GBP | 2024-03-31 | 2024-07-07 | filed | no | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 16442 | GBP | 2024-03-31 | 2025-08-20 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 16442 | GBP | 2024-03-31 | 2024-07-07 | filed | no | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 17718 | GBP | 2024-03-31 | 2025-08-20 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 17718 | GBP | 2024-03-31 | 2024-07-07 | filed | no | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 2 | iso4217:GBP | 2023-03-31 | 2024-07-07 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 79647 | GBP | 2023-03-31 | 2024-07-07 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 78247 | GBP | 2023-03-31 | 2024-07-07 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| equity | 48 | GBP | 2023-03-31 | 2024-07-07 | filed | yes | `uk-core:Equity` | micro-entity |
| fixed_assets | 1448 | GBP | 2023-03-31 | 2024-07-07 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| net_assets | 48 | GBP | 2023-03-31 | 2024-07-07 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 1400 | GBP | 2023-03-31 | 2024-07-07 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 48 | GBP | 2023-03-31 | 2024-07-07 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._

## EDIFACE LTD (`gb:08886142`)

- registration: `08886142` (GB), status active, incorporated 2014-02-11
- classification: ['62012'] (sic_2007)
- records: 5 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 34 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 0 | iso4217:GBP | 2025-05-31 | 2026-02-18 | filed | yes | `ns3:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 221982 | GBP | 2025-05-31 | 2026-02-18 | filed | yes | `ns3:Creditors` | micro-entity |
| current_assets | 3735 | GBP | 2025-05-31 | 2026-02-18 | filed | yes | `ns3:CurrentAssets` | micro-entity |
| equity | 78785 | GBP | 2025-05-31 | 2026-02-18 | filed | yes | `ns3:Equity` | micro-entity |
| fixed_assets | 140212 | GBP | 2025-05-31 | 2026-02-18 | filed | yes | `ns3:FixedAssets` | micro-entity |
| net_assets | 78785 | GBP | 2025-05-31 | 2026-02-18 | filed | yes | `ns3:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 218997 | GBP | 2025-05-31 | 2026-02-18 | filed | yes | `ns3:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 78785 | GBP | 2025-05-31 | 2026-02-18 | filed | yes | `ns3:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 0 | iso4217:GBP | 2024-05-31 | 2024-09-12 | filed | yes | `ns3:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 209025 | GBP | 2024-05-31 | 2024-09-12 | filed | no | `ns3:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 209025 | GBP | 2024-05-31 | 2026-02-18 | filed | yes | `ns3:Creditors` | micro-entity |
| current_assets | 751 | GBP | 2024-05-31 | 2026-02-18 | filed | yes | `ns3:CurrentAssets` | micro-entity |
| current_assets | 751 | GBP | 2024-05-31 | 2024-09-12 | filed | no | `ns3:CurrentAssets` | micro-entity |
| equity | 68023 | GBP | 2024-05-31 | 2024-09-12 | filed | no | `ns3:Equity` | micro-entity |
| equity | 68023 | GBP | 2024-05-31 | 2026-02-18 | filed | yes | `ns3:Equity` | micro-entity |
| fixed_assets | 141001 | GBP | 2024-05-31 | 2026-02-18 | filed | yes | `ns3:FixedAssets` | micro-entity |
| fixed_assets | 141001 | GBP | 2024-05-31 | 2024-09-12 | filed | no | `ns3:FixedAssets` | micro-entity |
| net_assets | 68023 | GBP | 2024-05-31 | 2026-02-18 | filed | yes | `ns3:NetAssetsLiabilities` | micro-entity |
| net_assets | 68023 | GBP | 2024-05-31 | 2024-09-12 | filed | no | `ns3:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 209024 | GBP | 2024-05-31 | 2026-02-18 | filed | yes | `ns3:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 209024 | GBP | 2024-05-31 | 2024-09-12 | filed | no | `ns3:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 68023 | GBP | 2024-05-31 | 2024-09-12 | filed | no | `ns3:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 68023 | GBP | 2024-05-31 | 2026-02-18 | filed | yes | `ns3:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 0 | iso4217:GBP | 2023-05-31 | 2023-10-02 | filed | yes | `ns3:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 192503 | GBP | 2023-05-31 | 2024-09-12 | filed | yes | `ns3:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 192503 | GBP | 2023-05-31 | 2023-10-02 | filed | no | `ns3:Creditors` | micro-entity |
| current_assets | 8427 | GBP | 2023-05-31 | 2024-09-12 | filed | yes | `ns3:CurrentAssets` | micro-entity |
| current_assets | 8427 | GBP | 2023-05-31 | 2023-10-02 | filed | no | `ns3:CurrentAssets` | micro-entity |
| equity | 53510 | GBP | 2023-05-31 | 2023-10-02 | filed | no | `ns3:Equity` | micro-entity |
| equity | 53510 | GBP | 2023-05-31 | 2024-09-12 | filed | yes | `ns3:Equity` | micro-entity |
| fixed_assets | 131316 | GBP | 2023-05-31 | 2024-09-12 | filed | yes | `ns3:FixedAssets` | micro-entity |
| fixed_assets | 131316 | GBP | 2023-05-31 | 2023-10-02 | filed | no | `ns3:FixedAssets` | micro-entity |
| net_assets | 53510 | GBP | 2023-05-31 | 2023-10-02 | filed | no | `ns3:NetAssetsLiabilities` | micro-entity |
| net_assets | 53510 | GBP | 2023-05-31 | 2024-09-12 | filed | yes | `ns3:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 184826 | GBP | 2023-05-31 | 2023-10-02 | filed | no | `ns3:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 184826 | GBP | 2023-05-31 | 2024-09-12 | filed | yes | `ns3:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 53510 | GBP | 2023-05-31 | 2024-09-12 | filed | yes | `ns3:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 53510 | GBP | 2023-05-31 | 2023-10-02 | filed | no | `ns3:TotalAssetsLessCurrentLiabilities` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 174821 | GBP | 2022-05-31 | 2023-10-02 | filed | yes | `ns3:Creditors` | micro-entity |
| current_assets | 6093 | GBP | 2022-05-31 | 2023-10-02 | filed | yes | `ns3:CurrentAssets` | micro-entity |
| equity | 57072 | GBP | 2022-05-31 | 2023-10-02 | filed | yes | `ns3:Equity` | micro-entity |
| fixed_assets | 112356 | GBP | 2022-05-31 | 2023-10-02 | filed | yes | `ns3:FixedAssets` | micro-entity |
| net_assets | 57072 | GBP | 2022-05-31 | 2023-10-02 | filed | yes | `ns3:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 169428 | GBP | 2022-05-31 | 2023-10-02 | filed | yes | `ns3:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 57072 | GBP | 2022-05-31 | 2023-10-02 | filed | yes | `ns3:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._
