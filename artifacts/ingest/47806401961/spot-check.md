# Ingest spot-check

- database: `data/engine.db`
- latest run: `20261207T110539Z-c1dd490d`
- companies in store: 68200; sampled: 10 (deterministic stride)

Every figure below is a filed observation citing its source document's period end and filed date; `current = no` marks superseded observations retained for the restatement record.

## WEST YORKSHIRE SOCIETY OF ARCHITECTS (`gb:00021805`)

- registration: `00021805` (GB), status active, incorporated 1885-11-14
- classification: ['71111'] (sic_2007)
- records: 23 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 136 filings, 0 events, 3 source documents

_No figures persisted for this company._

_No coverage facts for the latest run._

## GRAPHITE INC. LIMITED (`gb:03058223`)

- registration: `03058223` (GB), status active, incorporated 1995-05-18
- classification: ['62090'] (sic_2007)
- records: 6 officers, 2 beneficial owners, 1 ownership statements, 0 security interests, 110 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 4 | xbrli:pure | 2025-01-31 | 2025-10-30 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | unaudited-abridged |
| cash | 7075 | GBP | 2025-01-31 | 2025-10-30 | filed | yes | `core:CashBankOnHand` | unaudited-abridged |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 55632 | GBP | 2025-01-31 | 2025-10-30 | filed | yes | `core:Creditors` | unaudited-abridged |
| current_assets | 69187 | GBP | 2025-01-31 | 2025-10-30 | filed | yes | `core:CurrentAssets` | unaudited-abridged |
| debtors | 62112 | GBP | 2025-01-31 | 2025-10-30 | filed | yes | `core:Debtors` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses', 'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | 13816 | GBP | 2025-01-31 | 2025-10-30 | filed | yes | `core:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'ShareCapital', 'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | 100 | GBP | 2025-01-31 | 2025-10-30 | filed | yes | `core:Equity` | unaudited-abridged |
| equity `{'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | 13916 | GBP | 2025-01-31 | 2025-10-30 | filed | yes | `core:Equity` | unaudited-abridged |
| net_assets | 13916 | GBP | 2025-01-31 | 2025-10-30 | filed | yes | `core:NetAssetsLiabilities` | unaudited-abridged |
| net_current_assets | 13555 | GBP | 2025-01-31 | 2025-10-30 | filed | yes | `core:NetCurrentAssetsLiabilities` | unaudited-abridged |
| total_assets_less_current_liabilities | 14000 | GBP | 2025-01-31 | 2025-10-30 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | unaudited-abridged |
| average_employees | 4 | xbrli:pure | 2024-01-31 | 2025-10-30 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | unaudited-abridged |
| average_employees | 4 | xbrli:pure | 2024-01-31 | 2024-10-31 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | unaudited-abridged |
| cash | 1375 | GBP | 2024-01-31 | 2024-10-31 | filed | no | `core:CashBankOnHand` | unaudited-abridged |
| cash | 1375 | GBP | 2024-01-31 | 2025-10-30 | filed | yes | `core:CashBankOnHand` | unaudited-abridged |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 56105 | GBP | 2024-01-31 | 2024-10-31 | filed | no | `core:Creditors` | unaudited-abridged |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 56105 | GBP | 2024-01-31 | 2025-10-30 | filed | yes | `core:Creditors` | unaudited-abridged |
| current_assets | 67255 | GBP | 2024-01-31 | 2025-10-30 | filed | yes | `core:CurrentAssets` | unaudited-abridged |
| current_assets | 67255 | GBP | 2024-01-31 | 2024-10-31 | filed | no | `core:CurrentAssets` | unaudited-abridged |
| debtors | 65880 | GBP | 2024-01-31 | 2024-10-31 | filed | no | `core:Debtors` | unaudited-abridged |
| debtors | 65880 | GBP | 2024-01-31 | 2025-10-30 | filed | yes | `core:Debtors` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses', 'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | 11771 | GBP | 2024-01-31 | 2025-10-30 | filed | yes | `core:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'ShareCapital', 'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | 100 | GBP | 2024-01-31 | 2024-10-31 | filed | no | `core:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses', 'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | 11771 | GBP | 2024-01-31 | 2024-10-31 | filed | no | `core:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'ShareCapital', 'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | 100 | GBP | 2024-01-31 | 2025-10-30 | filed | yes | `core:Equity` | unaudited-abridged |
| equity `{'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | 11871 | GBP | 2024-01-31 | 2024-10-31 | filed | no | `core:Equity` | unaudited-abridged |
| equity `{'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | 11871 | GBP | 2024-01-31 | 2025-10-30 | filed | yes | `core:Equity` | unaudited-abridged |
| net_assets | 11871 | GBP | 2024-01-31 | 2024-10-31 | filed | no | `core:NetAssetsLiabilities` | unaudited-abridged |
| net_assets | 11871 | GBP | 2024-01-31 | 2025-10-30 | filed | yes | `core:NetAssetsLiabilities` | unaudited-abridged |
| net_current_assets | 11150 | GBP | 2024-01-31 | 2025-10-30 | filed | yes | `core:NetCurrentAssetsLiabilities` | unaudited-abridged |
| net_current_assets | 11150 | GBP | 2024-01-31 | 2024-10-31 | filed | no | `core:NetCurrentAssetsLiabilities` | unaudited-abridged |
| total_assets_less_current_liabilities | 12040 | GBP | 2024-01-31 | 2025-10-30 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | unaudited-abridged |
| total_assets_less_current_liabilities | 12040 | GBP | 2024-01-31 | 2024-10-31 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | unaudited-abridged |
| average_employees | 6 | xbrli:pure | 2023-01-31 | 2023-10-17 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 6 | xbrli:pure | 2023-01-31 | 2024-10-31 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | unaudited-abridged |
| cash | 1999 | GBP | 2023-01-31 | 2024-10-31 | filed | yes | `core:CashBankOnHand` | unaudited-abridged |
| cash | 1999 | GBP | 2023-01-31 | 2023-10-17 | filed | no | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 71683 | GBP | 2023-01-31 | 2024-10-31 | filed | yes | `core:Creditors` | unaudited-abridged |
| current_assets | 82607 | GBP | 2023-01-31 | 2024-10-31 | filed | yes | `core:CurrentAssets` | unaudited-abridged |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments'}` | 80608 | GBP | 2023-01-31 | 2023-10-17 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors | 80608 | GBP | 2023-01-31 | 2024-10-31 | filed | yes | `core:Debtors` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 11098 | GBP | 2023-01-31 | 2023-10-17 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 11198 | GBP | 2023-01-31 | 2023-10-17 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital', 'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | 100 | GBP | 2023-01-31 | 2024-10-31 | filed | yes | `core:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses', 'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | 11098 | GBP | 2023-01-31 | 2024-10-31 | filed | yes | `core:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2023-01-31 | 2023-10-17 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | 11198 | GBP | 2023-01-31 | 2024-10-31 | filed | yes | `core:Equity` | unaudited-abridged |
| net_assets | 11198 | GBP | 2023-01-31 | 2023-10-17 | filed | no | `core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 11198 | GBP | 2023-01-31 | 2024-10-31 | filed | yes | `core:NetAssetsLiabilities` | unaudited-abridged |
| net_current_assets | 10924 | GBP | 2023-01-31 | 2024-10-31 | filed | yes | `core:NetCurrentAssetsLiabilities` | unaudited-abridged |
| total_assets_less_current_liabilities | 11198 | GBP | 2023-01-31 | 2024-10-31 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | unaudited-abridged |
| average_employees | 7 | xbrli:pure | 2022-01-31 | 2023-10-17 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 4145 | GBP | 2022-01-31 | 2023-10-17 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments'}` | 145080 | GBP | 2022-01-31 | 2023-10-17 | filed | yes | `core:Debtors` | total-exemption-full |
| equity | 15579 | GBP | 2022-01-31 | 2023-10-17 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2022-01-31 | 2023-10-17 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 15479 | GBP | 2022-01-31 | 2023-10-17 | filed | yes | `core:Equity` | total-exemption-full |
| net_assets | 15579 | GBP | 2022-01-31 | 2023-10-17 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |

_No coverage facts for the latest run._

## ALLONMOBILE LIMITED (`gb:03847616`)

- registration: `03847616` (GB), status active, incorporated 1999-09-23
- classification: ['62020'] (sic_2007)
- records: 24 officers, 1 beneficial owners, 0 ownership statements, 2 security interests, 127 filings, 1 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 0.03 | xbrli:pure | 2025-12-31 | 2026-09-02 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 402126 | GBP | 2025-12-31 | 2026-09-02 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 368149 | GBP | 2025-12-31 | 2026-09-02 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 824437 | GBP | 2025-12-31 | 2026-09-02 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 422311 | GBP | 2025-12-31 | 2026-09-02 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors | 422311 | GBP | 2025-12-31 | 2026-09-02 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 456286 | GBP | 2025-12-31 | 2026-09-02 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapitalOrdinaryShareClass1'}` | 2 | GBP | 2025-12-31 | 2026-09-02 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 456288 | GBP | 2025-12-31 | 2026-09-02 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 2 | GBP | 2025-12-31 | 2026-09-02 | filed | yes | `core:Equity` | total-exemption-full |
| net_current_assets | 456288 | GBP | 2025-12-31 | 2026-09-02 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| average_employees | 0.03 | xbrli:pure | 2024-12-31 | 2026-09-02 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 3 | xbrli:pure | 2024-12-31 | 2025-08-13 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 318911 | GBP | 2024-12-31 | 2025-08-13 | filed | no | `core:CashBankOnHand` | total-exemption-full |
| cash | 318911 | GBP | 2024-12-31 | 2026-09-02 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 359543 | GBP | 2024-12-31 | 2025-08-13 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 359543 | GBP | 2024-12-31 | 2026-09-02 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 742362 | GBP | 2024-12-31 | 2025-08-13 | filed | no | `core:CurrentAssets` | total-exemption-full |
| current_assets | 742362 | GBP | 2024-12-31 | 2026-09-02 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 423451 | GBP | 2024-12-31 | 2026-09-02 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 423451 | GBP | 2024-12-31 | 2025-08-13 | filed | no | `core:Debtors` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 423451 | GBP | 2024-12-31 | 2026-09-02 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors | 423451 | GBP | 2024-12-31 | 2025-08-13 | filed | no | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 2 | GBP | 2024-12-31 | 2026-09-02 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 382817 | GBP | 2024-12-31 | 2026-09-02 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapitalOrdinaryShareClass1'}` | 2 | GBP | 2024-12-31 | 2025-08-13 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapitalOrdinaryShareClass1'}` | 2 | GBP | 2024-12-31 | 2026-09-02 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 382817 | GBP | 2024-12-31 | 2025-08-13 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 2 | GBP | 2024-12-31 | 2025-08-13 | filed | no | `core:Equity` | total-exemption-full |
| equity | 382819 | GBP | 2024-12-31 | 2025-08-13 | filed | no | `core:Equity` | total-exemption-full |
| equity | 382819 | GBP | 2024-12-31 | 2026-09-02 | filed | yes | `core:Equity` | total-exemption-full |
| net_current_assets | 382819 | GBP | 2024-12-31 | 2025-08-13 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 382819 | GBP | 2024-12-31 | 2026-09-02 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| average_employees | 3 | xbrli:pure | 2023-12-31 | 2025-08-13 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 303775 | GBP | 2023-12-31 | 2025-08-13 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 410566 | GBP | 2023-12-31 | 2025-08-13 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 773316 | GBP | 2023-12-31 | 2025-08-13 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 469541 | GBP | 2023-12-31 | 2025-08-13 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 469541 | GBP | 2023-12-31 | 2025-08-13 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapitalOrdinaryShareClass1'}` | 2 | GBP | 2023-12-31 | 2025-08-13 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 362750 | GBP | 2023-12-31 | 2025-08-13 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 362748 | GBP | 2023-12-31 | 2025-08-13 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 2 | GBP | 2023-12-31 | 2025-08-13 | filed | yes | `core:Equity` | total-exemption-full |
| net_current_assets | 362750 | GBP | 2023-12-31 | 2025-08-13 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |

_No coverage facts for the latest run._

- event restatement @ 2026-09-02: `{"superseded_document_id": "gb:03847616:doc:r2kbZtH7QhmoK8cIsF0GnfN9p-OSzTW4qhch3oQYn4E", "restatements": [{"concept": "average_employees", "period_end": "2024-12-31", "old_value": "3.0000", "new_valu`

## NEMESIS NOW LIMITED (`gb:04600330`)

- registration: `04600330` (GB), status active, incorporated 2002-11-25
- classification: ['46499', '62090'] (sic_2007)
- records: 9 officers, 3 beneficial owners, 0 ownership statements, 7 security interests, 94 filings, 0 events, 3 source documents

_No figures persisted for this company._

_No coverage facts for the latest run._

## CONTRAST PUBLISHING LIMITED (`gb:05379919`)

- registration: `05379919` (GB), status active, incorporated 2005-03-02
- classification: ['62012', '73110'] (sic_2007)
- records: 5 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 69 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 5 | iso4217:GBP | 2025-03-31 | 2025-12-30 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 0 | GBP | 2025-03-31 | 2025-12-30 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 100318 | GBP | 2025-03-31 | 2025-12-30 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 354531 | GBP | 2025-03-31 | 2025-12-30 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 262015 | GBP | 2025-03-31 | 2025-12-30 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 6302 | GBP | 2025-03-31 | 2025-12-30 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | 262015 | GBP | 2025-03-31 | 2025-12-30 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 255713 | GBP | 2025-03-31 | 2025-12-30 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 262015 | GBP | 2025-03-31 | 2025-12-30 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 4 | iso4217:GBP | 2024-03-31 | 2024-12-30 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 0 | GBP | 2024-03-31 | 2025-12-30 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 61876 | GBP | 2024-03-31 | 2025-12-30 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 61876 | GBP | 2024-03-31 | 2024-12-30 | filed | no | `core:Creditors` | micro-entity |
| current_assets | 346491 | GBP | 2024-03-31 | 2024-12-30 | filed | no | `core:CurrentAssets` | micro-entity |
| current_assets | 346491 | GBP | 2024-03-31 | 2025-12-30 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 294749 | GBP | 2024-03-31 | 2025-12-30 | filed | yes | `core:Equity` | micro-entity |
| equity | 294749 | GBP | 2024-03-31 | 2024-12-30 | filed | no | `core:Equity` | micro-entity |
| fixed_assets | 8403 | GBP | 2024-03-31 | 2024-12-30 | filed | no | `core:FixedAssets` | micro-entity |
| fixed_assets | 8403 | GBP | 2024-03-31 | 2025-12-30 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | 294749 | GBP | 2024-03-31 | 2025-12-30 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_assets | 294749 | GBP | 2024-03-31 | 2024-12-30 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 286346 | GBP | 2024-03-31 | 2024-12-30 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 286346 | GBP | 2024-03-31 | 2025-12-30 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 294749 | GBP | 2024-03-31 | 2024-12-30 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 294749 | GBP | 2024-03-31 | 2025-12-30 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 7 | iso4217:GBP | 2023-03-31 | 2023-12-31 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 0 | GBP | 2023-03-31 | 2024-12-30 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 110407 | GBP | 2023-03-31 | 2024-12-30 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 110407 | GBP | 2023-03-31 | 2023-12-31 | filed | no | `core:Creditors` | micro-entity |
| current_assets | 397161 | GBP | 2023-03-31 | 2023-12-31 | filed | no | `core:CurrentAssets` | micro-entity |
| current_assets | 397161 | GBP | 2023-03-31 | 2024-12-30 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 292858 | GBP | 2023-03-31 | 2024-12-30 | filed | yes | `core:Equity` | micro-entity |
| equity | 292858 | GBP | 2023-03-31 | 2023-12-31 | filed | no | `core:Equity` | micro-entity |
| fixed_assets | 11204 | GBP | 2023-03-31 | 2024-12-30 | filed | yes | `core:FixedAssets` | micro-entity |
| fixed_assets | 11204 | GBP | 2023-03-31 | 2023-12-31 | filed | no | `core:FixedAssets` | micro-entity |
| net_assets | 292858 | GBP | 2023-03-31 | 2023-12-31 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_assets | 292858 | GBP | 2023-03-31 | 2024-12-30 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 288154 | GBP | 2023-03-31 | 2023-12-31 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 288154 | GBP | 2023-03-31 | 2024-12-30 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 299358 | GBP | 2023-03-31 | 2023-12-31 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 299358 | GBP | 2023-03-31 | 2024-12-30 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 121840 | GBP | 2022-03-31 | 2023-12-31 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 379291 | GBP | 2022-03-31 | 2023-12-31 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 268369 | GBP | 2022-03-31 | 2023-12-31 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 15430 | GBP | 2022-03-31 | 2023-12-31 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | 268369 | GBP | 2022-03-31 | 2023-12-31 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 259301 | GBP | 2022-03-31 | 2023-12-31 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 274731 | GBP | 2022-03-31 | 2023-12-31 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._

## GRIMSHAW SERVICES LIMITED (`gb:06109299`)

- registration: `06109299` (GB), status active, incorporated 2007-02-15
- classification: ['71111'] (sic_2007)
- records: 12 officers, 1 beneficial owners, 0 ownership statements, 2 security interests, 65 filings, 0 events, 3 source documents

_No figures persisted for this company._

_No coverage facts for the latest run._

## CYTRON LIMITED (`gb:06655326`)

- registration: `06655326` (GB), status active, incorporated 2008-07-24
- classification: ['62020'] (sic_2007)
- records: 6 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 57 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 1 | xbrli:pure | 2025-11-25 | 2026-08-22 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 7680 | GBP | 2025-11-25 | 2026-08-22 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 7682 | GBP | 2025-11-25 | 2026-08-22 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 9958 | GBP | 2025-11-25 | 2026-08-22 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 2278 | GBP | 2025-11-25 | 2026-08-22 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 2278 | GBP | 2025-11-25 | 2026-08-22 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses', 'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | 1276 | GBP | 2025-11-25 | 2026-08-22 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | 2276 | GBP | 2025-11-25 | 2026-08-22 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital', 'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | 1000 | GBP | 2025-11-25 | 2026-08-22 | filed | yes | `core:Equity` | total-exemption-full |
| net_assets | 2276 | GBP | 2025-11-25 | 2026-08-22 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 2276 | GBP | 2025-11-25 | 2026-08-22 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2024-11-25 | 2026-08-22 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2024-11-25 | 2025-08-16 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 15397 | GBP | 2024-11-25 | 2026-08-22 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| cash | 15397 | GBP | 2024-11-25 | 2025-08-16 | filed | no | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 20307 | GBP | 2024-11-25 | 2026-08-22 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 20307 | GBP | 2024-11-25 | 2025-08-16 | filed | no | `core:Creditors` | total-exemption-full |
| current_assets | 19026 | GBP | 2024-11-25 | 2025-08-16 | filed | no | `core:CurrentAssets` | total-exemption-full |
| current_assets | 19026 | GBP | 2024-11-25 | 2026-08-22 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 3629 | GBP | 2024-11-25 | 2026-08-22 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors | 3629 | GBP | 2024-11-25 | 2025-08-16 | filed | no | `core:Debtors` | total-exemption-full |
| debtors | 3629 | GBP | 2024-11-25 | 2026-08-22 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 3629 | GBP | 2024-11-25 | 2025-08-16 | filed | no | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses', 'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | -2281 | GBP | 2024-11-25 | 2025-08-16 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital', 'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | 1000 | GBP | 2024-11-25 | 2025-08-16 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | -1281 | GBP | 2024-11-25 | 2026-08-22 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | -1281 | GBP | 2024-11-25 | 2025-08-16 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital', 'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | 1000 | GBP | 2024-11-25 | 2026-08-22 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses', 'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | -2281 | GBP | 2024-11-25 | 2026-08-22 | filed | yes | `core:Equity` | total-exemption-full |
| net_assets | -1281 | GBP | 2024-11-25 | 2025-08-16 | filed | no | `core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | -1281 | GBP | 2024-11-25 | 2026-08-22 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | -1281 | GBP | 2024-11-25 | 2025-08-16 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | -1281 | GBP | 2024-11-25 | 2026-08-22 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2023-11-25 | 2025-08-16 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2023-11-25 | 2024-08-18 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 6122 | GBP | 2023-11-25 | 2025-08-16 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| cash | 6122 | GBP | 2023-11-25 | 2024-08-18 | filed | no | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 6188 | GBP | 2023-11-25 | 2025-08-16 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 6188 | GBP | 2023-11-25 | 2024-08-18 | filed | no | `core:Creditors` | total-exemption-full |
| current_assets | 9165 | GBP | 2023-11-25 | 2024-08-18 | filed | no | `core:CurrentAssets` | total-exemption-full |
| current_assets | 9165 | GBP | 2023-11-25 | 2025-08-16 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 3043 | GBP | 2023-11-25 | 2024-08-18 | filed | no | `core:Debtors` | total-exemption-full |
| debtors | 3043 | GBP | 2023-11-25 | 2025-08-16 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 3043 | GBP | 2023-11-25 | 2025-08-16 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | 2977 | GBP | 2023-11-25 | 2025-08-16 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital', 'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | 1000 | GBP | 2023-11-25 | 2024-08-18 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital', 'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | 1000 | GBP | 2023-11-25 | 2025-08-16 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses', 'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | 1977 | GBP | 2023-11-25 | 2025-08-16 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | 2977 | GBP | 2023-11-25 | 2024-08-18 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses', 'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | 1977 | GBP | 2023-11-25 | 2024-08-18 | filed | no | `core:Equity` | total-exemption-full |
| net_assets | 2977 | GBP | 2023-11-25 | 2024-08-18 | filed | no | `core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 2977 | GBP | 2023-11-25 | 2025-08-16 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 2977 | GBP | 2023-11-25 | 2024-08-18 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 2977 | GBP | 2023-11-25 | 2025-08-16 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2022-11-25 | 2024-08-18 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 2171 | GBP | 2022-11-25 | 2024-08-18 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 6216 | GBP | 2022-11-25 | 2024-08-18 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 11856 | GBP | 2022-11-25 | 2024-08-18 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 9685 | GBP | 2022-11-25 | 2024-08-18 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses', 'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | 4640 | GBP | 2022-11-25 | 2024-08-18 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital', 'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | 1000 | GBP | 2022-11-25 | 2024-08-18 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | 5640 | GBP | 2022-11-25 | 2024-08-18 | filed | yes | `core:Equity` | total-exemption-full |
| net_assets | 5640 | GBP | 2022-11-25 | 2024-08-18 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 5640 | GBP | 2022-11-25 | 2024-08-18 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |

_No coverage facts for the latest run._

## INVENTYA LTD (`gb:07144394`)

- registration: `07144394` (GB), status active, incorporated 2010-02-03
- classification: ['69203', '70229', '71122', '74909'] (sic_2007)
- records: 9 officers, 3 beneficial owners, 0 ownership statements, 3 security interests, 67 filings, 1 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 0.7000000000000001 | xbrli:pure | 2025-03-31 | 2025-12-17 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 129722 | GBP | 2025-03-31 | 2025-12-17 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 838424 | GBP | 2025-03-31 | 2025-12-17 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 2191272 | GBP | 2025-03-31 | 2025-12-17 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 2061550 | GBP | 2025-03-31 | 2025-12-17 | filed | yes | `core:Debtors` | total-exemption-full |
| equity | 1369777 | GBP | 2025-03-31 | 2025-12-17 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 1369677 | GBP | 2025-03-31 | 2025-12-17 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2025-03-31 | 2025-12-17 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapitalOrdinaryShareClass1'}` | 100 | GBP | 2025-03-31 | 2025-12-17 | filed | yes | `core:Equity` | total-exemption-full |
| fixed_assets | 17120 | GBP | 2025-03-31 | 2025-12-17 | filed | yes | `core:FixedAssets` | total-exemption-full |
| net_assets | 1369777 | GBP | 2025-03-31 | 2025-12-17 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 1352848 | GBP | 2025-03-31 | 2025-12-17 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 1369968 | GBP | 2025-03-31 | 2025-12-17 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 63 | xbrli:pure | 2024-03-31 | 2024-12-23 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 0.63 | xbrli:pure | 2024-03-31 | 2025-12-17 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 66179 | GBP | 2024-03-31 | 2025-12-17 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| cash | 66179 | GBP | 2024-03-31 | 2024-12-23 | filed | no | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 736504 | GBP | 2024-03-31 | 2024-12-23 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 736504 | GBP | 2024-03-31 | 2025-12-17 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 1764524 | GBP | 2024-03-31 | 2024-12-23 | filed | no | `core:CurrentAssets` | total-exemption-full |
| current_assets | 1764524 | GBP | 2024-03-31 | 2025-12-17 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 1698345 | GBP | 2024-03-31 | 2024-12-23 | filed | no | `core:Debtors` | total-exemption-full |
| debtors | 1698345 | GBP | 2024-03-31 | 2025-12-17 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapitalOrdinaryShareClass1'}` | 100 | GBP | 2024-03-31 | 2025-12-17 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2024-03-31 | 2024-12-23 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 1241188 | GBP | 2024-03-31 | 2024-12-23 | filed | no | `core:Equity` | total-exemption-full |
| equity | 1241288 | GBP | 2024-03-31 | 2025-12-17 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2024-03-31 | 2025-12-17 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 1241288 | GBP | 2024-03-31 | 2024-12-23 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 1241188 | GBP | 2024-03-31 | 2025-12-17 | filed | yes | `core:Equity` | total-exemption-full |
| fixed_assets | 261619 | GBP | 2024-03-31 | 2025-12-17 | filed | yes | `core:FixedAssets` | total-exemption-full |
| fixed_assets | 261619 | GBP | 2024-03-31 | 2024-12-23 | filed | no | `core:FixedAssets` | total-exemption-full |
| net_assets | 1241288 | GBP | 2024-03-31 | 2024-12-23 | filed | no | `core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 1241288 | GBP | 2024-03-31 | 2025-12-17 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 1028020 | GBP | 2024-03-31 | 2025-12-17 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 1028020 | GBP | 2024-03-31 | 2024-12-23 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 1289639 | GBP | 2024-03-31 | 2024-12-23 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 1289639 | GBP | 2024-03-31 | 2025-12-17 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 54 | xbrli:pure | 2023-03-31 | 2023-12-22 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 54 | xbrli:pure | 2023-03-31 | 2024-12-23 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 181477 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `core:CashBankOnHand` | total-exemption-full |
| cash | 181477 | GBP | 2023-03-31 | 2024-12-23 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 502907 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 502907 | GBP | 2023-03-31 | 2024-12-23 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 1535084 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `core:CurrentAssets` | total-exemption-full |
| current_assets | 1535084 | GBP | 2023-03-31 | 2024-12-23 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 1353607 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `core:Debtors` | total-exemption-full |
| debtors | 1353607 | GBP | 2023-03-31 | 2024-12-23 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2023-03-31 | 2024-12-23 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 1204407 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 1204307 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 1204307 | GBP | 2023-03-31 | 2024-12-23 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `core:Equity` | total-exemption-full |
| equity | 1204407 | GBP | 2023-03-31 | 2024-12-23 | filed | yes | `core:Equity` | total-exemption-full |
| fixed_assets | 172362 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `core:FixedAssets` | total-exemption-full |
| fixed_assets | 172362 | GBP | 2023-03-31 | 2024-12-23 | filed | yes | `core:FixedAssets` | total-exemption-full |
| net_assets | 1204407 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 1204407 | GBP | 2023-03-31 | 2024-12-23 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 1032177 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 1032177 | GBP | 2023-03-31 | 2024-12-23 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 1204539 | GBP | 2023-03-31 | 2024-12-23 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 1204539 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 51 | xbrli:pure | 2022-03-31 | 2023-12-22 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 610345 | GBP | 2022-03-31 | 2023-12-22 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 779847 | GBP | 2022-03-31 | 2023-12-22 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 1739178 | GBP | 2022-03-31 | 2023-12-22 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 1128833 | GBP | 2022-03-31 | 2023-12-22 | filed | yes | `core:Debtors` | total-exemption-full |
| equity | 1000565 | GBP | 2022-03-31 | 2023-12-22 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 1000465 | GBP | 2022-03-31 | 2023-12-22 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2022-03-31 | 2023-12-22 | filed | yes | `core:Equity` | total-exemption-full |
| fixed_assets | 42195 | GBP | 2022-03-31 | 2023-12-22 | filed | yes | `core:FixedAssets` | total-exemption-full |
| net_assets | 1000565 | GBP | 2022-03-31 | 2023-12-22 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 959331 | GBP | 2022-03-31 | 2023-12-22 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 1001526 | GBP | 2022-03-31 | 2023-12-22 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |

_No coverage facts for the latest run._

- event restatement @ 2025-12-17: `{"superseded_document_id": "gb:07144394:doc:zqg591_2rpEaPECF70XtMy6WqekODU8OR6-ndCZzfYY", "restatements": [{"concept": "average_employees", "period_end": "2024-03-31", "old_value": "63.0000", "new_val`

## GREENWICH PICTURES LTD (`gb:07551381`)

- registration: `07551381` (GB), status active, incorporated 2011-03-03
- classification: ['59111', '62012', '62020', '96090'] (sic_2007)
- records: 1 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 37 filings, 2 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 0 | xbrli:pure | 2025-03-31 | 2025-12-31 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets | 90.65 | GBP | 2025-03-31 | 2025-12-31 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| equity | -8814.07 | GBP | 2025-03-31 | 2025-12-31 | filed | yes | `uk-core:Equity` | micro-entity |
| net_assets | -8814.07 | GBP | 2025-03-31 | 2025-12-31 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | -8814.07 | GBP | 2025-03-31 | 2025-12-31 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | -8814.07 | GBP | 2025-03-31 | 2025-12-31 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 0 | iso4217:GBP | 2024-03-31 | 2024-12-26 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 0 | xbrli:pure | 2024-03-31 | 2025-12-31 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 8580 | GBP | 2024-03-31 | 2024-12-26 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 2801 | GBP | 2024-03-31 | 2024-12-26 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 63.85 | GBP | 2024-03-31 | 2025-12-31 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| current_assets | 67 | GBP | 2024-03-31 | 2024-12-26 | filed | no | `core:CurrentAssets` | micro-entity |
| equity | -11314.72 | GBP | 2024-03-31 | 2025-12-31 | filed | yes | `uk-core:Equity` | micro-entity |
| equity | -11313 | GBP | 2024-03-31 | 2024-12-26 | filed | no | `core:Equity` | micro-entity |
| net_assets | -11314.72 | GBP | 2024-03-31 | 2025-12-31 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_assets | -11313 | GBP | 2024-03-31 | 2024-12-26 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | -11314.72 | GBP | 2024-03-31 | 2025-12-31 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | -2734 | GBP | 2024-03-31 | 2024-12-26 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| profit_for_period | 125 | GBP | 2024-03-31 | 2024-12-26 | filed | yes | `core:ProfitLoss` | micro-entity |
| revenue | 2096 | GBP | 2024-03-31 | 2024-12-26 | filed | yes | `core:TurnoverRevenue` | micro-entity |
| total_assets_less_current_liabilities | -2733 | GBP | 2024-03-31 | 2024-12-26 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | -11314.72 | GBP | 2024-03-31 | 2025-12-31 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 0 | iso4217:GBP | 2023-03-31 | 2023-12-26 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 8997 | GBP | 2023-03-31 | 2024-12-26 | filed | yes | `core:Creditors` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 8997 | GBP | 2023-03-31 | 2023-12-26 | filed | no | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 2669 | GBP | 2023-03-31 | 2024-12-26 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 2669 | GBP | 2023-03-31 | 2023-12-26 | filed | no | `core:Creditors` | micro-entity |
| current_assets | 226 | GBP | 2023-03-31 | 2023-12-26 | filed | no | `core:CurrentAssets` | micro-entity |
| current_assets | 226 | GBP | 2023-03-31 | 2024-12-26 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | -11439 | GBP | 2023-03-31 | 2024-12-26 | filed | yes | `core:Equity` | micro-entity |
| equity | -11440 | GBP | 2023-03-31 | 2023-12-26 | filed | no | `core:Equity` | micro-entity |
| fixed_assets | 0 | GBP | 2023-03-31 | 2023-12-26 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | -11439 | GBP | 2023-03-31 | 2024-12-26 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_assets | -11440 | GBP | 2023-03-31 | 2023-12-26 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | -2443 | GBP | 2023-03-31 | 2023-12-26 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | -2443 | GBP | 2023-03-31 | 2024-12-26 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| profit_for_period | 6910 | GBP | 2023-03-31 | 2023-12-26 | filed | no | `core:ProfitLoss` | micro-entity |
| profit_for_period | 6910 | GBP | 2023-03-31 | 2024-12-26 | filed | yes | `core:ProfitLoss` | micro-entity |
| revenue | 9822 | GBP | 2023-03-31 | 2023-12-26 | filed | no | `core:TurnoverRevenue` | micro-entity |
| revenue | 9822 | GBP | 2023-03-31 | 2024-12-26 | filed | yes | `core:TurnoverRevenue` | micro-entity |
| total_assets_less_current_liabilities | -2442 | GBP | 2023-03-31 | 2024-12-26 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | -2442 | GBP | 2023-03-31 | 2023-12-26 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 15692 | GBP | 2022-03-31 | 2023-12-26 | filed | yes | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 2680 | GBP | 2022-03-31 | 2023-12-26 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 22 | GBP | 2022-03-31 | 2023-12-26 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | -18349 | GBP | 2022-03-31 | 2023-12-26 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 0 | GBP | 2022-03-31 | 2023-12-26 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | -18349 | GBP | 2022-03-31 | 2023-12-26 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | -2658 | GBP | 2022-03-31 | 2023-12-26 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| profit_for_period | -714 | GBP | 2022-03-31 | 2023-12-26 | filed | yes | `core:ProfitLoss` | micro-entity |
| revenue | 1546 | GBP | 2022-03-31 | 2023-12-26 | filed | yes | `core:TurnoverRevenue` | micro-entity |
| total_assets_less_current_liabilities | -2657 | GBP | 2022-03-31 | 2023-12-26 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._

- event restatement @ 2024-12-26: `{"superseded_document_id": "gb:07551381:doc:1kFFfh67Z7tR_iincNlT_nqQWDdRSdnwKfuHfj2xIRc", "restatements": [{"concept": "net_assets", "period_end": "2023-03-31", "old_value": "-11440.0000", "new_value"`
- event restatement @ 2025-12-31: `{"superseded_document_id": "gb:07551381:doc:_rvGLmr_ky-ttexyT1gLbEZz3IrwM7i0r8AUXVo0KVk", "restatements": [{"concept": "current_assets", "period_end": "2024-03-31", "old_value": "67.0000", "new_value"`

## 22CANS LTD (`gb:07955622`)

- registration: `07955622` (GB), status active, incorporated 2012-02-20
- classification: ['62011'] (sic_2007)
- records: 4 officers, 2 beneficial owners, 0 ownership statements, 1 security interests, 66 filings, 1 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 0.23 | xbrli:pure | 2025-12-31 | 2026-08-26 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 240252 | GBP | 2025-12-31 | 2026-08-26 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 935520 | GBP | 2025-12-31 | 2026-08-26 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 353333 | GBP | 2025-12-31 | 2026-08-26 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 113081 | GBP | 2025-12-31 | 2026-08-26 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 113081 | GBP | 2025-12-31 | 2026-08-26 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -3834170 | GBP | 2025-12-31 | 2026-08-26 | filed | yes | `core:Equity` | total-exemption-full |
| equity | -570386 | GBP | 2025-12-31 | 2026-08-26 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 13782 | GBP | 2025-12-31 | 2026-08-26 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'SharePremium'}` | 3250002 | GBP | 2025-12-31 | 2026-08-26 | filed | yes | `core:Equity` | total-exemption-full |
| fixed_assets | 11801 | GBP | 2025-12-31 | 2026-08-26 | filed | yes | `core:FixedAssets` | total-exemption-full |
| net_current_assets | -582187 | GBP | 2025-12-31 | 2026-08-26 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | -570386 | GBP | 2025-12-31 | 2026-08-26 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 22 | xbrli:pure | 2024-12-31 | 2025-09-10 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 0.22 | xbrli:pure | 2024-12-31 | 2026-08-26 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 1474949 | GBP | 2024-12-31 | 2026-08-26 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| cash | 1474949 | GBP | 2024-12-31 | 2025-09-10 | filed | no | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 456941 | GBP | 2024-12-31 | 2025-09-10 | filed | no | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 456941 | GBP | 2024-12-31 | 2026-08-26 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 1945963 | GBP | 2024-12-31 | 2026-08-26 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| current_assets | 1945963 | GBP | 2024-12-31 | 2025-09-10 | filed | no | `core:CurrentAssets` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 471014 | GBP | 2024-12-31 | 2025-09-10 | filed | no | `core:Debtors` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 471014 | GBP | 2024-12-31 | 2026-08-26 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors | 471014 | GBP | 2024-12-31 | 2026-08-26 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors | 471014 | GBP | 2024-12-31 | 2025-09-10 | filed | no | `core:Debtors` | total-exemption-full |
| equity | 1512142 | GBP | 2024-12-31 | 2026-08-26 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 13782 | GBP | 2024-12-31 | 2026-08-26 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 1512142 | GBP | 2024-12-31 | 2025-09-10 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'SharePremium'}` | 3250002 | GBP | 2024-12-31 | 2026-08-26 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'SharePremium'}` | 3250002 | GBP | 2024-12-31 | 2025-09-10 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -1751642 | GBP | 2024-12-31 | 2025-09-10 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 13782 | GBP | 2024-12-31 | 2025-09-10 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -1751642 | GBP | 2024-12-31 | 2026-08-26 | filed | yes | `core:Equity` | total-exemption-full |
| fixed_assets | 23120 | GBP | 2024-12-31 | 2026-08-26 | filed | yes | `core:FixedAssets` | total-exemption-full |
| fixed_assets | 23120 | GBP | 2024-12-31 | 2025-09-10 | filed | no | `core:FixedAssets` | total-exemption-full |
| net_current_assets | 1489022 | GBP | 2024-12-31 | 2025-09-10 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 1489022 | GBP | 2024-12-31 | 2026-08-26 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 1512142 | GBP | 2024-12-31 | 2025-09-10 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 1512142 | GBP | 2024-12-31 | 2026-08-26 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 23 | xbrli:pure | 2023-12-31 | 2025-09-10 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 2724158 | GBP | 2023-12-31 | 2025-09-10 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 310604 | GBP | 2023-12-31 | 2025-09-10 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 3151201 | GBP | 2023-12-31 | 2025-09-10 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 427043 | GBP | 2023-12-31 | 2025-09-10 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors | 427043 | GBP | 2023-12-31 | 2025-09-10 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 13782 | GBP | 2023-12-31 | 2025-09-10 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -262389 | GBP | 2023-12-31 | 2025-09-10 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 3001395 | GBP | 2023-12-31 | 2025-09-10 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'SharePremium'}` | 3250002 | GBP | 2023-12-31 | 2025-09-10 | filed | yes | `core:Equity` | total-exemption-full |
| fixed_assets | 160798 | GBP | 2023-12-31 | 2025-09-10 | filed | yes | `core:FixedAssets` | total-exemption-full |
| net_current_assets | 2840597 | GBP | 2023-12-31 | 2025-09-10 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 3001395 | GBP | 2023-12-31 | 2025-09-10 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |

_No coverage facts for the latest run._

- event restatement @ 2026-08-26: `{"superseded_document_id": "gb:07955622:doc:IlAmerv29dDQRZA2fCDrutKRLivQcM0Cn7_pjcvBGGI", "restatements": [{"concept": "average_employees", "period_end": "2024-12-31", "old_value": "22.0000", "new_val`
