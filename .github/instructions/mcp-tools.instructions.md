---
description: "Use when adding new MCP tools, modifying tool schemas, creating Zod validation schemas, or registering tools in index.ts. Covers the tool authoring pattern for this MCP server."
applyTo: "src/tools/**"
---
# MCP Tool Authoring

## Adding a New Tool

1. **Schema**: Define a Zod schema named `{Action}Schema` with `.describe()` on every field
2. **Handler**: Export an async function that accepts `z.infer<typeof Schema>` and returns a plain object
3. **Register**: In `src/index.ts`, call `server.tool(name, description, Schema.shape, handler)` with the standard try/catch wrapper
4. **userId**: Always include `userId: z.string().optional().describe("Firebase user ID (falls back to FINBUDDY_USER_ID env var)")` — resolve it via `resolveUserId(params.userId)`

## Tool Registration Pattern

```ts
server.tool(
  "finbuddy_<action>",
  "<one-line description>",
  MySchema.shape,
  async (params) => {
    try {
      const result = await myHandler(MySchema.parse(params));
      return { content: [{ type: "text", text: JSON.stringify(result, null, 2) }] };
    } catch (error: unknown) {
      const msg = error instanceof Error ? error.message : String(error);
      return { isError: true, content: [{ type: "text", text: `Error: ${msg}` }] };
    }
  }
);
```

## Conventions

- Tool names: `finbuddy_` prefix + snake_case verb/noun (e.g. `finbuddy_list_expenses`)
- One tool file per domain — group related schemas and handlers together
- Import collection helpers from `../firebase.js` (e.g. `userExpensesRef`, `userBudgetsRef`)
- Firestore queries fetch all docs then filter client-side when multiple field filters are needed
- Return structured objects with counts, totals, and pagination metadata where applicable
- Throw descriptive errors that suggest the correct tool to use (e.g. "Use finbuddy_list_expenses to find valid IDs")
