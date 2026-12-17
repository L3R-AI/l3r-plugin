# Security

Report a vulnerability in this plugin or the [L3R MCP server](https://mcp.l3r.io/mcp) to [security@l3r.io](mailto:security@l3r.io). Do not open a public issue.

The plugin runs no code. It holds a server address (`.mcp.json`), a skill (`skills/l3r-property/SKILL.md`) and its manifest (`.claude-plugin/plugin.json`). Every tool call goes to `mcp.l3r.io`, so the server's protections apply in full: post-quantum encryption in transit, answers signed with Ed25519 and ML-DSA-65, and a public transparency log.

See the server's [security policy](https://github.com/L3R-AI/l3r-mcp/blob/main/SECURITY.md) for those protections, what is of interest and how to test.
