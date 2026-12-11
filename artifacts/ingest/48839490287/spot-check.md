# Ingest spot-check

- database: `data/engine.db`
- latest run: `20261211T174456Z-66710228`
- companies in store: 71400; sampled: 10 (deterministic stride)

Every figure below is a filed observation citing its source document's period end and filed date; `current = no` marks superseded observations retained for the restatement record.

## WEST YORKSHIRE SOCIETY OF ARCHITECTS (`gb:00021805`)

- registration: `00021805` (GB), status active, incorporated 1885-11-14
- classification: ['71111'] (sic_2007)
- records: 23 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 136 filings, 0 events, 3 source documents

_No figures persisted for this company._

_No coverage facts for the latest run._

## DIGITAL PRE-PRESS LIMITED (`gb:03103479`)

- registration: `03103479` (GB), status active, incorporated 1995-09-19
- classification: ['62020'] (sic_2007)
- records: 6 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 86 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 2 | xbrli:pure | 2025-09-30 | 2026-06-25 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 14021 | GBP | 2025-09-30 | 2026-06-25 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 10979 | GBP | 2025-09-30 | 2026-06-25 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 18141 | GBP | 2025-09-30 | 2026-06-25 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 4120 | GBP | 2025-09-30 | 2026-06-25 | filed | yes | `core:Debtors` | total-exemption-full |
| equity | 7162 | GBP | 2025-09-30 | 2026-06-25 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 7062 | GBP | 2025-09-30 | 2026-06-25 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2025-09-30 | 2026-06-25 | filed | yes | `core:Equity` | total-exemption-full |
| net_assets | 7162 | GBP | 2025-09-30 | 2026-06-25 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 7162 | GBP | 2025-09-30 | 2026-06-25 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2024-09-30 | 2025-06-30 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2024-09-30 | 2026-06-25 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 84392 | GBP | 2024-09-30 | 2025-06-30 | filed | no | `core:CashBankOnHand` | total-exemption-full |
| cash | 84392 | GBP | 2024-09-30 | 2026-06-25 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 78692 | GBP | 2024-09-30 | 2026-06-25 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 78692 | GBP | 2024-09-30 | 2025-06-30 | filed | no | `core:Creditors` | total-exemption-full |
| current_assets | 90030 | GBP | 2024-09-30 | 2025-06-30 | filed | no | `core:CurrentAssets` | total-exemption-full |
| current_assets | 90030 | GBP | 2024-09-30 | 2026-06-25 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 5638 | GBP | 2024-09-30 | 2025-06-30 | filed | no | `core:Debtors` | total-exemption-full |
| debtors | 5638 | GBP | 2024-09-30 | 2026-06-25 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2024-09-30 | 2026-06-25 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2024-09-30 | 2025-06-30 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 11239 | GBP | 2024-09-30 | 2025-06-30 | filed | no | `core:Equity` | total-exemption-full |
| equity | 11339 | GBP | 2024-09-30 | 2025-06-30 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 11239 | GBP | 2024-09-30 | 2026-06-25 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 11339 | GBP | 2024-09-30 | 2026-06-25 | filed | yes | `core:Equity` | total-exemption-full |
| net_assets | 11339 | GBP | 2024-09-30 | 2026-06-25 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 11339 | GBP | 2024-09-30 | 2025-06-30 | filed | no | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 11338 | GBP | 2024-09-30 | 2026-06-25 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 11338 | GBP | 2024-09-30 | 2025-06-30 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| average_employees | 3 | xbrli:pure | 2023-09-30 | 2025-06-30 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 3 | xbrli:pure | 2023-09-30 | 2024-06-27 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 87057 | GBP | 2023-09-30 | 2024-06-27 | filed | no | `core:CashBankOnHand` | total-exemption-full |
| cash | 87057 | GBP | 2023-09-30 | 2025-06-30 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 103617 | GBP | 2023-09-30 | 2025-06-30 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 103617 | GBP | 2023-09-30 | 2024-06-27 | filed | no | `core:Creditors` | total-exemption-full |
| current_assets | 118649 | GBP | 2023-09-30 | 2024-06-27 | filed | no | `core:CurrentAssets` | total-exemption-full |
| current_assets | 118649 | GBP | 2023-09-30 | 2025-06-30 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 31592 | GBP | 2023-09-30 | 2025-06-30 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors | 31592 | GBP | 2023-09-30 | 2024-06-27 | filed | no | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2023-09-30 | 2024-06-27 | filed | no | `core:Equity` | total-exemption-full |
| equity | 17878 | GBP | 2023-09-30 | 2024-06-27 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2023-09-30 | 2025-06-30 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 17778 | GBP | 2023-09-30 | 2025-06-30 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 17878 | GBP | 2023-09-30 | 2025-06-30 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 17778 | GBP | 2023-09-30 | 2024-06-27 | filed | no | `core:Equity` | total-exemption-full |
| net_assets | 17878 | GBP | 2023-09-30 | 2025-06-30 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 17878 | GBP | 2023-09-30 | 2024-06-27 | filed | no | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 15032 | GBP | 2023-09-30 | 2025-06-30 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 15032 | GBP | 2023-09-30 | 2024-06-27 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2022-09-30 | 2024-06-27 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 81982 | GBP | 2022-09-30 | 2024-06-27 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 88636 | GBP | 2022-09-30 | 2024-06-27 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 93291 | GBP | 2022-09-30 | 2024-06-27 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 11309 | GBP | 2022-09-30 | 2024-06-27 | filed | yes | `core:Debtors` | total-exemption-full |
| equity | 11441 | GBP | 2022-09-30 | 2024-06-27 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 11341 | GBP | 2022-09-30 | 2024-06-27 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2022-09-30 | 2024-06-27 | filed | yes | `core:Equity` | total-exemption-full |
| net_assets | 11441 | GBP | 2022-09-30 | 2024-06-27 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 4655 | GBP | 2022-09-30 | 2024-06-27 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |

_No coverage facts for the latest run._

## CTMS SERVICE MANAGEMENT LTD (`gb:03915670`)

