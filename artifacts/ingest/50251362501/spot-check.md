# Ingest spot-check

- database: `data/engine.db`
- latest run: `20261218T075043Z-2570fee5`
- companies in store: 77000; sampled: 10 (deterministic stride)

Every figure below is a filed observation citing its source document's period end and filed date; `current = no` marks superseded observations retained for the restatement record.

## WEST YORKSHIRE SOCIETY OF ARCHITECTS (`gb:00021805`)

- registration: `00021805` (GB), status active, incorporated 1885-11-14
- classification: ['71111'] (sic_2007)
- records: 23 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 136 filings, 0 events, 3 source documents

_No figures persisted for this company._

_No coverage facts for the latest run._

## ACES (ADAMS COMPUTER & ELECTRONIC SERVICES) LIMITED (`gb:03172886`)

- registration: `03172886` (GB), status active, incorporated 1996-03-14
- classification: ['26511', '62012', '62020'] (sic_2007)
- records: 5 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 88 filings, 1 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 0.03 | xbrli:pure | 2025-03-31 | 2025-12-19 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 16363 | GBP | 2025-03-31 | 2025-12-19 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| current_assets | 36195 | GBP | 2025-03-31 | 2025-12-19 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 704 | GBP | 2025-03-31 | 2025-12-19 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 704 | GBP | 2025-03-31 | 2025-12-19 | filed | yes | `core:Debtors` | total-exemption-full |
| equity | -53486 | GBP | 2025-03-31 | 2025-12-19 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 2 | GBP | 2025-03-31 | 2025-12-19 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapitalOrdinaryShareClass1'}` | 2 | GBP | 2025-03-31 | 2025-12-19 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -53488 | GBP | 2025-03-31 | 2025-12-19 | filed | yes | `core:Equity` | total-exemption-full |
| net_current_assets | -54166 | GBP | 2025-03-31 | 2025-12-19 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | -53486 | GBP | 2025-03-31 | 2025-12-19 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 3 | xbrli:pure | 2024-03-31 | 2024-12-16 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 0.03 | xbrli:pure | 2024-03-31 | 2025-12-19 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 26799 | GBP | 2024-03-31 | 2024-12-16 | filed | no | `core:CashBankOnHand` | total-exemption-full |
| cash | 26799 | GBP | 2024-03-31 | 2025-12-19 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 110176 | GBP | 2024-03-31 | 2024-12-16 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 47248 | GBP | 2024-03-31 | 2024-12-16 | filed | no | `core:CurrentAssets` | total-exemption-full |
| current_assets | 47248 | GBP | 2024-03-31 | 2025-12-19 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 4009 | GBP | 2024-03-31 | 2025-12-19 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 4009 | GBP | 2024-03-31 | 2024-12-16 | filed | no | `core:Debtors` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 4009 | GBP | 2024-03-31 | 2025-12-19 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors | 4009 | GBP | 2024-03-31 | 2024-12-16 | filed | no | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 2 | GBP | 2024-03-31 | 2025-12-19 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapitalOrdinaryShareClass1'}` | 2 | GBP | 2024-03-31 | 2025-12-19 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 2 | GBP | 2024-03-31 | 2024-12-16 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -62080 | GBP | 2024-03-31 | 2024-12-16 | filed | no | `core:Equity` | total-exemption-full |
| equity | -62078 | GBP | 2024-03-31 | 2024-12-16 | filed | no | `core:Equity` | total-exemption-full |
| equity | -62078 | GBP | 2024-03-31 | 2025-12-19 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -62080 | GBP | 2024-03-31 | 2025-12-19 | filed | yes | `core:Equity` | total-exemption-full |
| net_current_assets | -62928 | GBP | 2024-03-31 | 2024-12-16 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | -62928 | GBP | 2024-03-31 | 2025-12-19 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | -62078 | GBP | 2024-03-31 | 2025-12-19 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | -62078 | GBP | 2024-03-31 | 2024-12-16 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 3 | xbrli:pure | 2023-03-31 | 2024-12-16 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 3 | xbrli:pure | 2023-03-31 | 2023-12-12 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 33524 | GBP | 2023-03-31 | 2024-12-16 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| cash | 33524 | GBP | 2023-03-31 | 2023-12-12 | filed | no | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 118210 | GBP | 2023-03-31 | 2023-12-12 | filed | no | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 118210 | GBP | 2023-03-31 | 2024-12-16 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 51587 | GBP | 2023-03-31 | 2024-12-16 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| current_assets | 51587 | GBP | 2023-03-31 | 2023-12-12 | filed | no | `core:CurrentAssets` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 3924 | GBP | 2023-03-31 | 2023-12-12 | filed | no | `core:Debtors` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 3924 | GBP | 2023-03-31 | 2024-12-16 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors | 3924 | GBP | 2023-03-31 | 2023-12-12 | filed | no | `core:Debtors` | total-exemption-full |
| debtors | 3924 | GBP | 2023-03-31 | 2024-12-16 | filed | yes | `core:Debtors` | total-exemption-full |
| equity | -65561 | GBP | 2023-03-31 | 2023-12-12 | filed | no | `core:Equity` | total-exemption-full |
| equity | -65561 | GBP | 2023-03-31 | 2024-12-16 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -65563 | GBP | 2023-03-31 | 2023-12-12 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 2 | GBP | 2023-03-31 | 2024-12-16 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 2 | GBP | 2023-03-31 | 2023-12-12 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -65563 | GBP | 2023-03-31 | 2024-12-16 | filed | yes | `core:Equity` | total-exemption-full |
| net_current_assets | -66623 | GBP | 2023-03-31 | 2023-12-12 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | -66623 | GBP | 2023-03-31 | 2024-12-16 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | -65561 | GBP | 2023-03-31 | 2024-12-16 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | -65561 | GBP | 2023-03-31 | 2023-12-12 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 3 | xbrli:pure | 2022-03-31 | 2023-12-12 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 24765 | GBP | 2022-03-31 | 2023-12-12 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 115950 | GBP | 2022-03-31 | 2023-12-12 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 43583 | GBP | 2022-03-31 | 2023-12-12 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 5578 | GBP | 2022-03-31 | 2023-12-12 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors | 5578 | GBP | 2022-03-31 | 2023-12-12 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 2 | GBP | 2022-03-31 | 2023-12-12 | filed | yes | `core:Equity` | total-exemption-full |
| equity | -71040 | GBP | 2022-03-31 | 2023-12-12 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -71042 | GBP | 2022-03-31 | 2023-12-12 | filed | yes | `core:Equity` | total-exemption-full |
| net_current_assets | -72367 | GBP | 2022-03-31 | 2023-12-12 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | -71040 | GBP | 2022-03-31 | 2023-12-12 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |

