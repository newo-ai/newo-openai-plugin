# Connect Customer MCP

The plugin uses the `newo` server configured in `.mcp.json` at the package root. Its tool endpoint ends in `/openai`. Use that connection for Newo operations. Refresh the catalog after updating or reconnecting a client that used the earlier endpoint.

## Sign in

The host handles OAuth. The current configuration uses a preregistered public client with `mode: provided`, `tokenEndpointAuthMethod: none` and scopes `openid offline_access`. The OAuth resource is the base Customer MCP address advertised by Newo, without `/openai`. The authentication method applies to the application's secret. The user still signs in to Newo. Keep passwords, cookies, tokens and secrets out of chat and tool arguments.

For a first connection, choose Connect and sign in on the page opened by the host. Use the exact registered callback for that client. For the local port and path, see the last section. Keep OAuth enabled if a redirect needs correction.

## Verify access

1. Find the `newo` tools in the host's catalog. Names can be prefixed. Read the current descriptions and schemas.
2. List accessible businesses with `get_customers`. If several match, clarify which one and read details with `get_customers(customer_idn=...)`. Multiple `chat_urls` are valid for multiple `newo_chat` connectors. Preserve the server's link format. If needed, list `get_connectors(integration_idn="newo_chat")` and verify chat availability independently of business selection.
3. Check tools required by the request against the [tool reference](mcp-tools.md). See [catalog limitations](missing-tools.md) and use the exact names from the current schema.
4. Report the specific limitation when the catalog, authorization or required operation is unavailable. Use Customer MCP as the sole route.

A user account and a business customer are separate entities. Most operations require a customer link or contractor record. Writes require an eligible role on that link. Admin status alone does not grant a link. `list_customer_accounts` and `unlink_account` require a direct link from the caller. A contractor record alone is insufficient. The server checks customer access on each request. Authorization to connect does not extend to changes across all businesses.

## Errors

| Signal | Action |
| --- | --- |
| 401 or sign-in required | Use the host's reconnection or authorization refresh flow. |
| `forbidden` | Verify the current customer's link and role. |
| `phi_restricted` | Observe the restrictions on conversations and logs. Reconnecting does not change them. |
| `invalid_input` | Correct the rejected field according to the tool schema and preserve the request's target. |
| `not_found` | Verify the customer and IDs before taking further action. |
| Write transport timeout | Check actual state and results before deciding whether to retry. |

Authenticated discovery on the OpenAI endpoint confirmed 55 tools. Verify access and scenarios on the selected customer separately.

Use `list_customer_accounts` to inspect accounts. On an explicit unlink request, pass the target email to `unlink_account`. Omit email to unlink the current account. Unlinking another account requires the owner role.

For the local public client registration, use localhost on port 8765 with the exact path `/callback`. Set both the callback address and listener port. Check the generated request and use a client that preserves the registered path without a suffix. Retain both settings for subsequent sign-in. For other hosts, use their separately registered callback.