- registration: `03915670` (GB), status active, incorporated 2000-01-28
- classification: ['62020'] (sic_2007)
- records: 5 officers, 2 beneficial owners, 0 ownership statements, 4 security interests, 82 filings, 1 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 10 | xbrli:pure | 2025-03-31 | 2025-05-08 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | unaudited-abridged |
| cash | 305224 | GBP | 2025-03-31 | 2025-05-08 | filed | yes | `core:CashBankOnHand` | unaudited-abridged |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 454620 | GBP | 2025-03-31 | 2025-05-08 | filed | yes | `core:Creditors` | unaudited-abridged |
| current_assets | 528088 | GBP | 2025-03-31 | 2025-05-08 | filed | yes | `core:CurrentAssets` | unaudited-abridged |
| debtors | 222864 | GBP | 2025-03-31 | 2025-05-08 | filed | yes | `core:Debtors` | unaudited-abridged |
| equity | 301809 | GBP | 2025-03-31 | 2025-05-08 | filed | yes | `core:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 301709 | GBP | 2025-03-31 | 2025-05-08 | filed | yes | `core:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2025-03-31 | 2025-05-08 | filed | yes | `core:Equity` | unaudited-abridged |
| fixed_assets | 228341 | GBP | 2025-03-31 | 2025-05-08 | filed | yes | `core:FixedAssets` | unaudited-abridged |
| net_assets | 301809 | GBP | 2025-03-31 | 2025-05-08 | filed | yes | `core:NetAssetsLiabilities` | unaudited-abridged |
| net_current_assets | 73468 | GBP | 2025-03-31 | 2025-05-08 | filed | yes | `core:NetCurrentAssetsLiabilities` | unaudited-abridged |
| total_assets_less_current_liabilities | 301809 | GBP | 2025-03-31 | 2025-05-08 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | unaudited-abridged |
| average_employees | 10 | xbrli:pure | 2024-03-31 | 2025-05-08 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | unaudited-abridged |
| average_employees | 10 | xbrli:pure | 2024-03-31 | 2024-06-25 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | unaudited-abridged |
| cash | 301744 | GBP | 2024-03-31 | 2025-05-08 | filed | yes | `core:CashBankOnHand` | unaudited-abridged |
| cash | 301744 | GBP | 2024-03-31 | 2024-06-25 | filed | no | `core:CashBankOnHand` | unaudited-abridged |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 339695 | GBP | 2024-03-31 | 2024-06-25 | filed | no | `core:Creditors` | unaudited-abridged |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 339695 | GBP | 2024-03-31 | 2025-05-08 | filed | yes | `core:Creditors` | unaudited-abridged |
| current_assets | 356030 | GBP | 2024-03-31 | 2024-06-25 | filed | no | `core:CurrentAssets` | unaudited-abridged |
| current_assets | 356030 | GBP | 2024-03-31 | 2025-05-08 | filed | yes | `core:CurrentAssets` | unaudited-abridged |
| debtors | 54286 | GBP | 2024-03-31 | 2024-06-25 | filed | no | `core:Debtors` | unaudited-abridged |
| debtors | 54286 | GBP | 2024-03-31 | 2025-05-08 | filed | yes | `core:Debtors` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 244576 | GBP | 2024-03-31 | 2025-05-08 | filed | yes | `core:Equity` | unaudited-abridged |
| equity | 244676 | GBP | 2024-03-31 | 2025-05-08 | filed | yes | `core:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2024-03-31 | 2024-06-25 | filed | no | `core:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2024-03-31 | 2025-05-08 | filed | yes | `core:Equity` | unaudited-abridged |
| equity | 244676 | GBP | 2024-03-31 | 2024-06-25 | filed | no | `core:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 244576 | GBP | 2024-03-31 | 2024-06-25 | filed | no | `core:Equity` | unaudited-abridged |
| fixed_assets | 228341 | GBP | 2024-03-31 | 2025-05-08 | filed | yes | `core:FixedAssets` | unaudited-abridged |
| fixed_assets | 228341 | GBP | 2024-03-31 | 2024-06-25 | filed | no | `core:FixedAssets` | unaudited-abridged |
| net_assets | 244676 | GBP | 2024-03-31 | 2024-06-25 | filed | no | `core:NetAssetsLiabilities` | unaudited-abridged |
| net_assets | 244676 | GBP | 2024-03-31 | 2025-05-08 | filed | yes | `core:NetAssetsLiabilities` | unaudited-abridged |
| net_current_assets | 16335 | GBP | 2024-03-31 | 2025-05-08 | filed | yes | `core:NetCurrentAssetsLiabilities` | unaudited-abridged |
| net_current_assets | 16335 | GBP | 2024-03-31 | 2024-06-25 | filed | no | `core:NetCurrentAssetsLiabilities` | unaudited-abridged |
| total_assets_less_current_liabilities | 244676 | GBP | 2024-03-31 | 2024-06-25 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | unaudited-abridged |
| total_assets_less_current_liabilities | 244676 | GBP | 2024-03-31 | 2025-05-08 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | unaudited-abridged |
| average_employees | 9 | xbrli:pure | 2023-03-31 | 2023-05-16 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | unaudited-abridged |
| average_employees | 9 | xbrli:pure | 2023-03-31 | 2024-06-25 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | unaudited-abridged |
| cash | 535825 | GBP | 2023-03-31 | 2023-05-16 | filed | no | `core:CashBankOnHand` | unaudited-abridged |
| cash | 535825 | GBP | 2023-03-31 | 2024-06-25 | filed | yes | `core:CashBankOnHand` | unaudited-abridged |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 625234 | GBP | 2023-03-31 | 2023-05-16 | filed | yes | `core:Creditors` | unaudited-abridged |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 625234 | GBP | 2023-03-31 | 2024-06-25 | filed | yes | `core:Creditors` | unaudited-abridged |
| current_assets | 635355 | GBP | 2023-03-31 | 2024-06-25 | filed | yes | `core:CurrentAssets` | unaudited-abridged |
| current_assets | 635355 | GBP | 2023-03-31 | 2023-05-16 | filed | no | `core:CurrentAssets` | unaudited-abridged |
| debtors | 99530 | GBP | 2023-03-31 | 2024-06-25 | filed | yes | `core:Debtors` | unaudited-abridged |
| debtors | 99530 | GBP | 2023-03-31 | 2023-05-16 | filed | no | `core:Debtors` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2023-03-31 | 2024-06-25 | filed | yes | `core:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2023-03-31 | 2023-05-16 | filed | no | `core:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 238362 | GBP | 2023-03-31 | 2023-05-16 | filed | no | `core:Equity` | unaudited-abridged |
| equity | 238462 | GBP | 2023-03-31 | 2023-05-16 | filed | no | `core:Equity` | unaudited-abridged |
| equity | 238462 | GBP | 2023-03-31 | 2024-06-25 | filed | yes | `core:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 238362 | GBP | 2023-03-31 | 2024-06-25 | filed | yes | `core:Equity` | unaudited-abridged |
| fixed_assets | 228341 | GBP | 2023-03-31 | 2023-05-16 | filed | no | `core:FixedAssets` | unaudited-abridged |
| fixed_assets | 228341 | GBP | 2023-03-31 | 2024-06-25 | filed | yes | `core:FixedAssets` | unaudited-abridged |
| net_assets | 238462 | GBP | 2023-03-31 | 2024-06-25 | filed | yes | `core:NetAssetsLiabilities` | unaudited-abridged |
| net_assets | 238462 | GBP | 2023-03-31 | 2023-05-16 | filed | no | `core:NetAssetsLiabilities` | unaudited-abridged |
| net_current_assets | 10121 | GBP | 2023-03-31 | 2024-06-25 | filed | yes | `core:NetCurrentAssetsLiabilities` | unaudited-abridged |
| net_current_assets | 635355 | GBP | 2023-03-31 | 2023-05-16 | filed | no | `core:NetCurrentAssetsLiabilities` | unaudited-abridged |
| total_assets_less_current_liabilities | 863696 | GBP | 2023-03-31 | 2023-05-16 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | unaudited-abridged |
| total_assets_less_current_liabilities | 238462 | GBP | 2023-03-31 | 2024-06-25 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | unaudited-abridged |
| average_employees | 9 | xbrli:pure | 2022-03-31 | 2023-05-16 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | unaudited-abridged |
| cash | 278093 | GBP | 2022-03-31 | 2023-05-16 | filed | yes | `core:CashBankOnHand` | unaudited-abridged |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 619812 | GBP | 2022-03-31 | 2023-05-16 | filed | yes | `core:Creditors` | unaudited-abridged |
| current_assets | 561923 | GBP | 2022-03-31 | 2023-05-16 | filed | yes | `core:CurrentAssets` | unaudited-abridged |
| debtors | 283830 | GBP | 2022-03-31 | 2023-05-16 | filed | yes | `core:Debtors` | unaudited-abridged |
| equity | 170452 | GBP | 2022-03-31 | 2023-05-16 | filed | yes | `core:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 170352 | GBP | 2022-03-31 | 2023-05-16 | filed | yes | `core:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2022-03-31 | 2023-05-16 | filed | yes | `core:Equity` | unaudited-abridged |
| fixed_assets | 228341 | GBP | 2022-03-31 | 2023-05-16 | filed | yes | `core:FixedAssets` | unaudited-abridged |
| net_assets | 170452 | GBP | 2022-03-31 | 2023-05-16 | filed | yes | `core:NetAssetsLiabilities` | unaudited-abridged |
| net_current_assets | 561923 | GBP | 2022-03-31 | 2023-05-16 | filed | yes | `core:NetCurrentAssetsLiabilities` | unaudited-abridged |
| total_assets_less_current_liabilities | 790264 | GBP | 2022-03-31 | 2023-05-16 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | unaudited-abridged |