_No coverage facts for the latest run._

- event restatement @ 2025-12-19: `{"superseded_document_id": "gb:03172886:doc:0uYhrCw6Tfu1Jqlh6zgt-dsqKYzutNzXDCOWQAf2GCY", "restatements": [{"concept": "average_employees", "period_end": "2024-03-31", "old_value": "3.0000", "new_valu`

## KATALYSIS NET LIMITED (`gb:04038306`)

- registration: `04038306` (GB), status active, incorporated 2000-07-21
- classification: ['62012', '63110', '73110'] (sic_2007)
- records: 4 officers, 2 beneficial owners, 0 ownership statements, 1 security interests, 75 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 2 | xbrli:pure | 2025-03-31 | 2025-12-11 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 11998 | GBP | 2025-03-31 | 2025-12-11 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_after_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'Non-currentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 2667 | GBP | 2025-03-31 | 2025-12-11 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 33272 | GBP | 2025-03-31 | 2025-12-11 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 30698 | GBP | 2025-03-31 | 2025-12-11 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 18700 | GBP | 2025-03-31 | 2025-12-11 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors | 18700 | GBP | 2025-03-31 | 2025-12-11 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2025-03-31 | 2025-12-11 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 8803 | GBP | 2025-03-31 | 2025-12-11 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 8703 | GBP | 2025-03-31 | 2025-12-11 | filed | yes | `core:Equity` | total-exemption-full |
| net_assets | 8803 | GBP | 2025-03-31 | 2025-12-11 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | -2574 | GBP | 2025-03-31 | 2025-12-11 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 11819 | GBP | 2025-03-31 | 2025-12-11 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2024-03-31 | 2025-12-11 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2024-03-31 | 2024-12-09 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 8245 | GBP | 2024-03-31 | 2024-12-09 | filed | no | `core:CashBankOnHand` | total-exemption-full |
| cash | 8245 | GBP | 2024-03-31 | 2025-12-11 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_after_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'Non-currentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 6667 | GBP | 2024-03-31 | 2025-12-11 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_after_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'Non-currentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 6667 | GBP | 2024-03-31 | 2024-12-09 | filed | no | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 42721 | GBP | 2024-03-31 | 2025-12-11 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 42721 | GBP | 2024-03-31 | 2024-12-09 | filed | no | `core:Creditors` | total-exemption-full |
| current_assets | 42268 | GBP | 2024-03-31 | 2025-12-11 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| current_assets | 42268 | GBP | 2024-03-31 | 2024-12-09 | filed | no | `core:CurrentAssets` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 33986 | GBP | 2024-03-31 | 2024-12-09 | filed | no | `core:Debtors` | total-exemption-full |
| debtors | 34023 | GBP | 2024-03-31 | 2025-12-11 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 33986 | GBP | 2024-03-31 | 2025-12-11 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors | 34023 | GBP | 2024-03-31 | 2024-12-09 | filed | no | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 6696 | GBP | 2024-03-31 | 2024-12-09 | filed | no | `core:Equity` | total-exemption-full |
| equity | 6796 | GBP | 2024-03-31 | 2025-12-11 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2024-03-31 | 2025-12-11 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 6696 | GBP | 2024-03-31 | 2025-12-11 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 6796 | GBP | 2024-03-31 | 2024-12-09 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2024-03-31 | 2024-12-09 | filed | no | `core:Equity` | total-exemption-full |
| net_assets | 6796 | GBP | 2024-03-31 | 2024-12-09 | filed | no | `core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 6796 | GBP | 2024-03-31 | 2025-12-11 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | -453 | GBP | 2024-03-31 | 2024-12-09 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | -453 | GBP | 2024-03-31 | 2025-12-11 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 13463 | GBP | 2024-03-31 | 2025-12-11 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 13463 | GBP | 2024-03-31 | 2024-12-09 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2023-03-31 | 2023-12-04 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2023-03-31 | 2024-12-09 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 21648 | GBP | 2023-03-31 | 2024-12-09 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| cash | 21648 | GBP | 2023-03-31 | 2023-12-04 | filed | no | `core:CashBankOnHand` | total-exemption-full |
| creditors_after_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'Non-currentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 10667 | GBP | 2023-03-31 | 2024-12-09 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_after_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'Non-currentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 10667 | GBP | 2023-03-31 | 2023-12-04 | filed | no | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 48350 | GBP | 2023-03-31 | 2023-12-04 | filed | no | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 48350 | GBP | 2023-03-31 | 2024-12-09 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 65244 | GBP | 2023-03-31 | 2023-12-04 | filed | no | `core:CurrentAssets` | total-exemption-full |
| current_assets | 65244 | GBP | 2023-03-31 | 2024-12-09 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 43596 | GBP | 2023-03-31 | 2024-12-09 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 43596 | GBP | 2023-03-31 | 2023-12-04 | filed | no | `core:Debtors` | total-exemption-full |
| debtors | 43596 | GBP | 2023-03-31 | 2023-12-04 | filed | no | `core:Debtors` | total-exemption-full |
| debtors | 43596 | GBP | 2023-03-31 | 2024-12-09 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2023-03-31 | 2024-12-09 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 22730 | GBP | 2023-03-31 | 2024-12-09 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 22630 | GBP | 2023-03-31 | 2023-12-04 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2023-03-31 | 2023-12-04 | filed | no | `core:Equity` | total-exemption-full |
| equity | 22730 | GBP | 2023-03-31 | 2023-12-04 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 22630 | GBP | 2023-03-31 | 2024-12-09 | filed | yes | `core:Equity` | total-exemption-full |
| net_assets | 22730 | GBP | 2023-03-31 | 2023-12-04 | filed | no | `core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 22730 | GBP | 2023-03-31 | 2024-12-09 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 16894 | GBP | 2023-03-31 | 2023-12-04 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 16894 | GBP | 2023-03-31 | 2024-12-09 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 33693 | GBP | 2023-03-31 | 2024-12-09 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 33693 | GBP | 2023-03-31 | 2023-12-04 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2022-03-31 | 2023-12-04 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 20115 | GBP | 2022-03-31 | 2023-12-04 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_after_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'Non-currentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 14667 | GBP | 2022-03-31 | 2023-12-04 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 37139 | GBP | 2022-03-31 | 2023-12-04 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 49917 | GBP | 2022-03-31 | 2023-12-04 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 29802 | GBP | 2022-03-31 | 2023-12-04 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 29802 | GBP | 2022-03-31 | 2023-12-04 | filed | yes | `core:Debtors` | total-exemption-full |
| equity | 15450 | GBP | 2022-03-31 | 2023-12-04 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 15350 | GBP | 2022-03-31 | 2023-12-04 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2022-03-31 | 2023-12-04 | filed | yes | `core:Equity` | total-exemption-full |
| net_assets | 15450 | GBP | 2022-03-31 | 2023-12-04 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 12778 | GBP | 2022-03-31 | 2023-12-04 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 30342 | GBP | 2022-03-31 | 2023-12-04 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |

