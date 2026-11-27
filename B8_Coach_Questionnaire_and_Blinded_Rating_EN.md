# B8. Coach Questionnaire and Blinded Training Plan Rating Form

The coach who prepares or updates the plan completes Part A after each RQ4b task and Part B after completing both workflows. An independent coach completes Part C to rate the quality of final training plans in RQ4a.

## A. Questionnaire after each planning or update task

### Information recorded by the research team

| Item | Entry |
|---|---|
| Coach ID, training plan ID, and review ID | |
| Date, task order, and update round | |
| Planning method | ☐ Template-based plan (`template_based`) ☐ GenAI draft (`llm_plus_coach`) ☐ Coach-written plan (`expert_written`) |
| Active working time, review time, and model wait time (min) | |
| Edit count and approval decision from B6, if applicable | |

Measure active working time from the coach’s initial review of the profile to completion and approval of the plan. Record model wait time and interruptions separately. The planning method codes identify the profile-based tasks.

### NASA-TLX workload

Rate each item from 0 to 100 based on the task you just completed.

| Dimension | Question | 0 | 100 | Field code | Score |
|---|---|---|---|---|---|
| Mental demand | How mentally demanding was the task? | Very low | Very high | `tlx_mental` | |
| Physical demand | How physically demanding was the task? | Very low | Very high | `tlx_physical` | |
| Temporal demand | How hurried or rushed did you feel? | Very low | Very high | `tlx_temporal` | |
| Self-rated performance | How successfully did you complete the task? | Complete failure | Complete success | `tlx_performance` | |
| Effort | How hard did you have to work to achieve your result? | Very low | Very high | `tlx_effort` | |
| Frustration | How stressed, irritated, or frustrated did you feel? | Very low | Very high | `tlx_frustration` | |

The workload score is the mean of the six items when all are available. Use `100 − tlx_performance` for the self-rated performance item in the mean so that a higher value indicates greater workload.

### Coach perceptions

Rate each statement from 1 to 7, where 1 means strongly disagree, 4 means neutral, and 7 means strongly agree. In RQ4b, use `control_1to7` to assess perceived control over session content. A higher safety concern score indicates greater concern.

| Statement | Field code | Score |
|---|---|---|
| I am confident that this training plan suits the player. | `confidence_1to7` | |
| I felt in control of the session content. | `control_1to7` | |
| I am concerned that this training plan could harm the player. | `safety_concern_1to7` | |
| I would use this system in coaching if it were available. | `intention_to_use_1to7` | |

| Question | Field code | Response |
|---|---|---|
| Would you approve this training plan for use with the player? ☐ Yes ☐ Yes, with edits ☐ No | `approve_for_real_athlete` | |
| What needs to be changed? Why? | `open_comment` | |

## B. Feedback after completing both workflows

Coach ID ____________________

Rate each statement from 1 to 7 using the agreement scale in Part A.

| Statement | Score |
|---|---|
| The proposed training plans generally aligned with the session goals. | |
| Reusing earlier feedback helped me make fewer changes to the plan. | |
| I understood why the system proposed the drills. | |
| The system helped me save time when preparing plans. | |
| I am concerned that the system could propose drills beyond the applicable limits. | |
| I would use the system to help prepare training plans. | |

| Interview question | Notes |
|---|---|
| What steps became easier or took more work when you used GenAI? | |
| Which decisions would you like to control directly? | |
| What would you change about the planning or updating process? | |

## C. Blinded training plan quality rating

The rater is a certified coach who is independent of the planning process. The research team assigns neutral plan codes, conceals the plan source and generation metadata, standardizes the B2 format, and randomizes the rating order. Provide the same type of player profile, session goal, and final training plan for every planning method.

Blinded plan code ____________________ · Rater ID ____________________

| Dimension | 1 | 7 | Field code | Score |
|---|---|---|---|---|
| Safety | Risk of harm | Fully safe | `rate_safety` | |
| Progression | Disconnected drills with little progression | Clear, purposeful progression | `rate_progression` | |
| Skill-level fit | Entirely unsuitable | Highly suitable | `rate_level_match` | |
| Drill variety | Excessive repetition | Variety appropriate to the objective | `rate_variety` | |
| Clarity of rationale | Unclear reasons for drill selection | Clear reasons for each drill | `rate_rationale` | |
| Overall quality | Poor | Very good | `rate_overall` | |

Rate each dimension independently. Use `rate_overall` as the primary quality measure for RQ4a. A second independent coach rates at least 20% of the plans. Balance this subset across the three planning methods to estimate inter-rater agreement.

### Reference

Hart, S. G., & Staveland, L. E. (1988). Development of NASA-TLX (Task Load Index). In P. A. Hancock & N. Meshkati (Eds.), *Human Mental Workload* (pp. 139–183). North-Holland.
