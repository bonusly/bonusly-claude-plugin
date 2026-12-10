---
name: rewards-spend-report
description: Use when reporting on reward spend, pulling redemption totals or detail, checking how many points have been redeemed by department or country, reviewing the rewards budget, or checking custom reward stock (what's sold out, which sold-out rewards are still enabled, units left by size or color), without taking action on individual redemptions or rewards.
---
This is a read-only reporting skill for rewards spend. It answers questions like "how much have we spent on rewards this quarter?", "which department redeems the most?", "show me all fulfilled redemptions last month," or "which of our custom rewards are sold out?" It does **not** approve, decline, fulfill, or refund anything — for actioning individual redemptions, use the `process-redemptions` skill.

Start by clarifying scope:
* **Totals vs. detail** — a summary of spend (totals report) or a list of individual redemption records (redemptions report)?
* **Grouping** — overall, or broken down by a custom property (such as department) or by country?
* **Date range** — if not specified, default to the current calendar month and tell the user what range you used.
* **State / fulfillment** — detail reports use `aasm_state`; pending is `'new'`. To restrict the approved report to unfulfilled rewards, use `aasm_state: 'approved'` with `unfulfilled: true`. Without that flag, `'approved'` includes fulfilled rewards too; use `'fulfilled'` for fulfilled-only detail.

For spend summaries, call `adminRewardsTotalsReport`. Without `group_by`, it returns paginated per-user totals; with `group_by`, it returns groups for a company custom property or country. Use the returned `group_by_options` to discover valid grouping dimensions. This report measures reward redemptions, not spend attributable to a particular recognition award.

Totals include rewards currently approved or fulfilled, filtered by **approval date** in the company's time zone. Deactivated users are excluded by default; set `include_archived: true` when they belong in the requested scope. In the per-user response, `totals` covers the current page and `entire_company_totals` covers the full report population, including any supplied user-property filters. Use the latter for an overall spend answer.

For redemption-level detail, call `adminRewardsRedemptionsReport` with `aasm_state`, `user_email`, `start_date`, `end_date`, and, where applicable, `unfulfilled: true`. Detail dates refer to **redemption creation**, not approval, so the same dates need not reconcile with the totals report. Use `range: 'all'` when the requested scope is all time; do not also supply date bounds.

Both admin reports use `page` and `per_page`, not cursors. Follow `pagination.current_page` and `pagination.total_pages` when returning all per-user totals or redemption records, and disclose truncation. Detail defaults to 40 records per page; per-user totals default to 100; both allow at most 100.

## Custom reward inventory

For current stock of the company's custom rewards, call `adminCustomRewardInventory`. It reports live inventory, not redemption history or spend, and it never hides or restocks anything, so don't say you did either.

* **Sold out but still showing** — to find rewards an admin may want to hide, pass `stock_status: 'out_of_stock'` and `catalog_state: 'active'`. List each reward's name with its `edit_path`. Don't suggest hiding rewards that are only partly sold out, have no options, or are already inactive.
* **Stock by size, color, or amount** — pass `reward_name` (a case-insensitive substring) and `include_options: true`. An option with no size or color is identified by its `option_name` or price.
* **Reading the numbers** — a `null` option `quantity` means no finite limit, not zero. A `null` `units_remaining` on a reward means it has no options or at least one unlimited option; use `stock_status` to tell which.
* **Active means enabled** — `catalog_state: 'active'` means the company turned the reward on. It doesn't mean every employee can redeem it.

The report pages with `page` and `per_page` (default 20, maximum 50). Follow `pagination.total_pages`, or say the answer is partial and give `pagination.total_count`. If nothing matches the filters, say so plainly.

If currency or company context would help frame the numbers, call `getCompany`. `listDepartments` or `listLocations` can help identify values to filter by; the totals report's `filters` combines properties with AND and values within a property with OR.

Present results clearly. Distinguish reward face value, monetary spend/debits, credit-card contributions, and points; preserve the currency and units returned with each value. Highlight outliers among groups such as departments or countries — "the Sales department accounts for 41% of reward spend this month" is more useful than a raw table. Don't rank or compare named people by how much they redeem; per-user totals are for looking up one person or for totals, not for leaderboards. Use report-provided full-population totals rather than re-summing page subtotals.

If the user then wants to act on specific pending redemptions they see in the report, offer to hand off to the `process-redemptions` workflow.

**Access note:** `adminRewardsTotalsReport`, `adminRewardsRedemptionsReport`, and `adminCustomRewardInventory` require `rewards:administer`. If a call fails, surface the required permission.
