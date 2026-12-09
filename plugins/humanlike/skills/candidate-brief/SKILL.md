---
name: candidate-brief
description: One-page brief on a single Humanlike candidate before an interview or decision. Use when the user names a candidate and wants a summary, interview prep, questions to ask, or their AI interview results.
argument-hint: "[candidate name or email]"
---

# Candidate brief

1. `hiring_list_candidates` with `q` set to `$ARGUMENTS`. If more than one application matches (same person,
   several jobs), ask which job.
2. `hiring_get_candidate` with the application id.
3. If there is a completed AI interview, `hiring_get_interview` with its session id for the transcript and scores.

Write the brief:

- Who: name, job applied for, stage, applied date, rating.
- Strengths and gaps against the job's requirements, each with the evidence (CV, interview answer, score).
- AI interview: result and two or three telling answers, quoted briefly.
- Five interview questions that probe the gaps.

Job-related evidence only; ignore protected characteristics. Read only: offer notes or ratings as a next step,
and save them only when the user asks (`hiring_add_note`, `hiring_rate_candidate`).
