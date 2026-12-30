# Ingest spot-check

- database: `data/engine.db`
- latest run: `20261230T090232Z-33c5bcca`
- companies in store: 86600; sampled: 10 (deterministic stride)

Every figure below is a filed observation citing its source document's period end and filed date; `current = no` marks superseded observations retained for the restatement record.

## WEST YORKSHIRE SOCIETY OF ARCHITECTS (`gb:00021805`)

- registration: `00021805` (GB), status active, incorporated 1885-11-14
- classification: ['71111'] (sic_2007)
- records: 23 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 136 filings, 0 events, 3 source documents

_No figures persisted for this company._

_No coverage facts for the latest run._

## SPRINGVALE ENVIRONMENT LIMITED (`gb:03289136`)

- registration: `03289136` (GB), status active, incorporated 1996-12-09
- classification: ['02100', '68209', '71112'] (sic_2007)
- records: 4 officers, 2 beneficial owners, 0 ownership statements, 3 security interests, 82 filings, 1 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 0.02 | xbrli:pure | 2025-06-30 | 2026-03-31 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 4618 | GBP | 2025-06-30 | 2026-03-31 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_after_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'Non-currentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 116250 | GBP | 2025-06-30 | 2026-03-31 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 6851 | GBP | 2025-06-30 | 2026-03-31 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 4618 | GBP | 2025-06-30 | 2026-03-31 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 0 | GBP | 2025-06-30 | 2026-03-31 | filed | yes | `core:Debtors` | total-exemption-full |
| equity | 411074 | GBP | 2025-06-30 | 2026-03-31 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 64745 | GBP | 2025-06-30 | 2026-03-31 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 2 | GBP | 2025-06-30 | 2026-03-31 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RevaluationReserve'}` | 346327 | GBP | 2025-06-30 | 2026-03-31 | filed | yes | `core:Equity` | total-exemption-full |
| net_assets | 411074 | GBP | 2025-06-30 | 2026-03-31 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | -2233 | GBP | 2025-06-30 | 2026-03-31 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| tax_charge | 130 | GBP | 2025-06-30 | 2026-03-31 | filed | yes | `core:TaxTaxCreditOnProfitOrLossOnOrdinaryActivities` | total-exemption-full |
| total_assets_less_current_liabilities | 642767 | GBP | 2025-06-30 | 2026-03-31 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 0.02 | xbrli:pure | 2024-06-30 | 2026-03-31 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2024-06-30 | 2024-12-04 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 9318 | GBP | 2024-06-30 | 2026-03-31 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| cash | 9318 | GBP | 2024-06-30 | 2024-12-04 | filed | no | `core:CashBankOnHand` | total-exemption-full |
| creditors_after_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'Non-currentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 116250 | GBP | 2024-06-30 | 2026-03-31 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_after_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'Non-currentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 116250 | GBP | 2024-06-30 | 2024-12-04 | filed | no | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 18540 | GBP | 2024-06-30 | 2026-03-31 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 18540 | GBP | 2024-06-30 | 2024-12-04 | filed | no | `core:Creditors` | total-exemption-full |
| current_assets | 10417 | GBP | 2024-06-30 | 2026-03-31 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| current_assets | 10417 | GBP | 2024-06-30 | 2024-12-04 | filed | no | `core:CurrentAssets` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 1099 | GBP | 2024-06-30 | 2024-12-04 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments'}` | 1099 | GBP | 2024-06-30 | 2024-12-04 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors | 1099 | GBP | 2024-06-30 | 2026-03-31 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 58855 | GBP | 2024-06-30 | 2026-03-31 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 408934 | GBP | 2024-06-30 | 2026-03-31 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 408934 | GBP | 2024-06-30 | 2024-12-04 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RevaluationReserve'}` | 350077 | GBP | 2024-06-30 | 2026-03-31 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 2 | GBP | 2024-06-30 | 2024-12-04 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 58855 | GBP | 2024-06-30 | 2024-12-04 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 2 | GBP | 2024-06-30 | 2026-03-31 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RevaluationReserve'}` | 350077 | GBP | 2024-06-30 | 2024-12-04 | filed | no | `core:Equity` | total-exemption-full |
| net_assets | 408934 | GBP | 2024-06-30 | 2026-03-31 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 408934 | GBP | 2024-06-30 | 2024-12-04 | filed | no | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | -8123 | GBP | 2024-06-30 | 2024-12-04 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | -8123 | GBP | 2024-06-30 | 2026-03-31 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| profit_for_period | 11636 | GBP | 2024-06-30 | 2024-12-04 | filed | yes | `core:ProfitLoss` | total-exemption-full |
| profit_for_period `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 11636 | GBP | 2024-06-30 | 2024-12-04 | filed | yes | `core:ProfitLoss` | total-exemption-full |
| tax_charge | 2729 | GBP | 2024-06-30 | 2026-03-31 | filed | yes | `core:TaxTaxCreditOnProfitOrLossOnOrdinaryActivities` | total-exemption-full |
| total_assets_less_current_liabilities | 641877 | GBP | 2024-06-30 | 2026-03-31 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 641877 | GBP | 2024-06-30 | 2024-12-04 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2023-06-30 | 2024-03-08 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2023-06-30 | 2024-12-04 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 7733 | GBP | 2023-06-30 | 2024-03-08 | filed | no | `core:CashBankOnHand` | total-exemption-full |
| cash | 7733 | GBP | 2023-06-30 | 2024-12-04 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_after_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'Non-currentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 116250 | GBP | 2023-06-30 | 2024-03-08 | filed | no | `core:Creditors` | total-exemption-full |
| creditors_after_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'Non-currentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 116250 | GBP | 2023-06-30 | 2024-12-04 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 5426 | GBP | 2023-06-30 | 2024-03-08 | filed | no | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 5426 | GBP | 2023-06-30 | 2024-12-04 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 9667 | GBP | 2023-06-30 | 2024-12-04 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| current_assets | 9667 | GBP | 2023-06-30 | 2024-03-08 | filed | no | `core:CurrentAssets` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments'}` | 1934 | GBP | 2023-06-30 | 2024-12-04 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 1934 | GBP | 2023-06-30 | 2024-03-08 | filed | no | `core:Debtors` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments'}` | 1934 | GBP | 2023-06-30 | 2024-03-08 | filed | no | `core:Debtors` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 1934 | GBP | 2023-06-30 | 2024-12-04 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RevaluationReserve'}` | 350077 | GBP | 2023-06-30 | 2024-12-04 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 421298 | GBP | 2023-06-30 | 2024-12-04 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 71219 | GBP | 2023-06-30 | 2024-03-08 | filed | no | `core:Equity` | total-exemption-full |
| equity | 421298 | GBP | 2023-06-30 | 2024-03-08 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 71219 | GBP | 2023-06-30 | 2024-12-04 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 2 | GBP | 2023-06-30 | 2024-12-04 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 2 | GBP | 2023-06-30 | 2024-03-08 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RevaluationReserve'}` | 350077 | GBP | 2023-06-30 | 2024-03-08 | filed | no | `core:Equity` | total-exemption-full |
| net_assets | 421298 | GBP | 2023-06-30 | 2024-03-08 | filed | no | `core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 421298 | GBP | 2023-06-30 | 2024-12-04 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 4241 | GBP | 2023-06-30 | 2024-03-08 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 4241 | GBP | 2023-06-30 | 2024-12-04 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| profit_for_period `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 12615 | GBP | 2023-06-30 | 2024-12-04 | filed | yes | `core:ProfitLoss` | total-exemption-full |
| profit_for_period | 12615 | GBP | 2023-06-30 | 2024-12-04 | filed | yes | `core:ProfitLoss` | total-exemption-full |
| profit_for_period | 12615 | GBP | 2023-06-30 | 2024-03-08 | filed | no | `core:ProfitLoss` | total-exemption-full |
| profit_for_period `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 12615 | GBP | 2023-06-30 | 2024-03-08 | filed | no | `core:ProfitLoss` | total-exemption-full |
| total_assets_less_current_liabilities | 654241 | GBP | 2023-06-30 | 2024-12-04 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 654241 | GBP | 2023-06-30 | 2024-03-08 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2022-06-30 | 2024-03-08 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 13177 | GBP | 2022-06-30 | 2024-03-08 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_after_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'Non-currentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 116250 | GBP | 2022-06-30 | 2024-03-08 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 5553 | GBP | 2022-06-30 | 2024-03-08 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 13179 | GBP | 2022-06-30 | 2024-03-08 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments'}` | 2 | GBP | 2022-06-30 | 2024-03-08 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 2 | GBP | 2022-06-30 | 2024-03-08 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 2 | GBP | 2022-06-30 | 2024-12-04 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 74604 | GBP | 2022-06-30 | 2024-03-08 | filed | no | `core:Equity` | total-exemption-full |
| equity | 74606 | GBP | 2022-06-30 | 2024-12-04 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 74606 | GBP | 2022-06-30 | 2024-03-08 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 2 | GBP | 2022-06-30 | 2024-03-08 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 74604 | GBP | 2022-06-30 | 2024-12-04 | filed | yes | `core:Equity` | total-exemption-full |
| net_assets | 74606 | GBP | 2022-06-30 | 2024-03-08 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 7626 | GBP | 2022-06-30 | 2024-03-08 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| profit_for_period `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 10080 | GBP | 2022-06-30 | 2024-03-08 | filed | yes | `core:ProfitLoss` | total-exemption-full |
| profit_for_period | 10080 | GBP | 2022-06-30 | 2024-03-08 | filed | yes | `core:ProfitLoss` | total-exemption-full |
| total_assets_less_current_liabilities | 190856 | GBP | 2022-06-30 | 2024-03-08 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 2 | GBP | 2021-06-30 | 2024-03-08 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 64524 | GBP | 2021-06-30 | 2024-03-08 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 64526 | GBP | 2021-06-30 | 2024-03-08 | filed | yes | `core:Equity` | total-exemption-full |

_No coverage facts for the latest run._

- event restatement @ 2026-03-31: `{"superseded_document_id": "gb:03289136:doc:rb1ERoFhVrgE-JhEEiN1g5iVDMrhjwvpTYj_NUmJrLk", "restatements": [{"concept": "average_employees", "period_end": "2024-06-30", "old_value": "2.0000", "new_valu`

## JAM MANAGEMENT CONSULTANCY LIMITED (`gb:04249807`)

- registration: `04249807` (GB), status active, incorporated 2001-07-10
- classification: ['62020'] (sic_2007)
- records: 4 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 61 filings, 1 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 1 | iso4217:GBP | 2025-07-31 | 2026-04-25 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 0 | GBP | 2025-07-31 | 2026-04-25 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 37800 | GBP | 2025-07-31 | 2026-04-25 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| equity | 37800 | GBP | 2025-07-31 | 2026-04-25 | filed | yes | `uk-core:Equity` | micro-entity |
| net_assets | 37800 | GBP | 2025-07-31 | 2026-04-25 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 37800 | GBP | 2025-07-31 | 2026-04-25 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 37800 | GBP | 2025-07-31 | 2026-04-25 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 2 | iso4217:GBP | 2024-07-31 | 2026-04-25 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 2 | iso4217:GBP | 2024-07-31 | 2025-04-08 | filed | no | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 1000 | GBP | 2024-07-31 | 2025-04-08 | filed | yes | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 1000 | GBP | 2024-07-31 | 2026-04-25 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 35000 | GBP | 2024-07-31 | 2026-04-25 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| current_assets | 35000 | GBP | 2024-07-31 | 2025-04-08 | filed | no | `uk-core:CurrentAssets` | micro-entity |
| equity | 34000 | GBP | 2024-07-31 | 2026-04-25 | filed | yes | `uk-core:Equity` | micro-entity |
| equity | 34000 | GBP | 2024-07-31 | 2025-04-08 | filed | no | `uk-core:Equity` | micro-entity |
| net_assets | 34000 | GBP | 2024-07-31 | 2026-04-25 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_assets | 34000 | GBP | 2024-07-31 | 2025-04-08 | filed | no | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 34000 | GBP | 2024-07-31 | 2026-04-25 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 35000 | GBP | 2024-07-31 | 2025-04-08 | filed | no | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 35000 | GBP | 2024-07-31 | 2025-04-08 | filed | no | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 34000 | GBP | 2024-07-31 | 2026-04-25 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 2 | iso4217:GBP | 2023-07-31 | 2024-04-28 | filed | no | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 2 | iso4217:GBP | 2023-07-31 | 2025-04-08 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 5000 | GBP | 2023-07-31 | 2024-04-28 | filed | no | `uk-core:Creditors` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 5000 | GBP | 2023-07-31 | 2025-04-08 | filed | yes | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 0 | GBP | 2023-07-31 | 2024-04-28 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 35000 | GBP | 2023-07-31 | 2025-04-08 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| current_assets | 35000 | GBP | 2023-07-31 | 2024-04-28 | filed | no | `uk-core:CurrentAssets` | micro-entity |
| equity | 30000 | GBP | 2023-07-31 | 2025-04-08 | filed | yes | `uk-core:Equity` | micro-entity |
| equity | 30000 | GBP | 2023-07-31 | 2024-04-28 | filed | no | `uk-core:Equity` | micro-entity |
| net_assets | 30000 | GBP | 2023-07-31 | 2024-04-28 | filed | no | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_assets | 30000 | GBP | 2023-07-31 | 2025-04-08 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 35000 | GBP | 2023-07-31 | 2024-04-28 | filed | no | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 35000 | GBP | 2023-07-31 | 2025-04-08 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 35000 | GBP | 2023-07-31 | 2025-04-08 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 35000 | GBP | 2023-07-31 | 2024-04-28 | filed | no | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | iso4217:GBP | 2022-07-31 | 2024-04-28 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 6000 | GBP | 2022-07-31 | 2024-04-28 | filed | yes | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 682 | GBP | 2022-07-31 | 2024-04-28 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 40699 | GBP | 2022-07-31 | 2024-04-28 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| equity | 34017 | GBP | 2022-07-31 | 2024-04-28 | filed | yes | `uk-core:Equity` | micro-entity |
| net_assets | 34017 | GBP | 2022-07-31 | 2024-04-28 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 40017 | GBP | 2022-07-31 | 2024-04-28 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 40017 | GBP | 2022-07-31 | 2024-04-28 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._

- event restatement @ 2026-04-25: `{"superseded_document_id": "gb:04249807:doc:7bb4az_UJzu2wUvH0sJ63sakyfOOP77LdfkA2qcms2I", "restatements": [{"concept": "net_current_assets", "period_end": "2024-07-31", "old_value": "35000.0000", "new`

## M J MAYFIELD LIMITED (`gb:05229464`)

- registration: `05229464` (GB), status active, incorporated 2004-09-13
- classification: ['62090'] (sic_2007)
- records: 5 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 76 filings, 1 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 2 | xbrli:pure | 2025-09-30 | 2026-02-19 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets | 186995 | GBP | 2025-09-30 | 2026-02-19 | filed | yes | `ns5:CurrentAssets` | micro-entity |
| equity | 145098 | GBP | 2025-09-30 | 2026-02-19 | filed | yes | `ns5:Equity` | micro-entity |
| fixed_assets | 1466 | GBP | 2025-09-30 | 2026-02-19 | filed | yes | `ns5:FixedAssets` | micro-entity |
| net_current_assets | 143632 | GBP | 2025-09-30 | 2026-02-19 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 145098 | GBP | 2025-09-30 | 2026-02-19 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 2 | xbrli:pure | 2024-09-30 | 2024-11-26 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2024-09-30 | 2026-02-19 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | micro-entity |
| cash | 177010 | GBP | 2024-09-30 | 2024-11-26 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 48148 | GBP | 2024-09-30 | 2024-11-26 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 220049 | GBP | 2024-09-30 | 2026-02-19 | filed | yes | `ns5:CurrentAssets` | micro-entity |
| current_assets | 220050 | GBP | 2024-09-30 | 2024-11-26 | filed | no | `core:CurrentAssets` | total-exemption-full |
| debtors | 43040 | GBP | 2024-09-30 | 2024-11-26 | filed | yes | `core:Debtors` | total-exemption-full |
| equity | 171902 | GBP | 2024-09-30 | 2024-11-26 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2024-09-30 | 2024-11-26 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 171902 | GBP | 2024-09-30 | 2026-02-19 | filed | yes | `ns5:Equity` | micro-entity |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 171802 | GBP | 2024-09-30 | 2024-11-26 | filed | yes | `core:Equity` | total-exemption-full |
| fixed_assets | 0 | GBP | 2024-09-30 | 2026-02-19 | filed | yes | `ns5:FixedAssets` | micro-entity |
| net_assets | 171902 | GBP | 2024-09-30 | 2024-11-26 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 171902 | GBP | 2024-09-30 | 2024-11-26 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 171902 | GBP | 2024-09-30 | 2026-02-19 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 171902 | GBP | 2024-09-30 | 2026-02-19 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 2 | xbrli:pure | 2023-09-30 | 2024-11-26 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2023-09-30 | 2024-01-03 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 181698 | GBP | 2023-09-30 | 2024-11-26 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| cash | 181698 | GBP | 2023-09-30 | 2024-01-03 | filed | no | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 48082 | GBP | 2023-09-30 | 2024-11-26 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 48082 | GBP | 2023-09-30 | 2024-01-03 | filed | no | `core:Creditors` | total-exemption-full |
| current_assets | 217618 | GBP | 2023-09-30 | 2024-01-03 | filed | no | `core:CurrentAssets` | total-exemption-full |
| current_assets | 217618 | GBP | 2023-09-30 | 2024-11-26 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 35920 | GBP | 2023-09-30 | 2024-11-26 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors | 35920 | GBP | 2023-09-30 | 2024-01-03 | filed | no | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 170601 | GBP | 2023-09-30 | 2024-01-03 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2023-09-30 | 2024-11-26 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 170701 | GBP | 2023-09-30 | 2024-01-03 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2023-09-30 | 2024-01-03 | filed | no | `core:Equity` | total-exemption-full |
| equity | 170701 | GBP | 2023-09-30 | 2024-11-26 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 170601 | GBP | 2023-09-30 | 2024-11-26 | filed | yes | `core:Equity` | total-exemption-full |
| net_assets | 170701 | GBP | 2023-09-30 | 2024-01-03 | filed | no | `core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 170701 | GBP | 2023-09-30 | 2024-11-26 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 169536 | GBP | 2023-09-30 | 2024-11-26 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 169536 | GBP | 2023-09-30 | 2024-01-03 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2022-09-30 | 2024-01-03 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 197011 | GBP | 2022-09-30 | 2024-01-03 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 35135 | GBP | 2022-09-30 | 2024-01-03 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 198538 | GBP | 2022-09-30 | 2024-01-03 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 1527 | GBP | 2022-09-30 | 2024-01-03 | filed | yes | `core:Debtors` | total-exemption-full |
| equity | 165992 | GBP | 2022-09-30 | 2024-01-03 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2022-09-30 | 2024-01-03 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 165892 | GBP | 2022-09-30 | 2024-01-03 | filed | yes | `core:Equity` | total-exemption-full |
| net_assets | 165992 | GBP | 2022-09-30 | 2024-01-03 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 163403 | GBP | 2022-09-30 | 2024-01-03 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |

_No coverage facts for the latest run._

- event restatement @ 2026-02-19: `{"superseded_document_id": "gb:05229464:doc:_PV4jDCN_aHm744BEnTGt4KpUhgkJTxFxhiz-CtD-7k", "restatements": [{"concept": "current_assets", "period_end": "2024-09-30", "old_value": "220050.0000", "new_va`

## AUDAX GLOBAL SOLUTIONS LIMITED (`gb:06154507`)

- registration: `06154507` (GB), status active, incorporated 2007-03-12
- classification: ['26309', '62090'] (sic_2007)
- records: 7 officers, 1 beneficial owners, 0 ownership statements, 1 security interests, 75 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 6 | xbrli:pure | 2026-02-28 | 2026-07-27 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 73213 | GBP | 2026-02-28 | 2026-07-27 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments'}` | 97332 | GBP | 2026-02-28 | 2026-07-27 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 105895 | GBP | 2026-02-28 | 2026-07-27 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 105995 | GBP | 2026-02-28 | 2026-07-27 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2026-02-28 | 2026-07-27 | filed | yes | `core:Equity` | total-exemption-full |
| net_assets | 105995 | GBP | 2026-02-28 | 2026-07-27 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| average_employees | 6 | xbrli:pure | 2025-02-28 | 2025-06-11 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 6 | xbrli:pure | 2025-02-28 | 2026-07-27 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 111500 | GBP | 2025-02-28 | 2025-06-11 | filed | no | `core:CashBankOnHand` | total-exemption-full |
| cash | 111500 | GBP | 2025-02-28 | 2026-07-27 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments'}` | 110686 | GBP | 2025-02-28 | 2026-07-27 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments'}` | 110686 | GBP | 2025-02-28 | 2025-06-11 | filed | no | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 337173 | GBP | 2025-02-28 | 2025-06-11 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2025-02-28 | 2026-07-27 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2025-02-28 | 2025-06-11 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 337173 | GBP | 2025-02-28 | 2026-07-27 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 337273 | GBP | 2025-02-28 | 2026-07-27 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 337273 | GBP | 2025-02-28 | 2025-06-11 | filed | no | `core:Equity` | total-exemption-full |
| net_assets | 337273 | GBP | 2025-02-28 | 2026-07-27 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 337273 | GBP | 2025-02-28 | 2025-06-11 | filed | no | `core:NetAssetsLiabilities` | total-exemption-full |
| average_employees | 5 | xbrli:pure | 2024-02-28 | 2025-06-11 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 5 | xbrli:pure | 2024-02-28 | 2024-06-24 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 54911 | GBP | 2024-02-28 | 2025-06-11 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| cash | 54911 | GBP | 2024-02-28 | 2024-06-24 | filed | no | `core:CashBankOnHand` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments'}` | 1349518 | GBP | 2024-02-28 | 2025-06-11 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments'}` | 1349518 | GBP | 2024-02-28 | 2024-06-24 | filed | no | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2024-02-28 | 2024-06-24 | filed | no | `core:Equity` | total-exemption-full |
| equity | 429125 | GBP | 2024-02-28 | 2025-06-11 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 429025 | GBP | 2024-02-28 | 2025-06-11 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 429025 | GBP | 2024-02-28 | 2024-06-24 | filed | no | `core:Equity` | total-exemption-full |
| equity | 429125 | GBP | 2024-02-28 | 2024-06-24 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2024-02-28 | 2025-06-11 | filed | yes | `core:Equity` | total-exemption-full |
| net_assets | 429125 | GBP | 2024-02-28 | 2024-06-24 | filed | no | `core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 429125 | GBP | 2024-02-28 | 2025-06-11 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| average_employees | 6 | xbrli:pure | 2023-02-28 | 2024-06-24 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 4805 | GBP | 2023-02-28 | 2024-06-24 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments'}` | 26317 | GBP | 2023-02-28 | 2024-06-24 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 68190 | GBP | 2023-02-28 | 2024-06-24 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 68290 | GBP | 2023-02-28 | 2024-06-24 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2023-02-28 | 2024-06-24 | filed | yes | `core:Equity` | total-exemption-full |
| net_assets | 68290 | GBP | 2023-02-28 | 2024-06-24 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |

_No coverage facts for the latest run._

## PROJECT MANAGEMENT SOFTWARE LIMITED (`gb:06829852`)

- registration: `06829852` (GB), status active, incorporated 2009-02-25
- classification: ['62020'] (sic_2007)
- records: 5 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 52 filings, 1 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 3 | xbrli:pure | 2025-02-28 | 2025-10-14 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 288 | GBP | 2025-02-28 | 2025-10-14 | filed | yes | `frs-core:CashBankOnHand` | total-exemption-full |
| current_assets | 532 | GBP | 2025-02-28 | 2025-10-14 | filed | yes | `frs-core:CurrentAssets` | total-exemption-full |
| debtors | 244 | GBP | 2025-02-28 | 2025-10-14 | filed | yes | `frs-core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'SharePremium'}` | 80305 | GBP | 2025-02-28 | 2025-10-14 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -118399 | GBP | 2025-02-28 | 2025-10-14 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1000 | GBP | 2025-02-28 | 2025-10-14 | filed | yes | `frs-core:Equity` | total-exemption-full |
| fixed_assets | 35706 | GBP | 2025-02-28 | 2025-10-14 | filed | yes | `frs-core:FixedAssets` | total-exemption-full |
| net_assets | -37094 | GBP | 2025-02-28 | 2025-10-14 | filed | yes | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | -47874 | GBP | 2025-02-28 | 2025-10-14 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | -12168 | GBP | 2025-02-28 | 2025-10-14 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 3 | xbrli:pure | 2024-02-28 | 2025-02-28 | filed | no | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 3 | xbrli:pure | 2024-02-28 | 2025-10-14 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 6026 | GBP | 2024-02-28 | 2025-10-14 | filed | yes | `frs-core:CashBankOnHand` | total-exemption-full |
| cash | 6026 | GBP | 2024-02-28 | 2025-02-28 | filed | no | `frs-core:CashBankOnHand` | total-exemption-full |
| current_assets | 6361 | GBP | 2024-02-28 | 2025-10-14 | filed | yes | `frs-core:CurrentAssets` | total-exemption-full |
| current_assets | 6361 | GBP | 2024-02-28 | 2025-02-28 | filed | no | `frs-core:CurrentAssets` | total-exemption-full |
| debtors | 335 | GBP | 2024-02-28 | 2025-10-14 | filed | yes | `frs-core:Debtors` | total-exemption-full |
| debtors | 335 | GBP | 2024-02-28 | 2025-02-28 | filed | no | `frs-core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -87126 | GBP | 2024-02-28 | 2025-02-28 | filed | no | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'SharePremium'}` | 80305 | GBP | 2024-02-28 | 2025-02-28 | filed | no | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'SharePremium'}` | 80305 | GBP | 2024-02-28 | 2025-10-14 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1000 | GBP | 2024-02-28 | 2025-02-28 | filed | no | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1000 | GBP | 2024-02-28 | 2025-10-14 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -87126 | GBP | 2024-02-28 | 2025-10-14 | filed | yes | `frs-core:Equity` | total-exemption-full |
| fixed_assets | 39745 | GBP | 2024-02-28 | 2025-10-14 | filed | yes | `frs-core:FixedAssets` | total-exemption-full |
| fixed_assets | 39745 | GBP | 2024-02-28 | 2025-02-28 | filed | no | `frs-core:FixedAssets` | total-exemption-full |
| net_assets | -5821 | GBP | 2024-02-28 | 2025-02-28 | filed | no | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | -5821 | GBP | 2024-02-28 | 2025-10-14 | filed | yes | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | -17223 | GBP | 2024-02-28 | 2025-02-28 | filed | no | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | -17223 | GBP | 2024-02-28 | 2025-10-14 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 22522 | GBP | 2024-02-28 | 2025-10-14 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 22522 | GBP | 2024-02-28 | 2025-02-28 | filed | no | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 3 | xbrli:pure | 2023-02-28 | 2025-02-28 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2023-02-28 | 2024-02-28 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| cash | 15919 | GBP | 2023-02-28 | 2025-02-28 | filed | yes | `frs-core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 6922 | GBP | 2023-02-28 | 2024-02-28 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 44968 | GBP | 2023-02-28 | 2025-02-28 | filed | yes | `frs-core:CurrentAssets` | total-exemption-full |
| current_assets | 44968 | GBP | 2023-02-28 | 2024-02-28 | filed | no | `core:CurrentAssets` | micro-entity |
| debtors | 29049 | GBP | 2023-02-28 | 2025-02-28 | filed | yes | `frs-core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1000 | GBP | 2023-02-28 | 2025-02-28 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -28659 | GBP | 2023-02-28 | 2025-02-28 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity | 52646 | GBP | 2023-02-28 | 2024-02-28 | filed | yes | `core:Equity` | micro-entity |
| equity `{'EquityClassesDimension': 'SharePremium'}` | 80305 | GBP | 2023-02-28 | 2025-02-28 | filed | yes | `frs-core:Equity` | total-exemption-full |
| fixed_assets | 45344 | GBP | 2023-02-28 | 2024-02-28 | filed | no | `core:FixedAssets` | micro-entity |
| fixed_assets | 45344 | GBP | 2023-02-28 | 2025-02-28 | filed | yes | `frs-core:FixedAssets` | total-exemption-full |
| net_assets | 52646 | GBP | 2023-02-28 | 2025-02-28 | filed | yes | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 38046 | GBP | 2023-02-28 | 2025-02-28 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 83390 | GBP | 2023-02-28 | 2025-02-28 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2022-02-28 | 2024-02-28 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 6773 | GBP | 2022-02-28 | 2024-02-28 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 18543 | GBP | 2022-02-28 | 2024-02-28 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 29041 | GBP | 2022-02-28 | 2024-02-28 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 51744 | GBP | 2022-02-28 | 2024-02-28 | filed | yes | `core:FixedAssets` | micro-entity |

_No coverage facts for the latest run._

- event restatement @ 2025-02-28: `{"superseded_document_id": "gb:06829852:doc:dAgyWe9u8-qBgj1msAcXHj8Vf1_5_pdPKVuQXHLt7dI", "restatements": [{"concept": "average_employees", "period_end": "2023-02-28", "old_value": "1.0000", "new_valu`

## ZUROSOFT LIMITED (`gb:07399086`)

- registration: `07399086` (GB), status active, incorporated 2010-10-06
- classification: ['62090'] (sic_2007)
- records: 2 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 51 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 0 | xbrli:pure | 2025-10-31 | 2026-09-20 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 4901 | GBP | 2025-10-31 | 2026-09-20 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 1523 | GBP | 2025-10-31 | 2026-09-20 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | -3778 | GBP | 2025-10-31 | 2026-09-20 | filed | yes | `core:Equity` | micro-entity |
| net_assets | -3778 | GBP | 2025-10-31 | 2026-09-20 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | -3378 | GBP | 2025-10-31 | 2026-09-20 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | -3378 | GBP | 2025-10-31 | 2026-09-20 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 2 | xbrli:pure | 2024-10-31 | 2025-03-14 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 2 | xbrli:pure | 2024-10-31 | 2026-09-20 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 3435 | GBP | 2024-10-31 | 2025-03-14 | filed | no | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 3435 | GBP | 2024-10-31 | 2026-09-20 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 216 | GBP | 2024-10-31 | 2025-03-14 | filed | no | `core:CurrentAssets` | micro-entity |
| current_assets | 216 | GBP | 2024-10-31 | 2026-09-20 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | -3199 | GBP | 2024-10-31 | 2026-09-20 | filed | yes | `core:Equity` | micro-entity |
| equity | -3199 | GBP | 2024-10-31 | 2025-03-14 | filed | no | `core:Equity` | micro-entity |
| net_assets | -3199 | GBP | 2024-10-31 | 2026-09-20 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_assets | -3199 | GBP | 2024-10-31 | 2025-03-14 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | -3199 | GBP | 2024-10-31 | 2025-03-14 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | -3199 | GBP | 2024-10-31 | 2026-09-20 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | -3199 | GBP | 2024-10-31 | 2026-09-20 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | -3199 | GBP | 2024-10-31 | 2025-03-14 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 2 | xbrli:pure | 2023-10-31 | 2024-09-04 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 2 | xbrli:pure | 2023-10-31 | 2025-03-14 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 6355 | GBP | 2023-10-31 | 2025-03-14 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 6355 | GBP | 2023-10-31 | 2024-09-04 | filed | no | `core:Creditors` | micro-entity |
| current_assets | 9587 | GBP | 2023-10-31 | 2025-03-14 | filed | yes | `core:CurrentAssets` | micro-entity |
| current_assets | 9587 | GBP | 2023-10-31 | 2024-09-04 | filed | no | `core:CurrentAssets` | micro-entity |
| equity | 3444 | GBP | 2023-10-31 | 2024-09-04 | filed | no | `core:Equity` | micro-entity |
| equity | 3444 | GBP | 2023-10-31 | 2025-03-14 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 225 | GBP | 2023-10-31 | 2024-09-04 | filed | no | `core:FixedAssets` | micro-entity |
| fixed_assets | 225 | GBP | 2023-10-31 | 2025-03-14 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | 3444 | GBP | 2023-10-31 | 2025-03-14 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_assets | 3444 | GBP | 2023-10-31 | 2024-09-04 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 3232 | GBP | 2023-10-31 | 2025-03-14 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 3232 | GBP | 2023-10-31 | 2024-09-04 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 3457 | GBP | 2023-10-31 | 2025-03-14 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 3457 | GBP | 2023-10-31 | 2024-09-04 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 2 | xbrli:pure | 2022-10-31 | 2024-09-04 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 30203 | GBP | 2022-10-31 | 2024-09-04 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 51658 | GBP | 2022-10-31 | 2024-09-04 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 21905 | GBP | 2022-10-31 | 2024-09-04 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 450 | GBP | 2022-10-31 | 2024-09-04 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | 21905 | GBP | 2022-10-31 | 2024-09-04 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 21455 | GBP | 2022-10-31 | 2024-09-04 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 21905 | GBP | 2022-10-31 | 2024-09-04 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._

## OPTIMUS EQUATIONS LTD (`gb:07879846`)

- registration: `07879846` (GB), status active, incorporated 2011-12-13
- classification: ['62020'] (sic_2007)
- records: 1 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 41 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 1 | xbrli:pure | 2025-12-31 | 2026-09-21 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets | 47282 | GBP | 2025-12-31 | 2026-09-21 | filed | yes | `frs-core:CurrentAssets` | micro-entity |
| equity | 22705 | GBP | 2025-12-31 | 2026-09-21 | filed | yes | `frs-core:Equity` | micro-entity |
| fixed_assets | 0 | GBP | 2025-12-31 | 2026-09-21 | filed | yes | `frs-core:FixedAssets` | micro-entity |
| net_assets | 22705 | GBP | 2025-12-31 | 2026-09-21 | filed | yes | `frs-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 29394 | GBP | 2025-12-31 | 2026-09-21 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 29394 | GBP | 2025-12-31 | 2026-09-21 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | xbrli:pure | 2024-12-31 | 2026-09-21 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 1 | xbrli:pure | 2024-12-31 | 2025-09-23 | filed | no | `frs-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets | 27653 | GBP | 2024-12-31 | 2025-09-23 | filed | no | `frs-core:CurrentAssets` | micro-entity |
| current_assets | 27653 | GBP | 2024-12-31 | 2026-09-21 | filed | yes | `frs-core:CurrentAssets` | micro-entity |
| equity | 520 | GBP | 2024-12-31 | 2026-09-21 | filed | yes | `frs-core:Equity` | micro-entity |
| equity | 520 | GBP | 2024-12-31 | 2025-09-23 | filed | no | `frs-core:Equity` | micro-entity |
| fixed_assets | 240 | GBP | 2024-12-31 | 2026-09-21 | filed | yes | `frs-core:FixedAssets` | micro-entity |
| fixed_assets | 240 | GBP | 2024-12-31 | 2025-09-23 | filed | no | `frs-core:FixedAssets` | micro-entity |
| net_assets | 520 | GBP | 2024-12-31 | 2025-09-23 | filed | no | `frs-core:NetAssetsLiabilities` | micro-entity |
| net_assets | 520 | GBP | 2024-12-31 | 2026-09-21 | filed | yes | `frs-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 10056 | GBP | 2024-12-31 | 2026-09-21 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 10056 | GBP | 2024-12-31 | 2025-09-23 | filed | no | `frs-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 10296 | GBP | 2024-12-31 | 2025-09-23 | filed | no | `frs-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 10296 | GBP | 2024-12-31 | 2026-09-21 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | xbrli:pure | 2023-12-31 | 2024-06-28 | filed | no | `frs-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 1 | xbrli:pure | 2023-12-31 | 2025-09-23 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets | 52526 | GBP | 2023-12-31 | 2025-09-23 | filed | yes | `frs-core:CurrentAssets` | micro-entity |
| current_assets | 52526 | GBP | 2023-12-31 | 2024-06-28 | filed | no | `frs-core:CurrentAssets` | micro-entity |
| equity | 27105 | GBP | 2023-12-31 | 2025-09-23 | filed | yes | `frs-core:Equity` | micro-entity |
| equity | 27105 | GBP | 2023-12-31 | 2024-06-28 | filed | no | `frs-core:Equity` | micro-entity |
| fixed_assets | 318 | GBP | 2023-12-31 | 2024-06-28 | filed | no | `frs-core:FixedAssets` | micro-entity |
| fixed_assets | 318 | GBP | 2023-12-31 | 2025-09-23 | filed | yes | `frs-core:FixedAssets` | micro-entity |
| net_assets | 27105 | GBP | 2023-12-31 | 2025-09-23 | filed | yes | `frs-core:NetAssetsLiabilities` | micro-entity |
| net_assets | 27105 | GBP | 2023-12-31 | 2024-06-28 | filed | no | `frs-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 26787 | GBP | 2023-12-31 | 2024-06-28 | filed | no | `frs-core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 26787 | GBP | 2023-12-31 | 2025-09-23 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 27105 | GBP | 2023-12-31 | 2025-09-23 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 27105 | GBP | 2023-12-31 | 2024-06-28 | filed | no | `frs-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | xbrli:pure | 2022-12-31 | 2024-06-28 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets | 64392 | GBP | 2022-12-31 | 2024-06-28 | filed | yes | `frs-core:CurrentAssets` | micro-entity |
| equity | 28820 | GBP | 2022-12-31 | 2024-06-28 | filed | yes | `frs-core:Equity` | micro-entity |
| fixed_assets | 424 | GBP | 2022-12-31 | 2024-06-28 | filed | yes | `frs-core:FixedAssets` | micro-entity |
| net_assets | 28820 | GBP | 2022-12-31 | 2024-06-28 | filed | yes | `frs-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 28396 | GBP | 2022-12-31 | 2024-06-28 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 28820 | GBP | 2022-12-31 | 2024-06-28 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._

## ULLMORE LIMITED (`gb:08345745`)

- registration: `08345745` (GB), status active, incorporated 2013-01-03
- classification: ['62012'] (sic_2007)
- records: 2 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 31 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 1 | iso4217:GBP | 2026-01-31 | 2026-10-05 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 54083 | GBP | 2026-01-31 | 2026-10-05 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 52348 | GBP | 2026-01-31 | 2026-10-05 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| equity | 1027 | GBP | 2026-01-31 | 2026-10-05 | filed | yes | `uk-core:Equity` | micro-entity |
| fixed_assets | 708 | GBP | 2026-01-31 | 2026-10-05 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| net_assets | 1027 | GBP | 2026-01-31 | 2026-10-05 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 1735 | GBP | 2026-01-31 | 2026-10-05 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 1027 | GBP | 2026-01-31 | 2026-10-05 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | iso4217:GBP | 2025-01-31 | 2026-10-05 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 1 | iso4217:GBP | 2025-01-31 | 2025-10-01 | filed | no | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 43825 | GBP | 2025-01-31 | 2025-10-01 | filed | no | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 43825 | GBP | 2025-01-31 | 2026-10-05 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 38956 | GBP | 2025-01-31 | 2026-10-05 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| current_assets | 38956 | GBP | 2025-01-31 | 2025-10-01 | filed | no | `uk-core:CurrentAssets` | micro-entity |
| equity | 4869 | GBP | 2025-01-31 | 2025-10-01 | filed | no | `uk-core:Equity` | micro-entity |
| equity | 4869 | GBP | 2025-01-31 | 2026-10-05 | filed | yes | `uk-core:Equity` | micro-entity |
| fixed_assets | 0 | GBP | 2025-01-31 | 2026-10-05 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| net_assets | 4869 | GBP | 2025-01-31 | 2026-10-05 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_assets | 4869 | GBP | 2025-01-31 | 2025-10-01 | filed | no | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 4869 | GBP | 2025-01-31 | 2026-10-05 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 4869 | GBP | 2025-01-31 | 2025-10-01 | filed | no | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 4869 | GBP | 2025-01-31 | 2026-10-05 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 4869 | GBP | 2025-01-31 | 2025-10-01 | filed | no | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | iso4217:GBP | 2024-01-31 | 2025-10-01 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 1 | iso4217:GBP | 2024-01-31 | 2024-09-02 | filed | no | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 54045 | GBP | 2024-01-31 | 2024-09-02 | filed | no | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 54045 | GBP | 2024-01-31 | 2025-10-01 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 26764 | GBP | 2024-01-31 | 2025-10-01 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| current_assets | 26764 | GBP | 2024-01-31 | 2024-09-02 | filed | no | `uk-core:CurrentAssets` | micro-entity |
| equity | 27281 | GBP | 2024-01-31 | 2025-10-01 | filed | yes | `uk-core:Equity` | micro-entity |
| equity | 27281 | GBP | 2024-01-31 | 2024-09-02 | filed | no | `uk-core:Equity` | micro-entity |
| net_assets | 27281 | GBP | 2024-01-31 | 2025-10-01 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_assets | 27281 | GBP | 2024-01-31 | 2024-09-02 | filed | no | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 27281 | GBP | 2024-01-31 | 2025-10-01 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 27281 | GBP | 2024-01-31 | 2024-09-02 | filed | no | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 27281 | GBP | 2024-01-31 | 2024-09-02 | filed | no | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 27281 | GBP | 2024-01-31 | 2025-10-01 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | iso4217:GBP | 2023-01-31 | 2024-09-02 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 53918 | GBP | 2023-01-31 | 2024-09-02 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 40473 | GBP | 2023-01-31 | 2024-09-02 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| equity | 13445 | GBP | 2023-01-31 | 2024-09-02 | filed | yes | `uk-core:Equity` | micro-entity |
| net_assets | 13445 | GBP | 2023-01-31 | 2024-09-02 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 13445 | GBP | 2023-01-31 | 2024-09-02 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 13445 | GBP | 2023-01-31 | 2024-09-02 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._

## CHEADLE ARCHITECTS LIMITED (`gb:08785021`)

- registration: `08785021` (GB), status active, incorporated 2013-11-21
- classification: ['71111'] (sic_2007)
- records: 1 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 28 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 1 | xbrli:pure | 2025-11-30 | 2026-08-26 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 25957 | GBP | 2025-11-30 | 2026-08-26 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 41133 | GBP | 2025-11-30 | 2026-08-26 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 27007 | GBP | 2025-11-30 | 2026-08-26 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 1050 | GBP | 2025-11-30 | 2026-08-26 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors | 1050 | GBP | 2025-11-30 | 2026-08-26 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 8706 | GBP | 2025-11-30 | 2026-08-26 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 8806 | GBP | 2025-11-30 | 2026-08-26 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2025-11-30 | 2026-08-26 | filed | yes | `core:Equity` | total-exemption-full |
| fixed_assets | 22932 | GBP | 2025-11-30 | 2026-08-26 | filed | yes | `core:FixedAssets` | total-exemption-full |
| net_assets | 8806 | GBP | 2025-11-30 | 2026-08-26 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 14126 | GBP | 2025-11-30 | 2026-08-26 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 8806 | GBP | 2025-11-30 | 2026-08-26 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2024-11-30 | 2026-08-26 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2024-11-30 | 2025-07-28 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 9277 | GBP | 2024-11-30 | 2025-07-28 | filed | no | `core:CashBankOnHand` | total-exemption-full |
| cash | 9277 | GBP | 2024-11-30 | 2026-08-26 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 36516 | GBP | 2024-11-30 | 2025-07-28 | filed | no | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 36516 | GBP | 2024-11-30 | 2026-08-26 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 13025 | GBP | 2024-11-30 | 2025-07-28 | filed | no | `core:CurrentAssets` | total-exemption-full |
| current_assets | 13025 | GBP | 2024-11-30 | 2026-08-26 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 3748 | GBP | 2024-11-30 | 2025-07-28 | filed | no | `core:Debtors` | total-exemption-full |
| debtors `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 3748 | GBP | 2024-11-30 | 2025-07-28 | filed | no | `core:Debtors` | total-exemption-full |
| debtors | 3748 | GBP | 2024-11-30 | 2026-08-26 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 3748 | GBP | 2024-11-30 | 2026-08-26 | filed | yes | `core:Debtors` | total-exemption-full |
| equity | 255 | GBP | 2024-11-30 | 2025-07-28 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2024-11-30 | 2026-08-26 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 155 | GBP | 2024-11-30 | 2026-08-26 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 255 | GBP | 2024-11-30 | 2026-08-26 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2024-11-30 | 2025-07-28 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 155 | GBP | 2024-11-30 | 2025-07-28 | filed | no | `core:Equity` | total-exemption-full |
| fixed_assets | 23746 | GBP | 2024-11-30 | 2025-07-28 | filed | no | `core:FixedAssets` | total-exemption-full |
| fixed_assets | 23746 | GBP | 2024-11-30 | 2026-08-26 | filed | yes | `core:FixedAssets` | total-exemption-full |
| net_assets | 255 | GBP | 2024-11-30 | 2026-08-26 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 255 | GBP | 2024-11-30 | 2025-07-28 | filed | no | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 23491 | GBP | 2024-11-30 | 2026-08-26 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 23491 | GBP | 2024-11-30 | 2025-07-28 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 255 | GBP | 2024-11-30 | 2025-07-28 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 255 | GBP | 2024-11-30 | 2026-08-26 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2023-11-30 | 2025-07-28 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2023-11-30 | 2024-08-12 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 17965 | GBP | 2023-11-30 | 2025-07-28 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| cash | 17965 | GBP | 2023-11-30 | 2024-08-12 | filed | no | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 36432 | GBP | 2023-11-30 | 2024-08-12 | filed | no | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 36432 | GBP | 2023-11-30 | 2025-07-28 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 20163 | GBP | 2023-11-30 | 2024-08-12 | filed | no | `core:CurrentAssets` | total-exemption-full |
| current_assets | 20163 | GBP | 2023-11-30 | 2025-07-28 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 2198 | GBP | 2023-11-30 | 2025-07-28 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 2198 | GBP | 2023-11-30 | 2024-08-12 | filed | no | `core:Debtors` | total-exemption-full |
| debtors | 2198 | GBP | 2023-11-30 | 2025-07-28 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors | 2198 | GBP | 2023-11-30 | 2024-08-12 | filed | no | `core:Debtors` | total-exemption-full |
| equity | 10095 | GBP | 2023-11-30 | 2025-07-28 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2023-11-30 | 2024-08-12 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 9995 | GBP | 2023-11-30 | 2025-07-28 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 9995 | GBP | 2023-11-30 | 2024-08-12 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2023-11-30 | 2025-07-28 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 10095 | GBP | 2023-11-30 | 2024-08-12 | filed | no | `core:Equity` | total-exemption-full |
| fixed_assets | 26364 | GBP | 2023-11-30 | 2024-08-12 | filed | no | `core:FixedAssets` | total-exemption-full |
| fixed_assets | 26364 | GBP | 2023-11-30 | 2025-07-28 | filed | yes | `core:FixedAssets` | total-exemption-full |
| net_assets | 10095 | GBP | 2023-11-30 | 2024-08-12 | filed | no | `core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 10095 | GBP | 2023-11-30 | 2025-07-28 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 16269 | GBP | 2023-11-30 | 2025-07-28 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 16269 | GBP | 2023-11-30 | 2024-08-12 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 10095 | GBP | 2023-11-30 | 2025-07-28 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 10095 | GBP | 2023-11-30 | 2024-08-12 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2022-11-30 | 2024-08-12 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 24397 | GBP | 2022-11-30 | 2024-08-12 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 28043 | GBP | 2022-11-30 | 2024-08-12 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 30038 | GBP | 2022-11-30 | 2024-08-12 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 5641 | GBP | 2022-11-30 | 2024-08-12 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 5641 | GBP | 2022-11-30 | 2024-08-12 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 5483 | GBP | 2022-11-30 | 2024-08-12 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 5583 | GBP | 2022-11-30 | 2024-08-12 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2022-11-30 | 2024-08-12 | filed | yes | `core:Equity` | total-exemption-full |
| fixed_assets | 3588 | GBP | 2022-11-30 | 2024-08-12 | filed | yes | `core:FixedAssets` | total-exemption-full |
| net_assets | 5583 | GBP | 2022-11-30 | 2024-08-12 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 1995 | GBP | 2022-11-30 | 2024-08-12 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 5583 | GBP | 2022-11-30 | 2024-08-12 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |

_No coverage facts for the latest run._
