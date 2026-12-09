---
name: hiring-pipeline
description: Status of the user's Humanlike hiring pipeline. Use when they ask how hiring is going, what is open, how many candidates sit in each stage, what came in this week, or for a hiring standup or weekly summary. Read only.
argument-hint: "[job title or id, optional]"
---

# Hiring pipeline status

Give a short, accurate status of the user's Humanlike hiring, read only.

The tools come from the Humanlike Hiring MCP server, bundled with this plugin or added as a Humanlike connector
or app. Tool names below are the server's own names; call them under whichever prefix your tool list shows. If no
`hiring_` tools are available, follow the `connect` skill instead.

## Steps

1. If `$ARGUMENTS` names a job, call `hiring_list_jobs` with `q` set to it and pick the match. Otherwise work
   across the whole workspace.
2. Call `hiring_pipeline_summary` (with `job_id` when you have one). It returns candidates per stage and new
   applications in the last 7 days.
3. Call `hiring_list_jobs` with `status: "published"` to list what is live, with applicant counts.
4. Call `hiring_list_interviews` with `upcoming: true` for interviews still to happen.

## Answer

- One line: total candidates, new this week, live jobs.
- A small table: stage, count. Skip empty stages unless there are 8 or fewer.
- Live jobs with applicant counts, busiest first.
- Upcoming interviews (date, candidate, job), at most 5.
- One or two suggestions, such as a stage that is piling up or a job with no applicants.

If the user has more than one workspace, the tools take a `workspace` argument; say which one you used.

Never move, rate, email or add candidates from this skill. Offer it as a next step instead.
