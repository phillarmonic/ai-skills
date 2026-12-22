## mcpinstall

When adding install or uninstall commands, agent guidance, Agent Skills, or
lifecycle hooks to a Go MCP server, load and follow the installed `mcpinstall`
skill before hand-rolling per-host config writers or merges. Drive every host
from one `mcpinstall.Spec` and `cli.Run` rather than a separate adapter per
agent.