_No coverage facts for the latest run._

- event restatement @ 2024-06-25: `{"superseded_document_id": "gb:03915670:doc:iqjubW98mfLOGah80T4CIl5zsMZBNWJvXrJBxl8BmUc", "restatements": [{"concept": "net_current_assets", "period_end": "2023-03-31", "old_value": "635355.0000", "ne`

## CREAM CONSULTING LIMITED (`gb:04703723`)

- registration: `04703723` (GB), status active, incorporated 2003-03-19
- classification: ['58110', '62020', '90030'] (sic_2007)
- records: 6 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 67 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 0 | iso4217:GBP | 2025-03-31 | 2025-12-16 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 12105 | GBP | 2025-03-31 | 2025-12-16 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 4343 | GBP | 2025-03-31 | 2025-12-16 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| equity | 53948 | GBP | 2025-03-31 | 2025-12-16 | filed | yes | `uk-core:Equity` | micro-entity |
| fixed_assets | 61710 | GBP | 2025-03-31 | 2025-12-16 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| net_assets | 53948 | GBP | 2025-03-31 | 2025-12-16 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 7762 | GBP | 2025-03-31 | 2025-12-16 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 53948 | GBP | 2025-03-31 | 2025-12-16 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 0 | iso4217:GBP | 2024-03-31 | 2025-12-16 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 0 | iso4217:GBP | 2024-03-31 | 2024-12-06 | filed | no | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 7226 | GBP | 2024-03-31 | 2025-12-16 | filed | yes | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 7226 | GBP | 2024-03-31 | 2024-12-06 | filed | no | `uk-core:Creditors` | micro-entity |
| current_assets | 40028 | GBP | 2024-03-31 | 2024-12-06 | filed | no | `uk-core:CurrentAssets` | micro-entity |
| current_assets | 40028 | GBP | 2024-03-31 | 2025-12-16 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| equity | 55805 | GBP | 2024-03-31 | 2025-12-16 | filed | yes | `uk-core:Equity` | micro-entity |
| equity | 55805 | GBP | 2024-03-31 | 2024-12-06 | filed | no | `uk-core:Equity` | micro-entity |
| fixed_assets | 23003 | GBP | 2024-03-31 | 2024-12-06 | filed | no | `uk-core:FixedAssets` | micro-entity |
| fixed_assets | 23003 | GBP | 2024-03-31 | 2025-12-16 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| net_assets | 55805 | GBP | 2024-03-31 | 2025-12-16 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_assets | 55805 | GBP | 2024-03-31 | 2024-12-06 | filed | no | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 32802 | GBP | 2024-03-31 | 2024-12-06 | filed | no | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 32802 | GBP | 2024-03-31 | 2025-12-16 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 55805 | GBP | 2024-03-31 | 2025-12-16 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 55805 | GBP | 2024-03-31 | 2024-12-06 | filed | no | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 0 | iso4217:GBP | 2023-03-31 | 2024-12-06 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 0 | iso4217:GBP | 2023-03-31 | 2023-11-27 | filed | no | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 21757 | GBP | 2023-03-31 | 2024-12-06 | filed | yes | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 21757 | GBP | 2023-03-31 | 2023-11-27 | filed | no | `uk-core:Creditors` | micro-entity |
| current_assets | 6797 | GBP | 2023-03-31 | 2024-12-06 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| current_assets | 6797 | GBP | 2023-03-31 | 2023-11-27 | filed | no | `uk-core:CurrentAssets` | micro-entity |
| equity | 13086 | GBP | 2023-03-31 | 2023-11-27 | filed | no | `uk-core:Equity` | micro-entity |
| equity | 13086 | GBP | 2023-03-31 | 2024-12-06 | filed | yes | `uk-core:Equity` | micro-entity |
| fixed_assets | 28046 | GBP | 2023-03-31 | 2024-12-06 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| fixed_assets | 28046 | GBP | 2023-03-31 | 2023-11-27 | filed | no | `uk-core:FixedAssets` | micro-entity |
| net_assets | 13086 | GBP | 2023-03-31 | 2024-12-06 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_assets | 13086 | GBP | 2023-03-31 | 2023-11-27 | filed | no | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 14960 | GBP | 2023-03-31 | 2024-12-06 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 14960 | GBP | 2023-03-31 | 2023-11-27 | filed | no | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 13086 | GBP | 2023-03-31 | 2024-12-06 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 13086 | GBP | 2023-03-31 | 2023-11-27 | filed | no | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 0 | iso4217:GBP | 2022-03-31 | 2023-11-27 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 450 | GBP | 2022-03-31 | 2023-11-27 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 20647 | GBP | 2022-03-31 | 2023-11-27 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| equity | 20273 | GBP | 2022-03-31 | 2023-11-27 | filed | yes | `uk-core:Equity` | micro-entity |
| fixed_assets | 76 | GBP | 2022-03-31 | 2023-11-27 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| net_assets | 20273 | GBP | 2022-03-31 | 2023-11-27 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 20197 | GBP | 2022-03-31 | 2023-11-27 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 20273 | GBP | 2022-03-31 | 2023-11-27 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._

