# Ingest spot-check

- database: `data/engine.db`
- latest run: `20261223T082628Z-4323da6e`
- companies in store: 81000; sampled: 10 (deterministic stride)

Every figure below is a filed observation citing its source document's period end and filed date; `current = no` marks superseded observations retained for the restatement record.

## WEST YORKSHIRE SOCIETY OF ARCHITECTS (`gb:00021805`)

- registration: `00021805` (GB), status active, incorporated 1885-11-14
- classification: ['71111'] (sic_2007)
- records: 23 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 136 filings, 0 events, 3 source documents

_No figures persisted for this company._

_No coverage facts for the latest run._

## SELLERDECK LIMITED (`gb:03221222`)

- registration: `03221222` (GB), status active, incorporated 1996-07-05
- classification: ['62012', '62020', '62030', '62090'] (sic_2007)
- records: 28 officers, 4 beneficial owners, 0 ownership statements, 4 security interests, 197 filings, 0 events, 3 source documents

_No figures persisted for this company._

_No coverage facts for the latest run._

## G.C.D. ENTERPRISES LIMITED (`gb:04124552`)

- registration: `04124552` (GB), status active, incorporated 2000-12-13
- classification: ['62020', '90020'] (sic_2007)
- records: 5 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 73 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 2 | xbrli:pure | 2025-10-31 | 2026-07-29 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 53261 | GBP | 2025-10-31 | 2026-07-29 | filed | yes | `frs-core:CashBankOnHand` | total-exemption-full |
| current_assets | 75526 | GBP | 2025-10-31 | 2026-07-29 | filed | yes | `frs-core:CurrentAssets` | total-exemption-full |
| debtors | 22265 | GBP | 2025-10-31 | 2026-07-29 | filed | yes | `frs-core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -13007 | GBP | 2025-10-31 | 2026-07-29 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 2 | GBP | 2025-10-31 | 2026-07-29 | filed | yes | `frs-core:Equity` | total-exemption-full |
| fixed_assets | 15465 | GBP | 2025-10-31 | 2026-07-29 | filed | yes | `frs-core:FixedAssets` | total-exemption-full |
| net_assets | -13005 | GBP | 2025-10-31 | 2026-07-29 | filed | yes | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | -22079 | GBP | 2025-10-31 | 2026-07-29 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | -6614 | GBP | 2025-10-31 | 2026-07-29 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2024-10-31 | 2025-07-30 | filed | no | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2024-10-31 | 2026-07-29 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 187108 | GBP | 2024-10-31 | 2026-07-29 | filed | yes | `frs-core:CashBankOnHand` | total-exemption-full |
| cash | 187108 | GBP | 2024-10-31 | 2025-07-30 | filed | no | `frs-core:CashBankOnHand` | total-exemption-full |
| current_assets | 257540 | GBP | 2024-10-31 | 2026-07-29 | filed | yes | `frs-core:CurrentAssets` | total-exemption-full |
| current_assets | 257540 | GBP | 2024-10-31 | 2025-07-30 | filed | no | `frs-core:CurrentAssets` | total-exemption-full |
| debtors | 70432 | GBP | 2024-10-31 | 2025-07-30 | filed | no | `frs-core:Debtors` | total-exemption-full |
| debtors | 70432 | GBP | 2024-10-31 | 2026-07-29 | filed | yes | `frs-core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 31538 | GBP | 2024-10-31 | 2026-07-29 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 2 | GBP | 2024-10-31 | 2025-07-30 | filed | no | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 31538 | GBP | 2024-10-31 | 2025-07-30 | filed | no | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 2 | GBP | 2024-10-31 | 2026-07-29 | filed | yes | `frs-core:Equity` | total-exemption-full |
| fixed_assets | 29548 | GBP | 2024-10-31 | 2025-07-30 | filed | no | `frs-core:FixedAssets` | total-exemption-full |
| fixed_assets | 29548 | GBP | 2024-10-31 | 2026-07-29 | filed | yes | `frs-core:FixedAssets` | total-exemption-full |
| net_assets | 31540 | GBP | 2024-10-31 | 2026-07-29 | filed | yes | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 31540 | GBP | 2024-10-31 | 2025-07-30 | filed | no | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 24655 | GBP | 2024-10-31 | 2026-07-29 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 24655 | GBP | 2024-10-31 | 2025-07-30 | filed | no | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 54203 | GBP | 2024-10-31 | 2025-07-30 | filed | no | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 54203 | GBP | 2024-10-31 | 2026-07-29 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2023-10-31 | 2025-07-30 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2023-10-31 | 2024-07-31 | filed | no | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 54105 | GBP | 2023-10-31 | 2024-07-31 | filed | no | `frs-core:CashBankOnHand` | total-exemption-full |
| cash | 54105 | GBP | 2023-10-31 | 2025-07-30 | filed | yes | `frs-core:CashBankOnHand` | total-exemption-full |
| current_assets | 246859 | GBP | 2023-10-31 | 2025-07-30 | filed | yes | `frs-core:CurrentAssets` | total-exemption-full |
| current_assets | 246859 | GBP | 2023-10-31 | 2024-07-31 | filed | no | `frs-core:CurrentAssets` | total-exemption-full |
| debtors | 192754 | GBP | 2023-10-31 | 2025-07-30 | filed | yes | `frs-core:Debtors` | total-exemption-full |
| debtors | 192754 | GBP | 2023-10-31 | 2024-07-31 | filed | no | `frs-core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 2 | GBP | 2023-10-31 | 2025-07-30 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 43501 | GBP | 2023-10-31 | 2024-07-31 | filed | no | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 43501 | GBP | 2023-10-31 | 2025-07-30 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 2 | GBP | 2023-10-31 | 2024-07-31 | filed | no | `frs-core:Equity` | total-exemption-full |
| fixed_assets | 46425 | GBP | 2023-10-31 | 2025-07-30 | filed | yes | `frs-core:FixedAssets` | total-exemption-full |
| fixed_assets | 46425 | GBP | 2023-10-31 | 2024-07-31 | filed | no | `frs-core:FixedAssets` | total-exemption-full |
| net_assets | 43503 | GBP | 2023-10-31 | 2025-07-30 | filed | yes | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 43503 | GBP | 2023-10-31 | 2024-07-31 | filed | no | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 39764 | GBP | 2023-10-31 | 2024-07-31 | filed | no | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 39764 | GBP | 2023-10-31 | 2025-07-30 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 86189 | GBP | 2023-10-31 | 2025-07-30 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 86189 | GBP | 2023-10-31 | 2024-07-31 | filed | no | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2022-10-31 | 2024-07-31 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 85928 | GBP | 2022-10-31 | 2024-07-31 | filed | yes | `frs-core:CashBankOnHand` | total-exemption-full |
| current_assets | 140242 | GBP | 2022-10-31 | 2024-07-31 | filed | yes | `frs-core:CurrentAssets` | total-exemption-full |
| debtors | 54314 | GBP | 2022-10-31 | 2024-07-31 | filed | yes | `frs-core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 2 | GBP | 2022-10-31 | 2024-07-31 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -6756 | GBP | 2022-10-31 | 2024-07-31 | filed | yes | `frs-core:Equity` | total-exemption-full |
| fixed_assets | 54392 | GBP | 2022-10-31 | 2024-07-31 | filed | yes | `frs-core:FixedAssets` | total-exemption-full |
| net_assets | -6754 | GBP | 2022-10-31 | 2024-07-31 | filed | yes | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | -12920 | GBP | 2022-10-31 | 2024-07-31 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 41472 | GBP | 2022-10-31 | 2024-07-31 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |

_No coverage facts for the latest run._

## HLMAD LIMITED (`gb:05047778`)

