# Humanlike plugin for Claude Code

Run your Humanlike hiring from Claude Code: see the pipeline, post jobs, review and brief candidates. It connects
to the Humanlike Hiring MCP server at `https://api.humanlike.co/mcp/hiring` and signs in with your own Humanlike
account (OAuth). Nothing is stored in the plugin.

## Install

```
/plugin marketplace add humanlike-co/humanlike-claude-plugins
/plugin install humanlike@humanlike
```

Then run `/mcp`, choose `plugin:humanlike:hiring`, and Authenticate in the browser.

## Skills (also slash commands)

| Command | What it does | Changes data |
|---|---|---|
| `/humanlike:hiring-pipeline [job]` | Candidates per stage, new this week, live jobs, upcoming interviews | No |
| `/humanlike:post-job [role]` | Drafts a job, creates it after you approve, publishes on a clear yes | After you approve |
| `/humanlike:review-candidates [job]` | Ranked shortlist from applications and AI interviews | Only if you ask |
| `/humanlike:candidate-brief [name]` | One-page brief and interview questions | Only if you ask |
| `/humanlike:connect` | Sign-in help and fixes | No |

Agent: `candidate-reviewer` reads long applicant lists in its own context and returns a short ranking.

## Privacy

Tool calls go from Claude Code straight to api.humanlike.co with your token; Humanlike logs which tool ran, never
its arguments. Candidate data is personal data: the skills judge only job-related evidence, and a person makes
every hiring decision. See https://humanlike.co/privacy.