## APPLIED ARCHITECTURE LIMITED (`gb:05517007`)

- registration: `05517007` (GB), status active, incorporated 2005-07-25
- classification: ['71111'] (sic_2007)
- records: 3 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 59 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 0 | xbrli:pure | 2025-07-31 | 2026-07-24 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets | 727 | GBP | 2025-07-31 | 2026-07-24 | filed | yes | `ns5:CurrentAssets` | micro-entity |
| equity | 503 | GBP | 2025-07-31 | 2026-07-24 | filed | yes | `ns5:Equity` | micro-entity |
| net_current_assets | 503 | GBP | 2025-07-31 | 2026-07-24 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 503 | GBP | 2025-07-31 | 2026-07-24 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | xbrli:pure | 2024-07-31 | 2026-07-24 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 1 | xbrli:pure | 2024-07-31 | 2025-04-30 | filed | no | `ns5:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets | 1669 | GBP | 2024-07-31 | 2025-04-30 | filed | no | `ns5:CurrentAssets` | micro-entity |
| current_assets | 1669 | GBP | 2024-07-31 | 2026-07-24 | filed | yes | `ns5:CurrentAssets` | micro-entity |
| equity | 1669 | GBP | 2024-07-31 | 2026-07-24 | filed | yes | `ns5:Equity` | micro-entity |
| equity | 1669 | GBP | 2024-07-31 | 2025-04-30 | filed | no | `ns5:Equity` | micro-entity |
| net_current_assets | 1669 | GBP | 2024-07-31 | 2025-04-30 | filed | no | `ns5:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 1669 | GBP | 2024-07-31 | 2026-07-24 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 1669 | GBP | 2024-07-31 | 2026-07-24 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 1669 | GBP | 2024-07-31 | 2025-04-30 | filed | no | `ns5:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | xbrli:pure | 2023-07-31 | 2025-04-30 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 1 | xbrli:pure | 2023-07-31 | 2024-04-29 | filed | no | `ns5:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets | 20982 | GBP | 2023-07-31 | 2024-04-29 | filed | no | `ns5:CurrentAssets` | micro-entity |
| current_assets | 20982 | GBP | 2023-07-31 | 2025-04-30 | filed | yes | `ns5:CurrentAssets` | micro-entity |
| equity | 19794 | GBP | 2023-07-31 | 2025-04-30 | filed | yes | `ns5:Equity` | micro-entity |
| equity | 19794 | GBP | 2023-07-31 | 2024-04-29 | filed | no | `ns5:Equity` | micro-entity |
| fixed_assets | 0 | GBP | 2023-07-31 | 2024-04-29 | filed | yes | `ns5:FixedAssets` | micro-entity |
| net_current_assets | 19794 | GBP | 2023-07-31 | 2025-04-30 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 19794 | GBP | 2023-07-31 | 2024-04-29 | filed | no | `ns5:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 19794 | GBP | 2023-07-31 | 2025-04-30 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 19794 | GBP | 2023-07-31 | 2024-04-29 | filed | no | `ns5:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | xbrli:pure | 2022-07-31 | 2024-04-29 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets | 42582 | GBP | 2022-07-31 | 2024-04-29 | filed | yes | `ns5:CurrentAssets` | micro-entity |
| equity | 41962 | GBP | 2022-07-31 | 2024-04-29 | filed | yes | `ns5:Equity` | micro-entity |
| fixed_assets | 260 | GBP | 2022-07-31 | 2024-04-29 | filed | yes | `ns5:FixedAssets` | micro-entity |
| net_current_assets | 41702 | GBP | 2022-07-31 | 2024-04-29 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 41962 | GBP | 2022-07-31 | 2024-04-29 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._

