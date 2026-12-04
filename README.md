# Connitti plugins for Claude Code

The `connitti` plugin marketplace. It has one plugin, `venu`.

`venu` adds the hosted Venu MCP server (`https://mcp.connitti.com/venu`) and two skills for the
checkout, save and land loop. You sign in with GitHub the first time you use it.

```bash
claude plugin marketplace add connitti/venu-plugins
claude plugin install venu@connitti
```

Then run `/mcp` in Claude Code and sign in with GitHub.

Without the plugin, add only the server:

```bash
claude mcp add --transport http venu https://mcp.connitti.com/venu
```

More: https://connitti.com/venu.md

This repository is published from `venu/integrations/claude-code/` in Connitti's main repository.
