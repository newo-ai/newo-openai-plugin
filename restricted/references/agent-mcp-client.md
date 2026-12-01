# External MCP for a Newo agent

[newo-external-mcp](../skills/newo-external-mcp/SKILL.md) connects an external server through a Newo customer's connector. For OAuth2 it prepares a local project that starts authorization from the dedicated MCP actor and verifies current catalog access after a sandbox message.

This procedure draws on the Confluence pages “MCP Usage” (323944449, version 4), “MCP: tools & OAuth2” (615940100, version 5) and “Projects v2: Overview and Key Components” (506101766, version 2). Use the current Customer MCP schemas for creation and updates.

For runtime tool discovery and generation after setup, use the [Python action reference](python-actions.md#events-messages-and-integrations) and [development guide](agent-development.md#generate-text-structured-results-or-a-stream).

## Inputs

Identify the `customer_idn`, MCP server address and authorization method. Supported methods include no authorization, headers, JWT and OAuth2. Confirm the intended use, existing connection and required tools. For OAuth2, find out which scopes the provider needs and who will open the consent link. A preconfigured `client_id` may be optional when the provider supports discovery and client registration.

Use a unique connector IDN containing ASCII letters, digits and underscores. Start with a letter or underscore. A customer connector with the same IDN takes precedence over a global AvailableMCP. The top-level `title` names the connector. Use `settings.title` to name the MCP server if the field is supported and needed.

## Create or update the connector

1. Read `get_integrations(integration_idn="mcp")` and `get_connectors(customer_idn, integration_idn="mcp")`. Verify field type, availability and write support before creation. Record the current state of a connector you plan to reuse.
2. Set `settings.url` to the requested address. For a new connector without authorization, leave authorization settings empty. The header and JWT formats from “MCP Usage” apply when the metadata declares a string field named `auth`. Serialize the corresponding object as a JSON string once.

   ```json
   {"type":"headers","data":{"HeaderName":"VALUE_FROM_SECURE_INPUT"}}
   ```

   ```json
   {"type":"jwt","data":"VALUE_FROM_SECURE_INPUT"}
   ```

   Have the user enter secrets through the approved secure interface. Report only whether they are configured.

3. For interactive OAuth2, use `auth_type="oauth2"` and optional `oauth2_scopes` when the current metadata declares these IDs. The scope list defaults to empty. Use the representation supported by the field and tool. Customer MCP `settings` accepts strings and numbers. If scopes must be entered as a list and string encoding is unconfirmed, use a supported connector settings interface. Use the default when the request requires no specific scopes.

   If the catalog only shows the string field `auth`, verify how interactive OAuth2 is enabled in this deployment. The older `auth.type="oauth2"` JSON format alone does not establish support for `oauth2_start`. If the OAuth2 mode cannot be set through a supported interface, stop before creating the project and report the specific gap.

4. Create the connector with `create_connector(customer_idn, integration_idn="mcp", connector_idn, title, settings)`. For an existing connector, pass only agreed fields in `update_connector.settings`. Read back the address, authorization mode and scopes with `get_connectors`. New connectors start stopped. When asked to start the connection, use `run_connector(customer_idn, integration_idn="mcp", connector_idn, is_run=true)` and verify its status.
5. For a connection without OAuth2, finish with connector configuration and the agreed verification. The rest of this procedure applies to OAuth2.

## Prepare the persona, actor and local OAuth2 project

1. Check access and project IDs with `list_projects(customer_idn)`. Use a dedicated project clearly associated with the connector, such as `mcp_oauth_<connector_idn>`. For a repeat request, read the existing project and verify its subscriptions, connector and actor binding.
2. Call `create_persona(customer_idn, name)`. Pass `customer_idn`, the returned `persona_id`, `integration_idn="mcp"`, the current `connector_idn`, `name` and a service `external_id` such as `oauth2_init_<connector_idn>` to `add_persona_actor`. Use `get_persona` to verify the UUIDs and the actor's connector. Reuse the verified persona and actor UUIDs from the project on subsequent runs.
3. For a new project, call `create_project(customer_idn, idn, title)` and `create_project_version(customer_idn, project_idn)` without a source version. For a published project, fork its active local version with `source_project_version_id`. Replace the legacy `StartOAuth` subscription to `init_mcp` with `user_message` on the same MCP connector. Remove any old global OAuth2 subscription to `project_publish_finish` or `project_publish_finished`. If the project still uses `RouteOAuth`, remove that skill, its obsolete subscription and its file using `delete_paths`.
4. Verify that `sandbox/convo_agent_sandbox` is running using `get_connectors(customer_idn, integration_idn="sandbox")`. Check the active projects for other handlers that respond to the status command. Write the template files with `write_project_version_files`. Substitute the verified `MCP_CONNECTOR_IDN`, `MCP_PERSONA_ID` and `MCP_ACTOR_ID`. When updating an older template, replace its custom sandbox check subscription with the `OAuthVerification` flow below. Preserve unrelated subscriptions and files. Read the files back. Record the previous version UUID and activate the draft when requested. Verify the active version with `list_projects`.

## Send user_message from the MCP actor

1. Confirm the connector is running and the project is active. Use a separately authorized Newo actor-event interface with the exact `customer_idn`, MCP actor UUID, event IDN `user_message` and a text argument such as `Start MCP OAuth2 authorization`. Capture the returned event ID or time. If the required actor-event interface is unavailable, report authorization as pending.
2. `StartOAuth` receives `user_message` on `mcp/<connector_idn>`, checks the actual actor and persona, then sends `oauth2_start` with `newo.commands.send`. The OpenAI Customer MCP `send_message` tool uses a sandbox actor. Global events, including `project_publish_finish`, lack the required context.
3. Verify `StartOAuth` and the command with `search_logs(external_event_id=...)`. Query `search_conversations` from `sent_at` with `connector="mcp/<connector_idn>"`, `event_names=["user_message"]` and `user_actor_ids=[...]`. Match `external_event_id`, `user_actor_id` and `user_persona_id`. On timeout, check acts and logs before retrying. For reauthorization, send another `user_message` through the same actor-event interface.

## Local project template

`project.yaml`

```yaml
name: External MCP OAuth setup
agents:
  ExternalMcpOAuth:
    flows:
      OAuthSetup:
        skills:
          StartOAuth:
            execution_path: skills/StartOAuth.py
            runner_type: python_wasm
            parameters: []
          ObserveOAuth:
            execution_path: skills/ObserveOAuth.py
            runner_type: python_wasm
            parameters: []
        subscriptions:
          - idn: user_message
            integration_idn: mcp
            connector_idn: "MCP_CONNECTOR_IDN"
            interrupt_mode: queue
            skill_selector: skill_idn
            skill_idn: StartOAuth
          - idn: oauth2_link
            integration_idn: mcp
            connector_idn: "MCP_CONNECTOR_IDN"
            interrupt_mode: queue
            skill_selector: skill_idn
            skill_idn: ObserveOAuth
          - idn: oauth2_success
            integration_idn: mcp
            connector_idn: "MCP_CONNECTOR_IDN"
            interrupt_mode: queue
            skill_selector: skill_idn
            skill_idn: ObserveOAuth
          - idn: oauth2_error
            integration_idn: mcp
            connector_idn: "MCP_CONNECTOR_IDN"
            interrupt_mode: queue
            skill_selector: skill_idn
            skill_idn: ObserveOAuth
        state_fields: []
      OAuthVerification:
        skills:
          CheckOAuth:
            execution_path: skills/CheckOAuth.py
            runner_type: python_wasm
            parameters: []
        subscriptions:
          - idn: user_message
            integration_idn: sandbox
            connector_idn: convo_agent_sandbox
            interrupt_mode: queue
            skill_selector: skill_idn
            skill_idn: CheckOAuth
        state_fields: []
```

`skills/StartOAuth.py`

```python
from uuid import UUID

import newo


def main() -> None:
    actor = newo.actors.get()
    if (
        actor.id != UUID("MCP_ACTOR_ID")
        or actor.persona_id != UUID("MCP_PERSONA_ID")
        or actor.integration_idn != "mcp"
        or actor.connector_idn != "MCP_CONNECTOR_IDN"
    ):
        raise ValueError("Unexpected actor for MCP OAuth2 initialization")

    newo.commands.send(
        integration_idn="mcp",
        connector_idn="MCP_CONNECTOR_IDN",
        command_idn="oauth2_start",
    )
```

`skills/ObserveOAuth.py`

```python
def main() -> str:
    return "mcp_oauth_event_observed"
```

`skills/CheckOAuth.py`

```python
import newo


CONNECTOR_IDN = "MCP_CONNECTOR_IDN"
CHECK_TEXT = f"Check MCP OAuth2 access for {CONNECTOR_IDN}"


def main() -> str | None:
    act = newo.acts.get_triggered()
    if CHECK_TEXT not in (act.text, act.original_text):
        return None

    actor = newo.actors.get()
    if (
        actor.integration_idn != "sandbox"
        or actor.connector_idn != "convo_agent_sandbox"
    ):
        raise ValueError("OAuth2 status checks require the configured sandbox connector")

    try:
        newo.mcp.get_tools(mcp_idn=CONNECTOR_IDN)
    except newo.ServiceError:
        status = "catalog_unverified"
    else:
        status = "catalog_verified"

    newo.messages.send(message=f"MCP OAuth2 check for {CONNECTOR_IDN}: {status}")
    return status
```

`ObserveOAuth` records an execution marker. Read consent and result details from the connector's acts. The final browser callback can have a different event ID from the start and can omit the command act ID.

`CheckOAuth` handles only the exact connector-specific status text. Other sandbox messages cause no catalog request or reply from this handler. In the supported OAuth2 integration, the server resolves the customer MCP connector and requires its successful OAuth2 state and usable grant before calling the provider's tool listing. The check calls only discovery and sends a fixed status to the current sandbox actor. It does not invoke any discovered tool and does not expose definitions, tokens, consent links or provider errors in its reply.

## Retrieve the consent link

`newo.commands.send` starts authorization asynchronously. Query `search_conversations` from the time of the initiating `user_message` with `connector="mcp/<connector_idn>"`, `turn_type="custom"` and `event_names=["oauth2_link","oauth2_success","oauth2_error"]`. Match the connector, time and logs for the attempt. A result event can have its own `external_event_id`. If acts are unavailable, say which confirmation is missing.

| Event | Action |
| --- | --- |
| `oauth2_link` | Read `authorization_url` and `expires_at` from the arguments. Share the link and expiration with the authorized user. Record the status as awaiting consent. |
| `oauth2_success` | Record observed consent for the matching connector and actor. The event has no arguments. |
| `oauth2_error` | Report `code`, `error_type` and a safe summary of `reason`. For `409`, check the authorization type. For `410`, check the attempt expiry. For `403`, check the user's or provider's decision. For `502`, check discovery and registration. Retry after resolving the cause or on an agreed request. |

If the server reports unsupported CIMD or DCR, register an OAuth2 client with the provider. Confirm the `client_id` and direct the owner to the approved secure interface for `oauth2_client_secret`. Use these fields only as supported by the current deployment. Keep secrets out of project code and output. After configuration, repeat the actor-event procedure and verify the new link.

## Verify consent from a user message

1. When the user says they confirmed access or asks for status, verify the intended customer MCP connector is present, running and configured for OAuth2. Verify that `sandbox/convo_agent_sandbox` is running and `CheckOAuth` is subscribed to `user_message` there. Call `send_message(customer_idn, text="Check MCP OAuth2 access for <connector_idn>")` with the exact IDN of the MCP connector in the text. Omit `actor_external_id` for a fresh sandbox session. The user message requests the check. The project tests actual access.
2. Record `actor_id`, `external_event_id` and `sent_at`. Read `search_conversations` on `sandbox/convo_agent_sandbox` from `sent_at`. Match the actor and the exact `MCP OAuth2 check for <connector_idn>:` reply with `is_agent=true`, `flow_idn="OAuthVerification"` and `skill_idn="CheckOAuth"`. Match `external_event_id` when present. If the reply or its execution metadata is missing, verify the result in `search_logs(external_event_id=..., skill_idn="CheckOAuth")`. A queued send does not confirm access.
3. Report `catalog_verified` as confirmed current catalog access. To confirm a specific consent attempt, identify its `oauth2_success` by connector, dedicated actor and time, and use a verified correlation ID when attempts overlap. For `catalog_unverified` or a missing reply, inspect the matching MCP result acts and sandbox logs. Report an `oauth2_error` attributed to the attempt as an authorization failure. If the attempt cannot be matched or the catalog read failed for another reason, report that limitation. A sandbox status check never sends `oauth2_start` or creates another consent request.

## Verify the tool catalog

`newo.mcp.get_tools(mcp_idn=...)` in Python WASM reads a connector's tool catalog for the current customer. Use `tool_names` for exact names and `query` to search names and descriptions. Omit the names list to request all tools. An empty list returns no tools. Authorization or external server errors can prevent catalog reads. A successful call confirms access to the tool definitions.

For an authorized Newo agent scenario, restrict `newo.models.MCPTool` in `newo.generation.generate_structured` to the verified `server_idn` and an explicit `allowed_tools` list. An empty list disables tools for that server. For the `platform_tools` attribute, verify the actual scenario's contract separately. Stop after catalog discovery when verifying a connection. Use only the plugin's exposed operations for requests in the plugin chat.
