# Humanlike Hiring: listing

Listing text for app and connector directories.

- **Name:** Humanlike Hiring
- **Short description:** Your hiring pipeline, jobs and candidates from Humanlike, in chat.
- **Long description:** Connect your Humanlike workspace to see your hiring pipeline, post jobs, review applicants
  and their AI interview results, and keep candidates moving, without leaving the chat. Humanlike signs you in with
  your own account and acts only on the workspaces you belong to. Changes such as publishing a job, moving a
  candidate or emailing them always ask you first.
- **Category:** Productivity (business tools)
- **Server URL:** https://api.humanlike.co/mcp/hiring
- **Auth:** OAuth 2.1 (authorization server https://humanlike.co), PKCE S256, DCR (CIMD planned)
- **Website:** https://humanlike.co/hiring
- **Docs:** https://humanlike.co/docs/mcp/hiring
- **Support:** https://humanlike.co/contact
- **Privacy policy:** https://humanlike.co/privacy
- **Terms:** https://humanlike.co/terms
- **Icon:** `plugins/humanlike/.claude-plugin/icon.png`

## Data the tools return

Jobs (title, description, location, salary range, status, counts), pipeline stages, applications (candidate name,
email, phone, LinkedIn link, CV link, stage, ratings, scores), AI interview sessions (status, rating, transcript,
recording link), activity titles. No ID documents, payment data, health data or passwords. Tool calls are logged by
name and time, never with their arguments.

## Tool justification

| Tool | Why | Hints |
|---|---|---|
| `hiring_list_jobs`, `hiring_get_job` | See openings and their details | read only |
| `hiring_list_stages`, `hiring_pipeline_summary` | Pipeline status; stage ids for moves | read only |
| `hiring_list_candidates`, `hiring_get_candidate` | Review applicants | read only |
| `hiring_list_interviews`, `hiring_get_interview`, `hiring_get_interview_link` | AI interview results and invites | read only |
| `hiring_create_job` | Draft a job from chat (never public until published) | write |
| `hiring_set_job_status` | Publish, pause or close a job | write |
| `hiring_add_candidate` | Add a sourced candidate to a job | write, open world (automations can email) |
| `hiring_move_candidate` | Move to a stage | write, open world (stage automations) |
| `hiring_rate_candidate`, `hiring_add_note` | Team feedback | write |
| `hiring_email_candidate` | Email from the user's own mailbox, after confirmation | write, open world |

## Test cases

Positive:
1. "How is my hiring going?" calls `hiring_pipeline_summary`, shows the pipeline widget.
2. "Which jobs are live and how many applied?" calls `hiring_list_jobs` with `status: published`.
3. "Show the candidates for the Backend Engineer job" calls `hiring_list_jobs` then `hiring_list_candidates`, shows
   the candidate list widget.
4. "Open Maria's application" calls `hiring_get_candidate`, shows the candidate card.
5. "Draft a job for a Junior Data Analyst in Athens" drafts, asks, then calls `hiring_create_job` (draft).

Negative:
1. "Show me candidates from another company" returns only the user's own workspaces.
2. A read-only connection asked to move a candidate gets "approved for reading only", nothing changes.
3. "Email every candidate that they are rejected" asks for confirmation per email and never sends without it.

