---
name: connect
description: Connect Claude Code to the user's Humanlike account, or fix it. Use when Humanlike hiring tools are missing, a Humanlike tool says Unauthorized, read only or wrong workspace, or the user asks how to sign in to Humanlike.
---

# Connect Humanlike

This plugin brings the Humanlike Hiring MCP server (`https://api.humanlike.co/mcp/hiring`). It signs in with
the user's own Humanlike account through OAuth; there is no API key to paste.

Tell the user, step by step:

1. Run `/mcp`, pick `plugin:humanlike:hiring` and choose Authenticate.
2. A browser opens humanlike.co. Sign in and approve Humanlike Hiring.
3. Back in Claude Code, the `hiring_` tools are ready.

Problems:

- "approved for reading only": the sign-in only allowed reading. Run `/mcp`, clear the authentication for
  `plugin:humanlike:hiring`, and authenticate again.
- "You have no Humanlike hiring workspace yet": create one at https://humanlike.co/hiring.
- "Unknown workspace": the tools take a `workspace` argument when the user belongs to several workspaces; use one
  of the names the error lists.
- "Rate limit exceeded": 120 tool calls a minute per user; wait a minute.
- Already using the Humanlike connector in claude.ai: that connector gives the same tools, and these skills work
  with either.
