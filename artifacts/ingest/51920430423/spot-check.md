# Ingest spot-check

- database: `data/engine.db`
- latest run: `20261226T081603Z-45596c1a`
- companies in store: 83400; sampled: 10 (deterministic stride)

Every figure below is a filed observation citing its source document's period end and filed date; `current = no` marks superseded observations retained for the restatement record.

## WEST YORKSHIRE SOCIETY OF ARCHITECTS (`gb:00021805`)

- registration: `00021805` (GB), status active, incorporated 1885-11-14
- classification: ['71111'] (sic_2007)
- records: 23 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 136 filings, 0 events, 3 source documents

_No figures persisted for this company._

_No coverage facts for the latest run._

## CHRIS NAYLOR RESEARCH LIMITED (`gb:03249624`)

- registration: `03249624` (GB), status active, incorporated 1996-09-13
- classification: ['62012'] (sic_2007)
- records: 6 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 73 filings, 1 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 0 | xbrli:pure | 2025-08-31 | 2025-09-01 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 7 | GBP | 2025-08-31 | 2025-09-01 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 3 | GBP | 2025-08-31 | 2025-09-01 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 20414 | GBP | 2025-08-31 | 2025-09-01 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 30 | GBP | 2025-08-31 | 2025-09-01 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 23 | GBP | 2025-08-31 | 2025-09-01 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RevaluationReserve'}` | 2943 | GBP | 2025-08-31 | 2025-09-01 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1 | GBP | 2025-08-31 | 2025-09-01 | filed | yes | `core:Equity` | total-exemption-full |
| equity | -20195 | GBP | 2025-08-31 | 2025-09-01 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -23139 | GBP | 2025-08-31 | 2025-09-01 | filed | yes | `core:Equity` | total-exemption-full |
| fixed_assets | 192 | GBP | 2025-08-31 | 2025-09-01 | filed | yes | `core:FixedAssets` | total-exemption-full |
| net_assets | -20195 | GBP | 2025-08-31 | 2025-09-01 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | -20384 | GBP | 2025-08-31 | 2025-09-01 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | -20192 | GBP | 2025-08-31 | 2025-09-01 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 0 | xbrli:pure | 2024-08-31 | 2025-09-01 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 0 | xbrli:pure | 2024-08-31 | 2024-09-02 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 6 | GBP | 2024-08-31 | 2024-09-02 | filed | no | `core:CashBankOnHand` | total-exemption-full |
| cash | 6 | GBP | 2024-08-31 | 2025-09-01 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 3 | GBP | 2024-08-31 | 2024-09-02 | filed | no | `core:Creditors` | total-exemption-full |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 3 | GBP | 2024-08-31 | 2025-09-01 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 19959 | GBP | 2024-08-31 | 2025-09-01 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 19959 | GBP | 2024-08-31 | 2024-09-02 | filed | no | `core:Creditors` | total-exemption-full |
| current_assets | 188 | GBP | 2024-08-31 | 2024-09-02 | filed | no | `core:CurrentAssets` | total-exemption-full |
| current_assets | 188 | GBP | 2024-08-31 | 2025-09-01 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 182 | GBP | 2024-08-31 | 2025-09-01 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors | 182 | GBP | 2024-08-31 | 2024-09-02 | filed | no | `core:Debtors` | total-exemption-full |
| equity | -19518 | GBP | 2024-08-31 | 2024-09-02 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -22462 | GBP | 2024-08-31 | 2025-09-01 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1 | GBP | 2024-08-31 | 2025-09-01 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RevaluationReserve'}` | 2943 | GBP | 2024-08-31 | 2024-09-02 | filed | no | `core:Equity` | total-exemption-full |
| equity | -19518 | GBP | 2024-08-31 | 2025-09-01 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1 | GBP | 2024-08-31 | 2024-09-02 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RevaluationReserve'}` | 2943 | GBP | 2024-08-31 | 2025-09-01 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -22462 | GBP | 2024-08-31 | 2024-09-02 | filed | no | `core:Equity` | total-exemption-full |
| fixed_assets | 256 | GBP | 2024-08-31 | 2025-09-01 | filed | yes | `core:FixedAssets` | total-exemption-full |
| fixed_assets | 256 | GBP | 2024-08-31 | 2024-09-02 | filed | no | `core:FixedAssets` | total-exemption-full |
| net_assets | -19518 | GBP | 2024-08-31 | 2024-09-02 | filed | no | `core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | -19518 | GBP | 2024-08-31 | 2025-09-01 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | -19771 | GBP | 2024-08-31 | 2024-09-02 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | -19771 | GBP | 2024-08-31 | 2025-09-01 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | -19515 | GBP | 2024-08-31 | 2024-09-02 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | -19515 | GBP | 2024-08-31 | 2025-09-01 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 0 | xbrli:pure | 2023-08-31 | 2023-09-06 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 0 | xbrli:pure | 2023-08-31 | 2024-09-02 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 8 | GBP | 2023-08-31 | 2023-09-06 | filed | no | `core:CashBankOnHand` | total-exemption-full |
| cash | 8 | GBP | 2023-08-31 | 2024-09-02 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 3 | GBP | 2023-08-31 | 2023-09-06 | filed | no | `core:Creditors` | total-exemption-full |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 3 | GBP | 2023-08-31 | 2024-09-02 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 18699 | GBP | 2023-08-31 | 2024-09-02 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 18698 | GBP | 2023-08-31 | 2023-09-06 | filed | no | `core:Creditors` | total-exemption-full |
| current_assets | 92 | GBP | 2023-08-31 | 2024-09-02 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| current_assets | 92 | GBP | 2023-08-31 | 2023-09-06 | filed | no | `core:CurrentAssets` | total-exemption-full |
| debtors | 84 | GBP | 2023-08-31 | 2024-09-02 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors | 84 | GBP | 2023-08-31 | 2023-09-06 | filed | no | `core:Debtors` | total-exemption-full |
| equity | -18269 | GBP | 2023-08-31 | 2024-09-02 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1 | GBP | 2023-08-31 | 2024-09-02 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1 | GBP | 2023-08-31 | 2023-09-06 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -21213 | GBP | 2023-08-31 | 2023-09-06 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RevaluationReserve'}` | 2943 | GBP | 2023-08-31 | 2023-09-06 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -21213 | GBP | 2023-08-31 | 2024-09-02 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RevaluationReserve'}` | 2943 | GBP | 2023-08-31 | 2024-09-02 | filed | yes | `core:Equity` | total-exemption-full |
| equity | -18269 | GBP | 2023-08-31 | 2023-09-06 | filed | no | `core:Equity` | total-exemption-full |
| fixed_assets | 340 | GBP | 2023-08-31 | 2023-09-06 | filed | no | `core:FixedAssets` | total-exemption-full |
| fixed_assets | 341 | GBP | 2023-08-31 | 2024-09-02 | filed | yes | `core:FixedAssets` | total-exemption-full |
| net_assets | -18269 | GBP | 2023-08-31 | 2023-09-06 | filed | no | `core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | -18269 | GBP | 2023-08-31 | 2024-09-02 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | -18606 | GBP | 2023-08-31 | 2023-09-06 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | -18607 | GBP | 2023-08-31 | 2024-09-02 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | -18266 | GBP | 2023-08-31 | 2023-09-06 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | -18266 | GBP | 2023-08-31 | 2024-09-02 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 0 | xbrli:pure | 2022-08-31 | 2023-09-06 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 10 | GBP | 2022-08-31 | 2023-09-06 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 5 | GBP | 2022-08-31 | 2023-09-06 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 18124 | GBP | 2022-08-31 | 2023-09-06 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 192 | GBP | 2022-08-31 | 2023-09-06 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 182 | GBP | 2022-08-31 | 2023-09-06 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1 | GBP | 2022-08-31 | 2023-09-06 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RevaluationReserve'}` | 2943 | GBP | 2022-08-31 | 2023-09-06 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -20427 | GBP | 2022-08-31 | 2023-09-06 | filed | yes | `core:Equity` | total-exemption-full |
| equity | -17483 | GBP | 2022-08-31 | 2023-09-06 | filed | yes | `core:Equity` | total-exemption-full |
| fixed_assets | 454 | GBP | 2022-08-31 | 2023-09-06 | filed | yes | `core:FixedAssets` | total-exemption-full |
| net_assets | -17483 | GBP | 2022-08-31 | 2023-09-06 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | -17932 | GBP | 2022-08-31 | 2023-09-06 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | -17478 | GBP | 2022-08-31 | 2023-09-06 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |

_No coverage facts for the latest run._

- event restatement @ 2024-09-02: `{"superseded_document_id": "gb:03249624:doc:bZPsdeS98sMlUzGDNJ5GV3reDGug5rvhxb7XuiJG490", "restatements": [{"concept": "fixed_assets", "period_end": "2023-08-31", "old_value": "340.0000", "new_value":`

## RAPORTIX LIMITED (`gb:04178043`)

- registration: `04178043` (GB), status active, incorporated 2001-03-13
- classification: ['62090'] (sic_2007)
- records: 5 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 71 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 1 | xbrli:pure | 2025-09-30 | 2026-02-05 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 13879 | GBP | 2025-09-30 | 2026-02-05 | filed | yes | `ns5:CashBankOnHand` | total-exemption-full |
| current_assets | 17441 | GBP | 2025-09-30 | 2026-02-05 | filed | yes | `ns5:CurrentAssets` | total-exemption-full |
| debtors | 3562 | GBP | 2025-09-30 | 2026-02-05 | filed | yes | `ns5:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 2 | GBP | 2025-09-30 | 2026-02-05 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity | 52 | GBP | 2025-09-30 | 2026-02-05 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 50 | GBP | 2025-09-30 | 2026-02-05 | filed | yes | `ns5:Equity` | total-exemption-full |
| net_assets | 52 | GBP | 2025-09-30 | 2026-02-05 | filed | yes | `ns5:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | -2500 | GBP | 2025-09-30 | 2026-02-05 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 710 | GBP | 2025-09-30 | 2026-02-05 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2024-09-30 | 2026-02-05 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2024-09-30 | 2025-03-18 | filed | no | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 7345 | GBP | 2024-09-30 | 2026-02-05 | filed | yes | `ns5:CashBankOnHand` | total-exemption-full |
| cash | 7345 | GBP | 2024-09-30 | 2025-03-18 | filed | no | `ns5:CashBankOnHand` | total-exemption-full |
| current_assets | 18167 | GBP | 2024-09-30 | 2026-02-05 | filed | yes | `ns5:CurrentAssets` | total-exemption-full |
| current_assets | 18167 | GBP | 2024-09-30 | 2025-03-18 | filed | no | `ns5:CurrentAssets` | total-exemption-full |
| debtors | 10822 | GBP | 2024-09-30 | 2025-03-18 | filed | no | `ns5:Debtors` | total-exemption-full |
| debtors | 10822 | GBP | 2024-09-30 | 2026-02-05 | filed | yes | `ns5:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 2 | GBP | 2024-09-30 | 2025-03-18 | filed | no | `ns5:Equity` | total-exemption-full |
| equity | 170 | GBP | 2024-09-30 | 2026-02-05 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 168 | GBP | 2024-09-30 | 2025-03-18 | filed | no | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 2 | GBP | 2024-09-30 | 2026-02-05 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 168 | GBP | 2024-09-30 | 2026-02-05 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity | 170 | GBP | 2024-09-30 | 2025-03-18 | filed | no | `ns5:Equity` | total-exemption-full |
| net_assets | 170 | GBP | 2024-09-30 | 2025-03-18 | filed | no | `ns5:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 170 | GBP | 2024-09-30 | 2026-02-05 | filed | yes | `ns5:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | -2478 | GBP | 2024-09-30 | 2026-02-05 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | -2478 | GBP | 2024-09-30 | 2025-03-18 | filed | no | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 779 | GBP | 2024-09-30 | 2025-03-18 | filed | no | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 779 | GBP | 2024-09-30 | 2026-02-05 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2023-09-30 | 2025-03-18 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees `{'OriginalRevisedDataDimension': 'Original'}` | 1 | xbrli:pure | 2023-09-30 | 2024-01-26 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 6355 | GBP | 2023-09-30 | 2025-03-18 | filed | yes | `ns5:CashBankOnHand` | total-exemption-full |
| cash `{'OriginalRevisedDataDimension': 'Original'}` | 6355 | GBP | 2023-09-30 | 2024-01-26 | filed | yes | `ns5:CashBankOnHand` | total-exemption-full |
| current_assets `{'OriginalRevisedDataDimension': 'Original'}` | 19046 | GBP | 2023-09-30 | 2024-01-26 | filed | yes | `ns5:CurrentAssets` | total-exemption-full |
| current_assets | 19046 | GBP | 2023-09-30 | 2025-03-18 | filed | yes | `ns5:CurrentAssets` | total-exemption-full |
| debtors | 12691 | GBP | 2023-09-30 | 2025-03-18 | filed | yes | `ns5:Debtors` | total-exemption-full |
| debtors `{'OriginalRevisedDataDimension': 'Original'}` | 12691 | GBP | 2023-09-30 | 2024-01-26 | filed | yes | `ns5:Debtors` | total-exemption-full |
| equity `{'OriginalRevisedDataDimension': 'Original'}` | 8 | GBP | 2023-09-30 | 2024-01-26 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 6 | GBP | 2023-09-30 | 2025-03-18 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'OriginalRevisedDataDimension': 'Original', 'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 6 | GBP | 2023-09-30 | 2024-01-26 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity | 8 | GBP | 2023-09-30 | 2025-03-18 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital', 'OriginalRevisedDataDimension': 'Original'}` | 2 | GBP | 2023-09-30 | 2024-01-26 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 2 | GBP | 2023-09-30 | 2025-03-18 | filed | yes | `ns5:Equity` | total-exemption-full |
| net_assets `{'OriginalRevisedDataDimension': 'Original'}` | 8 | GBP | 2023-09-30 | 2024-01-26 | filed | yes | `ns5:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 8 | GBP | 2023-09-30 | 2025-03-18 | filed | yes | `ns5:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets `{'OriginalRevisedDataDimension': 'Original'}` | -1336 | GBP | 2023-09-30 | 2024-01-26 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | -1336 | GBP | 2023-09-30 | 2025-03-18 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities `{'OriginalRevisedDataDimension': 'Original'}` | 231 | GBP | 2023-09-30 | 2024-01-26 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 231 | GBP | 2023-09-30 | 2025-03-18 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees `{'OriginalRevisedDataDimension': 'Original'}` | 1 | xbrli:pure | 2022-09-30 | 2024-01-26 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash `{'OriginalRevisedDataDimension': 'Original'}` | 5820 | GBP | 2022-09-30 | 2024-01-26 | filed | yes | `ns5:CashBankOnHand` | total-exemption-full |
| current_assets `{'OriginalRevisedDataDimension': 'Original'}` | 17775 | GBP | 2022-09-30 | 2024-01-26 | filed | yes | `ns5:CurrentAssets` | total-exemption-full |
| debtors `{'OriginalRevisedDataDimension': 'Original'}` | 11955 | GBP | 2022-09-30 | 2024-01-26 | filed | yes | `ns5:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital', 'OriginalRevisedDataDimension': 'Original'}` | 2 | GBP | 2022-09-30 | 2024-01-26 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'OriginalRevisedDataDimension': 'Original', 'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 30 | GBP | 2022-09-30 | 2024-01-26 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'OriginalRevisedDataDimension': 'Original'}` | 32 | GBP | 2022-09-30 | 2024-01-26 | filed | yes | `ns5:Equity` | total-exemption-full |
| net_assets `{'OriginalRevisedDataDimension': 'Original'}` | 32 | GBP | 2022-09-30 | 2024-01-26 | filed | yes | `ns5:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets `{'OriginalRevisedDataDimension': 'Original'}` | -1462 | GBP | 2022-09-30 | 2024-01-26 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities `{'OriginalRevisedDataDimension': 'Original'}` | 365 | GBP | 2022-09-30 | 2024-01-26 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |

_No coverage facts for the latest run._

## INCENTICA LTD (`gb:05125016`)

- registration: `05125016` (GB), status active, incorporated 2004-05-11
- classification: ['18129', '62012', '62020', '63110'] (sic_2007)
- records: 4 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 49 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 1 | xbrli:pure | 2025-05-31 | 2026-04-09 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| current_assets | 1000 | GBP | 2025-05-31 | 2026-04-09 | filed | yes | `frs-core:CurrentAssets` | total-exemption-full |
| debtors | 1000 | GBP | 2025-05-31 | 2026-04-09 | filed | yes | `frs-core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1000 | GBP | 2025-05-31 | 2026-04-09 | filed | yes | `frs-core:Equity` | total-exemption-full |
| net_assets | 1000 | GBP | 2025-05-31 | 2026-04-09 | filed | yes | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 1000 | GBP | 2025-05-31 | 2026-04-09 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 1000 | GBP | 2025-05-31 | 2026-04-09 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 0 | xbrli:pure | 2024-05-31 | 2026-04-09 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 0 | xbrli:pure | 2024-05-31 | 2025-04-09 | filed | no | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| current_assets | 1000 | GBP | 2024-05-31 | 2025-04-09 | filed | no | `frs-core:CurrentAssets` | total-exemption-full |
| current_assets | 1000 | GBP | 2024-05-31 | 2026-04-09 | filed | yes | `frs-core:CurrentAssets` | total-exemption-full |
| debtors | 1000 | GBP | 2024-05-31 | 2025-04-09 | filed | no | `frs-core:Debtors` | total-exemption-full |
| debtors | 1000 | GBP | 2024-05-31 | 2026-04-09 | filed | yes | `frs-core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1000 | GBP | 2024-05-31 | 2025-04-09 | filed | no | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1000 | GBP | 2024-05-31 | 2026-04-09 | filed | yes | `frs-core:Equity` | total-exemption-full |
| net_assets | 1000 | GBP | 2024-05-31 | 2026-04-09 | filed | yes | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 1000 | GBP | 2024-05-31 | 2025-04-09 | filed | no | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 1000 | GBP | 2024-05-31 | 2025-04-09 | filed | no | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 1000 | GBP | 2024-05-31 | 2026-04-09 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 1000 | GBP | 2024-05-31 | 2025-04-09 | filed | no | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 1000 | GBP | 2024-05-31 | 2026-04-09 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 0 | xbrli:pure | 2023-05-31 | 2024-04-06 | filed | no | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 0 | xbrli:pure | 2023-05-31 | 2025-04-09 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| current_assets | 1000 | GBP | 2023-05-31 | 2024-04-06 | filed | no | `frs-core:CurrentAssets` | total-exemption-full |
| current_assets | 1000 | GBP | 2023-05-31 | 2025-04-09 | filed | yes | `frs-core:CurrentAssets` | total-exemption-full |
| debtors | 1000 | GBP | 2023-05-31 | 2025-04-09 | filed | yes | `frs-core:Debtors` | total-exemption-full |
| debtors | 1000 | GBP | 2023-05-31 | 2024-04-06 | filed | no | `frs-core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1000 | GBP | 2023-05-31 | 2025-04-09 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1000 | GBP | 2023-05-31 | 2024-04-06 | filed | no | `frs-core:Equity` | total-exemption-full |
| net_assets | 1000 | GBP | 2023-05-31 | 2024-04-06 | filed | no | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 1000 | GBP | 2023-05-31 | 2025-04-09 | filed | yes | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 1000 | GBP | 2023-05-31 | 2024-04-06 | filed | no | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 1000 | GBP | 2023-05-31 | 2025-04-09 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 1000 | GBP | 2023-05-31 | 2025-04-09 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 1000 | GBP | 2023-05-31 | 2024-04-06 | filed | no | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 0 | xbrli:pure | 2022-05-31 | 2024-04-06 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| current_assets | 1000 | GBP | 2022-05-31 | 2024-04-06 | filed | yes | `frs-core:CurrentAssets` | total-exemption-full |
| debtors | 1000 | GBP | 2022-05-31 | 2024-04-06 | filed | yes | `frs-core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1000 | GBP | 2022-05-31 | 2024-04-06 | filed | yes | `frs-core:Equity` | total-exemption-full |
| net_assets | 1000 | GBP | 2022-05-31 | 2024-04-06 | filed | yes | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 1000 | GBP | 2022-05-31 | 2024-04-06 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 1000 | GBP | 2022-05-31 | 2024-04-06 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |

_No coverage facts for the latest run._

## EASY ENGINEERING SERVICES LTD (`gb:06024448`)

- registration: `06024448` (GB), status active, incorporated 2006-12-11
- classification: ['71129'] (sic_2007)
- records: 4 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 62 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 1 | iso4217:GBP | 2025-12-31 | 2026-09-16 | filed | yes | `pt:AverageNumberEmployeesDuringPeriod` | micro-entity |
| net_assets | -2319 | GBP | 2025-12-31 | 2026-09-16 | filed | yes | `pt:NetAssetsLiabilities` | micro-entity |
| net_current_assets | -1620 | GBP | 2025-12-31 | 2026-09-16 | filed | yes | `pt:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | -1619 | GBP | 2025-12-31 | 2026-09-16 | filed | yes | `pt:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | iso4217:GBP | 2024-12-31 | 2025-09-30 | filed | yes | `pt:AverageNumberEmployeesDuringPeriod` | micro-entity |
| net_assets | -1869 | GBP | 2024-12-31 | 2026-09-16 | filed | yes | `pt:NetAssetsLiabilities` | micro-entity |
| net_assets | -1869 | GBP | 2024-12-31 | 2025-09-30 | filed | no | `pt:NetAssetsLiabilities` | micro-entity |
| net_current_assets | -1080 | GBP | 2024-12-31 | 2025-09-30 | filed | yes | `pt:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | -1079 | GBP | 2024-12-31 | 2026-09-16 | filed | yes | `pt:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | -1079 | GBP | 2024-12-31 | 2025-09-30 | filed | no | `pt:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | iso4217:GBP | 2023-12-31 | 2024-08-30 | filed | yes | `pt:AverageNumberEmployeesDuringPeriod` | micro-entity |
| net_assets | -1388 | GBP | 2023-12-31 | 2024-08-30 | filed | no | `pt:NetAssetsLiabilities` | micro-entity |
| net_assets | -1388 | GBP | 2023-12-31 | 2025-09-30 | filed | yes | `pt:NetAssetsLiabilities` | micro-entity |
| net_current_assets | -480 | GBP | 2023-12-31 | 2024-08-30 | filed | yes | `pt:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | -478 | GBP | 2023-12-31 | 2024-08-30 | filed | no | `pt:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | -478 | GBP | 2023-12-31 | 2025-09-30 | filed | yes | `pt:TotalAssetsLessCurrentLiabilities` | micro-entity |
| net_assets | 592 | GBP | 2022-12-31 | 2024-08-30 | filed | yes | `pt:NetAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 2392 | GBP | 2022-12-31 | 2024-08-30 | filed | yes | `pt:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._