## JAMES DODDRELL ARCHITECT LTD (`gb:06236232`)

- registration: `06236232` (GB), status active, incorporated 2007-05-03
- classification: ['71111'] (sic_2007)
- records: 4 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 47 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 2 | iso4217:GBP | 2025-03-31 | 2025-10-15 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 0 | GBP | 2025-03-31 | 2025-10-15 | filed | yes | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 36170 | GBP | 2025-03-31 | 2025-10-15 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 81867 | GBP | 2025-03-31 | 2025-10-15 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| equity | 49523 | GBP | 2025-03-31 | 2025-10-15 | filed | yes | `uk-core:Equity` | micro-entity |
| fixed_assets | 3826 | GBP | 2025-03-31 | 2025-10-15 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| net_assets | 49523 | GBP | 2025-03-31 | 2025-10-15 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 45697 | GBP | 2025-03-31 | 2025-10-15 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 49523 | GBP | 2025-03-31 | 2025-10-15 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 2 | iso4217:GBP | 2024-03-31 | 2025-10-15 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 2 | xbrli:pure | 2024-03-31 | 2024-09-27 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 31991 | GBP | 2024-03-31 | 2024-09-27 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 38 | GBP | 2024-03-31 | 2025-10-15 | filed | yes | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 51503 | GBP | 2024-03-31 | 2025-10-15 | filed | yes | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 51503 | GBP | 2024-03-31 | 2024-09-27 | filed | no | `core:Creditors` | total-exemption-full |
| current_assets | 106395 | GBP | 2024-03-31 | 2025-10-15 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| current_assets | 106395 | GBP | 2024-03-31 | 2024-09-27 | filed | no | `core:CurrentAssets` | total-exemption-full |
| debtors | 74404 | GBP | 2024-03-31 | 2024-09-27 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 59320 | GBP | 2024-03-31 | 2024-09-27 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2024-03-31 | 2024-09-27 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 59638 | GBP | 2024-03-31 | 2025-10-15 | filed | yes | `uk-core:Equity` | micro-entity |
| equity | 59638 | GBP | 2024-03-31 | 2024-09-27 | filed | no | `core:Equity` | total-exemption-full |
| fixed_assets | 4784 | GBP | 2024-03-31 | 2025-10-15 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| net_assets | 59638 | GBP | 2024-03-31 | 2025-10-15 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_assets | 59638 | GBP | 2024-03-31 | 2024-09-27 | filed | no | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 54892 | GBP | 2024-03-31 | 2025-10-15 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 54892 | GBP | 2024-03-31 | 2024-09-27 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 59676 | GBP | 2024-03-31 | 2024-09-27 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 59676 | GBP | 2024-03-31 | 2025-10-15 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 2 | xbrli:pure | 2023-03-31 | 2024-09-27 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2023-03-31 | 2023-05-03 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 12060 | GBP | 2023-03-31 | 2024-09-27 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| cash | 12060 | GBP | 2023-03-31 | 2023-05-03 | filed | no | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 40523 | GBP | 2023-03-31 | 2023-05-03 | filed | no | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 40523 | GBP | 2023-03-31 | 2024-09-27 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 84029 | GBP | 2023-03-31 | 2024-09-27 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| current_assets | 84029 | GBP | 2023-03-31 | 2023-05-03 | filed | no | `core:CurrentAssets` | total-exemption-full |
| debtors | 71969 | GBP | 2023-03-31 | 2023-05-03 | filed | no | `core:Debtors` | total-exemption-full |
| debtors | 71969 | GBP | 2023-03-31 | 2024-09-27 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2023-03-31 | 2024-09-27 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 52954 | GBP | 2023-03-31 | 2023-05-03 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2023-03-31 | 2023-05-03 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 52095 | GBP | 2023-03-31 | 2023-05-03 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 52095 | GBP | 2023-03-31 | 2024-09-27 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 52954 | GBP | 2023-03-31 | 2024-09-27 | filed | yes | `core:Equity` | total-exemption-full |
| net_assets | 52954 | GBP | 2023-03-31 | 2024-09-27 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 52954 | GBP | 2023-03-31 | 2023-05-03 | filed | no | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 43506 | GBP | 2023-03-31 | 2024-09-27 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 43506 | GBP | 2023-03-31 | 2023-05-03 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 52998 | GBP | 2023-03-31 | 2023-05-03 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 52998 | GBP | 2023-03-31 | 2024-09-27 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2022-03-31 | 2023-05-03 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 36893 | GBP | 2022-03-31 | 2023-05-03 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 19686 | GBP | 2022-03-31 | 2023-05-03 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 53693 | GBP | 2022-03-31 | 2023-05-03 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 16800 | GBP | 2022-03-31 | 2023-05-03 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2022-03-31 | 2023-05-03 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 48181 | GBP | 2022-03-31 | 2023-05-03 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 19042 | GBP | 2022-03-31 | 2023-05-03 | filed | yes | `core:Equity` | total-exemption-full |
| net_assets | 48181 | GBP | 2022-03-31 | 2023-05-03 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 34007 | GBP | 2022-03-31 | 2023-05-03 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 48246 | GBP | 2022-03-31 | 2023-05-03 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |

_No coverage facts for the latest run._

## COGNAC BROWN LTD (`gb:06795061`)

