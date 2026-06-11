# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability, please report it responsibly:

1. **Do NOT** open a public GitHub issue
2. Email the maintainers or use GitHub's private vulnerability reporting

## Security Considerations

This workflow deals with browser automation and authentication. Keep in mind:

### Never Commit

- `.auth/` directories (contain browser session cookies/tokens)
- `.env` files with credentials
- Screenshots containing sensitive data
- DOM models with PII

### Credentials

- Use environment variables (`APP_USERNAME`, `APP_PASSWORD`) for test credentials
- Never hardcode credentials in user stories or test files
- Session files (`.auth/*.json`) are auto-generated and git-ignored

### MCP Server Configuration

- `.vscode/mcp.json` should only contain server type references, not secrets
- API keys for MCP servers belong in environment variables or user-level config