## NJPW LIMITED (`gb:06713200`)

- registration: `06713200` (GB), status active, incorporated 2008-10-01
- classification: ['62020'] (sic_2007)
- records: 1 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 43 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 1 | xbrli:pure | 2025-03-31 | 2025-10-20 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 13759 | GBP | 2025-03-31 | 2025-10-20 | filed | yes | `ns5:CashBankOnHand` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 11310 | GBP | 2025-03-31 | 2025-10-20 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity | 11311 | GBP | 2025-03-31 | 2025-10-20 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1 | GBP | 2025-03-31 | 2025-10-20 | filed | yes | `ns5:Equity` | total-exemption-full |
| net_current_assets | 11143 | GBP | 2025-03-31 | 2025-10-20 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 11311 | GBP | 2025-03-31 | 2025-10-20 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2024-03-31 | 2025-10-20 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2024-03-31 | 2024-12-23 | filed | no | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 45044 | GBP | 2024-03-31 | 2025-10-20 | filed | yes | `ns5:CashBankOnHand` | total-exemption-full |
| cash | 45044 | GBP | 2024-03-31 | 2024-12-23 | filed | no | `ns5:CashBankOnHand` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1 | GBP | 2024-03-31 | 2025-10-20 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1 | GBP | 2024-03-31 | 2024-12-23 | filed | no | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 43513 | GBP | 2024-03-31 | 2024-12-23 | filed | no | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 43513 | GBP | 2024-03-31 | 2025-10-20 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity | 43514 | GBP | 2024-03-31 | 2024-12-23 | filed | no | `ns5:Equity` | total-exemption-full |
| equity | 43514 | GBP | 2024-03-31 | 2025-10-20 | filed | yes | `ns5:Equity` | total-exemption-full |
| net_current_assets | 43246 | GBP | 2024-03-31 | 2025-10-20 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 43246 | GBP | 2024-03-31 | 2024-12-23 | filed | no | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 43514 | GBP | 2024-03-31 | 2025-10-20 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 43514 | GBP | 2024-03-31 | 2024-12-23 | filed | no | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees `{'OriginalRevisedDataDimension': 'Original'}` | 1 | xbrli:pure | 2023-03-31 | 2023-11-06 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2023-03-31 | 2024-12-23 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 57355 | GBP | 2023-03-31 | 2024-12-23 | filed | yes | `ns5:CashBankOnHand` | total-exemption-full |
| cash `{'OriginalRevisedDataDimension': 'Original'}` | 57355 | GBP | 2023-03-31 | 2023-11-06 | filed | yes | `ns5:CashBankOnHand` | total-exemption-full |
| equity `{'OriginalRevisedDataDimension': 'Original', 'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 55299 | GBP | 2023-03-31 | 2023-11-06 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1 | GBP | 2023-03-31 | 2024-12-23 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity | 55300 | GBP | 2023-03-31 | 2024-12-23 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 55299 | GBP | 2023-03-31 | 2024-12-23 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'OriginalRevisedDataDimension': 'Original'}` | 55300 | GBP | 2023-03-31 | 2023-11-06 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital', 'OriginalRevisedDataDimension': 'Original'}` | 1 | GBP | 2023-03-31 | 2023-11-06 | filed | yes | `ns5:Equity` | total-exemption-full |
| net_current_assets `{'OriginalRevisedDataDimension': 'Original'}` | 54899 | GBP | 2023-03-31 | 2023-11-06 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 54899 | GBP | 2023-03-31 | 2024-12-23 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 55300 | GBP | 2023-03-31 | 2024-12-23 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities `{'OriginalRevisedDataDimension': 'Original'}` | 55300 | GBP | 2023-03-31 | 2023-11-06 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees `{'OriginalRevisedDataDimension': 'Original'}` | 1 | xbrli:pure | 2022-03-31 | 2023-11-06 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash `{'OriginalRevisedDataDimension': 'Original'}` | 61759 | GBP | 2022-03-31 | 2023-11-06 | filed | yes | `ns5:CashBankOnHand` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital', 'OriginalRevisedDataDimension': 'Original'}` | 1 | GBP | 2022-03-31 | 2023-11-06 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'OriginalRevisedDataDimension': 'Original', 'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 57936 | GBP | 2022-03-31 | 2023-11-06 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'OriginalRevisedDataDimension': 'Original'}` | 57937 | GBP | 2022-03-31 | 2023-11-06 | filed | yes | `ns5:Equity` | total-exemption-full |
| net_current_assets `{'OriginalRevisedDataDimension': 'Original'}` | 57403 | GBP | 2022-03-31 | 2023-11-06 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities `{'OriginalRevisedDataDimension': 'Original'}` | 57937 | GBP | 2022-03-31 | 2023-11-06 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |

_No coverage facts for the latest run._

## COMPUTER WASTE LIMITED (`gb:07279932`)

- registration: `07279932` (GB), status active, incorporated 2010-06-10
- classification: ['62090'] (sic_2007)
- records: 2 officers, 1 beneficial owners, 0 ownership statements, 1 security interests, 47 filings, 1 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 10 | xbrli:pure | 2024-12-31 | 2025-12-27 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | unaudited-abridged |
| cash | 27845 | GBP | 2024-12-31 | 2025-12-27 | filed | yes | `core:CashBankOnHand` | unaudited-abridged |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 31664 | GBP | 2024-12-31 | 2025-12-27 | filed | yes | `core:Creditors` | unaudited-abridged |
| current_assets | 47677 | GBP | 2024-12-31 | 2025-12-27 | filed | yes | `core:CurrentAssets` | unaudited-abridged |
| debtors | 16157 | GBP | 2024-12-31 | 2025-12-27 | filed | yes | `core:Debtors` | unaudited-abridged |
| equity | 47926 | GBP | 2024-12-31 | 2025-12-27 | filed | yes | `core:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 2 | GBP | 2024-12-31 | 2025-12-27 | filed | yes | `core:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 47924 | GBP | 2024-12-31 | 2025-12-27 | filed | yes | `core:Equity` | unaudited-abridged |
| fixed_assets | 31913 | GBP | 2024-12-31 | 2025-12-27 | filed | yes | `core:FixedAssets` | unaudited-abridged |
| net_assets | 47926 | GBP | 2024-12-31 | 2025-12-27 | filed | yes | `core:NetAssetsLiabilities` | unaudited-abridged |
| net_current_assets | 16013 | GBP | 2024-12-31 | 2025-12-27 | filed | yes | `core:NetCurrentAssetsLiabilities` | unaudited-abridged |
| total_assets_less_current_liabilities | 47926 | GBP | 2024-12-31 | 2025-12-27 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | unaudited-abridged |
| average_employees | 10 | xbrli:pure | 2023-12-31 | 2025-12-27 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | unaudited-abridged |
| average_employees | 14 | xbrli:pure | 2023-12-31 | 2025-04-14 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | unaudited-abridged |
| cash | 9144 | GBP | 2023-12-31 | 2025-04-14 | filed | no | `core:CashBankOnHand` | unaudited-abridged |
| cash | 9144 | GBP | 2023-12-31 | 2025-12-27 | filed | yes | `core:CashBankOnHand` | unaudited-abridged |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 21450 | GBP | 2023-12-31 | 2025-04-14 | filed | yes | `core:Creditors` | unaudited-abridged |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 24418 | GBP | 2023-12-31 | 2025-04-14 | filed | no | `core:Creditors` | unaudited-abridged |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 36052 | GBP | 2023-12-31 | 2025-12-27 | filed | yes | `core:Creditors` | unaudited-abridged |
| current_assets | 24075 | GBP | 2023-12-31 | 2025-12-27 | filed | yes | `core:CurrentAssets` | unaudited-abridged |
| current_assets | 37579 | GBP | 2023-12-31 | 2025-04-14 | filed | no | `core:CurrentAssets` | unaudited-abridged |
| debtors | 24985 | GBP | 2023-12-31 | 2025-04-14 | filed | no | `core:Debtors` | unaudited-abridged |
| debtors | 11481 | GBP | 2023-12-31 | 2025-12-27 | filed | yes | `core:Debtors` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 33729 | GBP | 2023-12-31 | 2025-12-27 | filed | yes | `core:Equity` | unaudited-abridged |
| equity | 33730 | GBP | 2023-12-31 | 2025-04-14 | filed | no | `core:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 2 | GBP | 2023-12-31 | 2025-04-14 | filed | no | `core:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 33728 | GBP | 2023-12-31 | 2025-04-14 | filed | no | `core:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 2 | GBP | 2023-12-31 | 2025-12-27 | filed | yes | `core:Equity` | unaudited-abridged |
| equity | 33731 | GBP | 2023-12-31 | 2025-12-27 | filed | yes | `core:Equity` | unaudited-abridged |
| fixed_assets | 45708 | GBP | 2023-12-31 | 2025-04-14 | filed | no | `core:FixedAssets` | unaudited-abridged |
| fixed_assets | 45708 | GBP | 2023-12-31 | 2025-12-27 | filed | yes | `core:FixedAssets` | unaudited-abridged |
| net_assets | 33731 | GBP | 2023-12-31 | 2025-12-27 | filed | yes | `core:NetAssetsLiabilities` | unaudited-abridged |
| net_assets | 33730 | GBP | 2023-12-31 | 2025-04-14 | filed | no | `core:NetAssetsLiabilities` | unaudited-abridged |
| net_current_assets | 13161 | GBP | 2023-12-31 | 2025-04-14 | filed | no | `core:NetCurrentAssetsLiabilities` | unaudited-abridged |
| net_current_assets | -11977 | GBP | 2023-12-31 | 2025-12-27 | filed | yes | `core:NetCurrentAssetsLiabilities` | unaudited-abridged |
| total_assets_less_current_liabilities | 33731 | GBP | 2023-12-31 | 2025-12-27 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | unaudited-abridged |
| total_assets_less_current_liabilities | 58869 | GBP | 2023-12-31 | 2025-04-14 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | unaudited-abridged |
| average_employees | 14 | xbrli:pure | 2022-12-31 | 2025-04-14 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | unaudited-abridged |
| cash | 12400 | GBP | 2022-12-31 | 2025-04-14 | filed | yes | `core:CashBankOnHand` | unaudited-abridged |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 27000 | GBP | 2022-12-31 | 2025-04-14 | filed | yes | `core:Creditors` | unaudited-abridged |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 38159 | GBP | 2022-12-31 | 2025-04-14 | filed | yes | `core:Creditors` | unaudited-abridged |
| current_assets | 47174 | GBP | 2022-12-31 | 2025-04-14 | filed | yes | `core:CurrentAssets` | unaudited-abridged |
| debtors | 30899 | GBP | 2022-12-31 | 2025-04-14 | filed | yes | `core:Debtors` | unaudited-abridged |
| equity | 35460 | GBP | 2022-12-31 | 2025-04-14 | filed | yes | `core:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 35458 | GBP | 2022-12-31 | 2025-04-14 | filed | yes | `core:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 2 | GBP | 2022-12-31 | 2025-04-14 | filed | yes | `core:Equity` | unaudited-abridged |
| fixed_assets | 57134 | GBP | 2022-12-31 | 2025-04-14 | filed | yes | `core:FixedAssets` | unaudited-abridged |
| net_assets | 35460 | GBP | 2022-12-31 | 2025-04-14 | filed | yes | `core:NetAssetsLiabilities` | unaudited-abridged |
| net_current_assets | 9015 | GBP | 2022-12-31 | 2025-04-14 | filed | yes | `core:NetCurrentAssetsLiabilities` | unaudited-abridged |
| total_assets_less_current_liabilities | 66149 | GBP | 2022-12-31 | 2025-04-14 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | unaudited-abridged |