- registration: `06795061` (GB), status active, incorporated 2009-01-19
- classification: ['62020'] (sic_2007)
- records: 3 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 53 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 1 | iso4217:GBP | 2025-04-05 | 2025-12-30 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 6824 | GBP | 2025-04-05 | 2025-12-30 | filed | yes | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 11160 | GBP | 2025-04-05 | 2025-12-30 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 0 | GBP | 2025-04-05 | 2025-12-30 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| equity | 15749 | GBP | 2025-04-05 | 2025-12-30 | filed | yes | `uk-core:Equity` | micro-entity |
| fixed_assets | 2235 | GBP | 2025-04-05 | 2025-12-30 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| net_assets | 15749 | GBP | 2025-04-05 | 2025-12-30 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 11160 | GBP | 2025-04-05 | 2025-12-30 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 8925 | GBP | 2025-04-05 | 2025-12-30 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | iso4217:GBP | 2024-04-05 | 2025-12-30 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 1 | iso4217:GBP | 2024-04-05 | 2025-01-30 | filed | no | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 9095 | GBP | 2024-04-05 | 2025-01-30 | filed | no | `uk-core:Creditors` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 9095 | GBP | 2024-04-05 | 2025-12-30 | filed | yes | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 9561 | GBP | 2024-04-05 | 2025-12-30 | filed | yes | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 9561 | GBP | 2024-04-05 | 2025-01-30 | filed | no | `uk-core:Creditors` | micro-entity |
| current_assets | 919 | GBP | 2024-04-05 | 2025-01-30 | filed | no | `uk-core:CurrentAssets` | micro-entity |
| current_assets | 919 | GBP | 2024-04-05 | 2025-12-30 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| equity | 15502 | GBP | 2024-04-05 | 2025-12-30 | filed | yes | `uk-core:Equity` | micro-entity |
| equity | 15502 | GBP | 2024-04-05 | 2025-01-30 | filed | no | `uk-core:Equity` | micro-entity |
| fixed_assets | 2235 | GBP | 2024-04-05 | 2025-12-30 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| fixed_assets | 2235 | GBP | 2024-04-05 | 2025-01-30 | filed | no | `uk-core:FixedAssets` | micro-entity |
| net_assets | 15502 | GBP | 2024-04-05 | 2025-12-30 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_assets | 15502 | GBP | 2024-04-05 | 2025-01-30 | filed | no | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 8642 | GBP | 2024-04-05 | 2025-01-30 | filed | no | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 8642 | GBP | 2024-04-05 | 2025-12-30 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 6407 | GBP | 2024-04-05 | 2025-12-30 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 6407 | GBP | 2024-04-05 | 2025-01-30 | filed | no | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | iso4217:GBP | 2023-04-05 | 2024-01-05 | filed | no | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 1 | iso4217:GBP | 2023-04-05 | 2025-01-30 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 12000 | GBP | 2023-04-05 | 2025-01-30 | filed | yes | `uk-core:Creditors` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 12000 | GBP | 2023-04-05 | 2024-01-05 | filed | no | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 7188 | GBP | 2023-04-05 | 2024-01-05 | filed | no | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 7188 | GBP | 2023-04-05 | 2025-01-30 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 238 | GBP | 2023-04-05 | 2024-01-05 | filed | no | `uk-core:CurrentAssets` | micro-entity |
| current_assets | 238 | GBP | 2023-04-05 | 2025-01-30 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| equity | 16157 | GBP | 2023-04-05 | 2025-01-30 | filed | yes | `uk-core:Equity` | micro-entity |
| equity | 16157 | GBP | 2023-04-05 | 2024-01-05 | filed | no | `uk-core:Equity` | micro-entity |
| fixed_assets | 2793 | GBP | 2023-04-05 | 2024-01-05 | filed | no | `uk-core:FixedAssets` | micro-entity |
| fixed_assets | 2793 | GBP | 2023-04-05 | 2025-01-30 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| net_assets | 16157 | GBP | 2023-04-05 | 2024-01-05 | filed | no | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_assets | 16157 | GBP | 2023-04-05 | 2025-01-30 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 6950 | GBP | 2023-04-05 | 2024-01-05 | filed | no | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 6950 | GBP | 2023-04-05 | 2025-01-30 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 4157 | GBP | 2023-04-05 | 2025-01-30 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 4157 | GBP | 2023-04-05 | 2024-01-05 | filed | no | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | iso4217:GBP | 2022-04-05 | 2024-01-05 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 15000 | GBP | 2022-04-05 | 2024-01-05 | filed | yes | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 4627 | GBP | 2022-04-05 | 2024-01-05 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 1605 | GBP | 2022-04-05 | 2024-01-05 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| equity | 14531 | GBP | 2022-04-05 | 2024-01-05 | filed | yes | `uk-core:Equity` | micro-entity |
| fixed_assets | 3491 | GBP | 2022-04-05 | 2024-01-05 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| net_assets | 14531 | GBP | 2022-04-05 | 2024-01-05 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 3022 | GBP | 2022-04-05 | 2024-01-05 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 469 | GBP | 2022-04-05 | 2024-01-05 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._

## KENDALL BLUCK CONSULTING LTD (`gb:07277785`)

