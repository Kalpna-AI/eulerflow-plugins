---
name: build-flow
description: Design an EulerFlow flow from EulerFlow's own cards and save it as a draft for a person to test and deploy. Use when the user asks to build, design, sketch or change an EulerFlow flow, pipeline, RAG app, agent or medical imaging workflow.
---

# Build an EulerFlow flow

EulerFlow flows are made of cards (nodes) joined by connections. You design the
flow with the EulerFlow MCP tools and save it as a **draft**. A person then
opens it in the builder, connects their accounts, tests it and deploys it. You
never deploy or run a draft, and no tool lets you.

## Steps

1. **Find the cards.** Call `eulerflow_list_components` with a few words from
   the request (`query`), and a `family` when the request settles it:
   `rag_agentic` for documents, search, chat and agents; `cv_medimage` for
   images, video and medical imaging. Every card in one flow must come from
   the same family.
2. **Read each card you plan to use.** Call `eulerflow_get_component` with its
   `node_id`. Use the setting keys, values and ranges it gives. Don't guess a
   setting from its label.
3. **Write the flow** in the shape the tools take:
   - `nodes`: each has a short unique `key`, the `node_id`, an optional
     `name`, a `config` of setting key to value, and `why`, one sentence on
     what it does here.
   - `edges`: each has `source` and `target` keys. Add `branch` (from 0) on a
     card with several outputs, such as If/Else or a router.
   - To use one card's output in a later card's setting, write
     `{{Card Name.key}}`, with the earlier card's `name`.
   - Never put API keys, passwords or file contents in `config`. The person
     connects accounts and files in the builder.
4. **Check it.** Call `eulerflow_validate_flow`. Fix every error it reports
   and check it again. Mention any warning that remains to the user.
5. **Save it.** Call `eulerflow_save_draft` with a clear `name` and a
   one-line `description`. To change a draft you saved earlier, pass its
   `flow_id`. A person's own flow is never overwritten.
6. **Hand over.** Tell the user the draft's name and the link the tool
   returns. List what they still have to do in the builder: connect accounts,
   add files, test, deploy.

## Changing an existing flow

`eulerflow_list_flows` lists the workspace's flows. `eulerflow_get_flow` reads
one. For a person's own flow it shows which settings are filled in, not
their values. Save your changes as a new draft, and say what you changed.

## When a tool is missing

The tools a token sees follow its scopes:
- `registry:read`: list, describe and check cards.
- `flows:draft`: list, read and save flows.

If the tools are missing, ask the user to create a token with those scopes
under Connect › API & MCP in EulerFlow. Then they run `/plugin`, open
EulerFlow and update the token.
