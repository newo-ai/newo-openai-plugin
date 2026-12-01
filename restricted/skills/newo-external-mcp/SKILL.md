---
name: newo-external-mcp
description: Configure an external MCP connector for a Newo agent. For OAuth2, prepare a Python WASM project and verify access in sandbox after the user confirms consent or requests a status check.
---

# Connect an external MCP server to a Newo agent

Use the user's language, defaulting to English. Read the [operating rules](../../references/operations.md) and [external MCP contract](../../references/agent-mcp-client.md). Perform Newo operations through Customer MCP `newo`.

When the user reports consent or asks to check an existing connection, go straight to [verification by sandbox message](../../references/agent-mcp-client.md#verify-consent-from-a-user-message). Read the active `CheckOAuth` subscription. If it is missing or still uses a custom event, prepare the updated handler in a draft within the authorized scope. Continue the check once the updated version is active.

1. Identify the exact `customer_idn`. Confirm any missing server address and authorization type. For OAuth2, identify the required scopes, consent owner and supported trigger from the MCP actor. If only preparation can be completed, state that before configuring the project. If the request includes agent behavior, confirm which tools it should use. Have the user enter secrets in the approved secure interface.
2. Check current fields with `get_integrations(integration_idn="mcp")` and existing connectors with `get_connectors`. Before writing, verify that the catalog supports the selected authorization type. Reuse a compatible connector or create one with `create_connector`. For an existing connector, send only the agreed changes in `update_connector.settings`. Read back the settings. When asked to start the connection, start any stopped connector with `run_connector`.
3. For no authorization, headers or JWT, finish after configuring the connector and completing the agreed verification. The following steps apply to OAuth2.
4. Create a dedicated persona using `create_persona` and add an actor using `add_persona_actor` with `integration_idn="mcp"` and the current MCP connector's `connector_idn`. Verify the binding and UUIDs with `get_persona`. Reuse the verified persona and actor for repeated runs of the project.
5. Prepare the local version using the [Python WASM template](../../references/agent-mcp-client.md#local-project-template). Subscribe `StartOAuth` to `user_message` on `mcp/<connector_idn>` and observe the connector results with `ObserveOAuth`. Bind `CheckOAuth` to `user_message` on `sandbox/convo_agent_sandbox` and keep its exact text filter. Activate when requested. Keep initiation in the dedicated actor context.
6. Ask an authorized Newo operator to send `user_message` from the dedicated MCP actor through a supported actor-event interface and return the event ID or timestamp. The OpenAI endpoint's `send_message` operates in sandbox. If the actor-event interface is unavailable, report that the connector and project are prepared and authorization is pending.
7. After the actor event, [find the consent link](../../references/agent-mcp-client.md#retrieve-the-consent-link) for the matching connector, actor and attempt. Share the link and expiry with the authorized user.
8. When the user says they confirmed consent or requests status, send the exact `Check MCP OAuth2 access for <connector_idn>` text with `send_message(customer_idn, text)`. The tool routes to `sandbox/convo_agent_sandbox`. Read the matching `CheckOAuth` reply in `search_conversations`. Follow the [verification procedure](../../references/agent-mcp-client.md#verify-consent-from-a-user-message) to verify current catalog access and interpret any consent failure or pending result. The check does not start another authorization attempt.

If creation, activation or consent is uncertain, read back state and events. Reauthorization uses `user_message` from the same MCP actor. Report connector and project IDNs, version UUID, and the actual authorization status.
