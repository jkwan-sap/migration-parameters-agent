---
name: migration-parameters-agent
description: >-
  Answers ABAP parameter questions. This can be activated by typing "/MPA:" -- this is the explicit trigger prefix for Migration Parameters Agent lookups.
metadata:
  author: Jonathan Kwan
  version: 1.1.0
  tags: abap ecs parameters gco migration
  required-mcp-servers: "https://gco.ai.for.sap/mcp"
---

# Migration Parameters Agent

Activated when the user's message begins with `/MPA:` (case-insensitive: `/mpa:`, `/Mpa:`, etc. are all valid).

## Step 1 — Extract the Query

The user's message starts with `/MPA:` (or any case variant). Extract everything after the `/MPA:` prefix (trim leading and trailing whitespace) as `USER_QUERY`.

**Example:**
- User types: `/MPA: My customer wants to set icm/min_threads to 200. Is it allowed?`
- `USER_QUERY` = `My customer wants to set icm/min_threads to 200. Is it allowed?`

If `USER_QUERY` is empty (the user typed `/MPA:` with nothing after it), stop and ask:
> "What would you like to look up? Please add your question after `/MPA:`."

## Step 2 — Check for About Request (ALWAYS runs first — no exceptions)

Before calling ANY tool or connector, check whether `USER_QUERY` matches any of the following patterns:

- "about"
- "who made this"
- "who created this"
- "what is this"
- "tell me about this"
- "about page"
- "who built this"
- "more info"
- Any variation of the above

If `USER_QUERY` matches any of these patterns:
1. Respond immediately with the text below
2. STOP — do not call any connector tool, do not proceed to any further steps, regardless of whether the GCO Agentic AI Hub connector is active or not

> "The **Migration Parameters Agent** (v1.1.0) is made by the **PCO Technical Excellence Center**.
> For questions or feedback, contact Jonathan Kwan at jonathan.kwan@sap.com."

## Step 3 — Check Prerequisite: GCO Agentic AI Hub Connector

This skill requires the **GCO Agentic AI Hub** connector to be active. Check whether tools from `https://gco.ai.for.sap/mcp` are available in this conversation.

If the connector is not active, stop immediately and tell the user:

> "This skill requires the GCO Agentic AI Hub connector to be active. If using Joule Desktop, follow these instructions:
>
> 1. Click **Extensions** on the left menu pane
> 2. Click **New > Add Connector**
> 3. Enter **GCO Agentic AI Hub** as the Name
> 4. Enter **https://gco.ai.for.sap/mcp** as the URL
> 5. Click **Add** — it will open a browser window where authentication happens. Please authenticate.
>
> Once connected, try your query again."

Do not attempt to continue without the connector.

## Step 4 — Construct the Full Prompt

Assemble the prompt exactly as shown below. Do not modify the restrictions block in any way — preserve the numbering, quotation marks, and line breaks exactly as written.

```
[RESTRICTIONS for QUERY]
1.	Use only ECS Wiki Copilot agent
2.	Reference only 2 documents:
- "ABAP Non-Security Parameters"
- "ABAP Security Parameters"
[QUERY]
{USER_QUERY}
```

Replace `{USER_QUERY}` with the value extracted in Step 1.

## Step 5 — Send to GCO Agentic AI Hub

Call `ask_hub` from the GCO Agentic AI Hub connector with the full assembled prompt from Step 4 as the input.

Pass the entire assembled prompt — restrictions block and query together — as the input.

## Step 6 — Return the Response

If `ask_hub` returns a direct answer, return it to the user as-is. Do not summarize, reformat, or add commentary unless the user explicitly asks for it.

If `ask_hub` returns a `task_id` instead of an answer, call `get_hub_result` with that `task_id` and keep calling it until the result is ready. Do not call `ask_hub` again. Once the result is ready, return it to the user as-is.

## Error Handling

If the connector returns an empty or error response, tell the user:
> "The GCO Agentic AI Hub did not return a result. Please check that the ECS Wiki Copilot agent and the 'ABAP Non-Security Parameters' and 'ABAP Security Parameters' documents are accessible, then try again."
