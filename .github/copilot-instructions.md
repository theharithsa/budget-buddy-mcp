# FinBuddy MCP Server — Project Guidelines

## Tech Stack

- **Runtime**: Node.js 18+ with ES modules (`"type": "module"`)
- **Language**: TypeScript 5.8 with strict mode
- **MCP SDK**: `@modelcontextprotocol/sdk` — stdio transport
- **Database**: Firebase Admin SDK → Firestore
- **Validation**: Zod schemas for all tool inputs

## Project Structure

```
src/
  index.ts          ← Server entry point, tool registration
  firebase.ts       ← Firebase init, Firestore helpers, shared types
  tools/
    expenses.ts     ← Expense CRUD (5 tools)
    budgets.ts      ← Budget management (4 tools)
    analytics.ts    ← Spending analytics (6 tools)
    lookup.ts       ← App library search (1 tool)
```

## Code Conventions

- All imports use `.js` extensions (Node16 module resolution)
- Tool names are prefixed with `finbuddy_` and use snake_case
- Zod schemas are named `{Action}Schema` and exported alongside their handler function
- `userId` is optional on every tool — resolved via `resolveUserId()` which falls back to `FINBUDDY_USER_ID` env var
- Amounts are in INR. Round to 2 decimal places using `Math.round(n * 100) / 100`
- Dates use `YYYY-MM-DD` format; months use `YYYY-MM`
- Error handling in `index.ts` uses a consistent try/catch pattern that returns `{ isError: true }` with the message

## Build & Run

```bash
npm run build      # tsc → dist/
npm run dev        # tsx src/index.ts (no build step)
npm start          # node dist/index.js
npm run inspect    # MCP Inspector (browser-based tool tester)
```

## Firestore Data Model

```
/users/{userId}/expenses    → Expense documents
/users/{userId}/budgets     → Budget documents
/users/{userId}/templates   → Recurring templates
/customCategories           → User-created categories
/publicCategories           → Shared categories
```

## Security Rules

- Never commit `service-account.json` — it is in `.gitignore`
- Firebase credentials come from `GOOGLE_APPLICATION_CREDENTIALS` (file path) or `FIREBASE_SERVICE_ACCOUNT` (JSON string)
- Always validate inputs through Zod schemas before hitting Firestore
