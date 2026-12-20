# Agent integrations

Run the local ANANZI check from your coding agent. Both integrations start
`arachnid check-mcp`, a read-only MCP server with one tool, `ananzi_check`.
It runs the same check as `arachnid check --json` on the folder the agent
works in. It needs no daemon, no network, no account and no token, and it
writes nothing. Paths outside that folder are refused.

You need `arachnid` 0.3.0 or later on your `PATH`. Today that is the Linux
release; macOS gets `check-mcp` with the next macOS build. Install:
<https://docs.ananzi.dev/install/>.

## Claude Code

```sh
claude plugin marketplace add ananzi-sec/arachnid
claude plugin install ananzi@ananzi
```

The plugin registers the `ananzi` MCP server and the `/ananzi:ananzi-check`
command. Then ask "run the ANANZI check", or run the command.

Without the plugin, one line does the same for the server:
`claude mcp add ananzi -- arachnid check-mcp`.

## Cursor

Copy [`cursor/.cursor/mcp.json`](cursor/.cursor/mcp.json) to `.cursor/mcp.json`
in your project (or `~/.cursor/mcp.json` for every project) and enable
`ananzi` in Cursor's MCP settings. Optionally copy the rule
[`cursor/.cursor/rules/ananzi-check.mdc`](cursor/.cursor/rules/ananzi-check.mdc)
to `.cursor/rules/`, so the agent reports results the same way. Then ask "run
the ANANZI check".

## What the result means

A result that says the check failed or did not run is not a clean result.
"No findings" covers only the rules listed. Findings give the file, line, why
it matters and what to do; the matched text is never returned. This is
detection, not prevention.

Neither integration installs the guard hooks. They block every tool call while
no daemon is running, so a fresh session would stop before the check could
run. To add them, run `arachnid init --agent claude --write` (or
`--agent cursor`) and keep `arachnid up` running.

Guide: <https://docs.ananzi.dev/quickstart/#5-ask-your-agent-to-run-the-check>.
