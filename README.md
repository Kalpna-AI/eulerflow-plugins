# EulerFlow plugins for Claude Code

EulerFlow is a canvas where you draw a pipeline, and a runtime that turns the drawing into something callable. Nothing here is code generation: the canvas is the program. There is no file it compiles to that you then have to maintain, and no step where the drawing and the thing that runs can drift apart.

This repository is the Claude Code marketplace for **EulerFlow by Kalpna AI**.

## The `eulerflow` plugin

The plugin connects Claude Code to your EulerFlow workspace through EulerFlow's
MCP server (`/api/v1/mcp`).

- **Build flows.** The `/eulerflow:build-flow` skill designs a flow from
  EulerFlow's own cards and checks it like the builder does. It saves the flow
  as a draft for you to open, connect, test and deploy. It never deploys or
  runs anything.
- **Run flows.** Every running deployment is a tool. The `/eulerflow:run-flow`
  skill runs one and reports the result.

### Install

```bash
claude plugin marketplace add Kalpna-AI/eulerflow-plugins
claude plugin install eulerflow@eulerflow
```

When the plugin is enabled, Claude Code asks for two values:

| Setting | Value |
|---|---|
| EulerFlow address | The address you open EulerFlow at, such as `https://app.your-company.com` |
| EulerFlow token | A token from **Connect › API & MCP**. Give it `registry:read` and `flows:draft` to build flows, and `deployments:execute` to run them |

The token is kept in your system's secure credential store, not in
`settings.json`. To change either value later, run `/plugin`, open
**EulerFlow** and choose **Configure**.

### Without the plugin

Any MCP client can connect to the same server:

```bash
claude mcp add --transport http eulerflow https://<your-eulerflow>/api/v1/mcp \
  --header "Authorization: Bearer <token>"
```

## Privacy and terms

The plugin sends your requests to the EulerFlow address you configure, and
nowhere else. See the [Privacy Policy](https://eulerflow.com/privacy) and the
[Terms of Service](https://eulerflow.com/terms).

## Develop

```bash
claude plugin validate .
claude plugin validate ./plugins/eulerflow
claude --plugin-dir ./plugins/eulerflow
```