_No coverage facts for the latest run._

- event restatement @ 2025-12-27: `{"superseded_document_id": "gb:07279932:doc:TT2jnjTGHGQ86MUkLha8dKfLFdiXpTl9S2AD-T6O7KM", "restatements": [{"concept": "debtors", "period_end": "2023-12-31", "old_value": "24985.0000", "new_value": "1`

## 2TWENTY4 CONSULTING LTD (`gb:07755609`)

- registration: `07755609` (GB), status active, incorporated 2011-08-30
- classification: ['62020'] (sic_2007)
- records: 2 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 56 filings, 2 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 2 | iso4217:GBP | 2025-08-31 | 2026-01-28 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 22440 | GBP | 2025-08-31 | 2026-01-28 | filed | yes | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 29309 | GBP | 2025-08-31 | 2026-01-28 | filed | yes | `uk-core:Creditors` | micro-entity |
| current_assets | 900 | GBP | 2025-08-31 | 2026-01-28 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| equity | 1249 | GBP | 2025-08-31 | 2026-01-28 | filed | yes | `uk-core:Equity` | micro-entity |
| fixed_assets | 52098 | GBP | 2025-08-31 | 2026-01-28 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| net_assets | 1249 | GBP | 2025-08-31 | 2026-01-28 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 28409 | GBP | 2025-08-31 | 2026-01-28 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 23689 | GBP | 2025-08-31 | 2026-01-28 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 2 | xbrli:pure | 2024-08-31 | 2025-04-14 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | unaudited-abridged |
| average_employees | 3 | iso4217:GBP | 2024-08-31 | 2026-01-28 | filed | yes | `uk-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| cash | 191060 | GBP | 2024-08-31 | 2025-04-14 | filed | yes | `core:CashBankOnHand` | unaudited-abridged |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 30243 | GBP | 2024-08-31 | 2026-01-28 | filed | yes | `uk-core:Creditors` | micro-entity |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 30243 | GBP | 2024-08-31 | 2025-04-14 | filed | no | `core:Creditors` | unaudited-abridged |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 219912 | GBP | 2024-08-31 | 2026-01-28 | filed | yes | `uk-core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 219912 | GBP | 2024-08-31 | 2025-04-14 | filed | no | `core:Creditors` | unaudited-abridged |
| current_assets | 206900 | GBP | 2024-08-31 | 2025-04-14 | filed | no | `core:CurrentAssets` | unaudited-abridged |
| current_assets | 206900 | GBP | 2024-08-31 | 2026-01-28 | filed | yes | `uk-core:CurrentAssets` | micro-entity |
| debtors | 15840 | GBP | 2024-08-31 | 2025-04-14 | filed | yes | `core:Debtors` | unaudited-abridged |
| equity | 6745 | GBP | 2024-08-31 | 2025-04-14 | filed | no | `core:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 5545 | GBP | 2024-08-31 | 2025-04-14 | filed | yes | `core:Equity` | unaudited-abridged |
| equity | 6745 | GBP | 2024-08-31 | 2026-01-28 | filed | yes | `uk-core:Equity` | micro-entity |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1200 | GBP | 2024-08-31 | 2025-04-14 | filed | yes | `core:Equity` | unaudited-abridged |
| fixed_assets | 50000 | GBP | 2024-08-31 | 2026-01-28 | filed | yes | `uk-core:FixedAssets` | micro-entity |
| fixed_assets | 50000 | GBP | 2024-08-31 | 2025-04-14 | filed | no | `core:FixedAssets` | unaudited-abridged |
| net_assets | 6745 | GBP | 2024-08-31 | 2025-04-14 | filed | no | `core:NetAssetsLiabilities` | unaudited-abridged |
| net_assets | 6745 | GBP | 2024-08-31 | 2026-01-28 | filed | yes | `uk-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 13012 | GBP | 2024-08-31 | 2026-01-28 | filed | yes | `uk-core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | -13012 | GBP | 2024-08-31 | 2025-04-14 | filed | no | `core:NetCurrentAssetsLiabilities` | unaudited-abridged |
| total_assets_less_current_liabilities | 36988 | GBP | 2024-08-31 | 2025-04-14 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | unaudited-abridged |
| total_assets_less_current_liabilities | 36988 | GBP | 2024-08-31 | 2026-01-28 | filed | yes | `uk-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 2 | xbrli:pure | 2023-08-31 | 2025-04-14 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | unaudited-abridged |
| average_employees | 3 | xbrli:pure | 2023-08-31 | 2024-04-09 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | unaudited-abridged |
| cash | 560 | GBP | 2023-08-31 | 2025-04-14 | filed | yes | `core:CashBankOnHand` | unaudited-abridged |
| cash | 560 | GBP | 2023-08-31 | 2024-04-09 | filed | no | `core:CashBankOnHand` | unaudited-abridged |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 31363 | GBP | 2023-08-31 | 2024-04-09 | filed | no | `core:Creditors` | unaudited-abridged |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 31363 | GBP | 2023-08-31 | 2025-04-14 | filed | yes | `core:Creditors` | unaudited-abridged |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 17115 | GBP | 2023-08-31 | 2025-04-14 | filed | yes | `core:Creditors` | unaudited-abridged |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 17115 | GBP | 2023-08-31 | 2024-04-09 | filed | no | `core:Creditors` | unaudited-abridged |
| current_assets | 1760 | GBP | 2023-08-31 | 2024-04-09 | filed | no | `core:CurrentAssets` | unaudited-abridged |
| current_assets | 1760 | GBP | 2023-08-31 | 2025-04-14 | filed | yes | `core:CurrentAssets` | unaudited-abridged |
| debtors | 1200 | GBP | 2023-08-31 | 2025-04-14 | filed | yes | `core:Debtors` | unaudited-abridged |
| debtors | 1200 | GBP | 2023-08-31 | 2024-04-09 | filed | no | `core:Debtors` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 2082 | GBP | 2023-08-31 | 2025-04-14 | filed | yes | `core:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1200 | GBP | 2023-08-31 | 2024-04-09 | filed | no | `core:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1200 | GBP | 2023-08-31 | 2025-04-14 | filed | yes | `core:Equity` | unaudited-abridged |
| equity | 3282 | GBP | 2023-08-31 | 2025-04-14 | filed | yes | `core:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 2082 | GBP | 2023-08-31 | 2024-04-09 | filed | no | `core:Equity` | unaudited-abridged |
| equity | 3282 | GBP | 2023-08-31 | 2024-04-09 | filed | no | `core:Equity` | unaudited-abridged |
| fixed_assets | 50000 | GBP | 2023-08-31 | 2024-04-09 | filed | no | `core:FixedAssets` | unaudited-abridged |
| fixed_assets | 50000 | GBP | 2023-08-31 | 2025-04-14 | filed | yes | `core:FixedAssets` | unaudited-abridged |
| net_assets | 3282 | GBP | 2023-08-31 | 2024-04-09 | filed | no | `core:NetAssetsLiabilities` | unaudited-abridged |
| net_assets | 3282 | GBP | 2023-08-31 | 2025-04-14 | filed | yes | `core:NetAssetsLiabilities` | unaudited-abridged |
| net_current_assets | -15355 | GBP | 2023-08-31 | 2024-04-09 | filed | no | `core:NetCurrentAssetsLiabilities` | unaudited-abridged |
| net_current_assets | -15355 | GBP | 2023-08-31 | 2025-04-14 | filed | yes | `core:NetCurrentAssetsLiabilities` | unaudited-abridged |
| total_assets_less_current_liabilities | 34645 | GBP | 2023-08-31 | 2025-04-14 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | unaudited-abridged |
| total_assets_less_current_liabilities | 34645 | GBP | 2023-08-31 | 2024-04-09 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | unaudited-abridged |
| average_employees | 3 | xbrli:pure | 2022-08-31 | 2024-04-09 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | unaudited-abridged |
| cash | 46958 | GBP | 2022-08-31 | 2024-04-09 | filed | yes | `core:CashBankOnHand` | unaudited-abridged |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 35594 | GBP | 2022-08-31 | 2024-04-09 | filed | yes | `core:Creditors` | unaudited-abridged |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 91195 | GBP | 2022-08-31 | 2024-04-09 | filed | yes | `core:Creditors` | unaudited-abridged |
| current_assets | 77222 | GBP | 2022-08-31 | 2024-04-09 | filed | yes | `core:CurrentAssets` | unaudited-abridged |
| debtors | 30264 | GBP | 2022-08-31 | 2024-04-09 | filed | yes | `core:Debtors` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1200 | GBP | 2022-08-31 | 2024-04-09 | filed | yes | `core:Equity` | unaudited-abridged |
| equity | 433 | GBP | 2022-08-31 | 2024-04-09 | filed | yes | `core:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -767 | GBP | 2022-08-31 | 2024-04-09 | filed | yes | `core:Equity` | unaudited-abridged |
| fixed_assets | 50000 | GBP | 2022-08-31 | 2024-04-09 | filed | yes | `core:FixedAssets` | unaudited-abridged |
| net_assets | 433 | GBP | 2022-08-31 | 2024-04-09 | filed | yes | `core:NetAssetsLiabilities` | unaudited-abridged |
| net_current_assets | -13973 | GBP | 2022-08-31 | 2024-04-09 | filed | yes | `core:NetCurrentAssetsLiabilities` | unaudited-abridged |
| total_assets_less_current_liabilities | 36027 | GBP | 2022-08-31 | 2024-04-09 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | unaudited-abridged |

