# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-04-06

### Added

- **Expense tools** (5): `finbuddy_list_expenses`, `finbuddy_get_expense`, `finbuddy_add_expense`, `finbuddy_update_expense`, `finbuddy_delete_expense`
- **Budget tools** (4): `finbuddy_list_budgets`, `finbuddy_set_budget`, `finbuddy_delete_budget`, `finbuddy_budget_status`
- **Analytics tools** (6): `finbuddy_spending_summary`, `finbuddy_category_breakdown`, `finbuddy_spending_trends`, `finbuddy_app_spending`, `finbuddy_daily_spending`, `finbuddy_financial_health`
- **Lookup tools** (1): `finbuddy_search_apps` — search the Indian app library by name or category
- Firebase Admin SDK integration with Firestore
- Zod schema validation on all tool inputs
- `resolveUserId()` with `FINBUDDY_USER_ID` env var fallback
- MCP Inspector support via `npm run inspect`
- Copilot instructions for workspace and MCP tool authoring

[1.0.0]: https://github.com/theharithsa/budget-buddy-mcp/releases/tag/v1.0.0
