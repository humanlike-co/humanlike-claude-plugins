---
name: post-job
description: Draft and create a job opening in Humanlike, and publish it when the user says so. Use when the user wants to post, open, write or publish a job, or turn notes or a role description into a job ad.
argument-hint: "[role, e.g. Senior Backend Engineer in Athens]"
---

# Post a job

Turn what the user gives you (`$ARGUMENTS`, notes, a pasted description) into a Humanlike job, step by step.

Tools come from the Humanlike Hiring MCP server; use the `hiring_` tools under whichever prefix your tool list
shows. If none are available, follow the `connect` skill.

## Steps

1. Check for a duplicate: call `hiring_list_jobs` with `q` set to the title. If a similar job exists, show it
   and ask whether to reuse it.
2. Draft the job and show it to the user before creating anything:
   - `title`
   - `description`: responsibilities, requirements, nice to have, benefits, how to apply. Plain, specific,
     inclusive language; no age, gender or nationality preferences.
   - `department`, `employment_type`, `location_type`, `location`, `salary_range`, `experience_level` when known.
     Ask for the salary range if missing: EU pay transparency rules expect it in the ad.
3. Only after the user approves the draft, call `hiring_create_job`. The job is created as a draft.
4. Ask whether to publish. Only on a clear yes, call `hiring_set_job_status` with `status: "published"`.
5. Offer the AI interview link for the job (`hiring_get_interview_link`) to put in outreach.

Report the job title, its status and the link the tool returns. Never publish without an explicit yes.