_No coverage facts for the latest run._

## SIMON'S LANDSCAPING LIMITED (`gb:04910572`)

- registration: `04910572` (GB), status active, incorporated 2003-09-24
- classification: ['71112'] (sic_2007)
- records: 3 officers, 3 beneficial owners, 0 ownership statements, 0 security interests, 65 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 30 | xbrli:pure | 2025-10-31 | 2025-12-12 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 1085798 | GBP | 2025-10-31 | 2025-12-12 | filed | yes | `frs-core:CashBankOnHand` | total-exemption-full |
| current_assets | 1275763 | GBP | 2025-10-31 | 2025-12-12 | filed | yes | `frs-core:CurrentAssets` | total-exemption-full |
| debtors | 96035 | GBP | 2025-10-31 | 2025-12-12 | filed | yes | `frs-core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2025-10-31 | 2025-12-12 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 989448 | GBP | 2025-10-31 | 2025-12-12 | filed | yes | `frs-core:Equity` | total-exemption-full |
| net_assets | 989548 | GBP | 2025-10-31 | 2025-12-12 | filed | yes | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 989548 | GBP | 2025-10-31 | 2025-12-12 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 989548 | GBP | 2025-10-31 | 2025-12-12 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 30 | xbrli:pure | 2024-10-31 | 2025-01-29 | filed | no | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 30 | xbrli:pure | 2024-10-31 | 2025-12-12 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 937796 | GBP | 2024-10-31 | 2025-12-12 | filed | yes | `frs-core:CashBankOnHand` | total-exemption-full |
| cash | 937796 | GBP | 2024-10-31 | 2025-01-29 | filed | no | `frs-core:CashBankOnHand` | total-exemption-full |
| current_assets | 1615334 | GBP | 2024-10-31 | 2025-01-29 | filed | no | `frs-core:CurrentAssets` | total-exemption-full |
| current_assets | 1615334 | GBP | 2024-10-31 | 2025-12-12 | filed | yes | `frs-core:CurrentAssets` | total-exemption-full |
| debtors | 621713 | GBP | 2024-10-31 | 2025-12-12 | filed | yes | `frs-core:Debtors` | total-exemption-full |
| debtors | 621713 | GBP | 2024-10-31 | 2025-01-29 | filed | no | `frs-core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 1238893 | GBP | 2024-10-31 | 2025-12-12 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2024-10-31 | 2025-01-29 | filed | no | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2024-10-31 | 2025-12-12 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 1238893 | GBP | 2024-10-31 | 2025-01-29 | filed | no | `frs-core:Equity` | total-exemption-full |
| fixed_assets | 0 | GBP | 2024-10-31 | 2025-01-29 | filed | yes | `frs-core:FixedAssets` | total-exemption-full |
| net_assets | 1238993 | GBP | 2024-10-31 | 2025-12-12 | filed | yes | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 1238993 | GBP | 2024-10-31 | 2025-01-29 | filed | no | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 1238993 | GBP | 2024-10-31 | 2025-01-29 | filed | no | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 1238993 | GBP | 2024-10-31 | 2025-12-12 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 1238993 | GBP | 2024-10-31 | 2025-12-12 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 1238993 | GBP | 2024-10-31 | 2025-01-29 | filed | no | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 30 | xbrli:pure | 2023-10-31 | 2025-01-29 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 30 | xbrli:pure | 2023-10-31 | 2023-12-21 | filed | no | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 1098599 | GBP | 2023-10-31 | 2023-12-21 | filed | no | `frs-core:CashBankOnHand` | total-exemption-full |
| cash | 1098599 | GBP | 2023-10-31 | 2025-01-29 | filed | yes | `frs-core:CashBankOnHand` | total-exemption-full |
| current_assets | 1937238 | GBP | 2023-10-31 | 2023-12-21 | filed | no | `frs-core:CurrentAssets` | total-exemption-full |
| current_assets | 1937238 | GBP | 2023-10-31 | 2025-01-29 | filed | yes | `frs-core:CurrentAssets` | total-exemption-full |
| debtors | 749167 | GBP | 2023-10-31 | 2023-12-21 | filed | no | `frs-core:Debtors` | total-exemption-full |
| debtors | 749167 | GBP | 2023-10-31 | 2025-01-29 | filed | yes | `frs-core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2023-10-31 | 2025-01-29 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 2445904 | GBP | 2023-10-31 | 2025-01-29 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 2445904 | GBP | 2023-10-31 | 2023-12-21 | filed | no | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2023-10-31 | 2023-12-21 | filed | no | `frs-core:Equity` | total-exemption-full |
| fixed_assets | 705932 | GBP | 2023-10-31 | 2023-12-21 | filed | no | `frs-core:FixedAssets` | total-exemption-full |
| fixed_assets | 705932 | GBP | 2023-10-31 | 2025-01-29 | filed | yes | `frs-core:FixedAssets` | total-exemption-full |
| net_assets | 2446004 | GBP | 2023-10-31 | 2023-12-21 | filed | no | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 2446004 | GBP | 2023-10-31 | 2025-01-29 | filed | yes | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 1740072 | GBP | 2023-10-31 | 2023-12-21 | filed | no | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 1740072 | GBP | 2023-10-31 | 2025-01-29 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 2446004 | GBP | 2023-10-31 | 2023-12-21 | filed | no | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 2446004 | GBP | 2023-10-31 | 2025-01-29 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 28 | xbrli:pure | 2022-10-31 | 2023-12-21 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 1118768 | GBP | 2022-10-31 | 2023-12-21 | filed | yes | `frs-core:CashBankOnHand` | total-exemption-full |
| current_assets | 1908145 | GBP | 2022-10-31 | 2023-12-21 | filed | yes | `frs-core:CurrentAssets` | total-exemption-full |
| debtors | 396448 | GBP | 2022-10-31 | 2023-12-21 | filed | yes | `frs-core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 2456373 | GBP | 2022-10-31 | 2023-12-21 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2022-10-31 | 2023-12-21 | filed | yes | `frs-core:Equity` | total-exemption-full |
| fixed_assets | 870400 | GBP | 2022-10-31 | 2023-12-21 | filed | yes | `frs-core:FixedAssets` | total-exemption-full |
| net_assets | 2456473 | GBP | 2022-10-31 | 2023-12-21 | filed | yes | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 1586073 | GBP | 2022-10-31 | 2023-12-21 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 2456473 | GBP | 2022-10-31 | 2023-12-21 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |

