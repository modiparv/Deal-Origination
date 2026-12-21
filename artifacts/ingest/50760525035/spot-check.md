# Ingest spot-check

- database: `data/engine.db`
- latest run: `20261221T083044Z-820701b1`
- companies in store: 79400; sampled: 10 (deterministic stride)

Every figure below is a filed observation citing its source document's period end and filed date; `current = no` marks superseded observations retained for the restatement record.

## WEST YORKSHIRE SOCIETY OF ARCHITECTS (`gb:00021805`)

- registration: `00021805` (GB), status active, incorporated 1885-11-14
- classification: ['71111'] (sic_2007)
- records: 23 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 136 filings, 0 events, 3 source documents

_No figures persisted for this company._

_No coverage facts for the latest run._

## DEEP BLUE SYSTEMS LIMITED (`gb:03201089`)

- registration: `03201089` (GB), status active, incorporated 1996-05-20
- classification: ['62020'] (sic_2007)
- records: 5 officers, 1 beneficial owners, 0 ownership statements, 3 security interests, 80 filings, 1 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 4 | xbrli:pure | 2025-05-31 | 2026-02-18 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | -26124 | GBP | 2025-05-31 | 2026-02-18 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 382490 | GBP | 2025-05-31 | 2026-02-18 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 508196 | GBP | 2025-05-31 | 2026-02-18 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 3466 | GBP | 2025-05-31 | 2026-02-18 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 29590 | GBP | 2025-05-31 | 2026-02-18 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 430679 | GBP | 2025-05-31 | 2026-02-18 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 430779 | GBP | 2025-05-31 | 2026-02-18 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2025-05-31 | 2026-02-18 | filed | yes | `core:Equity` | total-exemption-full |
| net_assets | 430779 | GBP | 2025-05-31 | 2026-02-18 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | -504730 | GBP | 2025-05-31 | 2026-02-18 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| average_employees | -5 | xbrli:pure | 2024-05-31 | 2025-02-12 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 5 | xbrli:pure | 2024-05-31 | 2026-02-18 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 34922 | GBP | 2024-05-31 | 2026-02-18 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| cash | 34922 | GBP | 2024-05-31 | 2025-02-12 | filed | no | `core:CashBankOnHand` | total-exemption-full |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 111353 | GBP | 2024-05-31 | 2026-02-18 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 111353 | GBP | 2024-05-31 | 2025-02-12 | filed | no | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 207201 | GBP | 2024-05-31 | 2026-02-18 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 207201 | GBP | 2024-05-31 | 2025-02-12 | filed | no | `core:Creditors` | total-exemption-full |
| current_assets | 72662 | GBP | 2024-05-31 | 2026-02-18 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| current_assets | 72662 | GBP | 2024-05-31 | 2025-02-12 | filed | no | `core:CurrentAssets` | total-exemption-full |
| debtors | 37740 | GBP | 2024-05-31 | 2026-02-18 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors | 37740 | GBP | 2024-05-31 | 2025-02-12 | filed | no | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 375500 | GBP | 2024-05-31 | 2026-02-18 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 15 | GBP | 2024-05-31 | 2025-02-12 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 375500 | GBP | 2024-05-31 | 2025-02-12 | filed | no | `core:Equity` | total-exemption-full |
| equity | 375515 | GBP | 2024-05-31 | 2025-02-12 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 15 | GBP | 2024-05-31 | 2026-02-18 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 375515 | GBP | 2024-05-31 | 2026-02-18 | filed | yes | `core:Equity` | total-exemption-full |
| net_assets | 375515 | GBP | 2024-05-31 | 2026-02-18 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 375515 | GBP | 2024-05-31 | 2025-02-12 | filed | no | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | -134539 | GBP | 2024-05-31 | 2025-02-12 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | -134539 | GBP | 2024-05-31 | 2026-02-18 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| average_employees | -5 | xbrli:pure | 2023-05-31 | 2024-02-14 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | -5 | xbrli:pure | 2023-05-31 | 2025-02-12 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | -11118 | GBP | 2023-05-31 | 2025-02-12 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| cash | -11118 | GBP | 2023-05-31 | 2024-02-14 | filed | no | `core:CashBankOnHand` | total-exemption-full |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 127435 | GBP | 2023-05-31 | 2025-02-12 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 127435 | GBP | 2023-05-31 | 2024-02-14 | filed | no | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 205144 | GBP | 2023-05-31 | 2024-02-14 | filed | no | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 205144 | GBP | 2023-05-31 | 2025-02-12 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 49585 | GBP | 2023-05-31 | 2025-02-12 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| current_assets | 49585 | GBP | 2023-05-31 | 2024-02-14 | filed | no | `core:CurrentAssets` | total-exemption-full |
| debtors | 60703 | GBP | 2023-05-31 | 2025-02-12 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors | 60703 | GBP | 2023-05-31 | 2024-02-14 | filed | no | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 349177 | GBP | 2023-05-31 | 2025-02-12 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 15 | GBP | 2023-05-31 | 2025-02-12 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 349192 | GBP | 2023-05-31 | 2024-02-14 | filed | no | `core:Equity` | total-exemption-full |
| equity | 349192 | GBP | 2023-05-31 | 2025-02-12 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 349177 | GBP | 2023-05-31 | 2024-02-14 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 15 | GBP | 2023-05-31 | 2024-02-14 | filed | no | `core:Equity` | total-exemption-full |
| net_assets | 349192 | GBP | 2023-05-31 | 2024-02-14 | filed | no | `core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 349192 | GBP | 2023-05-31 | 2025-02-12 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | -155559 | GBP | 2023-05-31 | 2024-02-14 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | -155559 | GBP | 2023-05-31 | 2025-02-12 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| average_employees | -5 | xbrli:pure | 2022-05-31 | 2024-02-14 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | -17468 | GBP | 2022-05-31 | 2024-02-14 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 131035 | GBP | 2022-05-31 | 2024-02-14 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 198275 | GBP | 2022-05-31 | 2024-02-14 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 17136 | GBP | 2022-05-31 | 2024-02-14 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 34604 | GBP | 2022-05-31 | 2024-02-14 | filed | yes | `core:Debtors` | total-exemption-full |
| equity | 330794 | GBP | 2022-05-31 | 2024-02-14 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 15 | GBP | 2022-05-31 | 2024-02-14 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 330779 | GBP | 2022-05-31 | 2024-02-14 | filed | yes | `core:Equity` | total-exemption-full |
| net_assets | 330794 | GBP | 2022-05-31 | 2024-02-14 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | -181139 | GBP | 2022-05-31 | 2024-02-14 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |

_No coverage facts for the latest run._

- event restatement @ 2026-02-18: `{"superseded_document_id": "gb:03201089:doc:c4TWsugDlvDoyHzzp6AjW9f83ECuUaA3ynSVr8JodTM", "restatements": [{"concept": "average_employees", "period_end": "2024-05-31", "old_value": "-5.0000", "new_val`

## AMS 1024 LIMITED (`gb:04090099`)

- registration: `04090099` (GB), status active, incorporated 2000-10-13
- classification: ['71129'] (sic_2007)
- records: 5 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 60 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 1 | xbrli:pure | 2025-10-31 | 2026-06-19 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 91533 | GBP | 2025-10-31 | 2026-06-19 | filed | yes | `ns5:CashBankOnHand` | total-exemption-full |
| current_assets | 103424 | GBP | 2025-10-31 | 2026-06-19 | filed | yes | `ns5:CurrentAssets` | total-exemption-full |
| debtors `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear', 'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments'}` | 11891 | GBP | 2025-10-31 | 2026-06-19 | filed | yes | `ns5:Debtors` | total-exemption-full |
| debtors | 11891 | GBP | 2025-10-31 | 2026-06-19 | filed | yes | `ns5:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 84711 | GBP | 2025-10-31 | 2026-06-19 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity | 84713 | GBP | 2025-10-31 | 2026-06-19 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 2 | GBP | 2025-10-31 | 2026-06-19 | filed | yes | `ns5:Equity` | total-exemption-full |
| net_current_assets | 84504 | GBP | 2025-10-31 | 2026-06-19 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 84713 | GBP | 2025-10-31 | 2026-06-19 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2024-10-31 | 2025-07-18 | filed | no | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2024-10-31 | 2026-06-19 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 60259 | GBP | 2024-10-31 | 2025-07-18 | filed | no | `ns5:CashBankOnHand` | total-exemption-full |
| cash | 60259 | GBP | 2024-10-31 | 2026-06-19 | filed | yes | `ns5:CashBankOnHand` | total-exemption-full |
| current_assets | 68624 | GBP | 2024-10-31 | 2026-06-19 | filed | yes | `ns5:CurrentAssets` | total-exemption-full |
| current_assets | 68624 | GBP | 2024-10-31 | 2025-07-18 | filed | no | `ns5:CurrentAssets` | total-exemption-full |
| debtors | 8365 | GBP | 2024-10-31 | 2026-06-19 | filed | yes | `ns5:Debtors` | total-exemption-full |
| debtors `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear', 'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments'}` | 8365 | GBP | 2024-10-31 | 2025-07-18 | filed | no | `ns5:Debtors` | total-exemption-full |
| debtors | 8365 | GBP | 2024-10-31 | 2025-07-18 | filed | no | `ns5:Debtors` | total-exemption-full |
| debtors `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear', 'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments'}` | 8365 | GBP | 2024-10-31 | 2026-06-19 | filed | yes | `ns5:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 2 | GBP | 2024-10-31 | 2026-06-19 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 2 | GBP | 2024-10-31 | 2025-07-18 | filed | no | `ns5:Equity` | total-exemption-full |
| equity | 59567 | GBP | 2024-10-31 | 2026-06-19 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 59565 | GBP | 2024-10-31 | 2026-06-19 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity | 59567 | GBP | 2024-10-31 | 2025-07-18 | filed | no | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 59565 | GBP | 2024-10-31 | 2025-07-18 | filed | no | `ns5:Equity` | total-exemption-full |
| net_assets | 59567 | GBP | 2024-10-31 | 2025-07-18 | filed | yes | `ns5:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 59288 | GBP | 2024-10-31 | 2026-06-19 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 59288 | GBP | 2024-10-31 | 2025-07-18 | filed | no | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 59567 | GBP | 2024-10-31 | 2025-07-18 | filed | no | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 59567 | GBP | 2024-10-31 | 2026-06-19 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2023-10-31 | 2024-07-03 | filed | no | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2023-10-31 | 2025-07-18 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 61452 | GBP | 2023-10-31 | 2025-07-18 | filed | yes | `ns5:CashBankOnHand` | total-exemption-full |
| cash | 61452 | GBP | 2023-10-31 | 2024-07-03 | filed | no | `ns5:CashBankOnHand` | total-exemption-full |
| current_assets | 61454 | GBP | 2023-10-31 | 2024-07-03 | filed | no | `ns5:CurrentAssets` | total-exemption-full |
| current_assets | 61454 | GBP | 2023-10-31 | 2025-07-18 | filed | yes | `ns5:CurrentAssets` | total-exemption-full |
| debtors `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear', 'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments'}` | 2 | GBP | 2023-10-31 | 2025-07-18 | filed | yes | `ns5:Debtors` | total-exemption-full |
| debtors | 2 | GBP | 2023-10-31 | 2025-07-18 | filed | yes | `ns5:Debtors` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 2 | GBP | 2023-10-31 | 2024-07-03 | filed | no | `ns5:Debtors` | total-exemption-full |
| debtors | 2 | GBP | 2023-10-31 | 2024-07-03 | filed | no | `ns5:Debtors` | total-exemption-full |
| equity | 50004 | GBP | 2023-10-31 | 2025-07-18 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity | 50004 | GBP | 2023-10-31 | 2024-07-03 | filed | no | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 2 | GBP | 2023-10-31 | 2025-07-18 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 50002 | GBP | 2023-10-31 | 2024-07-03 | filed | no | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 2 | GBP | 2023-10-31 | 2024-07-03 | filed | no | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 50002 | GBP | 2023-10-31 | 2025-07-18 | filed | yes | `ns5:Equity` | total-exemption-full |
| net_assets | 50004 | GBP | 2023-10-31 | 2025-07-18 | filed | yes | `ns5:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 50004 | GBP | 2023-10-31 | 2024-07-03 | filed | no | `ns5:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 50162 | GBP | 2023-10-31 | 2024-07-03 | filed | no | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 50162 | GBP | 2023-10-31 | 2025-07-18 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 50162 | GBP | 2023-10-31 | 2024-07-03 | filed | no | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 50162 | GBP | 2023-10-31 | 2025-07-18 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2022-10-31 | 2024-07-03 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 51975 | GBP | 2022-10-31 | 2024-07-03 | filed | yes | `ns5:CashBankOnHand` | total-exemption-full |
| current_assets | 52517 | GBP | 2022-10-31 | 2024-07-03 | filed | yes | `ns5:CurrentAssets` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 542 | GBP | 2022-10-31 | 2024-07-03 | filed | yes | `ns5:Debtors` | total-exemption-full |
| debtors | 542 | GBP | 2022-10-31 | 2024-07-03 | filed | yes | `ns5:Debtors` | total-exemption-full |
| equity | 24530 | GBP | 2022-10-31 | 2024-07-03 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 2 | GBP | 2022-10-31 | 2024-07-03 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 24528 | GBP | 2022-10-31 | 2024-07-03 | filed | yes | `ns5:Equity` | total-exemption-full |
| net_assets | 24530 | GBP | 2022-10-31 | 2024-07-03 | filed | yes | `ns5:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 24530 | GBP | 2022-10-31 | 2024-07-03 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 24530 | GBP | 2022-10-31 | 2024-07-03 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |

_No coverage facts for the latest run._

## COMPUTER FX LIMITED (`gb:04997049`)

- registration: `04997049` (GB), status active, incorporated 2003-12-16
- classification: ['62090'] (sic_2007)
- records: 6 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 62 filings, 1 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 2 | xbrli:pure | 2025-12-31 | 2026-02-23 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 49260 | GBP | 2025-12-31 | 2026-02-23 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 37155 | GBP | 2025-12-31 | 2026-02-23 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 62878 | GBP | 2025-12-31 | 2026-02-23 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 1211 | GBP | 2025-12-31 | 2026-02-23 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2025-12-31 | 2026-02-23 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 25645 | GBP | 2025-12-31 | 2026-02-23 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 25745 | GBP | 2025-12-31 | 2026-02-23 | filed | yes | `core:Equity` | total-exemption-full |
| fixed_assets | 22 | GBP | 2025-12-31 | 2026-02-23 | filed | yes | `core:FixedAssets` | total-exemption-full |
| net_assets | 25745 | GBP | 2025-12-31 | 2026-02-23 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 25723 | GBP | 2025-12-31 | 2026-02-23 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 25745 | GBP | 2025-12-31 | 2026-02-23 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2024-12-31 | 2025-09-12 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2024-12-31 | 2026-02-23 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 33312 | GBP | 2024-12-31 | 2026-02-23 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| cash | 33312 | GBP | 2024-12-31 | 2025-09-12 | filed | no | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 28509 | GBP | 2024-12-31 | 2025-09-12 | filed | no | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 28509 | GBP | 2024-12-31 | 2026-02-23 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 46976 | GBP | 2024-12-31 | 2025-09-12 | filed | no | `core:CurrentAssets` | total-exemption-full |
| current_assets | 46976 | GBP | 2024-12-31 | 2026-02-23 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 956 | GBP | 2024-12-31 | 2025-09-12 | filed | no | `core:Debtors` | total-exemption-full |
| debtors | 956 | GBP | 2024-12-31 | 2026-02-23 | filed | yes | `core:Debtors` | total-exemption-full |
| equity | 18497 | GBP | 2024-12-31 | 2025-09-12 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 18397 | GBP | 2024-12-31 | 2025-09-12 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 18397 | GBP | 2024-12-31 | 2026-02-23 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2024-12-31 | 2025-09-12 | filed | no | `core:Equity` | total-exemption-full |
| equity | 18497 | GBP | 2024-12-31 | 2026-02-23 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2024-12-31 | 2026-02-23 | filed | yes | `core:Equity` | total-exemption-full |
| fixed_assets | 30 | GBP | 2024-12-31 | 2025-09-12 | filed | no | `core:FixedAssets` | total-exemption-full |
| fixed_assets | 30 | GBP | 2024-12-31 | 2026-02-23 | filed | yes | `core:FixedAssets` | total-exemption-full |
| net_assets | 18497 | GBP | 2024-12-31 | 2026-02-23 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 18497 | GBP | 2024-12-31 | 2025-09-12 | filed | no | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 18467 | GBP | 2024-12-31 | 2025-09-12 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 18467 | GBP | 2024-12-31 | 2026-02-23 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 18497 | GBP | 2024-12-31 | 2026-02-23 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 18497 | GBP | 2024-12-31 | 2025-09-12 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2023-12-31 | 2025-09-12 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2023-12-31 | 2024-09-04 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 30079 | GBP | 2023-12-31 | 2024-09-04 | filed | no | `core:CashBankOnHand` | total-exemption-full |
| cash | 30079 | GBP | 2023-12-31 | 2025-09-12 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 33453 | GBP | 2023-12-31 | 2025-09-12 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 33454 | GBP | 2023-12-31 | 2024-09-04 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 49678 | GBP | 2023-12-31 | 2025-09-12 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| current_assets | 49678 | GBP | 2023-12-31 | 2024-09-04 | filed | no | `core:CurrentAssets` | total-exemption-full |
| debtors | 2662 | GBP | 2023-12-31 | 2024-09-04 | filed | no | `core:Debtors` | total-exemption-full |
| debtors | 2662 | GBP | 2023-12-31 | 2025-09-12 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 2662 | GBP | 2023-12-31 | 2024-09-04 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2023-12-31 | 2025-09-12 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2023-12-31 | 2024-09-04 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 16165 | GBP | 2023-12-31 | 2024-09-04 | filed | no | `core:Equity` | total-exemption-full |
| equity | 16265 | GBP | 2023-12-31 | 2025-09-12 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 16165 | GBP | 2023-12-31 | 2025-09-12 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 16265 | GBP | 2023-12-31 | 2024-09-04 | filed | no | `core:Equity` | total-exemption-full |
| fixed_assets | 40 | GBP | 2023-12-31 | 2025-09-12 | filed | yes | `core:FixedAssets` | total-exemption-full |
| net_assets | 16265 | GBP | 2023-12-31 | 2025-09-12 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 16224 | GBP | 2023-12-31 | 2024-09-04 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 16225 | GBP | 2023-12-31 | 2025-09-12 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| profit_for_period `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 16348 | GBP | 2023-12-31 | 2024-09-04 | filed | yes | `core:ProfitLoss` | total-exemption-full |
| profit_for_period | 16348 | GBP | 2023-12-31 | 2024-09-04 | filed | yes | `core:ProfitLoss` | total-exemption-full |
| total_assets_less_current_liabilities | 16265 | GBP | 2023-12-31 | 2024-09-04 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 16265 | GBP | 2023-12-31 | 2025-09-12 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2022-12-31 | 2024-09-04 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 26164 | GBP | 2022-12-31 | 2024-09-04 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 27078 | GBP | 2022-12-31 | 2024-09-04 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 42541 | GBP | 2022-12-31 | 2024-09-04 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 3098 | GBP | 2022-12-31 | 2024-09-04 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 3098 | GBP | 2022-12-31 | 2024-09-04 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2022-12-31 | 2024-09-04 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 15417 | GBP | 2022-12-31 | 2024-09-04 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 15517 | GBP | 2022-12-31 | 2024-09-04 | filed | yes | `core:Equity` | total-exemption-full |
| net_current_assets | 15463 | GBP | 2022-12-31 | 2024-09-04 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| profit_for_period `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 10323 | GBP | 2022-12-31 | 2024-09-04 | filed | yes | `core:ProfitLoss` | total-exemption-full |
| profit_for_period | 10323 | GBP | 2022-12-31 | 2024-09-04 | filed | yes | `core:ProfitLoss` | total-exemption-full |
| total_assets_less_current_liabilities | 15517 | GBP | 2022-12-31 | 2024-09-04 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2021-12-31 | 2024-09-04 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 20694 | GBP | 2021-12-31 | 2024-09-04 | filed | yes | `core:Equity` | total-exemption-full |

_No coverage facts for the latest run._

- event restatement @ 2025-09-12: `{"superseded_document_id": "gb:04997049:doc:4AmIpuD84TilYLOq5FCQ4AalD41enRW4-ZCu_zapz0c", "restatements": [{"concept": "net_current_assets", "period_end": "2023-12-31", "old_value": "16224.0000", "new`

## KILWORTH MARINE SERVICES LIMITED (`gb:05864223`)

- registration: `05864223` (GB), status active, incorporated 2006-07-03
- classification: ['71129'] (sic_2007)
- records: 5 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 61 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 1 | xbrli:pure | 2025-03-31 | 2025-12-17 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 43637 | GBP | 2025-03-31 | 2025-12-17 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 117492 | GBP | 2025-03-31 | 2025-12-17 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 51099 | GBP | 2025-03-31 | 2025-12-17 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 439 | GBP | 2025-03-31 | 2025-12-17 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | 51099 | GBP | 2025-03-31 | 2025-12-17 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 73855 | GBP | 2025-03-31 | 2025-12-17 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 74294 | GBP | 2025-03-31 | 2025-12-17 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | xbrli:pure | 2024-03-31 | 2025-12-17 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 1 | xbrli:pure | 2024-03-31 | 2024-12-05 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 49259 | GBP | 2024-03-31 | 2025-12-17 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 49259 | GBP | 2024-03-31 | 2024-12-05 | filed | no | `core:Creditors` | micro-entity |
| current_assets | 120254 | GBP | 2024-03-31 | 2024-12-05 | filed | no | `core:CurrentAssets` | micro-entity |
| current_assets | 120254 | GBP | 2024-03-31 | 2025-12-17 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 49589 | GBP | 2024-03-31 | 2024-12-05 | filed | no | `core:Equity` | micro-entity |
| equity | 49589 | GBP | 2024-03-31 | 2025-12-17 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 705 | GBP | 2024-03-31 | 2025-12-17 | filed | yes | `core:FixedAssets` | micro-entity |
| fixed_assets | 705 | GBP | 2024-03-31 | 2024-12-05 | filed | no | `core:FixedAssets` | micro-entity |
| net_assets | 49589 | GBP | 2024-03-31 | 2024-12-05 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_assets | 49589 | GBP | 2024-03-31 | 2025-12-17 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 72029 | GBP | 2024-03-31 | 2025-12-17 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 72029 | GBP | 2024-03-31 | 2024-12-05 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 72734 | GBP | 2024-03-31 | 2025-12-17 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 72734 | GBP | 2024-03-31 | 2024-12-05 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | xbrli:pure | 2023-03-31 | 2024-12-05 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 1 | xbrli:pure | 2023-03-31 | 2024-01-24 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 46705 | GBP | 2023-03-31 | 2024-01-24 | filed | no | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 46705 | GBP | 2023-03-31 | 2024-12-05 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 92959 | GBP | 2023-03-31 | 2024-01-24 | filed | no | `core:CurrentAssets` | micro-entity |
| current_assets | 92959 | GBP | 2023-03-31 | 2024-12-05 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 24315 | GBP | 2023-03-31 | 2024-12-05 | filed | yes | `core:Equity` | micro-entity |
| equity | 24315 | GBP | 2023-03-31 | 2024-01-24 | filed | no | `core:Equity` | micro-entity |
| fixed_assets | 272 | GBP | 2023-03-31 | 2024-01-24 | filed | no | `core:FixedAssets` | micro-entity |
| fixed_assets | 272 | GBP | 2023-03-31 | 2024-12-05 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | 24315 | GBP | 2023-03-31 | 2024-12-05 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_assets | 24315 | GBP | 2023-03-31 | 2024-01-24 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 47163 | GBP | 2023-03-31 | 2024-01-24 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 47163 | GBP | 2023-03-31 | 2024-12-05 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 47435 | GBP | 2023-03-31 | 2024-01-24 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 47435 | GBP | 2023-03-31 | 2024-12-05 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | xbrli:pure | 2022-03-31 | 2024-01-24 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 49881 | GBP | 2022-03-31 | 2024-01-24 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 75851 | GBP | 2022-03-31 | 2024-01-24 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 8395 | GBP | 2022-03-31 | 2024-01-24 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 303 | GBP | 2022-03-31 | 2024-01-24 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | 8395 | GBP | 2022-03-31 | 2024-01-24 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 26922 | GBP | 2022-03-31 | 2024-01-24 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 27225 | GBP | 2022-03-31 | 2024-01-24 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._

## A1X LIMITED (`gb:06558029`)

- registration: `06558029` (GB), status active, incorporated 2008-04-08
- classification: ['62012'] (sic_2007)
- records: 1 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 53 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 1 | xbrli:pure | 2025-04-30 | 2026-01-20 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 39179 | GBP | 2025-04-30 | 2026-01-20 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 54608 | GBP | 2025-04-30 | 2026-01-20 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 15486 | GBP | 2025-04-30 | 2026-01-20 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | -1 | GBP | 2025-04-30 | 2026-01-20 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | 15486 | GBP | 2025-04-30 | 2026-01-20 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 15487 | GBP | 2025-04-30 | 2026-01-20 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 15486 | GBP | 2025-04-30 | 2026-01-20 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | xbrli:pure | 2024-04-30 | 2025-01-10 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 1 | xbrli:pure | 2024-04-30 | 2026-01-20 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 36287 | GBP | 2024-04-30 | 2025-01-10 | filed | no | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 36287 | GBP | 2024-04-30 | 2026-01-20 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 43826 | GBP | 2024-04-30 | 2026-01-20 | filed | yes | `core:CurrentAssets` | micro-entity |
| current_assets | 43826 | GBP | 2024-04-30 | 2025-01-10 | filed | no | `core:CurrentAssets` | micro-entity |
| equity | 7598 | GBP | 2024-04-30 | 2026-01-20 | filed | yes | `core:Equity` | micro-entity |
| equity | 7598 | GBP | 2024-04-30 | 2025-01-10 | filed | no | `core:Equity` | micro-entity |
| fixed_assets | -1 | GBP | 2024-04-30 | 2025-01-10 | filed | no | `core:FixedAssets` | micro-entity |
| fixed_assets | -1 | GBP | 2024-04-30 | 2026-01-20 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | 7598 | GBP | 2024-04-30 | 2025-01-10 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_assets | 7598 | GBP | 2024-04-30 | 2026-01-20 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 7597 | GBP | 2024-04-30 | 2025-01-10 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 7597 | GBP | 2024-04-30 | 2026-01-20 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 7596 | GBP | 2024-04-30 | 2025-01-10 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 7596 | GBP | 2024-04-30 | 2026-01-20 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | xbrli:pure | 2023-04-30 | 2025-01-10 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 1 | xbrli:pure | 2023-04-30 | 2024-01-10 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 23002 | GBP | 2023-04-30 | 2024-01-10 | filed | no | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 23002 | GBP | 2023-04-30 | 2025-01-10 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 28886 | GBP | 2023-04-30 | 2025-01-10 | filed | yes | `core:CurrentAssets` | micro-entity |
| current_assets | 28886 | GBP | 2023-04-30 | 2024-01-10 | filed | no | `core:CurrentAssets` | micro-entity |
| equity | 5925 | GBP | 2023-04-30 | 2025-01-10 | filed | yes | `core:Equity` | micro-entity |
| equity | 5925 | GBP | 2023-04-30 | 2024-01-10 | filed | no | `core:Equity` | micro-entity |
| fixed_assets | -1 | GBP | 2023-04-30 | 2024-01-10 | filed | no | `core:FixedAssets` | micro-entity |
| fixed_assets | -1 | GBP | 2023-04-30 | 2025-01-10 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | 5925 | GBP | 2023-04-30 | 2025-01-10 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_assets | 5925 | GBP | 2023-04-30 | 2024-01-10 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 5950 | GBP | 2023-04-30 | 2024-01-10 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 5950 | GBP | 2023-04-30 | 2025-01-10 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 5949 | GBP | 2023-04-30 | 2025-01-10 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 5949 | GBP | 2023-04-30 | 2024-01-10 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | xbrli:pure | 2022-04-30 | 2024-01-10 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 18652 | GBP | 2022-04-30 | 2024-01-10 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 27365 | GBP | 2022-04-30 | 2024-01-10 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 9204 | GBP | 2022-04-30 | 2024-01-10 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 450 | GBP | 2022-04-30 | 2024-01-10 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | 9204 | GBP | 2022-04-30 | 2024-01-10 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 8780 | GBP | 2022-04-30 | 2024-01-10 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 9230 | GBP | 2022-04-30 | 2024-01-10 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._

## LUCAS DESIGNS LIMITED (`gb:07135902`)

- registration: `07135902` (GB), status active, incorporated 2010-01-26
- classification: ['62030', '82990'] (sic_2007)
- records: 2 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 43 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 1 | iso4217:GBP | 2026-01-30 | 2026-10-16 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 67385 | GBP | 2026-01-30 | 2026-10-16 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 1561 | GBP | 2026-01-30 | 2026-10-16 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| equity | 65283 | GBP | 2026-01-30 | 2026-10-16 | filed | yes | `uk-core:Equity` | micro-entity |
| fixed_assets | 1591 | GBP | 2026-01-30 | 2026-10-16 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| net_assets | 65283 | GBP | 2026-01-30 | 2026-10-16 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 65824 | GBP | 2026-01-30 | 2026-10-16 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 64233 | GBP | 2026-01-30 | 2026-10-16 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | iso4217:GBP | 2025-01-30 | 2025-10-28 | filed | no | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 1 | iso4217:GBP | 2025-01-30 | 2026-10-16 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 58186 | GBP | 2025-01-30 | 2026-10-16 | filed | yes | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 58186 | GBP | 2025-01-30 | 2025-10-28 | filed | no | `uk-core:Creditors` | micro-entity |
| current_assets | 2622 | GBP | 2025-01-30 | 2026-10-16 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| current_assets | 2622 | GBP | 2025-01-30 | 2025-10-28 | filed | no | `uk-core:CurrentAssets` | micro-entity |
| equity | 54492 | GBP | 2025-01-30 | 2025-10-28 | filed | no | `uk-core:Equity` | micro-entity |
| equity | 54492 | GBP | 2025-01-30 | 2026-10-16 | filed | yes | `uk-core:Equity` | micro-entity |
| fixed_assets | 2122 | GBP | 2025-01-30 | 2026-10-16 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| fixed_assets | 2122 | GBP | 2025-01-30 | 2025-10-28 | filed | no | `uk-core:FixedAssets` | micro-entity |
| net_assets | 54492 | GBP | 2025-01-30 | 2025-10-28 | filed | no | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_assets | 54492 | GBP | 2025-01-30 | 2026-10-16 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 55564 | GBP | 2025-01-30 | 2025-10-28 | filed | no | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 55564 | GBP | 2025-01-30 | 2026-10-16 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 53442 | GBP | 2025-01-30 | 2026-10-16 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 53442 | GBP | 2025-01-30 | 2025-10-28 | filed | no | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | iso4217:GBP | 2024-01-30 | 2025-10-28 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 1 | iso4217:GBP | 2024-01-30 | 2025-01-28 | filed | no | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 42524 | GBP | 2024-01-30 | 2025-01-28 | filed | no | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 42524 | GBP | 2024-01-30 | 2025-10-28 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 0 | GBP | 2024-01-30 | 2025-01-28 | filed | no | `uk-core:CurrentAssets` | micro-entity |
| current_assets | 0 | GBP | 2024-01-30 | 2025-10-28 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| equity | 40219 | GBP | 2024-01-30 | 2025-10-28 | filed | yes | `uk-core:Equity` | micro-entity |
| equity | 40219 | GBP | 2024-01-30 | 2025-01-28 | filed | no | `uk-core:Equity` | micro-entity |
| fixed_assets | 2830 | GBP | 2024-01-30 | 2025-01-28 | filed | no | `uk-core:FixedAssets` | micro-entity |
| fixed_assets | 2830 | GBP | 2024-01-30 | 2025-10-28 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| net_assets | 40219 | GBP | 2024-01-30 | 2025-10-28 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_assets | 40219 | GBP | 2024-01-30 | 2025-01-28 | filed | no | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 42524 | GBP | 2024-01-30 | 2025-01-28 | filed | no | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 42524 | GBP | 2024-01-30 | 2025-10-28 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 39694 | GBP | 2024-01-30 | 2025-01-28 | filed | no | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 39694 | GBP | 2024-01-30 | 2025-10-28 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | iso4217:GBP | 2023-01-30 | 2025-01-28 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 29915 | GBP | 2023-01-30 | 2025-01-28 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 2036 | GBP | 2023-01-30 | 2025-01-28 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| equity | 28232 | GBP | 2023-01-30 | 2025-01-28 | filed | yes | `uk-core:Equity` | micro-entity |
| fixed_assets | 697 | GBP | 2023-01-30 | 2025-01-28 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| net_assets | 28232 | GBP | 2023-01-30 | 2025-01-28 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 27879 | GBP | 2023-01-30 | 2025-01-28 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 27182 | GBP | 2023-01-30 | 2025-01-28 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._

## SLIQNET LTD (`gb:07599936`)

- registration: `07599936` (GB), status active, incorporated 2011-04-11
- classification: ['62090'] (sic_2007)
- records: 2 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 36 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 0 | xbrli:pure | 2025-03-31 | 2025-11-27 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets | 60282 | GBP | 2025-03-31 | 2025-11-27 | filed | yes | `frs-core:CurrentAssets` | micro-entity |
| equity | 57215 | GBP | 2025-03-31 | 2025-11-27 | filed | yes | `frs-core:Equity` | micro-entity |
| fixed_assets | 564 | GBP | 2025-03-31 | 2025-11-27 | filed | yes | `frs-core:FixedAssets` | micro-entity |
| net_assets | 57215 | GBP | 2025-03-31 | 2025-11-27 | filed | yes | `frs-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 57726 | GBP | 2025-03-31 | 2025-11-27 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 58290 | GBP | 2025-03-31 | 2025-11-27 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | xbrli:pure | 2024-03-31 | 2025-11-27 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 1 | xbrli:pure | 2024-03-31 | 2024-12-07 | filed | no | `frs-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets | 47992 | GBP | 2024-03-31 | 2024-12-07 | filed | no | `frs-core:CurrentAssets` | micro-entity |
| current_assets | 47992 | GBP | 2024-03-31 | 2025-11-27 | filed | yes | `frs-core:CurrentAssets` | micro-entity |
| equity | 49261 | GBP | 2024-03-31 | 2024-12-07 | filed | no | `frs-core:Equity` | micro-entity |
| equity | 49261 | GBP | 2024-03-31 | 2025-11-27 | filed | yes | `frs-core:Equity` | micro-entity |
| fixed_assets | 846 | GBP | 2024-03-31 | 2025-11-27 | filed | yes | `frs-core:FixedAssets` | micro-entity |
| fixed_assets | 846 | GBP | 2024-03-31 | 2024-12-07 | filed | no | `frs-core:FixedAssets` | micro-entity |
| net_assets | 49261 | GBP | 2024-03-31 | 2024-12-07 | filed | no | `frs-core:NetAssetsLiabilities` | micro-entity |
| net_assets | 49261 | GBP | 2024-03-31 | 2025-11-27 | filed | yes | `frs-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 49705 | GBP | 2024-03-31 | 2024-12-07 | filed | no | `frs-core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 49705 | GBP | 2024-03-31 | 2025-11-27 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 50551 | GBP | 2024-03-31 | 2024-12-07 | filed | no | `frs-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 50551 | GBP | 2024-03-31 | 2025-11-27 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 2 | xbrli:pure | 2023-03-31 | 2023-05-31 | filed | no | `frs-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 2 | xbrli:pure | 2023-03-31 | 2024-12-07 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets | 84855 | GBP | 2023-03-31 | 2024-12-07 | filed | yes | `frs-core:CurrentAssets` | micro-entity |
| current_assets | 84855 | GBP | 2023-03-31 | 2023-05-31 | filed | no | `frs-core:CurrentAssets` | micro-entity |
| equity | 68319 | GBP | 2023-03-31 | 2024-12-07 | filed | yes | `frs-core:Equity` | micro-entity |
| equity | 68319 | GBP | 2023-03-31 | 2023-05-31 | filed | no | `frs-core:Equity` | micro-entity |
| fixed_assets | 1268 | GBP | 2023-03-31 | 2024-12-07 | filed | yes | `frs-core:FixedAssets` | micro-entity |
| fixed_assets | 1268 | GBP | 2023-03-31 | 2023-05-31 | filed | no | `frs-core:FixedAssets` | micro-entity |
| net_assets | 68319 | GBP | 2023-03-31 | 2024-12-07 | filed | yes | `frs-core:NetAssetsLiabilities` | micro-entity |
| net_assets | 68319 | GBP | 2023-03-31 | 2023-05-31 | filed | no | `frs-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 68341 | GBP | 2023-03-31 | 2024-12-07 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 68341 | GBP | 2023-03-31 | 2023-05-31 | filed | no | `frs-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 69609 | GBP | 2023-03-31 | 2024-12-07 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 69609 | GBP | 2023-03-31 | 2023-05-31 | filed | no | `frs-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 2 | xbrli:pure | 2022-03-31 | 2023-05-31 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets | 92108 | GBP | 2022-03-31 | 2023-05-31 | filed | yes | `frs-core:CurrentAssets` | micro-entity |
| equity | 73052 | GBP | 2022-03-31 | 2023-05-31 | filed | yes | `frs-core:Equity` | micro-entity |
| fixed_assets | 1901 | GBP | 2022-03-31 | 2023-05-31 | filed | yes | `frs-core:FixedAssets` | micro-entity |
| net_assets | 73052 | GBP | 2022-03-31 | 2023-05-31 | filed | yes | `frs-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 72441 | GBP | 2022-03-31 | 2023-05-31 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 74342 | GBP | 2022-03-31 | 2023-05-31 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._

## KNOX MCCONNELL ARCHITECTS LTD (`gb:08038694`)

- registration: `08038694` (GB), status active, incorporated 2012-04-19
- classification: ['71111'] (sic_2007)
- records: 2 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 31 filings, 1 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 2 | xbrli:pure | 2026-04-30 | 2026-07-09 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 12444 | GBP | 2026-04-30 | 2026-07-09 | filed | yes | `ns5:CashBankOnHand` | total-exemption-full |
| current_assets | 50848 | GBP | 2026-04-30 | 2026-07-09 | filed | yes | `ns5:CurrentAssets` | total-exemption-full |
| debtors `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear', 'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments'}` | 38404 | GBP | 2026-04-30 | 2026-07-09 | filed | yes | `ns5:Debtors` | total-exemption-full |
| debtors | 38404 | GBP | 2026-04-30 | 2026-07-09 | filed | yes | `ns5:Debtors` | total-exemption-full |
| equity | 170 | GBP | 2026-04-30 | 2026-07-09 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2026-04-30 | 2026-07-09 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 70 | GBP | 2026-04-30 | 2026-07-09 | filed | yes | `ns5:Equity` | total-exemption-full |
| fixed_assets | 1330 | GBP | 2026-04-30 | 2026-07-09 | filed | yes | `ns5:FixedAssets` | total-exemption-full |
| net_assets | 170 | GBP | 2026-04-30 | 2026-07-09 | filed | yes | `ns5:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | -907 | GBP | 2026-04-30 | 2026-07-09 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 423 | GBP | 2026-04-30 | 2026-07-09 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2025-04-30 | 2026-07-09 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 3 | xbrli:pure | 2025-04-30 | 2025-07-23 | filed | no | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 31877 | GBP | 2025-04-30 | 2025-07-23 | filed | no | `ns5:CashBankOnHand` | total-exemption-full |
| cash | 31877 | GBP | 2025-04-30 | 2026-07-09 | filed | yes | `ns5:CashBankOnHand` | total-exemption-full |
| current_assets | 79512 | GBP | 2025-04-30 | 2025-07-23 | filed | no | `ns5:CurrentAssets` | total-exemption-full |
| current_assets | 79512 | GBP | 2025-04-30 | 2026-07-09 | filed | yes | `ns5:CurrentAssets` | total-exemption-full |
| debtors | 11869 | GBP | 2025-04-30 | 2026-07-09 | filed | yes | `ns5:Debtors` | total-exemption-full |
| debtors | 11869 | GBP | 2025-04-30 | 2025-07-23 | filed | no | `ns5:Debtors` | total-exemption-full |
| debtors `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear', 'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments'}` | 11869 | GBP | 2025-04-30 | 2026-07-09 | filed | yes | `ns5:Debtors` | total-exemption-full |
| debtors `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear', 'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments'}` | 11869 | GBP | 2025-04-30 | 2025-07-23 | filed | no | `ns5:Debtors` | total-exemption-full |
| equity | 314 | GBP | 2025-04-30 | 2026-07-09 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2025-04-30 | 2025-07-23 | filed | no | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2025-04-30 | 2026-07-09 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 214 | GBP | 2025-04-30 | 2026-07-09 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity | 314 | GBP | 2025-04-30 | 2025-07-23 | filed | no | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 214 | GBP | 2025-04-30 | 2025-07-23 | filed | no | `ns5:Equity` | total-exemption-full |
| fixed_assets | 2099 | GBP | 2025-04-30 | 2026-07-09 | filed | yes | `ns5:FixedAssets` | total-exemption-full |
| fixed_assets | 2099 | GBP | 2025-04-30 | 2025-07-23 | filed | no | `ns5:FixedAssets` | total-exemption-full |
| net_assets | 314 | GBP | 2025-04-30 | 2026-07-09 | filed | yes | `ns5:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 314 | GBP | 2025-04-30 | 2025-07-23 | filed | no | `ns5:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | -326 | GBP | 2025-04-30 | 2026-07-09 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | -326 | GBP | 2025-04-30 | 2025-07-23 | filed | no | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 1773 | GBP | 2025-04-30 | 2025-07-23 | filed | no | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 1773 | GBP | 2025-04-30 | 2026-07-09 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 3 | xbrli:pure | 2024-04-30 | 2024-07-24 | filed | no | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 3 | xbrli:pure | 2024-04-30 | 2025-07-23 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 29596 | GBP | 2024-04-30 | 2024-07-24 | filed | no | `ns5:CashBankOnHand` | total-exemption-full |
| cash | 29596 | GBP | 2024-04-30 | 2025-07-23 | filed | yes | `ns5:CashBankOnHand` | total-exemption-full |
| current_assets | 52219 | GBP | 2024-04-30 | 2025-07-23 | filed | yes | `ns5:CurrentAssets` | total-exemption-full |
| current_assets | 52219 | GBP | 2024-04-30 | 2024-07-24 | filed | no | `ns5:CurrentAssets` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 7930 | GBP | 2024-04-30 | 2024-07-24 | filed | no | `ns5:Debtors` | total-exemption-full |
| debtors | 7930 | GBP | 2024-04-30 | 2025-07-23 | filed | yes | `ns5:Debtors` | total-exemption-full |
| debtors `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear', 'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments'}` | 7930 | GBP | 2024-04-30 | 2025-07-23 | filed | yes | `ns5:Debtors` | total-exemption-full |
| debtors | 7930 | GBP | 2024-04-30 | 2024-07-24 | filed | no | `ns5:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 168 | GBP | 2024-04-30 | 2025-07-23 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2024-04-30 | 2024-07-24 | filed | no | `ns5:Equity` | total-exemption-full |
| equity | 268 | GBP | 2024-04-30 | 2025-07-23 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 168 | GBP | 2024-04-30 | 2024-07-24 | filed | no | `ns5:Equity` | total-exemption-full |
| equity | 268 | GBP | 2024-04-30 | 2024-07-24 | filed | no | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2024-04-30 | 2025-07-23 | filed | yes | `ns5:Equity` | total-exemption-full |
| fixed_assets | 3799 | GBP | 2024-04-30 | 2024-07-24 | filed | no | `ns5:FixedAssets` | total-exemption-full |
| fixed_assets | 3799 | GBP | 2024-04-30 | 2025-07-23 | filed | yes | `ns5:FixedAssets` | total-exemption-full |
| net_assets | 268 | GBP | 2024-04-30 | 2024-07-24 | filed | no | `ns5:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 268 | GBP | 2024-04-30 | 2025-07-23 | filed | yes | `ns5:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 4527 | GBP | 2024-04-30 | 2024-07-24 | filed | no | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 4527 | GBP | 2024-04-30 | 2025-07-23 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 8326 | GBP | 2024-04-30 | 2025-07-23 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 8326 | GBP | 2024-04-30 | 2024-07-24 | filed | no | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 3 | xbrli:pure | 2023-04-30 | 2024-07-24 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 43019 | GBP | 2023-04-30 | 2024-07-24 | filed | yes | `ns5:CashBankOnHand` | total-exemption-full |
| current_assets | 62909 | GBP | 2023-04-30 | 2024-07-24 | filed | yes | `ns5:CurrentAssets` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 5933 | GBP | 2023-04-30 | 2024-07-24 | filed | yes | `ns5:Debtors` | total-exemption-full |
| debtors | 5933 | GBP | 2023-04-30 | 2024-07-24 | filed | yes | `ns5:Debtors` | total-exemption-full |
| equity | 192 | GBP | 2023-04-30 | 2024-07-24 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 92 | GBP | 2023-04-30 | 2024-07-24 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2023-04-30 | 2024-07-24 | filed | yes | `ns5:Equity` | total-exemption-full |
| fixed_assets | 6758 | GBP | 2023-04-30 | 2024-07-24 | filed | yes | `ns5:FixedAssets` | total-exemption-full |
| net_assets | 192 | GBP | 2023-04-30 | 2024-07-24 | filed | yes | `ns5:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 7989 | GBP | 2023-04-30 | 2024-07-24 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 14747 | GBP | 2023-04-30 | 2024-07-24 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |

_No coverage facts for the latest run._

- event restatement @ 2026-07-09: `{"superseded_document_id": "gb:08038694:doc:jEQmcJUN8K6af0IFaVGM1fCGj-LQZ5oRQdqAuue8XTk", "restatements": [{"concept": "average_employees", "period_end": "2025-04-30", "old_value": "3.0000", "new_valu`

## AEO PRO LIMITED (`gb:08456659`)

- registration: `08456659` (GB), status active, incorporated 2013-03-21
- classification: ['25620', '71129'] (sic_2007)
- records: 4 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 34 filings, 2 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 2 | xbrli:pure | 2025-03-31 | 2025-12-25 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 37033 | GBP | 2025-03-31 | 2025-12-25 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 9938 | GBP | 2025-03-31 | 2025-12-25 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 13729 | GBP | 2025-03-31 | 2025-12-25 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | -17594 | GBP | 2025-03-31 | 2025-12-25 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 16687 | GBP | 2025-03-31 | 2025-12-25 | filed | yes | `core:FixedAssets` | micro-entity |
| average_employees | 2 | xbrli:pure | 2024-03-31 | 2024-12-26 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 2 | xbrli:pure | 2024-03-31 | 2025-12-25 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 15640 | GBP | 2024-03-31 | 2024-12-26 | filed | no | `core:Creditors` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 15640 | GBP | 2024-03-31 | 2025-12-25 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 11523 | GBP | 2024-03-31 | 2024-12-26 | filed | no | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 10196 | GBP | 2024-03-31 | 2025-12-25 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 14570 | GBP | 2024-03-31 | 2024-12-26 | filed | no | `core:CurrentAssets` | micro-entity |
| current_assets | 13242 | GBP | 2024-03-31 | 2025-12-25 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 5972 | GBP | 2024-03-31 | 2024-12-26 | filed | no | `core:Equity` | micro-entity |
| equity | 5971 | GBP | 2024-03-31 | 2025-12-25 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 20803 | GBP | 2024-03-31 | 2024-12-26 | filed | no | `core:FixedAssets` | micro-entity |
| fixed_assets | 20803 | GBP | 2024-03-31 | 2025-12-25 | filed | yes | `core:FixedAssets` | micro-entity |
| average_employees | 1 | xbrli:pure | 2023-03-31 | 2023-12-29 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 2 | xbrli:pure | 2023-03-31 | 2024-12-26 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 18667 | GBP | 2023-03-31 | 2024-12-26 | filed | yes | `core:Creditors` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 18667 | GBP | 2023-03-31 | 2023-12-29 | filed | no | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 19378 | GBP | 2023-03-31 | 2023-12-29 | filed | no | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 11985 | GBP | 2023-03-31 | 2024-12-26 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 21133 | GBP | 2023-03-31 | 2024-12-26 | filed | yes | `core:CurrentAssets` | micro-entity |
| current_assets | 21133 | GBP | 2023-03-31 | 2023-12-29 | filed | no | `core:CurrentAssets` | micro-entity |
| equity | 8408 | GBP | 2023-03-31 | 2023-12-29 | filed | no | `core:Equity` | micro-entity |
| equity | 8408 | GBP | 2023-03-31 | 2024-12-26 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 29438 | GBP | 2023-03-31 | 2023-12-29 | filed | no | `core:FixedAssets` | micro-entity |
| fixed_assets | 29438 | GBP | 2023-03-31 | 2024-12-26 | filed | yes | `core:FixedAssets` | micro-entity |
| average_employees | 0 | xbrli:pure | 2022-03-31 | 2023-12-29 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 61506 | GBP | 2022-03-31 | 2023-12-29 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 20816 | GBP | 2022-03-31 | 2023-12-29 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 61535 | GBP | 2022-03-31 | 2023-12-29 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 8645 | GBP | 2022-03-31 | 2023-12-29 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 32610 | GBP | 2022-03-31 | 2023-12-29 | filed | yes | `core:FixedAssets` | micro-entity |

_No coverage facts for the latest run._

- event restatement @ 2024-12-26: `{"superseded_document_id": "gb:08456659:doc:rqbyqpd92IJECJLTMnmX5-q9ja05hN79L-4JJKI6I4Q", "restatements": [{"concept": "creditors_within_one_year", "period_end": "2023-03-31", "old_value": "19378.0000`
- event restatement @ 2025-12-25: `{"superseded_document_id": "gb:08456659:doc:tNuRdb0z1exI2s4bRC4TwiSVTpRgJDopyp8MrKRukeo", "restatements": [{"concept": "current_assets", "period_end": "2024-03-31", "old_value": "14570.0000", "new_val`