- registration: `07277785` (GB), status active, incorporated 2010-06-08
- classification: ['62012', '70229'] (sic_2007)
- records: 8 officers, 3 beneficial owners, 0 ownership statements, 0 security interests, 68 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 4 | xbrli:pure | 2025-03-31 | 2025-11-06 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets | 222735 | GBP | 2025-03-31 | 2025-11-06 | filed | yes | `ns5:CurrentAssets` | micro-entity |
| equity | 54766 | GBP | 2025-03-31 | 2025-11-06 | filed | yes | `ns5:Equity` | micro-entity |
| fixed_assets | 1258 | GBP | 2025-03-31 | 2025-11-06 | filed | yes | `ns5:FixedAssets` | micro-entity |
| net_assets | 54766 | GBP | 2025-03-31 | 2025-11-06 | filed | yes | `ns5:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 126298 | GBP | 2025-03-31 | 2025-11-06 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 127556 | GBP | 2025-03-31 | 2025-11-06 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 5 | xbrli:pure | 2024-03-31 | 2024-07-30 | filed | no | `ns5:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 5 | xbrli:pure | 2024-03-31 | 2025-11-06 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets | 105674 | GBP | 2024-03-31 | 2025-11-06 | filed | yes | `ns5:CurrentAssets` | micro-entity |
| current_assets | 105674 | GBP | 2024-03-31 | 2024-07-30 | filed | no | `ns5:CurrentAssets` | micro-entity |
| equity | 50301 | GBP | 2024-03-31 | 2024-07-30 | filed | no | `ns5:Equity` | micro-entity |
| equity | 50301 | GBP | 2024-03-31 | 2025-11-06 | filed | yes | `ns5:Equity` | micro-entity |
| fixed_assets | 2522 | GBP | 2024-03-31 | 2024-07-30 | filed | no | `ns5:FixedAssets` | micro-entity |
| fixed_assets | 2522 | GBP | 2024-03-31 | 2025-11-06 | filed | yes | `ns5:FixedAssets` | micro-entity |
| net_assets | 50301 | GBP | 2024-03-31 | 2025-11-06 | filed | yes | `ns5:NetAssetsLiabilities` | micro-entity |
| net_assets | 50301 | GBP | 2024-03-31 | 2024-07-30 | filed | no | `ns5:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 107113 | GBP | 2024-03-31 | 2024-07-30 | filed | no | `ns5:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 107113 | GBP | 2024-03-31 | 2025-11-06 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 109635 | GBP | 2024-03-31 | 2025-11-06 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 109635 | GBP | 2024-03-31 | 2024-07-30 | filed | no | `ns5:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 5 | xbrli:pure | 2023-03-31 | 2023-09-27 | filed | no | `ns6:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 5 | xbrli:pure | 2023-03-31 | 2024-07-30 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets | 145591 | GBP | 2023-03-31 | 2024-07-30 | filed | yes | `ns5:CurrentAssets` | micro-entity |
| current_assets | 145591 | GBP | 2023-03-31 | 2023-09-27 | filed | no | `ns6:CurrentAssets` | micro-entity |
| equity | 44341 | GBP | 2023-03-31 | 2023-09-27 | filed | no | `ns6:Equity` | micro-entity |
| equity | 44341 | GBP | 2023-03-31 | 2024-07-30 | filed | yes | `ns5:Equity` | micro-entity |
| fixed_assets | 1526 | GBP | 2023-03-31 | 2024-07-30 | filed | yes | `ns5:FixedAssets` | micro-entity |
| fixed_assets | 1526 | GBP | 2023-03-31 | 2023-09-27 | filed | no | `ns6:FixedAssets` | micro-entity |
| net_assets | 44341 | GBP | 2023-03-31 | 2023-09-27 | filed | no | `ns6:NetAssetsLiabilities` | micro-entity |
| net_assets | 44341 | GBP | 2023-03-31 | 2024-07-30 | filed | yes | `ns5:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 167564 | GBP | 2023-03-31 | 2024-07-30 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 167564 | GBP | 2023-03-31 | 2023-09-27 | filed | no | `ns6:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 169090 | GBP | 2023-03-31 | 2023-09-27 | filed | no | `ns6:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 169090 | GBP | 2023-03-31 | 2024-07-30 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 7 | xbrli:pure | 2022-03-31 | 2023-09-27 | filed | yes | `ns6:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets | 653865 | GBP | 2022-03-31 | 2023-09-27 | filed | yes | `ns6:CurrentAssets` | micro-entity |
| equity | 38371 | GBP | 2022-03-31 | 2023-09-27 | filed | yes | `ns6:Equity` | micro-entity |
| fixed_assets | 2543 | GBP | 2022-03-31 | 2023-09-27 | filed | yes | `ns6:FixedAssets` | micro-entity |
| net_assets | 38371 | GBP | 2022-03-31 | 2023-09-27 | filed | yes | `ns6:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 362057 | GBP | 2022-03-31 | 2023-09-27 | filed | yes | `ns6:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 364600 | GBP | 2022-03-31 | 2023-09-27 | filed | yes | `ns6:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._

## BIRLA TECHNOLOGIES LTD (`gb:07687282`)

- registration: `07687282` (GB), status active, incorporated 2011-06-29
- classification: ['62020'] (sic_2007)
- records: 2 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 47 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 5 | iso4217:GBP | 2025-06-30 | 2026-06-30 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 71850 | GBP | 2025-06-30 | 2026-06-30 | filed | yes | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 78638 | GBP | 2025-06-30 | 2026-06-30 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 158574 | GBP | 2025-06-30 | 2026-06-30 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| equity | 12823 | GBP | 2025-06-30 | 2026-06-30 | filed | yes | `uk-core:Equity` | micro-entity |
| fixed_assets | 4737 | GBP | 2025-06-30 | 2026-06-30 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| net_assets | 12823 | GBP | 2025-06-30 | 2026-06-30 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 79936 | GBP | 2025-06-30 | 2026-06-30 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 84673 | GBP | 2025-06-30 | 2026-06-30 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 7 | iso4217:GBP | 2024-06-30 | 2026-06-30 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 7 | iso4217:GBP | 2024-06-30 | 2024-11-04 | filed | no | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 147967 | GBP | 2024-06-30 | 2026-06-30 | filed | yes | `uk-core:Creditors` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 147967 | GBP | 2024-06-30 | 2024-11-04 | filed | no | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 93069 | GBP | 2024-06-30 | 2024-11-04 | filed | no | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 93069 | GBP | 2024-06-30 | 2026-06-30 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 248850 | GBP | 2024-06-30 | 2026-06-30 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| current_assets | 248850 | GBP | 2024-06-30 | 2024-11-04 | filed | no | `uk-core:CurrentAssets` | micro-entity |
| equity | 11083 | GBP | 2024-06-30 | 2026-06-30 | filed | yes | `uk-core:Equity` | micro-entity |
| equity | 11083 | GBP | 2024-06-30 | 2024-11-04 | filed | no | `uk-core:Equity` | micro-entity |
| fixed_assets | 3269 | GBP | 2024-06-30 | 2026-06-30 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| fixed_assets | 3269 | GBP | 2024-06-30 | 2024-11-04 | filed | no | `uk-core:FixedAssets` | micro-entity |
| net_assets | 11083 | GBP | 2024-06-30 | 2024-11-04 | filed | no | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_assets | 11083 | GBP | 2024-06-30 | 2026-06-30 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 155781 | GBP | 2024-06-30 | 2024-11-04 | filed | no | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 155781 | GBP | 2024-06-30 | 2026-06-30 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 159050 | GBP | 2024-06-30 | 2024-11-04 | filed | no | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 159050 | GBP | 2024-06-30 | 2026-06-30 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 6 | iso4217:GBP | 2023-06-30 | 2024-03-30 | filed | no | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 6 | iso4217:GBP | 2023-06-30 | 2024-11-04 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 295909 | GBP | 2023-06-30 | 2024-03-30 | filed | no | `uk-core:Creditors` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 295909 | GBP | 2023-06-30 | 2024-11-04 | filed | yes | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 67348 | GBP | 2023-06-30 | 2024-03-30 | filed | no | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 67348 | GBP | 2023-06-30 | 2024-11-04 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 363273 | GBP | 2023-06-30 | 2024-11-04 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| current_assets | 363273 | GBP | 2023-06-30 | 2024-03-30 | filed | no | `uk-core:CurrentAssets` | micro-entity |
| equity | 4375 | GBP | 2023-06-30 | 2024-11-04 | filed | yes | `uk-core:Equity` | micro-entity |
| equity | 4375 | GBP | 2023-06-30 | 2024-03-30 | filed | no | `uk-core:Equity` | micro-entity |
| fixed_assets | 4359 | GBP | 2023-06-30 | 2024-11-04 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| fixed_assets | 4359 | GBP | 2023-06-30 | 2024-03-30 | filed | no | `uk-core:FixedAssets` | micro-entity |
| net_assets | 4375 | GBP | 2023-06-30 | 2024-03-30 | filed | no | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_assets | 4375 | GBP | 2023-06-30 | 2024-11-04 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 295925 | GBP | 2023-06-30 | 2024-03-30 | filed | no | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 295925 | GBP | 2023-06-30 | 2024-11-04 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 300284 | GBP | 2023-06-30 | 2024-11-04 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 300284 | GBP | 2023-06-30 | 2024-03-30 | filed | no | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 5 | iso4217:GBP | 2022-06-30 | 2024-03-30 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 265858 | GBP | 2022-06-30 | 2024-03-30 | filed | yes | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 62782 | GBP | 2022-06-30 | 2024-03-30 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 327136 | GBP | 2022-06-30 | 2024-03-30 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| equity | 2643 | GBP | 2022-06-30 | 2024-03-30 | filed | yes | `uk-core:Equity` | micro-entity |
| fixed_assets | 4147 | GBP | 2022-06-30 | 2024-03-30 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| net_assets | 2643 | GBP | 2022-06-30 | 2024-03-30 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 264354 | GBP | 2022-06-30 | 2024-03-30 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 268501 | GBP | 2022-06-30 | 2024-03-30 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._

## HAND BUILT SECURITY LTD (`gb:08080013`)

- registration: `08080013` (GB), status active, incorporated 2012-05-23
- classification: ['62020'] (sic_2007)
- records: 2 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 44 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 2 | xbrli:pure | 2025-05-31 | 2025-11-26 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 18259 | GBP | 2025-05-31 | 2025-11-26 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 11886 | GBP | 2025-05-31 | 2025-11-26 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 1202 | GBP | 2025-05-31 | 2025-11-26 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 6288 | GBP | 2025-05-31 | 2025-11-26 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | 1202 | GBP | 2025-05-31 | 2025-11-26 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | -4385 | GBP | 2025-05-31 | 2025-11-26 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 1903 | GBP | 2025-05-31 | 2025-11-26 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 2 | xbrli:pure | 2024-05-31 | 2025-01-20 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 20482 | GBP | 2024-05-31 | 2025-01-20 | filed | no | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 20482 | GBP | 2024-05-31 | 2025-11-26 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 16726 | GBP | 2024-05-31 | 2025-11-26 | filed | yes | `core:CurrentAssets` | micro-entity |
| current_assets | 16726 | GBP | 2024-05-31 | 2025-01-20 | filed | no | `core:CurrentAssets` | micro-entity |
| equity | 4308 | GBP | 2024-05-31 | 2025-01-20 | filed | no | `core:Equity` | micro-entity |
| equity | 4308 | GBP | 2024-05-31 | 2025-11-26 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 7555 | GBP | 2024-05-31 | 2025-01-20 | filed | no | `core:FixedAssets` | micro-entity |
| fixed_assets | 7555 | GBP | 2024-05-31 | 2025-11-26 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | 4308 | GBP | 2024-05-31 | 2025-01-20 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_assets | 4308 | GBP | 2024-05-31 | 2025-11-26 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | -2447 | GBP | 2024-05-31 | 2025-11-26 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | -2447 | GBP | 2024-05-31 | 2025-01-20 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 5108 | GBP | 2024-05-31 | 2025-01-20 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 5108 | GBP | 2024-05-31 | 2025-11-26 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 2 | xbrli:pure | 2023-05-31 | 2024-02-26 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 22690 | GBP | 2023-05-31 | 2024-02-26 | filed | no | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 22690 | GBP | 2023-05-31 | 2025-01-20 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 16062 | GBP | 2023-05-31 | 2025-01-20 | filed | yes | `core:CurrentAssets` | micro-entity |
| current_assets | 16062 | GBP | 2023-05-31 | 2024-02-26 | filed | no | `core:CurrentAssets` | micro-entity |
| equity | 25116 | GBP | 2023-05-31 | 2025-01-20 | filed | yes | `core:Equity` | micro-entity |
| equity | 25116 | GBP | 2023-05-31 | 2024-02-26 | filed | no | `core:Equity` | micro-entity |
| fixed_assets | 10103 | GBP | 2023-05-31 | 2024-02-26 | filed | no | `core:FixedAssets` | micro-entity |
| fixed_assets | 10103 | GBP | 2023-05-31 | 2025-01-20 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | 25116 | GBP | 2023-05-31 | 2024-02-26 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_assets | 25116 | GBP | 2023-05-31 | 2025-01-20 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 15643 | GBP | 2023-05-31 | 2025-01-20 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 15643 | GBP | 2023-05-31 | 2024-02-26 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 25746 | GBP | 2023-05-31 | 2025-01-20 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 25746 | GBP | 2023-05-31 | 2024-02-26 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 28902 | GBP | 2022-05-31 | 2024-02-26 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 38836 | GBP | 2022-05-31 | 2024-02-26 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 23284 | GBP | 2022-05-31 | 2024-02-26 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 12955 | GBP | 2022-05-31 | 2024-02-26 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | 23284 | GBP | 2022-05-31 | 2024-02-26 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 11032 | GBP | 2022-05-31 | 2024-02-26 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 23987 | GBP | 2022-05-31 | 2024-02-26 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._
