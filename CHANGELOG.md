# Changelog

Versions are the git tags of this repository (`go list -m -versions github.com/NlightN22/analytics-contracts`). Withdrawn versions are in the `retract` block of `go.mod` (`go list -m -retracted -versions ...`). The rule is additive-only: `make breaking` runs `buf breaking` against the latest tag. A running Analytics service reports the contract version it was built with in the response header `x-analytics-contract-version` of every gRPC call (also of a rejected one).

Kinds: additive (new fields, messages, services, values), docs (comments only, generated code regenerated), retracted (do not use). A tag marked docs contains no new fields; check the tag diff (`git diff <previous tag> <tag> -- proto`) when in doubt.

## v0.32.0 (2026-12-17) additive
PlanningFactsService (statistics for a planning grid). ListPlanningFacts: monthly facts of realizations and customer returns by counterparty, category (with its path from the root), manufacturer and optionally product, filters by customers, category subtree, manufacturers, organizations and departments, include_returns, cursor paging; every measure is additive (net revenue, quantity in base units, weight in kg and package volume in litres with the base quantity that has them, gross profit with the retro bonus subtracted and before it, retro bonus, discount and list revenue, line counts); distinct orders and sales documents per month and counterparty come as counterparty_months (first page, when counterparty_ids is set with at most 1000 values, else counterparty_months_omitted). GetActiveBase: the customers with positive net sales over a window of 3, 6 or 12 months, per month, optionally their ids (method_id positive_net_sales_window_v1). Months follow the Europe/Moscow calendar; history_start, data_as_of and current_month_partial say how far the facts can be trusted.

## v0.31.1 (2026-12-16) docs
gross_profit comment: states plainly that the retro bonus is already subtracted since v0.29.0 and must not be subtracted again.

## v0.31.0 (2026-12-15) additive
GetGrossProfitRequest.include_discounts and GrossProfitRow.discount, manual_discount, automatic_discount, list_revenue_net, discount_percent, discount_lines_unknown: the discounts given to customers (list price minus the price paid, without VAT, negative on returns) in the same buckets and filters as the gross profit; for the discounts and retro bonus report.

## v0.30.0 (2026-12-15) additive
SalesLinesService.ListSalesLines: the realization and customer return lines (set, document, product, net quantity and amount without VAT, the realization a return names) of counterparty sets, by document date, with cursor pagination (page_size up to 10000, next_page_token).

## v0.29.0 (2026-12-15) additive, the value of gross_profit changes
WARNING: the VALUE of gross_profit changed. It already has the retro bonus subtracted; do not subtract retro_bonus or covered_retro_bonus from it again (double subtraction). The old figure is gross_profit_before_retro_bonus.
GrossProfitService.GetGrossProfit subtracts the retro bonuses accrued in 1C (net of returns, without VAT, per product line): GrossProfitRow.retro_bonus, covered_retro_bonus and gross_profit_before_retro_bonus; gross_profit is now covered_revenue_net - cost - covered_retro_bonus (it was covered_revenue_net - cost; that figure is gross_profit_before_retro_bonus).

## v0.28.0 (2026-12-14) additive
PurchaseBaselineService.GetPurchaseBaseline: what a customer or counterparty set usually buys of an assortment in one document (orders, or realizations net of their linked returns): totals, quartiles of quantity and amount per document, optionally per product.

## v0.27.0 (2026-12-14) additive
OrderFrequencyService.GetOrderFrequency: order count, amount, average check and median days between ordering days per customer or counterparty set (partners), over the orders and filters of GetOrderTurnover.

## v0.26.0 (2026-12-14) additive
SalesConcentrationService.GetSalesConcentration: counterparties or counterparty sets ranked by net sales with share, cumulative share and ABC class (thresholds 80/15 by default), class and currency totals.

## v0.25.0 (2026-12-14) additive
SalesDimension.SALES_DIMENSION_MANUFACTURER in GetSalesTurnover and GetSalesDynamics: one row per brand of manufacturer_ids (1 to 50), line revenue without VAT.

## v0.24.0 (2026-12-14) additive
SalesDynamicsService.GetSalesDynamics: net sales of a GetSalesTurnover query compared with the previous period and the same period a year earlier (amount, delta, percent per bucket, dimension and currency).

