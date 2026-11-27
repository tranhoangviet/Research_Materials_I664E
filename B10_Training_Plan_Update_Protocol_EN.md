# B10. Protocol for Updating Training Plans Using Coach Edits

The protocol combines player training results with coach edits and their rationale to propose a plan for the next session. GenAI uses summarized feedback as input when drafting the plan. The coach decides on the final session content.

## Inputs

| Source | Data used to create or update the plan |
|---|---|
| B2 | Player profile, skill level, objectives, most recent approved plan, and player-specific limits. |
| B4 and B9 | Drills, parameter ranges, triggers, and operating bounds. |
| B5 | Results by drill, including the number of valid observations, successful return rate, and reaction time or landing error when measured. |
| B6 | Edited fields, original and revised values, reasons, and approval decisions. |

For the first session, use the player profile and objectives, the drill library, and known limits. After each session, summarize the relevant B5 and B6 records.

## Update procedure

1. **Summarize performance.** Identify techniques to practice again, an appropriate difficulty level, and settings to review. Record the valid observation count supporting each assessment.
2. **Summarize relevant coach edits.** Normalize field paths by drill ID or type so that comparable changes can be grouped. Group by field and reason code and consider drill type, skill level, and objective. Count the distinct reviews with the same type of edit and check the direction of the change.
3. **Write update guidance.** Apply the prespecified minimum number of supporting reviews. Express recurring edits with a consistent direction as instructions for the relevant context. Record the review IDs and reasons that support the guidance. When feedback varies by context, retain the context-specific information for coach review.
4. **Generate and check a draft.** Provide training results and applicable guidance as input to GenAI. Create a plan in the B2 format. Check drill IDs, order, workload, rest periods, target zones, parameter ranges, and rules against B4, B9, and the applicable plan limits.
5. **Review and maintain traceability.** Present the draft and rationale for the coach to edit, approve, or reject. Record the prior plan ID, inputs, feedback used, and final plan ID. Log new changes in B6 for use in later planning.

## Update record form

| Item | Entry |
|---|---|
| Player ID, prior plan ID, and next session ID | |
| Summary of training outcomes by drill | |
| Review or edit IDs consulted and number of supporting reviews | |
| Update guidance and applicable context | |
| Proposed changes to drills, sequence, difficulty, or settings | |
| Validation result and coach decision | |
| Final plan ID and approval time | |
