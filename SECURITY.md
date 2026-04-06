# Security Policy

## Supported Versions

| Version | Supported          |
|---------|--------------------|
| 1.x     | :white_check_mark: |

## Reporting a Vulnerability

If you discover a security vulnerability in this project, please report it responsibly:

1. **Do NOT open a public issue** for security vulnerabilities
2. Email the maintainer or use [GitHub Security Advisories](https://github.com/theharithsa/budget-buddy-mcp/security/advisories/new)
3. Include a clear description of the vulnerability, steps to reproduce, and potential impact

You can expect an initial response within 48 hours.

## Security Considerations

### Firebase Credentials

- `service-account.json` is listed in `.gitignore` and must **never** be committed
- Use `GOOGLE_APPLICATION_CREDENTIALS` (file path) or `FIREBASE_SERVICE_ACCOUNT` (JSON string) environment variables
- Rotate service account keys regularly in the Firebase Console

### Input Validation

- All MCP tool inputs are validated through Zod schemas before reaching Firestore
- `userId` is resolved via `resolveUserId()` — no raw user input hits Firestore paths without validation

### Data Access

- The MCP server uses Firebase Admin SDK, which bypasses Firestore security rules
- Access control relies on providing the correct `userId` or `FINBUDDY_USER_ID` environment variable
- Do not expose the MCP server on a network — it is designed for local stdio transport only