- registration: `05047778` (GB), status active, incorporated 2004-02-18
- classification: ['71111'] (sic_2007)
- records: 24 officers, 1 beneficial owners, 2 ownership statements, 5 security interests, 164 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 215 | xbrli:pure | 2025-03-31 | 2025-12-15 | filed | yes | `d:AverageNumberEmployeesDuringPeriod` | full |
| cash | 895272 | GBP | 2025-03-31 | 2025-12-15 | filed | yes | `d:CashBankOnHand` | full |
| creditors_after_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'Non-currentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 47813 | GBP | 2025-03-31 | 2025-12-15 | filed | yes | `d:Creditors` | full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 5720437 | GBP | 2025-03-31 | 2025-12-15 | filed | yes | `d:Creditors` | full |
| current_assets | 7324041 | GBP | 2025-03-31 | 2025-12-15 | filed | yes | `d:CurrentAssets` | full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments'}` | 6428769 | GBP | 2025-03-31 | 2025-12-15 | filed | yes | `d:Debtors` | full |
| equity | 2058342 | GBP | 2025-03-31 | 2025-12-15 | filed | yes | `d:Equity` | full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 140000 | GBP | 2025-03-31 | 2025-12-15 | filed | yes | `d:Equity` | full |
| equity `{'EquityClassesDimension': 'CapitalRedemptionReserve'}` | 60000 | GBP | 2025-03-31 | 2025-12-15 | filed | yes | `d:Equity` | full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 1858342 | GBP | 2025-03-31 | 2025-12-15 | filed | yes | `d:Equity` | full |
| gross_profit | 7057206 | GBP | 2025-03-31 | 2025-12-15 | filed | yes | `d:GrossProfitLoss` | full |
| net_assets | 2058342 | GBP | 2025-03-31 | 2025-12-15 | filed | yes | `d:NetAssetsLiabilities` | full |
| net_current_assets | 1603604 | GBP | 2025-03-31 | 2025-12-15 | filed | yes | `d:NetCurrentAssetsLiabilities` | full |
| operating_profit | 972619 | GBP | 2025-03-31 | 2025-12-15 | filed | yes | `d:OperatingProfitLoss` | full |
| profit_before_tax | 1019990 | GBP | 2025-03-31 | 2025-12-15 | filed | yes | `d:ProfitLossOnOrdinaryActivitiesBeforeTax` | full |
| profit_for_period `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 933939 | GBP | 2025-03-31 | 2025-12-15 | filed | yes | `d:ProfitLoss` | full |
| revenue | 19649780 | GBP | 2025-03-31 | 2025-12-15 | filed | yes | `d:TurnoverRevenue` | full |
| staff_costs | 10017264 | GBP | 2025-03-31 | 2025-12-15 | filed | yes | `d:StaffCostsEmployeeBenefitsExpense` | full |
| tax_charge | 86051 | GBP | 2025-03-31 | 2025-12-15 | filed | yes | `d:TaxTaxCreditOnProfitOrLossOnOrdinaryActivities` | full |
| total_assets_less_current_liabilities | 2194635 | GBP | 2025-03-31 | 2025-12-15 | filed | yes | `d:TotalAssetsLessCurrentLiabilities` | full |
| average_employees | 205 | xbrli:pure | 2024-03-31 | 2025-12-15 | filed | yes | `d:AverageNumberEmployeesDuringPeriod` | full |
| average_employees | 205 | xbrli:pure | 2024-03-31 | 2024-12-23 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | full |
| cash | 662293 | GBP | 2024-03-31 | 2024-12-23 | filed | no | `core:CashBankOnHand` | full |
| cash | 662293 | GBP | 2024-03-31 | 2025-12-15 | filed | yes | `d:CashBankOnHand` | full |
| creditors_after_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'Non-currentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 0 | GBP | 2024-03-31 | 2025-12-15 | filed | yes | `d:Creditors` | full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 5236517 | GBP | 2024-03-31 | 2024-12-23 | filed | no | `core:Creditors` | full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 5236517 | GBP | 2024-03-31 | 2025-12-15 | filed | yes | `d:Creditors` | full |
| current_assets | 6456106 | GBP | 2024-03-31 | 2024-12-23 | filed | no | `core:CurrentAssets` | full |
| current_assets | 6456106 | GBP | 2024-03-31 | 2025-12-15 | filed | yes | `d:CurrentAssets` | full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments'}` | 5793813 | GBP | 2024-03-31 | 2025-12-15 | filed | yes | `d:Debtors` | full |
| debtors | 5793813 | GBP | 2024-03-31 | 2024-12-23 | filed | yes | `core:Debtors` | full |
| equity | 1649403 | GBP | 2024-03-31 | 2025-12-15 | filed | yes | `d:Equity` | full |
| equity | 1649403 | GBP | 2024-03-31 | 2024-12-23 | filed | no | `core:Equity` | full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 140000 | GBP | 2024-03-31 | 2025-12-15 | filed | yes | `d:Equity` | full |
| equity `{'EquityClassesDimension': 'CapitalRedemptionReserve'}` | 60000 | GBP | 2024-03-31 | 2024-12-23 | filed | no | `core:Equity` | full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 140000 | GBP | 2024-03-31 | 2024-12-23 | filed | no | `core:Equity` | full |
| equity `{'EquityClassesDimension': 'CapitalRedemptionReserve'}` | 60000 | GBP | 2024-03-31 | 2025-12-15 | filed | yes | `d:Equity` | full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 1449403 | GBP | 2024-03-31 | 2025-12-15 | filed | yes | `d:Equity` | full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 1449403 | GBP | 2024-03-31 | 2024-12-23 | filed | no | `core:Equity` | full |
| gross_profit | 6330302 | GBP | 2024-03-31 | 2025-12-15 | filed | yes | `d:GrossProfitLoss` | full |
| net_assets | 1649403 | GBP | 2024-03-31 | 2024-12-23 | filed | no | `core:NetAssetsLiabilities` | full |
| net_assets | 1649403 | GBP | 2024-03-31 | 2025-12-15 | filed | yes | `d:NetAssetsLiabilities` | full |
| net_current_assets | 1219589 | GBP | 2024-03-31 | 2024-12-23 | filed | no | `core:NetCurrentAssetsLiabilities` | full |
| net_current_assets | 1219589 | GBP | 2024-03-31 | 2025-12-15 | filed | yes | `d:NetCurrentAssetsLiabilities` | full |
| operating_profit | 492683 | GBP | 2024-03-31 | 2025-12-15 | filed | yes | `d:OperatingProfitLoss` | full |
| profit_before_tax | 565680 | GBP | 2024-03-31 | 2024-12-23 | filed | no | `core:ProfitLossOnOrdinaryActivitiesBeforeTax` | full |
| profit_before_tax | 565680 | GBP | 2024-03-31 | 2025-12-15 | filed | yes | `d:ProfitLossOnOrdinaryActivitiesBeforeTax` | full |
| profit_for_period | 496397 | GBP | 2024-03-31 | 2024-12-23 | filed | yes | `core:ProfitLoss` | full |
| profit_for_period `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 496397 | GBP | 2024-03-31 | 2025-12-15 | filed | yes | `d:ProfitLoss` | full |
| profit_for_period `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 496397 | GBP | 2024-03-31 | 2024-12-23 | filed | no | `core:ProfitLoss` | full |
| revenue | 17110580 | GBP | 2024-03-31 | 2025-12-15 | filed | yes | `d:TurnoverRevenue` | full |
| staff_costs | 9340133 | GBP | 2024-03-31 | 2025-12-15 | filed | yes | `d:StaffCostsEmployeeBenefitsExpense` | full |
| staff_costs | 9340133 | GBP | 2024-03-31 | 2024-12-23 | filed | no | `core:StaffCostsEmployeeBenefitsExpense` | full |
| tax_charge | 69283 | GBP | 2024-03-31 | 2024-12-23 | filed | no | `core:TaxTaxCreditOnProfitOrLossOnOrdinaryActivities` | full |
| tax_charge | 69283 | GBP | 2024-03-31 | 2025-12-15 | filed | yes | `d:TaxTaxCreditOnProfitOrLossOnOrdinaryActivities` | full |
| total_assets_less_current_liabilities | 1722466 | GBP | 2024-03-31 | 2025-12-15 | filed | yes | `d:TotalAssetsLessCurrentLiabilities` | full |
| total_assets_less_current_liabilities | 1722466 | GBP | 2024-03-31 | 2024-12-23 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 1163006 | GBP | 2023-04-01 | 2025-12-15 | filed | yes | `d:Equity` | full |
| average_employees | 218 | xbrli:pure | 2023-03-31 | 2024-12-23 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | full |
| average_employees | 218 | xbrli:pure | 2023-03-31 | 2023-12-22 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | full |
| cash | 579141 | GBP | 2023-03-31 | 2024-12-23 | filed | yes | `core:CashBankOnHand` | full |
| cash | 579141 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `core:CashBankOnHand` | full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 4848300 | GBP | 2023-03-31 | 2024-12-23 | filed | yes | `core:Creditors` | full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 4848300 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `core:Creditors` | full |
| current_assets | 5796358 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `core:CurrentAssets` | full |
| current_assets | 5796358 | GBP | 2023-03-31 | 2024-12-23 | filed | yes | `core:CurrentAssets` | full |
| debtors | 5217217 | GBP | 2023-03-31 | 2024-12-23 | filed | yes | `core:Debtors` | full |
| debtors | 5217217 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `core:Debtors` | full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 1163006 | GBP | 2023-03-31 | 2024-12-23 | filed | yes | `core:Equity` | full |
| equity `{'EquityClassesDimension': 'CapitalRedemptionReserve'}` | 60000 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `core:Equity` | full |
| equity `{'EquityClassesDimension': 'CapitalRedemptionReserve'}` | 60000 | GBP | 2023-03-31 | 2024-12-23 | filed | yes | `core:Equity` | full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 140000 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `core:Equity` | full |
| equity | 1363006 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `core:Equity` | full |
| equity | 1363006 | GBP | 2023-03-31 | 2024-12-23 | filed | yes | `core:Equity` | full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 140000 | GBP | 2023-03-31 | 2024-12-23 | filed | yes | `core:Equity` | full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 1163006 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `core:Equity` | full |
| net_assets | 1363006 | GBP | 2023-03-31 | 2024-12-23 | filed | yes | `core:NetAssetsLiabilities` | full |
| net_assets | 1363006 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `core:NetAssetsLiabilities` | full |
| net_current_assets | 948058 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `core:NetCurrentAssetsLiabilities` | full |
| net_current_assets | 948058 | GBP | 2023-03-31 | 2024-12-23 | filed | yes | `core:NetCurrentAssetsLiabilities` | full |
| profit_before_tax | 1205944 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `core:ProfitLossOnOrdinaryActivitiesBeforeTax` | full |
| profit_before_tax | 1205944 | GBP | 2023-03-31 | 2024-12-23 | filed | yes | `core:ProfitLossOnOrdinaryActivitiesBeforeTax` | full |
| profit_for_period | 1078174 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `core:ProfitLoss` | full |
| profit_for_period `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 1078174 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `core:ProfitLoss` | full |
| profit_for_period | 1078174 | GBP | 2023-03-31 | 2024-12-23 | filed | yes | `core:ProfitLoss` | full |
| profit_for_period `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 1078174 | GBP | 2023-03-31 | 2024-12-23 | filed | yes | `core:ProfitLoss` | full |
| staff_costs | 9718701 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `core:StaffCostsEmployeeBenefitsExpense` | full |
| staff_costs | 9718701 | GBP | 2023-03-31 | 2024-12-23 | filed | yes | `core:StaffCostsEmployeeBenefitsExpense` | full |
| tax_charge | 127770 | GBP | 2023-03-31 | 2024-12-23 | filed | yes | `core:TaxTaxCreditOnProfitOrLossOnOrdinaryActivities` | full |
| tax_charge | 127770 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `core:TaxTaxCreditOnProfitOrLossOnOrdinaryActivities` | full |
| total_assets_less_current_liabilities | 1415979 | GBP | 2023-03-31 | 2024-12-23 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | full |
| total_assets_less_current_liabilities | 1415979 | GBP | 2023-03-31 | 2023-12-22 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | full |
| average_employees | 179 | xbrli:pure | 2022-03-31 | 2023-12-22 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | full |
| cash | 805488 | GBP | 2022-03-31 | 2023-12-22 | filed | yes | `core:CashBankOnHand` | full |
| creditors_within_one_year `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 4446968 | GBP | 2022-03-31 | 2023-12-22 | filed | yes | `core:Creditors` | full |
| current_assets | 6084926 | GBP | 2022-03-31 | 2023-12-22 | filed | yes | `core:CurrentAssets` | full |
| debtors | 5279438 | GBP | 2022-03-31 | 2023-12-22 | filed | yes | `core:Debtors` | full |
| equity | 1964832 | GBP | 2022-03-31 | 2023-12-22 | filed | no | `core:Equity` | full |
| equity `{'EquityClassesDimension': 'CapitalRedemptionReserve'}` | 60000 | GBP | 2022-03-31 | 2023-12-22 | filed | no | `core:Equity` | full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 1764832 | GBP | 2022-03-31 | 2023-12-22 | filed | no | `core:Equity` | full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 140000 | GBP | 2022-03-31 | 2024-12-23 | filed | yes | `core:Equity` | full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 140000 | GBP | 2022-03-31 | 2023-12-22 | filed | no | `core:Equity` | full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 1764832 | GBP | 2022-03-31 | 2024-12-23 | filed | yes | `core:Equity` | full |
| equity `{'EquityClassesDimension': 'CapitalRedemptionReserve'}` | 60000 | GBP | 2022-03-31 | 2024-12-23 | filed | yes | `core:Equity` | full |
| equity | 1964832 | GBP | 2022-03-31 | 2024-12-23 | filed | yes | `core:Equity` | full |
| net_assets | 1964832 | GBP | 2022-03-31 | 2023-12-22 | filed | yes | `core:NetAssetsLiabilities` | full |
| net_current_assets | 1637958 | GBP | 2022-03-31 | 2023-12-22 | filed | yes | `core:NetCurrentAssetsLiabilities` | full |
| profit_before_tax | 1522653 | GBP | 2022-03-31 | 2023-12-22 | filed | yes | `core:ProfitLossOnOrdinaryActivitiesBeforeTax` | full |
| profit_for_period | 1489775 | GBP | 2022-03-31 | 2023-12-22 | filed | yes | `core:ProfitLoss` | full |
| profit_for_period `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 1489775 | GBP | 2022-03-31 | 2023-12-22 | filed | yes | `core:ProfitLoss` | full |
| staff_costs | 7624102 | GBP | 2022-03-31 | 2023-12-22 | filed | yes | `core:StaffCostsEmployeeBenefitsExpense` | full |
| tax_charge | 32878 | GBP | 2022-03-31 | 2023-12-22 | filed | yes | `core:TaxTaxCreditOnProfitOrLossOnOrdinaryActivities` | full |
| total_assets_less_current_liabilities | 1979866 | GBP | 2022-03-31 | 2023-12-22 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | full |
| equity | 1595057 | GBP | 2021-03-31 | 2023-12-22 | filed | yes | `core:Equity` | full |
| equity `{'EquityClassesDimension': 'CapitalRedemptionReserve'}` | 60000 | GBP | 2021-03-31 | 2023-12-22 | filed | yes | `core:Equity` | full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 140000 | GBP | 2021-03-31 | 2023-12-22 | filed | yes | `core:Equity` | full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 1395057 | GBP | 2021-03-31 | 2023-12-22 | filed | yes | `core:Equity` | full |

