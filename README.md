# Humanlike plugins for Claude

Run your [Humanlike](https://humanlike.co) hiring from Claude Code, Cowork and claude.ai: see your pipeline, post
jobs, review and brief candidates, with AI interview results. The plugin connects to the Humanlike Hiring MCP server
at `https://api.humanlike.co/mcp/hiring` and signs in with your own Humanlike account (OAuth). It holds no keys or
data of its own.

## Install in Claude Code

```
/plugin marketplace add humanlike-co/humanlike-claude-plugins
/plugin install humanlike@humanlike
```

Then run `/mcp`, choose `plugin:humanlike:hiring` and Authenticate in the browser.

## What you get

| Command | What it does | Changes data |
|---|---|---|
| `/humanlike:hiring-pipeline [job]` | Candidates per stage, new this week, live jobs, upcoming interviews | No |
| `/humanlike:post-job [role]` | Drafts a job, creates it after you approve, publishes on a clear yes | After you approve |
| `/humanlike:review-candidates [job]` | Ranked shortlist from applications and AI interviews | Only if you ask |
| `/humanlike:candidate-brief [name]` | One-page brief and interview questions | Only if you ask |
| `/humanlike:connect` | Sign-in help and fixes | No |

The `candidate-reviewer` agent reads long applicant lists in its own context and returns a short ranking.

## Other AI tools

The same server works in ChatGPT, claude.ai connectors, Cursor, VS Code and other MCP clients: add
`https://api.humanlike.co/mcp/hiring` as a remote MCP server with OAuth. Docs: https://humanlike.co/docs/mcp/hiring

## Privacy and fairness

Tool calls go straight from your AI app to api.humanlike.co with your token; Humanlike logs which tool ran, never its
arguments. Candidate data is personal data: the skills judge only job-related evidence, and a person makes every
hiring decision. Privacy policy: https://humanlike.co/privacy. Support: https://humanlike.co/contact.

`listing/` holds the directory listing text and screenshots (sample data).

## License

MIT
