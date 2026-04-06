# Contributing to FinBuddy MCP Server

Thanks for your interest in contributing! This MCP server powers FinBuddy's AI agent integrations.

## Development Setup

```bash
# Clone
git clone https://github.com/theharithsa/budget-buddy-mcp.git
cd budget-buddy-mcp

# Install
npm install

# Build
npm run build

# Dev mode (no build step)
npm run dev

# Test tools interactively
npm run inspect
```

### Firebase Credentials

You need a Firebase service account for the `finbuddy-2025` project:

1. Go to Firebase Console → Project Settings → Service Accounts
2. Generate a new private key
3. Save as `service-account.json` in the project root (git-ignored)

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

## Adding a New Tool

1. Define a Zod schema named `{Action}Schema` in the appropriate `src/tools/*.ts` file
2. Export an async handler function that takes `z.infer<typeof Schema>`
3. Register in `src/index.ts` using `server.tool()` with the standard try/catch wrapper
4. Use the `finbuddy_` prefix and snake_case for tool names

See `.github/instructions/mcp-tools.instructions.md` for the full pattern.

## Code Conventions

- **Imports**: Always use `.js` extensions (Node16 module resolution)
- **userId**: Always optional — resolved via `resolveUserId()` falling back to `FINBUDDY_USER_ID` env var
- **Amounts**: INR, rounded to 2 decimal places with `Math.round(n * 100) / 100`
- **Dates**: `YYYY-MM-DD` for dates, `YYYY-MM` for months
- **No `any`**: Use proper types throughout

## Commit Conventions

Use [Conventional Commits](https://www.conventionalcommits.org/):

```
feat(mcp): add recurring template tools
fix(analytics): correct rounding in daily spending
docs: update tool descriptions in README
chore: bump MCP SDK to 1.13.0
```

## Pull Request Process

1. Fork the repo and create a feature branch from `main`
2. Make your changes following the conventions above
3. Run `npm run build` — must compile cleanly with zero errors
4. Update `README.md` if you add/change tools
5. Submit a PR with a clear description of what changed and why

## Code of Conduct

This project follows the [Contributor Covenant](CODE_OF_CONDUCT.md). Be respectful and constructive.