_No coverage facts for the latest run._

## HADWEBUTKNOWN LIMITED (`gb:05931356`)

- registration: `05931356` (GB), status active, incorporated 2006-09-11
- classification: ['55209', '62020', '85590'] (sic_2007)
- records: 6 officers, 3 beneficial owners, 0 ownership statements, 0 security interests, 65 filings, 2 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 0 | xbrli:pure | 2025-03-31 | 2025-08-12 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | -6800 | GBP | 2025-03-31 | 2025-08-12 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 21000 | GBP | 2025-03-31 | 2025-08-12 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 305571 | GBP | 2025-03-31 | 2025-08-12 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 92389 | GBP | 2025-03-31 | 2025-08-12 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 39956 | GBP | 2025-03-31 | 2025-08-12 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 39956 | GBP | 2025-03-31 | 2025-08-12 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | -202217 | GBP | 2025-03-31 | 2025-08-12 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses', 'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | -202218 | GBP | 2025-03-31 | 2025-08-12 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'SharePremium', 'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | 1 | GBP | 2025-03-31 | 2025-08-12 | filed | yes | `core:Equity` | total-exemption-full |
| net_assets | -202217 | GBP | 2025-03-31 | 2025-08-12 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | -213182 | GBP | 2025-03-31 | 2025-08-12 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | -181217 | GBP | 2025-03-31 | 2025-08-12 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 0 | xbrli:pure | 2024-03-31 | 2025-08-12 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2024-03-31 | 2024-05-03 | filed | no | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | -11437 | GBP | 2024-03-31 | 2025-08-12 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 21000 | GBP | 2024-03-31 | 2025-08-12 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 228147 | GBP | 2024-03-31 | 2025-08-12 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 20578 | GBP | 2024-03-31 | 2025-08-12 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| current_assets | 32015 | GBP | 2024-03-31 | 2024-05-03 | filed | no | `frs-core:CurrentAssets` | total-exemption-full |
| debtors | 11237 | GBP | 2024-03-31 | 2025-08-12 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 11237 | GBP | 2024-03-31 | 2025-08-12 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors | 11237 | GBP | 2024-03-31 | 2024-05-03 | filed | no | `frs-core:Debtors` | total-exemption-full |
| equity `{'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | -198747 | GBP | 2024-03-31 | 2025-08-12 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'SharePremium', 'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | 1 | GBP | 2024-03-31 | 2025-08-12 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses', 'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount'}` | -198748 | GBP | 2024-03-31 | 2025-08-12 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -198745 | GBP | 2024-03-31 | 2024-05-03 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 21001 | GBP | 2024-03-31 | 2024-05-03 | filed | yes | `frs-core:Equity` | total-exemption-full |
| fixed_assets | 29822 | GBP | 2024-03-31 | 2024-05-03 | filed | yes | `frs-core:FixedAssets` | total-exemption-full |
| net_assets | -177744 | GBP | 2024-03-31 | 2024-05-03 | filed | no | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | -198747 | GBP | 2024-03-31 | 2025-08-12 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | -107566 | GBP | 2024-03-31 | 2024-05-03 | filed | no | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | -207569 | GBP | 2024-03-31 | 2025-08-12 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | -177747 | GBP | 2024-03-31 | 2025-08-12 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | -77744 | GBP | 2024-03-31 | 2024-05-03 | filed | no | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2023-03-31 | 2024-05-03 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2023-03-31 | 2023-08-01 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | unaudited-abridged |
| cash | -5028 | GBP | 2023-03-31 | 2023-08-01 | filed | yes | `core:CashBankOnHand` | unaudited-abridged |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 115702 | GBP | 2023-03-31 | 2023-08-01 | filed | yes | `core:Creditors` | unaudited-abridged |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 89561 | GBP | 2023-03-31 | 2023-08-01 | filed | yes | `core:Creditors` | unaudited-abridged |
| current_assets | 45801 | GBP | 2023-03-31 | 2024-05-03 | filed | yes | `frs-core:CurrentAssets` | total-exemption-full |
| current_assets | 42092 | GBP | 2023-03-31 | 2023-08-01 | filed | no | `core:CurrentAssets` | unaudited-abridged |
| debtors | 11300 | GBP | 2023-03-31 | 2023-08-01 | filed | no | `core:Debtors` | unaudited-abridged |
| debtors | 6391 | GBP | 2023-03-31 | 2024-05-03 | filed | yes | `frs-core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -148374 | GBP | 2023-03-31 | 2023-08-01 | filed | no | `core:Equity` | unaudited-abridged |
| equity | -148373 | GBP | 2023-03-31 | 2023-08-01 | filed | yes | `core:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -148373 | GBP | 2023-03-31 | 2024-05-03 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1 | GBP | 2023-03-31 | 2024-05-03 | filed | yes | `frs-core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1 | GBP | 2023-03-31 | 2023-08-01 | filed | no | `core:Equity` | unaudited-abridged |
| fixed_assets | 14798 | GBP | 2023-03-31 | 2024-05-03 | filed | yes | `frs-core:FixedAssets` | total-exemption-full |
| net_assets | -148373 | GBP | 2023-03-31 | 2023-08-01 | filed | no | `core:NetAssetsLiabilities` | unaudited-abridged |
| net_assets | -148372 | GBP | 2023-03-31 | 2024-05-03 | filed | yes | `frs-core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | -134953 | GBP | 2023-03-31 | 2024-05-03 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | -47469 | GBP | 2023-03-31 | 2023-08-01 | filed | no | `core:NetCurrentAssetsLiabilities` | unaudited-abridged |
| total_assets_less_current_liabilities | -32671 | GBP | 2023-03-31 | 2023-08-01 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | unaudited-abridged |
| total_assets_less_current_liabilities | -120155 | GBP | 2023-03-31 | 2024-05-03 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2022-03-31 | 2023-08-01 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | unaudited-abridged |
| cash | 2167 | GBP | 2022-03-31 | 2023-08-01 | filed | yes | `core:CashBankOnHand` | unaudited-abridged |
| creditors_after_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'AfterOneYear'}` | 89227 | GBP | 2022-03-31 | 2023-08-01 | filed | yes | `core:Creditors` | unaudited-abridged |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 37159 | GBP | 2022-03-31 | 2023-08-01 | filed | yes | `core:Creditors` | unaudited-abridged |
| current_assets | 44847 | GBP | 2022-03-31 | 2023-08-01 | filed | yes | `core:CurrentAssets` | unaudited-abridged |
| debtors | 17597 | GBP | 2022-03-31 | 2023-08-01 | filed | yes | `core:Debtors` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1 | GBP | 2022-03-31 | 2023-08-01 | filed | yes | `core:Equity` | unaudited-abridged |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -75730 | GBP | 2022-03-31 | 2023-08-01 | filed | yes | `core:Equity` | unaudited-abridged |
| equity | -75729 | GBP | 2022-03-31 | 2023-08-01 | filed | yes | `core:Equity` | unaudited-abridged |
| net_assets | -75729 | GBP | 2022-03-31 | 2023-08-01 | filed | yes | `core:NetAssetsLiabilities` | unaudited-abridged |
| net_current_assets | 7688 | GBP | 2022-03-31 | 2023-08-01 | filed | yes | `core:NetCurrentAssetsLiabilities` | unaudited-abridged |
| total_assets_less_current_liabilities | 13498 | GBP | 2022-03-31 | 2023-08-01 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | unaudited-abridged |

_No coverage facts for the latest run._

- event restatement @ 2024-05-03: `{"superseded_document_id": "gb:05931356:doc:OPfFr87lF5pIFG2jGINoWAMS4rGeoG6zWCIoRo8nWt4", "restatements": [{"concept": "debtors", "period_end": "2023-03-31", "old_value": "11300.0000", "new_value": "6`
- event restatement @ 2025-08-12: `{"superseded_document_id": "gb:05931356:doc:C0F2cc86T8qNudVsvS9SCmJFshOgUPw6UhpcrXcRpZk", "restatements": [{"concept": "current_assets", "period_end": "2024-03-31", "old_value": "32015.0000", "new_val`

## PH&J LIMITED (`gb:06620006`)

- registration: `06620006` (GB), status active, incorporated 2008-06-13
- classification: ['71111'] (sic_2007)
- records: 2 officers, 1 beneficial owners, 0 ownership statements, 0 security interests, 44 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 1 | xbrli:pure | 2025-12-31 | 2026-09-30 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 56628 | GBP | 2025-12-31 | 2026-09-30 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 76891 | GBP | 2025-12-31 | 2026-09-30 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 19136 | GBP | 2025-12-31 | 2026-09-30 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 523 | GBP | 2025-12-31 | 2026-09-30 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | 19136 | GBP | 2025-12-31 | 2026-09-30 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 20263 | GBP | 2025-12-31 | 2026-09-30 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 20786 | GBP | 2025-12-31 | 2026-09-30 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | xbrli:pure | 2024-12-31 | 2025-09-30 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 1 | xbrli:pure | 2024-12-31 | 2026-09-30 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 38543 | GBP | 2024-12-31 | 2025-09-30 | filed | no | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 38543 | GBP | 2024-12-31 | 2026-09-30 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 45176 | GBP | 2024-12-31 | 2025-09-30 | filed | no | `core:CurrentAssets` | micro-entity |
| current_assets | 45176 | GBP | 2024-12-31 | 2026-09-30 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 5362 | GBP | 2024-12-31 | 2026-09-30 | filed | yes | `core:Equity` | micro-entity |
| equity | 5362 | GBP | 2024-12-31 | 2025-09-30 | filed | no | `core:Equity` | micro-entity |
| fixed_assets | 379 | GBP | 2024-12-31 | 2026-09-30 | filed | yes | `core:FixedAssets` | micro-entity |
| fixed_assets | 379 | GBP | 2024-12-31 | 2025-09-30 | filed | no | `core:FixedAssets` | micro-entity |
| net_assets | 5362 | GBP | 2024-12-31 | 2025-09-30 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_assets | 5362 | GBP | 2024-12-31 | 2026-09-30 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 6633 | GBP | 2024-12-31 | 2025-09-30 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 6633 | GBP | 2024-12-31 | 2026-09-30 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 7012 | GBP | 2024-12-31 | 2026-09-30 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 7012 | GBP | 2024-12-31 | 2025-09-30 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 1 | xbrli:pure | 2023-12-31 | 2024-09-30 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| average_employees | 1 | xbrli:pure | 2023-12-31 | 2025-09-30 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 16090 | GBP | 2023-12-31 | 2024-09-30 | filed | no | `core:Creditors` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 16090 | GBP | 2023-12-31 | 2025-09-30 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 16842 | GBP | 2023-12-31 | 2025-09-30 | filed | yes | `core:CurrentAssets` | micro-entity |
| current_assets | 16842 | GBP | 2023-12-31 | 2024-09-30 | filed | no | `core:CurrentAssets` | micro-entity |
| equity | 248 | GBP | 2023-12-31 | 2025-09-30 | filed | yes | `core:Equity` | micro-entity |
| equity | 248 | GBP | 2023-12-31 | 2024-09-30 | filed | no | `core:Equity` | micro-entity |
| fixed_assets | 521 | GBP | 2023-12-31 | 2025-09-30 | filed | yes | `core:FixedAssets` | micro-entity |
| fixed_assets | 521 | GBP | 2023-12-31 | 2024-09-30 | filed | no | `core:FixedAssets` | micro-entity |
| net_assets | 248 | GBP | 2023-12-31 | 2024-09-30 | filed | no | `core:NetAssetsLiabilities` | micro-entity |
| net_assets | 248 | GBP | 2023-12-31 | 2025-09-30 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 752 | GBP | 2023-12-31 | 2024-09-30 | filed | no | `core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 752 | GBP | 2023-12-31 | 2025-09-30 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 1273 | GBP | 2023-12-31 | 2025-09-30 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 1273 | GBP | 2023-12-31 | 2024-09-30 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 2 | xbrli:pure | 2022-12-31 | 2024-09-30 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 21740 | GBP | 2022-12-31 | 2024-09-30 | filed | yes | `core:Creditors` | micro-entity |
| current_assets | 21937 | GBP | 2022-12-31 | 2024-09-30 | filed | yes | `core:CurrentAssets` | micro-entity |
| equity | 212 | GBP | 2022-12-31 | 2024-09-30 | filed | yes | `core:Equity` | micro-entity |
| fixed_assets | 15 | GBP | 2022-12-31 | 2024-09-30 | filed | yes | `core:FixedAssets` | micro-entity |
| net_assets | 212 | GBP | 2022-12-31 | 2024-09-30 | filed | yes | `core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 197 | GBP | 2022-12-31 | 2024-09-30 | filed | yes | `core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 212 | GBP | 2022-12-31 | 2024-09-30 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | micro-entity |

_No coverage facts for the latest run._

## L & K ENGINEERING (UK) LIMITED (`gb:07193322`)

- registration: `07193322` (GB), status active, incorporated 2010-03-17
- classification: ['71129'] (sic_2007)
- records: 3 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 43 filings, 1 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 1 | xbrli:pure | 2025-10-31 | 2026-08-05 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| current_assets | 81198 | GBP | 2025-10-31 | 2026-08-05 | filed | yes | `frs-core:CurrentAssets` | micro-entity |
| equity | 64898 | GBP | 2025-10-31 | 2026-08-05 | filed | yes | `frs-core:Equity` | micro-entity |
| fixed_assets | 7396 | GBP | 2025-10-31 | 2026-08-05 | filed | yes | `frs-core:FixedAssets` | micro-entity |
| net_assets | 64898 | GBP | 2025-10-31 | 2026-08-05 | filed | yes | `frs-core:NetAssetsLiabilities` | micro-entity |
| net_current_assets | 79819 | GBP | 2025-10-31 | 2026-08-05 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 87215 | GBP | 2025-10-31 | 2026-08-05 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| average_employees | 3 | xbrli:pure | 2024-10-31 | 2025-07-22 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2024-10-31 | 2026-08-05 | filed | yes | `frs-core:AverageNumberEmployeesDuringPeriod` | micro-entity |
| cash | 19955 | GBP | 2024-10-31 | 2025-07-22 | filed | yes | `ns5:CashBankOnHand` | total-exemption-full |
| current_assets | 98099 | GBP | 2024-10-31 | 2025-07-22 | filed | no | `ns5:CurrentAssets` | total-exemption-full |
| current_assets | 98099 | GBP | 2024-10-31 | 2026-08-05 | filed | yes | `frs-core:CurrentAssets` | micro-entity |
| debtors `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear', 'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments'}` | 78144 | GBP | 2024-10-31 | 2025-07-22 | filed | yes | `ns5:Debtors` | total-exemption-full |
| debtors | 78144 | GBP | 2024-10-31 | 2025-07-22 | filed | yes | `ns5:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2024-10-31 | 2025-07-22 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity | 73788 | GBP | 2024-10-31 | 2025-07-22 | filed | no | `ns5:Equity` | total-exemption-full |
| equity | 73787 | GBP | 2024-10-31 | 2026-08-05 | filed | yes | `frs-core:Equity` | micro-entity |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 73688 | GBP | 2024-10-31 | 2025-07-22 | filed | yes | `ns5:Equity` | total-exemption-full |
| fixed_assets | 9861 | GBP | 2024-10-31 | 2026-08-05 | filed | yes | `frs-core:FixedAssets` | micro-entity |
| net_assets | 73787 | GBP | 2024-10-31 | 2026-08-05 | filed | yes | `frs-core:NetAssetsLiabilities` | micro-entity |
| net_assets | 73788 | GBP | 2024-10-31 | 2025-07-22 | filed | no | `ns5:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 79970 | GBP | 2024-10-31 | 2026-08-05 | filed | yes | `frs-core:NetCurrentAssetsLiabilities` | micro-entity |
| net_current_assets | 79971 | GBP | 2024-10-31 | 2025-07-22 | filed | no | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 89831 | GBP | 2024-10-31 | 2026-08-05 | filed | yes | `frs-core:TotalAssetsLessCurrentLiabilities` | micro-entity |
| total_assets_less_current_liabilities | 89832 | GBP | 2024-10-31 | 2025-07-22 | filed | no | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2023-10-31 | 2025-07-22 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2023-10-31 | 2024-07-30 | filed | no | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 54591 | GBP | 2023-10-31 | 2024-07-30 | filed | no | `ns5:CashBankOnHand` | total-exemption-full |
| cash | 54591 | GBP | 2023-10-31 | 2025-07-22 | filed | yes | `ns5:CashBankOnHand` | total-exemption-full |
| current_assets | 81170 | GBP | 2023-10-31 | 2024-07-30 | filed | no | `ns5:CurrentAssets` | total-exemption-full |
| current_assets | 81170 | GBP | 2023-10-31 | 2025-07-22 | filed | yes | `ns5:CurrentAssets` | total-exemption-full |
| debtors | 26579 | GBP | 2023-10-31 | 2025-07-22 | filed | yes | `ns5:Debtors` | total-exemption-full |
| debtors | 26579 | GBP | 2023-10-31 | 2024-07-30 | filed | no | `ns5:Debtors` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 26579 | GBP | 2023-10-31 | 2024-07-30 | filed | no | `ns5:Debtors` | total-exemption-full |
| debtors `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear', 'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments'}` | 26579 | GBP | 2023-10-31 | 2025-07-22 | filed | yes | `ns5:Debtors` | total-exemption-full |
| equity | 50758 | GBP | 2023-10-31 | 2024-07-30 | filed | no | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 50658 | GBP | 2023-10-31 | 2024-07-30 | filed | no | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2023-10-31 | 2025-07-22 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 50658 | GBP | 2023-10-31 | 2025-07-22 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity | 50758 | GBP | 2023-10-31 | 2025-07-22 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2023-10-31 | 2024-07-30 | filed | no | `ns5:Equity` | total-exemption-full |
| net_assets | 50758 | GBP | 2023-10-31 | 2025-07-22 | filed | yes | `ns5:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 50758 | GBP | 2023-10-31 | 2024-07-30 | filed | no | `ns5:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 50382 | GBP | 2023-10-31 | 2024-07-30 | filed | no | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 50382 | GBP | 2023-10-31 | 2025-07-22 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 50799 | GBP | 2023-10-31 | 2024-07-30 | filed | no | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 50799 | GBP | 2023-10-31 | 2025-07-22 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 1 | xbrli:pure | 2022-10-31 | 2024-07-30 | filed | yes | `ns5:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 42467 | GBP | 2022-10-31 | 2024-07-30 | filed | yes | `ns5:CashBankOnHand` | total-exemption-full |
| current_assets | 51385 | GBP | 2022-10-31 | 2024-07-30 | filed | yes | `ns5:CurrentAssets` | total-exemption-full |
| debtors `{'FinancialInstrumentCurrentNon-currentDimension': 'CurrentFinancialInstruments', 'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 8918 | GBP | 2022-10-31 | 2024-07-30 | filed | yes | `ns5:Debtors` | total-exemption-full |
| debtors | 8918 | GBP | 2022-10-31 | 2024-07-30 | filed | yes | `ns5:Debtors` | total-exemption-full |
| equity | 45399 | GBP | 2022-10-31 | 2024-07-30 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 45299 | GBP | 2022-10-31 | 2024-07-30 | filed | yes | `ns5:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2022-10-31 | 2024-07-30 | filed | yes | `ns5:Equity` | total-exemption-full |
| net_assets | 45399 | GBP | 2022-10-31 | 2024-07-30 | filed | yes | `ns5:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 45477 | GBP | 2022-10-31 | 2024-07-30 | filed | yes | `ns5:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 45477 | GBP | 2022-10-31 | 2024-07-30 | filed | yes | `ns5:TotalAssetsLessCurrentLiabilities` | total-exemption-full |

_No coverage facts for the latest run._

- event restatement @ 2026-08-05: `{"superseded_document_id": "gb:07193322:doc:VGj2KaUh844f651xSplCQJkAXEy-9yLs8rM6Tso0UUg", "restatements": [{"concept": "net_current_assets", "period_end": "2024-10-31", "old_value": "79971.0000", "new`

## OXFORD DESIGN STUDIO LIMITED (`gb:07661624`)

- registration: `07661624` (GB), status active, incorporated 2011-06-08
- classification: ['71111'] (sic_2007)
- records: 2 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 44 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 0 | xbrli:pure | 2024-12-31 | 2025-09-30 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 35909 | GBP | 2024-12-31 | 2025-09-30 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 4401 | GBP | 2024-12-31 | 2025-09-30 | filed | yes | `core:Creditors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 31649 | GBP | 2024-12-31 | 2025-09-30 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 31749 | GBP | 2024-12-31 | 2025-09-30 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2024-12-31 | 2025-09-30 | filed | yes | `core:Equity` | total-exemption-full |
| net_assets | 31749 | GBP | 2024-12-31 | 2025-09-30 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 31508 | GBP | 2024-12-31 | 2025-09-30 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 31749 | GBP | 2024-12-31 | 2025-09-30 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 0 | xbrli:pure | 2023-12-31 | 2024-10-08 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 42187 | GBP | 2023-12-31 | 2024-10-08 | filed | no | `core:CashBankOnHand` | total-exemption-full |
| cash | 42187 | GBP | 2023-12-31 | 2025-09-30 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 5269 | GBP | 2023-12-31 | 2024-10-08 | filed | no | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 5269 | GBP | 2023-12-31 | 2025-09-30 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 42187 | GBP | 2023-12-31 | 2024-10-08 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| equity | 37239 | GBP | 2023-12-31 | 2025-09-30 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 37139 | GBP | 2023-12-31 | 2025-09-30 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2023-12-31 | 2024-10-08 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2023-12-31 | 2025-09-30 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 37239 | GBP | 2023-12-31 | 2024-10-08 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 37139 | GBP | 2023-12-31 | 2024-10-08 | filed | no | `core:Equity` | total-exemption-full |
| net_assets | 37239 | GBP | 2023-12-31 | 2025-09-30 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 37239 | GBP | 2023-12-31 | 2024-10-08 | filed | no | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 36918 | GBP | 2023-12-31 | 2025-09-30 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 36918 | GBP | 2023-12-31 | 2024-10-08 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 37239 | GBP | 2023-12-31 | 2024-10-08 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 37239 | GBP | 2023-12-31 | 2025-09-30 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| cash | 96593 | GBP | 2022-12-31 | 2024-10-08 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 31196 | GBP | 2022-12-31 | 2024-10-08 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 103600 | GBP | 2022-12-31 | 2024-10-08 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 7007 | GBP | 2022-12-31 | 2024-10-08 | filed | yes | `core:Debtors` | total-exemption-full |
| equity | 72833 | GBP | 2022-12-31 | 2024-10-08 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 100 | GBP | 2022-12-31 | 2024-10-08 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 72733 | GBP | 2022-12-31 | 2024-10-08 | filed | yes | `core:Equity` | total-exemption-full |
| net_assets | 72833 | GBP | 2022-12-31 | 2024-10-08 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 72404 | GBP | 2022-12-31 | 2024-10-08 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 72833 | GBP | 2022-12-31 | 2024-10-08 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |

_No coverage facts for the latest run._

## CIRRUS SUPPLY CHAIN LIMITED (`gb:08107657`)

- registration: `08107657` (GB), status active, incorporated 2012-06-15
- classification: ['62020', '70229'] (sic_2007)
- records: 3 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 39 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 2 | xbrli:pure | 2026-06-30 | 2026-09-04 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 19064 | GBP | 2026-06-30 | 2026-09-04 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 21775 | GBP | 2026-06-30 | 2026-09-04 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 21777 | GBP | 2026-06-30 | 2026-09-04 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 2713 | GBP | 2026-06-30 | 2026-09-04 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'OtherReservesSubtotal'}` | 1 | GBP | 2026-06-30 | 2026-09-04 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RevaluationReserve'}` | 1 | GBP | 2026-06-30 | 2026-09-04 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 2 | GBP | 2026-06-30 | 2026-09-04 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1 | GBP | 2026-06-30 | 2026-09-04 | filed | yes | `core:Equity` | total-exemption-full |
| net_assets | 2 | GBP | 2026-06-30 | 2026-09-04 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 2 | GBP | 2026-06-30 | 2026-09-04 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 2 | GBP | 2026-06-30 | 2026-09-04 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2025-06-30 | 2025-08-18 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2025-06-30 | 2026-09-04 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 64249 | GBP | 2025-06-30 | 2026-09-04 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| cash | 64249 | GBP | 2025-06-30 | 2025-08-18 | filed | no | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 75094 | GBP | 2025-06-30 | 2026-09-04 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 75094 | GBP | 2025-06-30 | 2025-08-18 | filed | no | `core:Creditors` | total-exemption-full |
| current_assets | 77578 | GBP | 2025-06-30 | 2026-09-04 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| current_assets | 77578 | GBP | 2025-06-30 | 2025-08-18 | filed | no | `core:CurrentAssets` | total-exemption-full |
| debtors | 13329 | GBP | 2025-06-30 | 2025-08-18 | filed | no | `core:Debtors` | total-exemption-full |
| debtors | 13329 | GBP | 2025-06-30 | 2026-09-04 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 4317 | GBP | 2025-06-30 | 2026-09-04 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'OtherReservesSubtotal'}` | 1 | GBP | 2025-06-30 | 2025-08-18 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1 | GBP | 2025-06-30 | 2025-08-18 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RevaluationReserve'}` | 1 | GBP | 2025-06-30 | 2025-08-18 | filed | no | `core:Equity` | total-exemption-full |
| equity | 4319 | GBP | 2025-06-30 | 2025-08-18 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RevaluationReserve'}` | 1 | GBP | 2025-06-30 | 2026-09-04 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 4317 | GBP | 2025-06-30 | 2025-08-18 | filed | no | `core:Equity` | total-exemption-full |
| equity | 4319 | GBP | 2025-06-30 | 2026-09-04 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1 | GBP | 2025-06-30 | 2026-09-04 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'OtherReservesSubtotal'}` | 1 | GBP | 2025-06-30 | 2026-09-04 | filed | yes | `core:Equity` | total-exemption-full |
| net_assets | 4319 | GBP | 2025-06-30 | 2025-08-18 | filed | no | `core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 4319 | GBP | 2025-06-30 | 2026-09-04 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 2484 | GBP | 2025-06-30 | 2025-08-18 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 2484 | GBP | 2025-06-30 | 2026-09-04 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 4750 | GBP | 2025-06-30 | 2026-09-04 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 4750 | GBP | 2025-06-30 | 2025-08-18 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2024-06-30 | 2025-08-18 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2024-06-30 | 2024-10-31 | filed | no | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 99412 | GBP | 2024-06-30 | 2025-08-18 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| cash | 99412 | GBP | 2024-06-30 | 2024-10-31 | filed | no | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 109238 | GBP | 2024-06-30 | 2024-10-31 | filed | no | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 109238 | GBP | 2024-06-30 | 2025-08-18 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 111194 | GBP | 2024-06-30 | 2024-10-31 | filed | no | `core:CurrentAssets` | total-exemption-full |
| current_assets | 111194 | GBP | 2024-06-30 | 2025-08-18 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 11782 | GBP | 2024-06-30 | 2024-10-31 | filed | no | `core:Debtors` | total-exemption-full |
| debtors | 11782 | GBP | 2024-06-30 | 2025-08-18 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RevaluationReserve'}` | 1 | GBP | 2024-06-30 | 2025-08-18 | filed | no | `core:Equity` | total-exemption-full |
| equity | 3200 | GBP | 2024-06-30 | 2025-08-18 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'OtherReservesSubtotal'}` | 1 | GBP | 2024-06-30 | 2025-08-18 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1 | GBP | 2024-06-30 | 2024-10-31 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 3198 | GBP | 2024-06-30 | 2025-08-18 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'OtherReservesSubtotal'}` | 1 | GBP | 2024-06-30 | 2024-10-31 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RevaluationReserve'}` | 1 | GBP | 2024-06-30 | 2026-09-04 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 3200 | GBP | 2024-06-30 | 2024-10-31 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1 | GBP | 2024-06-30 | 2025-08-18 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 3198 | GBP | 2024-06-30 | 2024-10-31 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RevaluationReserve'}` | 1 | GBP | 2024-06-30 | 2024-10-31 | filed | no | `core:Equity` | total-exemption-full |
| net_assets | 3200 | GBP | 2024-06-30 | 2024-10-31 | filed | no | `core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | 3200 | GBP | 2024-06-30 | 2025-08-18 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 1956 | GBP | 2024-06-30 | 2024-10-31 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | 1956 | GBP | 2024-06-30 | 2025-08-18 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | 3200 | GBP | 2024-06-30 | 2025-08-18 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 2 | xbrli:pure | 2023-06-30 | 2024-10-31 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 101387 | GBP | 2023-06-30 | 2024-10-31 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 107721 | GBP | 2023-06-30 | 2024-10-31 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 108797 | GBP | 2023-06-30 | 2024-10-31 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 7410 | GBP | 2023-06-30 | 2024-10-31 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RevaluationReserve'}` | 1 | GBP | 2023-06-30 | 2024-10-31 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | 1533 | GBP | 2023-06-30 | 2024-10-31 | filed | yes | `core:Equity` | total-exemption-full |
| equity | 1535 | GBP | 2023-06-30 | 2024-10-31 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RevaluationReserve'}` | 1 | GBP | 2023-06-30 | 2025-08-18 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1 | GBP | 2023-06-30 | 2024-10-31 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'OtherReservesSubtotal'}` | 1 | GBP | 2023-06-30 | 2024-10-31 | filed | yes | `core:Equity` | total-exemption-full |
| net_assets | 1535 | GBP | 2023-06-30 | 2024-10-31 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | 1076 | GBP | 2023-06-30 | 2024-10-31 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RevaluationReserve'}` | 1 | GBP | 2022-06-30 | 2024-10-31 | filed | yes | `core:Equity` | total-exemption-full |

_No coverage facts for the latest run._

## EUREKAGEN LIMITED (`gb:08528042`)

- registration: `08528042` (GB), status active, incorporated 2013-05-14
- classification: ['71129', '72190'] (sic_2007)
- records: 4 officers, 2 beneficial owners, 0 ownership statements, 0 security interests, 42 filings, 0 events, 3 source documents

| concept | value | unit | period end | filed | basis | current | source tag | regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| average_employees | 0 | xbrli:pure | 2026-03-31 | 2026-12-06 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 3508 | GBP | 2026-03-31 | 2026-12-06 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 67276 | GBP | 2026-03-31 | 2026-12-06 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 5466 | GBP | 2026-03-31 | 2026-12-06 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 1958 | GBP | 2026-03-31 | 2026-12-06 | filed | yes | `core:Debtors` | total-exemption-full |
| equity | -30723 | GBP | 2026-03-31 | 2026-12-06 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1000 | GBP | 2026-03-31 | 2026-12-06 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount', 'EquityClassesDimension': 'ShareCapital'}` | 1000 | GBP | 2026-03-31 | 2026-12-06 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'SharePremium'}` | 149500 | GBP | 2026-03-31 | 2026-12-06 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -181223 | GBP | 2026-03-31 | 2026-12-06 | filed | yes | `core:Equity` | total-exemption-full |
| fixed_assets | 31087 | GBP | 2026-03-31 | 2026-12-06 | filed | yes | `core:FixedAssets` | total-exemption-full |
| net_assets | -30723 | GBP | 2026-03-31 | 2026-12-06 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | -61810 | GBP | 2026-03-31 | 2026-12-06 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| profit_for_period `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -170 | GBP | 2026-03-31 | 2026-12-06 | filed | yes | `core:ProfitLoss` | total-exemption-full |
| profit_for_period | -170 | GBP | 2026-03-31 | 2026-12-06 | filed | yes | `core:ProfitLoss` | total-exemption-full |
| total_assets_less_current_liabilities | -30723 | GBP | 2026-03-31 | 2026-12-06 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 0 | xbrli:pure | 2025-03-31 | 2025-12-09 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 2 | GBP | 2025-03-31 | 2025-12-09 | filed | no | `core:CashBankOnHand` | total-exemption-full |
| cash | 2 | GBP | 2025-03-31 | 2026-12-06 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 60251 | GBP | 2025-03-31 | 2026-12-06 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 60251 | GBP | 2025-03-31 | 2025-12-09 | filed | no | `core:Creditors` | total-exemption-full |
| current_assets | 3002 | GBP | 2025-03-31 | 2026-12-06 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| current_assets | 3002 | GBP | 2025-03-31 | 2025-12-09 | filed | no | `core:CurrentAssets` | total-exemption-full |
| debtors | 3000 | GBP | 2025-03-31 | 2026-12-06 | filed | yes | `core:Debtors` | total-exemption-full |
| debtors | 3000 | GBP | 2025-03-31 | 2025-12-09 | filed | no | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -181053 | GBP | 2025-03-31 | 2025-12-09 | filed | no | `core:Equity` | total-exemption-full |
| equity | -30553 | GBP | 2025-03-31 | 2026-12-06 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'SharePremium'}` | 149500 | GBP | 2025-03-31 | 2026-12-06 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount', 'EquityClassesDimension': 'ShareCapital'}` | 1000 | GBP | 2025-03-31 | 2025-12-09 | filed | yes | `core:Equity` | total-exemption-full |
| equity | -30553 | GBP | 2025-03-31 | 2025-12-09 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'SharePremium'}` | 149500 | GBP | 2025-03-31 | 2025-12-09 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1000 | GBP | 2025-03-31 | 2025-12-09 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1000 | GBP | 2025-03-31 | 2026-12-06 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -181053 | GBP | 2025-03-31 | 2026-12-06 | filed | yes | `core:Equity` | total-exemption-full |
| fixed_assets | 26696 | GBP | 2025-03-31 | 2026-12-06 | filed | yes | `core:FixedAssets` | total-exemption-full |
| fixed_assets | 26696 | GBP | 2025-03-31 | 2025-12-09 | filed | no | `core:FixedAssets` | total-exemption-full |
| net_assets | -30553 | GBP | 2025-03-31 | 2026-12-06 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | -30553 | GBP | 2025-03-31 | 2025-12-09 | filed | no | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | -57249 | GBP | 2025-03-31 | 2025-12-09 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | -57249 | GBP | 2025-03-31 | 2026-12-06 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| profit_for_period `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -6662 | GBP | 2025-03-31 | 2026-12-06 | filed | yes | `core:ProfitLoss` | total-exemption-full |
| profit_for_period `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -6662 | GBP | 2025-03-31 | 2025-12-09 | filed | no | `core:ProfitLoss` | total-exemption-full |
| profit_for_period | -6662 | GBP | 2025-03-31 | 2026-12-06 | filed | yes | `core:ProfitLoss` | total-exemption-full |
| profit_for_period | -6662 | GBP | 2025-03-31 | 2025-12-09 | filed | no | `core:ProfitLoss` | total-exemption-full |
| total_assets_less_current_liabilities | -30553 | GBP | 2025-03-31 | 2026-12-06 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | -30553 | GBP | 2025-03-31 | 2025-12-09 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| average_employees | 0 | xbrli:pure | 2024-03-31 | 2024-12-23 | filed | yes | `core:AverageNumberEmployeesDuringPeriod` | total-exemption-full |
| cash | 4 | GBP | 2024-03-31 | 2024-12-23 | filed | no | `core:CashBankOnHand` | total-exemption-full |
| cash | 4 | GBP | 2024-03-31 | 2025-12-09 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 50949 | GBP | 2024-03-31 | 2025-12-09 | filed | yes | `core:Creditors` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 50949 | GBP | 2024-03-31 | 2024-12-23 | filed | no | `core:Creditors` | total-exemption-full |
| current_assets | 2445 | GBP | 2024-03-31 | 2024-12-23 | filed | no | `core:CurrentAssets` | total-exemption-full |
| current_assets | 2445 | GBP | 2024-03-31 | 2025-12-09 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 2441 | GBP | 2024-03-31 | 2024-12-23 | filed | no | `core:Debtors` | total-exemption-full |
| debtors | 2441 | GBP | 2024-03-31 | 2025-12-09 | filed | yes | `core:Debtors` | total-exemption-full |
| equity `{'EquityClassesDimension': 'SharePremium'}` | 149500 | GBP | 2024-03-31 | 2026-12-06 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -174391 | GBP | 2024-03-31 | 2024-12-23 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1000 | GBP | 2024-03-31 | 2025-12-09 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'SharePremium'}` | 149500 | GBP | 2024-03-31 | 2024-12-23 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1000 | GBP | 2024-03-31 | 2026-12-06 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -174391 | GBP | 2024-03-31 | 2026-12-06 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'RestatementsFirstTimeAdoptionDimension': 'PreviouslyStatedAmount', 'EquityClassesDimension': 'ShareCapital'}` | 1000 | GBP | 2024-03-31 | 2024-12-23 | filed | yes | `core:Equity` | total-exemption-full |
| equity | -23891 | GBP | 2024-03-31 | 2026-12-06 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'SharePremium'}` | 149500 | GBP | 2024-03-31 | 2025-12-09 | filed | no | `core:Equity` | total-exemption-full |
| equity | -23891 | GBP | 2024-03-31 | 2024-12-23 | filed | no | `core:Equity` | total-exemption-full |
| equity | -23891 | GBP | 2024-03-31 | 2025-12-09 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -174391 | GBP | 2024-03-31 | 2025-12-09 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1000 | GBP | 2024-03-31 | 2024-12-23 | filed | no | `core:Equity` | total-exemption-full |
| fixed_assets | 24613 | GBP | 2024-03-31 | 2024-12-23 | filed | no | `core:FixedAssets` | total-exemption-full |
| fixed_assets | 24613 | GBP | 2024-03-31 | 2025-12-09 | filed | yes | `core:FixedAssets` | total-exemption-full |
| net_assets | -23891 | GBP | 2024-03-31 | 2024-12-23 | filed | no | `core:NetAssetsLiabilities` | total-exemption-full |
| net_assets | -23891 | GBP | 2024-03-31 | 2025-12-09 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | -48504 | GBP | 2024-03-31 | 2025-12-09 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| net_current_assets | -48504 | GBP | 2024-03-31 | 2024-12-23 | filed | no | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| profit_for_period | -11806 | GBP | 2024-03-31 | 2025-12-09 | filed | yes | `core:ProfitLoss` | total-exemption-full |
| profit_for_period | -11806 | GBP | 2024-03-31 | 2024-12-23 | filed | no | `core:ProfitLoss` | total-exemption-full |
| profit_for_period `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -11806 | GBP | 2024-03-31 | 2025-12-09 | filed | yes | `core:ProfitLoss` | total-exemption-full |
| profit_for_period `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -11806 | GBP | 2024-03-31 | 2024-12-23 | filed | no | `core:ProfitLoss` | total-exemption-full |
| total_assets_less_current_liabilities | -23891 | GBP | 2024-03-31 | 2024-12-23 | filed | no | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| total_assets_less_current_liabilities | -23891 | GBP | 2024-03-31 | 2025-12-09 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| cash | 43 | GBP | 2023-03-31 | 2024-12-23 | filed | yes | `core:CashBankOnHand` | total-exemption-full |
| creditors_within_one_year `{'MaturitiesOrExpirationPeriodsDimension': 'WithinOneYear'}` | 33565 | GBP | 2023-03-31 | 2024-12-23 | filed | yes | `core:Creditors` | total-exemption-full |
| current_assets | 321 | GBP | 2023-03-31 | 2024-12-23 | filed | yes | `core:CurrentAssets` | total-exemption-full |
| debtors | 278 | GBP | 2023-03-31 | 2024-12-23 | filed | yes | `core:Debtors` | total-exemption-full |
| equity | -12085 | GBP | 2023-03-31 | 2025-12-09 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1000 | GBP | 2023-03-31 | 2025-12-09 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'SharePremium'}` | 149500 | GBP | 2023-03-31 | 2024-12-23 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'SharePremium'}` | 149500 | GBP | 2023-03-31 | 2025-12-09 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -162585 | GBP | 2023-03-31 | 2025-12-09 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -162585 | GBP | 2023-03-31 | 2024-12-23 | filed | no | `core:Equity` | total-exemption-full |
| equity | -12085 | GBP | 2023-03-31 | 2024-12-23 | filed | no | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1000 | GBP | 2023-03-31 | 2024-12-23 | filed | no | `core:Equity` | total-exemption-full |
| fixed_assets | 21159 | GBP | 2023-03-31 | 2024-12-23 | filed | yes | `core:FixedAssets` | total-exemption-full |
| net_assets | -12085 | GBP | 2023-03-31 | 2024-12-23 | filed | yes | `core:NetAssetsLiabilities` | total-exemption-full |
| net_current_assets | -33244 | GBP | 2023-03-31 | 2024-12-23 | filed | yes | `core:NetCurrentAssetsLiabilities` | total-exemption-full |
| profit_for_period `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -96 | GBP | 2023-03-31 | 2024-12-23 | filed | yes | `core:ProfitLoss` | total-exemption-full |
| profit_for_period | -96 | GBP | 2023-03-31 | 2024-12-23 | filed | yes | `core:ProfitLoss` | total-exemption-full |
| total_assets_less_current_liabilities | -12085 | GBP | 2023-03-31 | 2024-12-23 | filed | yes | `core:TotalAssetsLessCurrentLiabilities` | total-exemption-full |
| equity | -11989 | GBP | 2022-03-31 | 2024-12-23 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'SharePremium'}` | 149500 | GBP | 2022-03-31 | 2024-12-23 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'ShareCapital'}` | 1000 | GBP | 2022-03-31 | 2024-12-23 | filed | yes | `core:Equity` | total-exemption-full |
| equity `{'EquityClassesDimension': 'RetainedEarningsAccumulatedLosses'}` | -162489 | GBP | 2022-03-31 | 2024-12-23 | filed | yes | `core:Equity` | total-exemption-full |

_No coverage facts for the latest run._