_No coverage facts for the latest run._

- event restatement @ 2025-04-14: `{"superseded_document_id": "gb:07755609:doc:bOei42CqAHiVQFTvbL995f_Hwb2cULHRDvtFlKKOthc", "restatements": [{"concept": "average_employees", "period_end": "2023-08-31", "old_value": "3.0000", "new_valu`
- event restatement @ 2026-01-28: `{"superseded_document_id": "gb:07755609:doc:Tqmmeui6L3C0ijvj7LwNkHlsdBiF9xnFba77z0QVuxc", "restatements": [{"concept": "net_current_assets", "period_end": "2024-08-31", "old_value": "-13012.0000", "ne`

## ENERGY SERVICE GP LTD (`gb:08209673`)

- registration: `08209673` (GB), status active, incorporated 2012-09-11
- classification: ['71122'] (sic_2007)
- records: 2 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 39 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 1 | xbrli:pure | 2025-09-30 | 2026-05-07 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | unaudited-abridged |
| cash | 14898 | GBP | 2025-09-30 | 2026-05-07 | filed | yes | `ns5:CashBankOnHand` | unaudited-abridged |
| current_assets | 15463 | GBP | 2025-09-30 | 2026-05-07 | filed | yes | `ns5:CurrentAssets` | unaudited-abridged |
| debtors | 565 | GBP | 2025-09-30 | 2026-05-07 | filed | yes | `ns5:Debtors` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 14040 | GBP | 2025-09-30 | 2026-05-07 | filed | yes | `ns5:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2025-09-30 | 2026-05-07 | filed | yes | `ns5:Equity` | unaudited-abridged |
| equity | 14140 | GBP | 2025-09-30 | 2026-05-07 | filed | yes | `ns5:Equity` | unaudited-abridged |
| net_assets | 14140 | GBP | 2025-09-30 | 2026-05-07 | filed | yes | `ns5:NetAssetsLiabilities` | unaudited-abridged |
| net_current_assets | 13397 | GBP | 2025-09-30 | 2026-05-07 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | unaudited-abridged |
| total_assets_less_current_liabilities | 14314 | GBP | 2025-09-30 | 2026-05-07 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | unaudited-abridged |
| average_employees | 1 | xbrli:pure | 2024-09-30 | 2024-12-05 | filed | no | `ns5:AverageNumberEmployeesDuringPeriod` | unaudited-abridged |
| average_employees | 1 | xbrli:pure | 2024-09-30 | 2026-05-07 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | unaudited-abridged |
| cash | 16949 | GBP | 2024-09-30 | 2026-05-07 | filed | yes | `ns5:CashBankOnHand` | unaudited-abridged |
| cash | 16949 | GBP | 2024-09-30 | 2024-12-05 | filed | no | `ns5:CashBankOnHand` | unaudited-abridged |
| current_assets | 17765 | GBP | 2024-09-30 | 2024-12-05 | filed | no | `ns5:CurrentAssets` | unaudited-abridged |
| current_assets | 17765 | GBP | 2024-09-30 | 2026-05-07 | filed | yes | `ns5:CurrentAssets` | unaudited-abridged |
| debtors | 816 | GBP | 2024-09-30 | 2024-12-05 | filed | no | `ns5:Debtors` | unaudited-abridged |
| debtors | 816 | GBP | 2024-09-30 | 2026-05-07 | filed | yes | `ns5:Debtors` | unaudited-abridged |
| equity | 19733 | GBP | 2024-09-30 | 2026-05-07 | filed | yes | `ns5:Equity` | unaudited-abridged |
| equity | 19733 | GBP | 2024-09-30 | 2024-12-05 | filed | no | `ns5:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 19633 | GBP | 2024-09-30 | 2024-12-05 | filed | no | `ns5:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 19633 | GBP | 2024-09-30 | 2026-05-07 | filed | yes | `ns5:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2024-09-30 | 2024-12-05 | filed | no | `ns5:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2024-09-30 | 2026-05-07 | filed | yes | `ns5:Equity` | unaudited-abridged |
| net_assets | 19733 | GBP | 2024-09-30 | 2024-12-05 | filed | no | `ns5:NetAssetsLiabilities` | unaudited-abridged |
| net_assets | 19733 | GBP | 2024-09-30 | 2026-05-07 | filed | yes | `ns5:NetAssetsLiabilities` | unaudited-abridged |
| net_current_assets | 18821 | GBP | 2024-09-30 | 2024-12-05 | filed | no | `ns5:NetCurrentAssetsLiabilities` | unaudited-abridged |
| net_current_assets | 18821 | GBP | 2024-09-30 | 2026-05-07 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | unaudited-abridged |
| total_assets_less_current_liabilities | 20042 | GBP | 2024-09-30 | 2026-05-07 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | unaudited-abridged |
| total_assets_less_current_liabilities | 20042 | GBP | 2024-09-30 | 2024-12-05 | filed | no | `ns5:TotalAssetsLessCurrentLiabilities` | unaudited-abridged |
| average_employees | 1 | xbrli:pure | 2023-09-30 | 2024-12-05 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | unaudited-abridged |
| average_employees | 1 | xbrli:pure | 2023-09-30 | 2024-04-02 | filed | no | `ns5:AverageNumberEmployeesDuringPeriod` | unaudited-abridged |
| cash | 22423 | GBP | 2023-09-30 | 2024-12-05 | filed | yes | `ns5:CashBankOnHand` | unaudited-abridged |
| cash | 22423 | GBP | 2023-09-30 | 2024-04-02 | filed | no | `ns5:CashBankOnHand` | unaudited-abridged |
| current_assets | 69756 | GBP | 2023-09-30 | 2024-04-02 | filed | no | `ns5:CurrentAssets` | unaudited-abridged |
| current_assets | 69756 | GBP | 2023-09-30 | 2024-12-05 | filed | yes | `ns5:CurrentAssets` | unaudited-abridged |
| debtors | 47333 | GBP | 2023-09-30 | 2024-04-02 | filed | no | `ns5:Debtors` | unaudited-abridged |
| debtors | 47333 | GBP | 2023-09-30 | 2024-12-05 | filed | yes | `ns5:Debtors` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2023-09-30 | 2024-04-02 | filed | no | `ns5:Equity` | unaudited-abridged |
| equity | 30648 | GBP | 2023-09-30 | 2024-04-02 | filed | no | `ns5:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2023-09-30 | 2024-12-05 | filed | yes | `ns5:Equity` | unaudited-abridged |
| equity | 30648 | GBP | 2023-09-30 | 2024-12-05 | filed | yes | `ns5:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 30548 | GBP | 2023-09-30 | 2024-04-02 | filed | no | `ns5:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 30548 | GBP | 2023-09-30 | 2024-12-05 | filed | yes | `ns5:Equity` | unaudited-abridged |
| net_assets | 30648 | GBP | 2023-09-30 | 2024-04-02 | filed | no | `ns5:NetAssetsLiabilities` | unaudited-abridged |
| net_assets | 30648 | GBP | 2023-09-30 | 2024-12-05 | filed | yes | `ns5:NetAssetsLiabilities` | unaudited-abridged |
| net_current_assets | 29330 | GBP | 2023-09-30 | 2024-04-02 | filed | no | `ns5:NetCurrentAssetsLiabilities` | unaudited-abridged |
| net_current_assets | 29330 | GBP | 2023-09-30 | 2024-12-05 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | unaudited-abridged |
| total_assets_less_current_liabilities | 30957 | GBP | 2023-09-30 | 2024-04-02 | filed | no | `ns5:TotalAssetsLessCurrentLiabilities` | unaudited-abridged |
| total_assets_less_current_liabilities | 30957 | GBP | 2023-09-30 | 2024-12-05 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | unaudited-abridged |
| average_employees | 1 | xbrli:pure | 2022-09-30 | 2024-04-02 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | unaudited-abridged |
| cash | 16432 | GBP | 2022-09-30 | 2024-04-02 | filed | yes | `ns5:CashBankOnHand` | unaudited-abridged |
| current_assets | 20608 | GBP | 2022-09-30 | 2024-04-02 | filed | yes | `ns5:CurrentAssets` | unaudited-abridged |
| debtors | 4176 | GBP | 2022-09-30 | 2024-04-02 | filed | yes | `ns5:Debtors` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 19811 | GBP | 2022-09-30 | 2024-04-02 | filed | yes | `ns5:Equity` | unaudited-abridged |
| equity | 19911 | GBP | 2022-09-30 | 2024-04-02 | filed | yes | `ns5:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2022-09-30 | 2024-04-02 | filed | yes | `ns5:Equity` | unaudited-abridged |
| net_assets | 19911 | GBP | 2022-09-30 | 2024-04-02 | filed | yes | `ns5:NetAssetsLiabilities` | unaudited-abridged |
| net_current_assets | 19455 | GBP | 2022-09-30 | 2024-04-02 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | unaudited-abridged |
| total_assets_less_current_liabilities | 20083 | GBP | 2022-09-30 | 2024-04-02 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | unaudited-abridged |

_No coverage facts for the latest run._

## MARK ALFORD DESIGN LIMITED (`gb:08672043`)

- registration: `08672043` (GB), status active, incorporated 2013-09-02
- classification: ['71111'] (sic_2007)
- records: 2 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 29 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 1 | xbrli:pure | 2025-08-31 | 2026-02-20 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 79085 | GBP | 2025-08-31 | 2026-02-20 | filed | yes | `frs-core:CashBankOnHand` | total-exemption-full |
| current_assets | 79085 | GBP | 2025-08-31 | 2026-02-20 | filed | yes | `frs-core:CurrentAssets` | total-exemption-full |
| debtors | 0 | GBP | 2025-08-31 | 2026-02-20 | filed | yes | `frs-core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 75744 | GBP | 2025-08-31 | 2026-02-20 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1 | GBP | 2025-08-31 | 2026-02-20 | filed | yes | `frs-core:Equity` | total-exemption-full |
| fixed_assets | 20330 | GBP | 2025-08-31 | 2026-02-20 | filed | yes | `frs-core:FixedAssets` | total-exemption-full |
| net_assets | 75745 | GBP | 2025-08-31 | 2026-02-20 | filed | yes | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 55415 | GBP | 2025-08-31 | 2026-02-20 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 75745 | GBP | 2025-08-31 | 2026-02-20 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2024-08-31 | 2026-02-20 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2024-08-31 | 2024-11-11 | filed | no | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 56602 | GBP | 2024-08-31 | 2026-02-20 | filed | yes | `frs-core:CashBankOnHand` | total-exemption-full |
| cash | 56602 | GBP | 2024-08-31 | 2024-11-11 | filed | no | `frs-core:CashBankOnHand` | total-exemption-full |
| current_assets | 62206 | GBP | 2024-08-31 | 2026-02-20 | filed | yes | `frs-core:CurrentAssets` | total-exemption-full |
| current_assets | 62206 | GBP | 2024-08-31 | 2024-11-11 | filed | no | `frs-core:CurrentAssets` | total-exemption-full |
| debtors | 5604 | GBP | 2024-08-31 | 2026-02-20 | filed | yes | `frs-core:Debtors` | total-exemption-full |
| debtors | 5604 | GBP | 2024-08-31 | 2024-11-11 | filed | no | `frs-core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1 | GBP | 2024-08-31 | 2024-11-11 | filed | no | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1 | GBP | 2024-08-31 | 2026-02-20 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 68142 | GBP | 2024-08-31 | 2024-11-11 | filed | no | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 68142 | GBP | 2024-08-31 | 2026-02-20 | filed | yes | `frs-core:Equity` | total-exemption-full |
| fixed_assets | 20815 | GBP | 2024-08-31 | 2026-02-20 | filed | yes | `frs-core:FixedAssets` | total-exemption-full |
| fixed_assets | 20815 | GBP | 2024-08-31 | 2024-11-11 | filed | no | `frs-core:FixedAssets` | total-exemption-full |
| net_assets | 68143 | GBP | 2024-08-31 | 2024-11-11 | filed | no | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 68143 | GBP | 2024-08-31 | 2026-02-20 | filed | yes | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 47328 | GBP | 2024-08-31 | 2024-11-11 | filed | no | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 47328 | GBP | 2024-08-31 | 2026-02-20 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 68143 | GBP | 2024-08-31 | 2024-11-11 | filed | no | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 68143 | GBP | 2024-08-31 | 2026-02-20 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2023-08-31 | 2024-11-11 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2023-08-31 | 2024-02-20 | filed | no | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 65988 | GBP | 2023-08-31 | 2024-11-11 | filed | yes | `frs-core:CashBankOnHand` | total-exemption-full |
| cash | 65988 | GBP | 2023-08-31 | 2024-02-20 | filed | no | `frs-core:CashBankOnHand` | total-exemption-full |
| current_assets | 67716 | GBP | 2023-08-31 | 2024-02-20 | filed | no | `frs-core:CurrentAssets` | total-exemption-full |
| current_assets | 67716 | GBP | 2023-08-31 | 2024-11-11 | filed | yes | `frs-core:CurrentAssets` | total-exemption-full |
| debtors | 1728 | GBP | 2023-08-31 | 2024-11-11 | filed | yes | `frs-core:Debtors` | total-exemption-full |
| debtors | 1728 | GBP | 2023-08-31 | 2024-02-20 | filed | no | `frs-core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 76084 | GBP | 2023-08-31 | 2024-02-20 | filed | no | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1 | GBP | 2023-08-31 | 2024-11-11 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1 | GBP | 2023-08-31 | 2024-02-20 | filed | no | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 76084 | GBP | 2023-08-31 | 2024-11-11 | filed | yes | `frs-core:Equity` | total-exemption-full |
| fixed_assets | 20624 | GBP | 2023-08-31 | 2024-02-20 | filed | no | `frs-core:FixedAssets` | total-exemption-full |
| fixed_assets | 20624 | GBP | 2023-08-31 | 2024-11-11 | filed | yes | `frs-core:FixedAssets` | total-exemption-full |
| net_assets | 76085 | GBP | 2023-08-31 | 2024-11-11 | filed | yes | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 76085 | GBP | 2023-08-31 | 2024-02-20 | filed | no | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 55461 | GBP | 2023-08-31 | 2024-02-20 | filed | no | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 55461 | GBP | 2023-08-31 | 2024-11-11 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 76085 | GBP | 2023-08-31 | 2024-11-11 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 76085 | GBP | 2023-08-31 | 2024-02-20 | filed | no | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2022-08-31 | 2024-02-20 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 86052 | GBP | 2022-08-31 | 2024-02-20 | filed | yes | `frs-core:CashBankOnHand` | total-exemption-full |
| current_assets | 89052 | GBP | 2022-08-31 | 2024-02-20 | filed | yes | `frs-core:CurrentAssets` | total-exemption-full |
| debtors | 3000 | GBP | 2022-08-31 | 2024-02-20 | filed | yes | `frs-core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 88681 | GBP | 2022-08-31 | 2024-02-20 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1 | GBP | 2022-08-31 | 2024-02-20 | filed | yes | `frs-core:Equity` | total-exemption-full |
| fixed_assets | 21253 | GBP | 2022-08-31 | 2024-02-20 | filed | yes | `frs-core:FixedAssets` | total-exemption-full |
| net_assets | 88682 | GBP | 2022-08-31 | 2024-02-20 | filed | yes | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 67429 | GBP | 2022-08-31 | 2024-02-20 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 88682 | GBP | 2022-08-31 | 2024-02-20 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |

_No coverage facts for the latest run._