## v0.23.0 (2026-12-14) additive
SalesMetricsService.GetSalesTurnover: GetSalesTurnoverRequest.manufacturer_ids and exclude_manufacturer_ids (brand filter, up to 1000 ids each). Product filters: the figures are line sums without VAT, corrections and services excluded.

## v0.22.0 (2026-12-14) additive
SalesMetricsService.GetSalesTurnover: SalesDimension COUNTERPARTY_SET, message CounterpartySet (set_id, counterparty_ids) and GetSalesTurnoverRequest.counterparty_sets: one row per set, period and currency (for example one set per partner). Up to 10000 sets and 50000 ids in all (RESOURCE_EXHAUSTED), 1 to 10000 ids per set (INVALID_ARGUMENT), a counterparty in one set only.

## v0.21.0 (2026-12-09) additive
OrderSliceMetricsService.GetOrderTurnoverBySlices (basis SALES): GetOrderTurnoverBySlicesRequest.contract_ids (filter by the contract of the document header, up to 1000 ids), GetOrderTurnoverBySlicesRequest.split (enum SliceSplit, CONTRACT: one row per slice, period, currency and contract) and SliceTurnoverRow.contract_id. Net of returns per contract (a return carries its own document's contract), revenue without VAT, stock-unit quantity, services excluded; a document without a contract is a row with an empty contract_id. Basis ORDERS with contract_ids or split is INVALID_ARGUMENT. The call scans lines, limit 2 million lines like the other SALES calls.

## v0.20.0 (2026-12-08) additive
CustomerBaseService: unit ACTIVITY_UNIT_DELIVERY_POINT is implemented (counterparty plus the 1C shipping address id; unit_id is "<counterparty id>/<address id>" for a point and the counterparty id for the lines without an address; returns take the address of their sale). ActivityCriteria.single_unit_counterparty_ids (each listed counterparty is one unit with all its points folded in); UnitActivityRow.counterparty_id and delivery_point_id. The address is stored from the moment it was consumed; the history before it is filled by a re-send from the source, so old periods show a higher share of lines without an address until that is finished.

## v0.19.0 (2026-12-07) additive
CustomerBaseService: ListUnitActivityRequest.cycle_policy (ActivityCyclePolicy: fading_cycle_multiplier, lost_cycle_multiplier, own_min_shipments, blend_k, fallback_scope, floor_cycle_days), enums CycleFallbackScope (SAME_FILTER_SET implemented, OVERALL and COUNTERPARTY_GROUP reserved) and CycleBasis (OWN: the own median gap, also for a unit with fewer shipment days when the request has no group cycle; HYBRID: the own gap blended with the group cycle; FALLBACK: a unit without a gap uses the group cycle or the floor); UnitActivityRow.cycle_days and cycle_basis; ListUnitActivityResponse.group_cycle_days. With cycle_policy the list limit of 100000 units counts every unit of the filtered set, not only the active ones of only_active.

## v0.18.0 (2026-12-06) additive
CustomerBaseService: GetActiveUnitCountRequest.unit_sets (UnitSet: several unit sets per call, distinct units per set and period, ActiveUnitCountRow.set_id), ActivityCriteria.product_ids and exclude_product_ids, counterparty_ids up to 50000 (one budget with the unit ids of the sets); ListUnitActivityRequest as_of, states, fading_gaps, lost_gaps, lost_days, new_max_shipments, new_window_days, min_gap_days; UnitActivityRow first_shipment_date, state (UnitState), days_since_last, gaps_since_last; ListUnitActivityResponse.state_counts (UnitStateCount); UnitSort GAPS_SINCE_LAST_DESC, MEDIAN_GAP_DESC, FIRST_SHIPMENT_DESC.

## v0.17.0 (2026-12-05) additive
TurnoverSlice.counterparty_any_manager_ids (customer selector by ANY manager the ERP lists on the counterparty, main or not; ANDed with customer_ids, customer_group_ids and counterparty_manager_ids; both bases; same id budget).

## v0.16.0 (2026-12-05) additive
TurnoverSlice.counterparty_manager_ids (customer selector by the counterparty's main manager, ANDed with customer_ids and customer_group_ids, works with both bases, conditions and validity dates); PropertyFilter.and_with_same_property and ProductPropertyFilter.and_with_same_property (an entry ANDed with the other entries of the same property instead of ORed; default keeps the old behavior).

## v0.15.0 (2026-12-05) additive
CustomerBaseService: GetActiveUnitCount (active customers per period and slice, threshold as a filter) and ListUnitActivity (last shipment, shipment days, median gap per unit); unit DELIVERY_POINT reserved (UNIMPLEMENTED).

## v0.14.1 (2026-12-05) additive
TurnoverSlice.include_conditions and exclude_conditions (any-of and none-of product conditions per slice); GetOrderTurnoverBySlicesRequest.basis (OrderSliceBasis: ORDERS by default, SALES counts realization lines net of returns); GetOrderTurnoverRequest.property_filters (ProductPropertyFilter); GetGrossProfitRequest product_ids, exclude_product_ids and property_filters; GetSalesTurnoverRequest product_ids, exclude_product_ids and property_filters (line-based figures).

## v0.13.1 (2026-12-03) docs
PropertyFilter: limits of the value id lists and the 100-character text values.

## v0.13.0 (2026-12-03) additive
ProductCondition.property_filters: filter slice products by 1C property values (reference values, text contains, number range, boolean).

## v0.12.1 (2026-12-03) docs
GetOrderTurnoverBySlices: cost per slice and the advice to split calls with more than about 80 slices.

## v0.12.0 (2026-12-03) additive
OrderSliceMetricsService.GetOrderTurnoverBySlices: order turnover by line split into slices (customers x product condition or its complement x validity).

## v0.11.0 (2026-12-01) additive
GrossProfitService.GetGrossProfit; comment: management currency is the rouble code 643 or RUB, an empty or unresolved currency is another currency.

## v0.10.1 (2026-11-28) docs
Regenerated code for the v0.10.0 comment.

## v0.10.0 (2026-11-28) additive
ListOrderTurnoverFilterValues lists the shipment schemes and order statuses present, with order counts.

## v0.9.1 (2026-11-26) docs
Scheme and status filters are incomplete until orders are re-sent.

## v0.9.0 (2026-11-26) additive
Order shipment scheme and status filters with excludes.

## v0.8.1 (2026-11-26) docs
A group list expanding to more than 20000 members is RESOURCE_EXHAUSTED.

## v0.8.0 (2026-11-26) additive
Product category and customer/counterparty group filters with excludes.

## v0.7.1 (2026-11-26) docs
Order turnover does not count unposted orders.

## v0.7.0 (2026-11-26) additive
Exclude lists: GetOrderTurnoverRequest exclude_customer_ids .. exclude_manufacturer_ids (14-20) and manufacturer_group_ids, exclude_manufacturer_group_ids (21, 22); GetSalesTurnoverRequest exclude_counterparty_ids, exclude_organization_ids, exclude_contract_ids, exclude_counterparty_manager_ids (11-14). Comment: exclude by manufacturer keeps products without a known manufacturer.

## v0.6.3 (2026-11-26) docs
Settlement balance comments (currency in combinations, snapshot rows for any period, row limit).

## v0.6.2, v0.6.1 (2026-11-26) additive
entries_without_date and per-currency combinations in the settlement balance response.

## v0.6.0 (2026-11-26) additive
SettlementBalanceService (opening, debit, credit, closing per organization, counterparty, contract).

## v0.5.1 (2026-11-25) docs
unresolved_currencies means not confirmed by the catalog.

## v0.5.0 (2026-11-25) additive
SalesMetricsService: net_sales is field 8 with 7 reserved, documents without amount, unresolved currencies. Use this version instead of the retracted v0.4.x.

## v0.4.1, v0.4.0 (2026-11-25) retracted
SalesMetricsService.GetSalesTurnover first versions. v0.4.0 changed field numbers in v0.5.0; v0.4.1 reused the number of a removed field. Use v0.5.0 or later.

## v0.3.2, v0.3.1 (2026-11-24) docs
Line amount basis, main_manager_only scope, manufacturer matching, deleted products are not matched by manufacturer.

## v0.3.0 (2026-11-24) additive
Counterparty manager dimension and filters, product and manufacturer filters.

## v0.2.1 (2026-11-21) docs
Regenerated code for the 5000-row limit comment.

## v0.2.0 (2026-11-21) additive
Time zone for buckets, turnover with and without VAT.

## v0.1.2 (2026-11-21) docs
All error codes of GetOrderTurnover listed.

## v0.1.1 (2026-11-21)
First usable version; v0.1.0 is retracted.
