---
name: review-candidates
description: Review and shortlist candidates for a Humanlike job. Use when the user asks who applied, who is the best fit, to screen or rank applicants, or to prepare a shortlist. Reads candidates and interview results; changes nothing unless the user asks.
argument-hint: "[job title or id]"
---

# Review candidates

Read the applicants for one job and give the user a ranked, evidence-based shortlist.

Tools come from the Humanlike Hiring MCP server; use the `hiring_` tools under whichever prefix your tool list
shows. If none are available, follow the `connect` skill.

For a long list (more than about 15 applicants), hand the reading to the `candidate-reviewer` agent so the details stay out of this conversation. <!-- claude-only -->

## Steps

1. Find the job: `hiring_list_jobs` with `q` from `$ARGUMENTS`. If several match, ask which. Then
   `hiring_get_job` for the requirements.
2. `hiring_list_candidates` with `job_id`. Leave out rejected and withdrawn applications unless asked.
3. For each remaining candidate (newest 20 at most unless the user asks for more), `hiring_get_candidate` for
   scores, ratings, AI interview results and activity. Use `hiring_get_interview` only when you need the
   transcript to settle a close call.
4. Compare each candidate with the job's stated requirements only.

## Answer

- A table: candidate, stage, rating, AI interview result, one line of evidence.
- A shortlist of 3 to 5 with the reason for each, and the gaps to probe in the next interview.
- Who looks like a poor fit and why, kindly worded.

## Fairness and privacy

- Judge only job-related evidence. Ignore and never infer age, gender, nationality, ethnicity, religion,
  disability, health, family status or photos.
- Your ranking is a suggestion for a person to decide on, not a decision. Say so.
- Do not copy CVs, emails or phone numbers into your answer unless the user asks for them.

## Changes

Only on the user's explicit request: `hiring_rate_candidate`, `hiring_add_note`, `hiring_move_candidate`.
Moving a candidate runs stage automations that can email or call them: confirm each move first.
