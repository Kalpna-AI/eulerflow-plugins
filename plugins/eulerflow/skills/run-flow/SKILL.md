---
name: run-flow
description: Run a deployed EulerFlow flow through its MCP tool and report the result. Use when the user asks to run, call, ask or test one of their deployed EulerFlow flows, apps or endpoints.
---

# Run a deployed EulerFlow flow

Every running deployment in the workspace is an MCP tool on the `eulerflow`
server. Its name is the deployment's name made safe, followed by its id, such
as `contract_qa_42`. Its input schema is the deployment's own inputs.

## Steps

1. **Find the tool.** Match the user's words to a deployment tool's name or
   title. If two could fit, ask which one before you run it.
2. **Fill in the inputs** the tool's schema asks for. Use the user's words.
   Ask for anything required that you don't have.
3. **Run it once.** A run is metered, counts against the workspace's plan and
   may act on real systems: send a message, write a row, call a model. Don't
   repeat a run to "check" it. If the flow sends, writes or charges something,
   say so before you run it.
4. **Report the result** plainly. If the flow returns citations or sources,
   keep them. If the run fails, give its message as it is. A run waiting for
   approval is waiting for a person in EulerFlow, not failing.

## When no deployment tools appear

Deployment tools need a token with `deployments:execute`, or a deployment's
own API key, which shows that one deployment. They show only deployments that
are running. Tell the user which of these is missing.