_No coverage facts for the latest run._

## MONROVIA SOLUTIONS LTD (`gb:05758519`)

- registration: `05758519` (GB), status active, incorporated 2006-03-28
- classification: ['47910', '62020', '63990', '73120'] (sic_2007)
- records: 2 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 46 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 0 | xbrli:pure | 2025-03-31 | 2025-12-18 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets | 16681 | GBP | 2025-03-31 | 2025-12-18 | filed | yes | `ns5:CurrentAssets` | micro-entity |
| equity | -8990 | GBP | 2025-03-31 | 2025-12-18 | filed | yes | `ns5:Equity` | micro-entity |
| net_assets | -8990 | GBP | 2025-03-31 | 2025-12-18 | filed | yes | `ns5:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 14453 | GBP | 2025-03-31 | 2025-12-18 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 14453 | GBP | 2025-03-31 | 2025-12-18 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 0 | xbrli:pure | 2024-03-31 | 2025-03-27 | filed | no | `ns5:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 0 | xbrli:pure | 2024-03-31 | 2025-12-18 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets | 16681 | GBP | 2024-03-31 | 2025-12-18 | filed | yes | `ns5:CurrentAssets` | micro-entity |
| current_assets | 16681 | GBP | 2024-03-31 | 2025-03-27 | filed | no | `ns5:CurrentAssets` | micro-entity |
| equity | -8990 | GBP | 2024-03-31 | 2025-12-18 | filed | yes | `ns5:Equity` | micro-entity |
| equity | -8990 | GBP | 2024-03-31 | 2025-03-27 | filed | no | `ns5:Equity` | micro-entity |
| net_assets | -8990 | GBP | 2024-03-31 | 2025-03-27 | filed | no | `ns5:NetAssetsLiabilities` | micro-entity |
| net_assets | -8990 | GBP | 2024-03-31 | 2025-12-18 | filed | yes | `ns5:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 14453 | GBP | 2024-03-31 | 2025-03-27 | filed | no | `ns5:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 14453 | GBP | 2024-03-31 | 2025-12-18 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 14453 | GBP | 2024-03-31 | 2025-12-18 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 14453 | GBP | 2024-03-31 | 2025-03-27 | filed | no | `ns5:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 0 | xbrli:pure | 2023-03-31 | 2023-12-22 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 0 | xbrli:pure | 2023-03-31 | 2025-03-27 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 23443 | GBP | 2023-03-31 | 2023-12-22 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 2228 | GBP | 2023-03-31 | 2023-12-22 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 16681 | GBP | 2023-03-31 | 2025-03-27 | filed | yes | `ns5:CurrentAssets` | micro-entity |
| current_assets | 16681 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `core:CurrentAssets` | micro-entity |
| equity | -8990 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `core:Equity` | micro-entity |
| equity | -8990 | GBP | 2023-03-31 | 2025-03-27 | filed | yes | `ns5:Equity` | micro-entity |
| net_assets | -8990 | GBP | 2023-03-31 | 2025-03-27 | filed | yes | `ns5:NetAssetsLiabilities` | micro-entity |
| net_assets | -8990 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 14453 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 14453 | GBP | 2023-03-31 | 2025-03-27 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 14453 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 14453 | GBP | 2023-03-31 | 2025-03-27 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 0 | xbrli:pure | 2022-03-31 | 2023-12-22 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 23443 | GBP | 2022-03-31 | 2023-12-22 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 15420 | GBP | 2022-03-31 | 2023-12-22 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 33821 | GBP | 2022-03-31 | 2023-12-22 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | -5042 | GBP | 2022-03-31 | 2023-12-22 | filed | yes | `core:Equity` | micro-entity |
| net_assets | -5042 | GBP | 2022-03-31 | 2023-12-22 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 18401 | GBP | 2022-03-31 | 2023-12-22 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 18401 | GBP | 2022-03-31 | 2023-12-22 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._

## SAINTSWEB LTD (`gb:06471076`)

- registration: `06471076` (GB), status active, incorporated 2008-01-14
- classification: ['62090'] (sic_2007)
- records: 3 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 45 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 0 | iso4217:GBP | 2025-06-30 | 2026-03-12 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 0 | GBP | 2025-06-30 | 2026-03-12 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 372 | GBP | 2025-06-30 | 2026-03-12 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 373 | GBP | 2025-06-30 | 2026-03-12 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 0 | GBP | 2025-06-30 | 2026-03-12 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | 373 | GBP | 2025-06-30 | 2026-03-12 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 372 | GBP | 2025-06-30 | 2026-03-12 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 373 | GBP | 2025-06-30 | 2026-03-12 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 0 | iso4217:GBP | 2024-06-30 | 2025-02-23 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 0 | GBP | 2024-06-30 | 2025-02-23 | filed | no | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 0 | GBP | 2024-06-30 | 2026-03-12 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 1641 | GBP | 2024-06-30 | 2026-03-12 | filed | yes | `core:CurrentAssets` | micro-entity |
| current_assets | 1641 | GBP | 2024-06-30 | 2025-02-23 | filed | no | `core:CurrentAssets` | micro-entity |
| equity | 1642 | GBP | 2024-06-30 | 2026-03-12 | filed | yes | `core:Equity` | micro-entity |
| equity | 1642 | GBP | 2024-06-30 | 2025-02-23 | filed | no | `core:Equity` | micro-entity |
| fixed_assets | 0 | GBP | 2024-06-30 | 2026-03-12 | filed | yes | `core:FixedAssets` | micro-entity |
| fixed_assets | 0 | GBP | 2024-06-30 | 2025-02-23 | filed | no | `core:FixedAssets` | micro-entity |
| net_assets | 1642 | GBP | 2024-06-30 | 2025-02-23 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_assets | 1642 | GBP | 2024-06-30 | 2026-03-12 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 1641 | GBP | 2024-06-30 | 2026-03-12 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 1641 | GBP | 2024-06-30 | 2025-02-23 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 1642 | GBP | 2024-06-30 | 2025-02-23 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 1642 | GBP | 2024-06-30 | 2026-03-12 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 0 | iso4217:GBP | 2023-06-30 | 2024-03-10 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 0 | GBP | 2023-06-30 | 2024-03-10 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 0 | GBP | 2023-06-30 | 2024-03-10 | filed | no | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 0 | GBP | 2023-06-30 | 2025-02-23 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 219 | GBP | 2023-06-30 | 2024-03-10 | filed | no | `core:CurrentAssets` | micro-entity |
| current_assets | 219 | GBP | 2023-06-30 | 2025-02-23 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 220 | GBP | 2023-06-30 | 2025-02-23 | filed | yes | `core:Equity` | micro-entity |
| equity | 220 | GBP | 2023-06-30 | 2024-03-10 | filed | no | `core:Equity` | micro-entity |
| fixed_assets | 0 | GBP | 2023-06-30 | 2024-03-10 | filed | no | `core:FixedAssets` | micro-entity |
| fixed_assets | 0 | GBP | 2023-06-30 | 2025-02-23 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | 220 | GBP | 2023-06-30 | 2024-03-10 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_assets | 220 | GBP | 2023-06-30 | 2025-02-23 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 219 | GBP | 2023-06-30 | 2025-02-23 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 219 | GBP | 2023-06-30 | 2024-03-10 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 220 | GBP | 2023-06-30 | 2025-02-23 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 220 | GBP | 2023-06-30 | 2024-03-10 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 0 | GBP | 2022-06-30 | 2024-03-10 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 0 | GBP | 2022-06-30 | 2024-03-10 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 514 | GBP | 2022-06-30 | 2024-03-10 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 515 | GBP | 2022-06-30 | 2024-03-10 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 0 | GBP | 2022-06-30 | 2024-03-10 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | 515 | GBP | 2022-06-30 | 2024-03-10 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 514 | GBP | 2022-06-30 | 2024-03-10 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 515 | GBP | 2022-06-30 | 2024-03-10 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._

## PS WEBSITE DESIGN LTD (`gb:07041239`)

- registration: `07041239` (GB), status active, incorporated 2009-10-14
- classification: ['62090'] (sic_2007)
- records: 4 officers, 2 beneficial owners, 0 ownership statements, 2 security interests, 67 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 6 | xbrli:pure | 2025-12-31 | 2026-09-11 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 0 | GBP | 2025-12-31 | 2026-09-11 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 74804 | GBP | 2025-12-31 | 2026-09-11 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 157092 | GBP | 2025-12-31 | 2026-09-11 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 136403 | GBP | 2025-12-31 | 2026-09-11 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 53658 | GBP | 2025-12-31 | 2026-09-11 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | 136403 | GBP | 2025-12-31 | 2026-09-11 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 82745 | GBP | 2025-12-31 | 2026-09-11 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 136403 | GBP | 2025-12-31 | 2026-09-11 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 7 | xbrli:pure | 2024-12-31 | 2025-09-18 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 7 | xbrli:pure | 2024-12-31 | 2026-09-11 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 172700 | GBP | 2024-12-31 | 2025-09-18 | filed | no | `core:Creditors` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 172700 | GBP | 2024-12-31 | 2026-09-11 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 195184 | GBP | 2024-12-31 | 2026-09-11 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 195184 | GBP | 2024-12-31 | 2025-09-18 | filed | no | `core:Creditors` | micro-entity |
| current_assets | 41811 | GBP | 2024-12-31 | 2026-09-11 | filed | yes | `core:CurrentAssets` | micro-entity |
| current_assets | 41811 | GBP | 2024-12-31 | 2025-09-18 | filed | no | `core:CurrentAssets` | micro-entity |
| equity | 83476 | GBP | 2024-12-31 | 2025-09-18 | filed | no | `core:Equity` | micro-entity |
| equity | 83476 | GBP | 2024-12-31 | 2026-09-11 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 409549 | GBP | 2024-12-31 | 2026-09-11 | filed | yes | `core:FixedAssets` | micro-entity |
| fixed_assets | 409549 | GBP | 2024-12-31 | 2025-09-18 | filed | no | `core:FixedAssets` | micro-entity |
| net_assets | 83476 | GBP | 2024-12-31 | 2026-09-11 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_assets | 83476 | GBP | 2024-12-31 | 2025-09-18 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | -153373 | GBP | 2024-12-31 | 2026-09-11 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | -153373 | GBP | 2024-12-31 | 2025-09-18 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 256176 | GBP | 2024-12-31 | 2026-09-11 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 256176 | GBP | 2024-12-31 | 2025-09-18 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 9 | xbrli:pure | 2023-12-31 | 2025-09-18 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 9 | xbrli:pure | 2023-12-31 | 2024-09-17 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 172700 | GBP | 2023-12-31 | 2024-09-17 | filed | no | `core:Creditors` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 172700 | GBP | 2023-12-31 | 2025-09-18 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 248904 | GBP | 2023-12-31 | 2024-09-17 | filed | no | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 248904 | GBP | 2023-12-31 | 2025-09-18 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 62591 | GBP | 2023-12-31 | 2024-09-17 | filed | no | `core:CurrentAssets` | micro-entity |
| current_assets | 62591 | GBP | 2023-12-31 | 2025-09-18 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 97185 | GBP | 2023-12-31 | 2024-09-17 | filed | no | `core:Equity` | micro-entity |
| equity | 97185 | GBP | 2023-12-31 | 2025-09-18 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 456198 | GBP | 2023-12-31 | 2025-09-18 | filed | yes | `core:FixedAssets` | micro-entity |
| fixed_assets | 456198 | GBP | 2023-12-31 | 2024-09-17 | filed | no | `core:FixedAssets` | micro-entity |
| net_assets | 97185 | GBP | 2023-12-31 | 2025-09-18 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_assets | 97185 | GBP | 2023-12-31 | 2024-09-17 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | -186313 | GBP | 2023-12-31 | 2024-09-17 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | -186313 | GBP | 2023-12-31 | 2025-09-18 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 269885 | GBP | 2023-12-31 | 2025-09-18 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 269885 | GBP | 2023-12-31 | 2024-09-17 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 11 | xbrli:pure | 2022-12-31 | 2024-09-17 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 172700 | GBP | 2022-12-31 | 2024-09-17 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 243216 | GBP | 2022-12-31 | 2024-09-17 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 61567 | GBP | 2022-12-31 | 2024-09-17 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 121437 | GBP | 2022-12-31 | 2024-09-17 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 475786 | GBP | 2022-12-31 | 2024-09-17 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | 121437 | GBP | 2022-12-31 | 2024-09-17 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | -181649 | GBP | 2022-12-31 | 2024-09-17 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 294137 | GBP | 2022-12-31 | 2024-09-17 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._

## HPA INNOVATIVE SOLUTIONS LTD (`gb:07509496`)

- registration: `07509496` (GB), status active, incorporated 2011-01-28
- classification: ['62020'] (sic_2007)
- records: 2 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 56 filings, 1 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 1 | xbrli:pure | 2025-03-31 | 2025-12-26 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 18835 | GBP | 2025-03-31 | 2025-12-26 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 1153 | GBP | 2025-03-31 | 2025-12-26 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 16298 | GBP | 2025-03-31 | 2025-12-26 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 1384 | GBP | 2025-03-31 | 2025-12-26 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | 16298 | GBP | 2025-03-31 | 2025-12-26 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 17682 | GBP | 2025-03-31 | 2025-12-26 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 16298 | GBP | 2025-03-31 | 2025-12-26 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 4 | xbrli:pure | 2024-03-31 | 2024-12-01 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 4 | xbrli:pure | 2024-03-31 | 2025-12-26 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 19167 | GBP | 2024-03-31 | 2024-12-01 | filed | no | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 19167 | GBP | 2024-03-31 | 2025-12-26 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 3812 | GBP | 2024-03-31 | 2025-12-26 | filed | yes | `core:CurrentAssets` | micro-entity |
| current_assets | 3812 | GBP | 2024-03-31 | 2024-12-01 | filed | no | `core:CurrentAssets` | micro-entity |
| equity | 13289 | GBP | 2024-03-31 | 2024-12-01 | filed | no | `core:Equity` | micro-entity |
| equity | 13289 | GBP | 2024-03-31 | 2025-12-26 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 2066 | GBP | 2024-03-31 | 2025-12-26 | filed | yes | `core:FixedAssets` | micro-entity |
| fixed_assets | 2066 | GBP | 2024-03-31 | 2024-12-01 | filed | no | `core:FixedAssets` | micro-entity |
| net_assets | 13289 | GBP | 2024-03-31 | 2025-12-26 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_assets | 13289 | GBP | 2024-03-31 | 2024-12-01 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 15355 | GBP | 2024-03-31 | 2025-12-26 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 15355 | GBP | 2024-03-31 | 2024-12-01 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 13289 | GBP | 2024-03-31 | 2025-12-26 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 13289 | GBP | 2024-03-31 | 2024-12-01 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 4 | xbrli:pure | 2023-03-31 | 2023-11-22 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 5 | xbrli:pure | 2023-03-31 | 2024-12-01 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 23386 | GBP | 2023-03-31 | 2023-11-22 | filed | no | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 23386 | GBP | 2023-03-31 | 2024-12-01 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 5422 | GBP | 2023-03-31 | 2024-12-01 | filed | yes | `core:CurrentAssets` | micro-entity |
| current_assets | 5422 | GBP | 2023-03-31 | 2023-11-22 | filed | no | `core:CurrentAssets` | micro-entity |
| equity | 17519 | GBP | 2023-03-31 | 2023-11-22 | filed | no | `core:Equity` | micro-entity |
| equity | 17519 | GBP | 2023-03-31 | 2024-12-01 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 445 | GBP | 2023-03-31 | 2024-12-01 | filed | yes | `core:FixedAssets` | micro-entity |
| fixed_assets | 445 | GBP | 2023-03-31 | 2023-11-22 | filed | no | `core:FixedAssets` | micro-entity |
| net_assets | 17519 | GBP | 2023-03-31 | 2024-12-01 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_assets | 17519 | GBP | 2023-03-31 | 2023-11-22 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 17964 | GBP | 2023-03-31 | 2024-12-01 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 17964 | GBP | 2023-03-31 | 2023-11-22 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 17519 | GBP | 2023-03-31 | 2024-12-01 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 17519 | GBP | 2023-03-31 | 2023-11-22 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 5 | xbrli:pure | 2022-03-31 | 2023-11-22 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 22444 | GBP | 2022-03-31 | 2023-11-22 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 36966 | GBP | 2022-03-31 | 2023-11-22 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 15186 | GBP | 2022-03-31 | 2023-11-22 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 664 | GBP | 2022-03-31 | 2023-11-22 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | 15186 | GBP | 2022-03-31 | 2023-11-22 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 14522 | GBP | 2022-03-31 | 2023-11-22 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 15186 | GBP | 2022-03-31 | 2023-11-22 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._

- event restatement @ 2024-12-01: `{"superseded_document_id": "gb:07509496:doc:Ju5OetOS-F92nPmJpMgriUrViyWVcy4UlMzXZDoeTE0", "restatements": [{"concept": "average_employees", "period_end": "2023-03-31", "old_value": "4.0000", "new_valu`

## FORMAT14 LIMITED (`gb:07934500`)

- registration: `07934500` (GB), status active, incorporated 2012-02-03
- classification: ['62020'] (sic_2007)
- records: 4 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 43 filings, 1 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 2 | xbrli:pure | 2025-03-31 | 2025-06-25 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 16897 | GBP | 2025-03-31 | 2025-06-25 | filed | yes | `ns5:CashBankOnHand` | total-exemption-full |
| current_assets | 64801 | GBP | 2025-03-31 | 2025-06-25 | filed | yes | `ns5:CurrentAssets` | total-exemption-full |
| debtors `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear', 'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments'}` | 47904 | GBP | 2025-03-31 | 2025-06-25 | filed | yes | `ns5:Debtors` | total-exemption-full |
| debtors | 47904 | GBP | 2025-03-31 | 2025-06-25 | filed | yes | `ns5:Debtors` | total-exemption-full |
| equity | -6654 | GBP | 2025-03-31 | 2025-06-25 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2025-03-31 | 2025-06-25 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -6754 | GBP | 2025-03-31 | 2025-06-25 | filed | yes | `ns5:Equity` | total-exemption-full |
| net_current_assets | -6654 | GBP | 2025-03-31 | 2025-06-25 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | -6654 | GBP | 2025-03-31 | 2025-06-25 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2024-03-31 | 2025-06-25 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 0 | xbrli:pure | 2024-03-31 | 2024-09-03 | filed | no | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 274 | GBP | 2024-03-31 | 2024-09-03 | filed | no | `ns5:CashBankOnHand` | total-exemption-full |
| cash | 274 | GBP | 2024-03-31 | 2025-06-25 | filed | yes | `ns5:CashBankOnHand` | total-exemption-full |
| current_assets | 33798 | GBP | 2024-03-31 | 2024-09-03 | filed | no | `ns5:CurrentAssets` | total-exemption-full |
| current_assets | 33798 | GBP | 2024-03-31 | 2025-06-25 | filed | yes | `ns5:CurrentAssets` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 33524 | GBP | 2024-03-31 | 2024-09-03 | filed | no | `ns5:Debtors` | total-exemption-full |
| debtors | 33524 | GBP | 2024-03-31 | 2025-06-25 | filed | yes | `ns5:Debtors` | total-exemption-full |
| debtors | 33524 | GBP | 2024-03-31 | 2024-09-03 | filed | no | `ns5:Debtors` | total-exemption-full |
| debtors `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear', 'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments'}` | 33524 | GBP | 2024-03-31 | 2025-06-25 | filed | yes | `ns5:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2024-03-31 | 2025-06-25 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity | -8352 | GBP | 2024-03-31 | 2024-09-03 | filed | no | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2024-03-31 | 2024-09-03 | filed | no | `ns5:Equity` | total-exemption-full |
| equity | -8352 | GBP | 2024-03-31 | 2025-06-25 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -8452 | GBP | 2024-03-31 | 2025-06-25 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -8452 | GBP | 2024-03-31 | 2024-09-03 | filed | no | `ns5:Equity` | total-exemption-full |
| net_current_assets | -8352 | GBP | 2024-03-31 | 2025-06-25 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | -8352 | GBP | 2024-03-31 | 2024-09-03 | filed | no | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | -8352 | GBP | 2024-03-31 | 2025-06-25 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | -8352 | GBP | 2024-03-31 | 2024-09-03 | filed | no | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 0 | xbrli:pure | 2023-03-31 | 2024-09-03 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 0 | xbrli:pure | 2023-03-31 | 2023-12-06 | filed | no | `ns6:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 1347 | GBP | 2023-03-31 | 2023-12-06 | filed | no | `ns6:CashBankOnHand` | total-exemption-full |
| cash | 1347 | GBP | 2023-03-31 | 2024-09-03 | filed | yes | `ns5:CashBankOnHand` | total-exemption-full |
| current_assets | 37702 | GBP | 2023-03-31 | 2023-12-06 | filed | no | `ns6:CurrentAssets` | total-exemption-full |
| current_assets | 37702 | GBP | 2023-03-31 | 2024-09-03 | filed | yes | `ns5:CurrentAssets` | total-exemption-full |
| debtors | 36355 | GBP | 2023-03-31 | 2024-09-03 | filed | yes | `ns5:Debtors` | total-exemption-full |
| debtors | 36355 | GBP | 2023-03-31 | 2023-12-06 | filed | no | `ns6:Debtors` | total-exemption-full |
| debtors `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear', 'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments'}` | 36355 | GBP | 2023-03-31 | 2023-12-06 | filed | no | `ns6:Debtors` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 36355 | GBP | 2023-03-31 | 2024-09-03 | filed | yes | `ns5:Debtors` | total-exemption-full |
| equity | -7466 | GBP | 2023-03-31 | 2023-12-06 | filed | no | `ns6:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2023-03-31 | 2024-09-03 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -7566 | GBP | 2023-03-31 | 2023-12-06 | filed | no | `ns6:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -7566 | GBP | 2023-03-31 | 2024-09-03 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2023-03-31 | 2023-12-06 | filed | no | `ns6:Equity` | total-exemption-full |
| equity | -7466 | GBP | 2023-03-31 | 2024-09-03 | filed | yes | `ns5:Equity` | total-exemption-full |
| net_current_assets | -7721 | GBP | 2023-03-31 | 2023-12-06 | filed | no | `ns6:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | -7721 | GBP | 2023-03-31 | 2024-09-03 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | -7466 | GBP | 2023-03-31 | 2023-12-06 | filed | no | `ns6:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | -7466 | GBP | 2023-03-31 | 2024-09-03 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 0 | xbrli:pure | 2022-03-31 | 2023-12-06 | filed | yes | `ns6:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 1476 | GBP | 2022-03-31 | 2023-12-06 | filed | yes | `ns6:CashBankOnHand` | total-exemption-full |
| current_assets | 37263 | GBP | 2022-03-31 | 2023-12-06 | filed | yes | `ns6:CurrentAssets` | total-exemption-full |
| debtors `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear', 'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments'}` | 35787 | GBP | 2022-03-31 | 2023-12-06 | filed | yes | `ns6:Debtors` | total-exemption-full |
| debtors | 35787 | GBP | 2022-03-31 | 2023-12-06 | filed | yes | `ns6:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2022-03-31 | 2023-12-06 | filed | yes | `ns6:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -7198 | GBP | 2022-03-31 | 2023-12-06 | filed | yes | `ns6:Equity` | total-exemption-full |
| equity | -7098 | GBP | 2022-03-31 | 2023-12-06 | filed | yes | `ns6:Equity` | total-exemption-full |
| net_current_assets | -7483 | GBP | 2022-03-31 | 2023-12-06 | filed | yes | `ns6:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | -7098 | GBP | 2022-03-31 | 2023-12-06 | filed | yes | `ns6:TotalAssetsLessCurrentLiabilities` | total-exemption-full |

_No coverage facts for the latest run._

- event restatement @ 2025-06-25: `{"superseded_document_id": "gb:07934500:doc:Wg59rTd32Dfa7gqAvgam3Bbbvrnhs5EpW09EeazAuc0", "restatements": [{"concept": "average_employees", "period_end": "2024-03-31", "old_value": "0.0000", "new_valu`

## MOOMALADE LTD (`gb:08363802`)

- registration: `08363802` (GB), status active, incorporated 2013-01-17
- classification: ['62012'] (sic_2007)
- records: 2 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 35 filings, 1 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 2 | xbrli:pure | 2025-11-30 | 2026-03-10 | filed | yes | `uk-frs102:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 0 | GBP | 2025-11-30 | 2026-03-10 | filed | yes | `uk-frs102:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 8982 | GBP | 2025-11-30 | 2026-03-10 | filed | yes | `uk-frs102:Creditors` | micro-entity |
| current_assets | 155134 | GBP | 2025-11-30 | 2026-03-10 | filed | yes | `uk-frs102:CurrentAssets` | micro-entity |
| equity | 150289 | GBP | 2025-11-30 | 2026-03-10 | filed | yes | `uk-frs102:Equity` | micro-entity |
| fixed_assets | 4137 | GBP | 2025-11-30 | 2026-03-10 | filed | yes | `uk-frs102:FixedAssets` | micro-entity |
| net_assets | 150289 | GBP | 2025-11-30 | 2026-03-10 | filed | yes | `uk-frs102:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 146152 | GBP | 2025-11-30 | 2026-03-10 | filed | yes | `uk-frs102:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 150289 | GBP | 2025-11-30 | 2026-03-10 | filed | yes | `uk-frs102:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 2 | xbrli:pure | 2024-11-30 | 2025-03-18 | filed | yes | `uk-frs102:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 0 | GBP | 2024-11-30 | 2026-03-10 | filed | yes | `uk-frs102:Creditors` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 0 | GBP | 2024-11-30 | 2025-03-18 | filed | no | `uk-frs102:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 43472 | GBP | 2024-11-30 | 2025-03-18 | filed | no | `uk-frs102:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 46079 | GBP | 2024-11-30 | 2026-03-10 | filed | yes | `uk-frs102:Creditors` | micro-entity |
| current_assets | 191608 | GBP | 2024-11-30 | 2025-03-18 | filed | no | `uk-frs102:CurrentAssets` | micro-entity |
| current_assets | 190001 | GBP | 2024-11-30 | 2026-03-10 | filed | yes | `uk-frs102:CurrentAssets` | micro-entity |
| equity | 145673 | GBP | 2024-11-30 | 2025-03-18 | filed | no | `uk-frs102:Equity` | micro-entity |
| equity | 150608 | GBP | 2024-11-30 | 2026-03-10 | filed | yes | `uk-frs102:Equity` | micro-entity |
| fixed_assets | 6738 | GBP | 2024-11-30 | 2026-03-10 | filed | yes | `uk-frs102:FixedAssets` | micro-entity |
| fixed_assets | 0 | GBP | 2024-11-30 | 2025-03-18 | filed | no | `uk-frs102:FixedAssets` | micro-entity |
| net_assets | 150608 | GBP | 2024-11-30 | 2026-03-10 | filed | yes | `uk-frs102:NetAssetsLiabilities` | micro-entity |
| net_assets | 145673 | GBP | 2024-11-30 | 2025-03-18 | filed | no | `uk-frs102:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 143922 | GBP | 2024-11-30 | 2026-03-10 | filed | yes | `uk-frs102:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 148136 | GBP | 2024-11-30 | 2025-03-18 | filed | no | `uk-frs102:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 150660 | GBP | 2024-11-30 | 2026-03-10 | filed | yes | `uk-frs102:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 148136 | GBP | 2024-11-30 | 2025-03-18 | filed | no | `uk-frs102:TotalAssetsLessCurrentLiabilities` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 0 | GBP | 2024-01-31 | 2025-03-18 | filed | yes | `uk-frs102:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 33442 | GBP | 2024-01-31 | 2025-03-18 | filed | yes | `uk-frs102:Creditors` | micro-entity |
| current_assets | 239976 | GBP | 2024-01-31 | 2025-03-18 | filed | yes | `uk-frs102:CurrentAssets` | micro-entity |
| equity | 215440 | GBP | 2024-01-31 | 2025-03-18 | filed | yes | `uk-frs102:Equity` | micro-entity |
| fixed_assets | 8906 | GBP | 2024-01-31 | 2025-03-18 | filed | yes | `uk-frs102:FixedAssets` | micro-entity |
| net_assets | 215440 | GBP | 2024-01-31 | 2025-03-18 | filed | yes | `uk-frs102:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 206534 | GBP | 2024-01-31 | 2025-03-18 | filed | yes | `uk-frs102:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 215440 | GBP | 2024-01-31 | 2025-03-18 | filed | yes | `uk-frs102:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._

- event restatement @ 2026-03-10: `{"superseded_document_id": "gb:08363802:doc:9gSQ9iV7YLbElZs_r5z1HsXsV_5N_qNtPwq5vPSdd0I", "restatements": [{"concept": "fixed_assets", "period_end": "2024-11-30", "old_value": "0.0000", "new_value": "`
