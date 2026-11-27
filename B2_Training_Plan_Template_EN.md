# B2. Shared Training Plan Template for Coaches

Use the same form to prepare, revise, and approve training plans. State the session objective as an observable outcome. Select drill IDs from B4 and progression rules from B9.

## A. Session information

| Item | Entry | Field |
|---|---|---|
| Training plan ID | | `plan_id` |
| Player ID | | `player_id` |
| Session number | | `session_number` |
| Session date | | `session_date` |
| Planned total duration (min) | | `session_duration_min` |
| Technical objective for the session | | `session_goal` |

## B. Player profile

| Item | Entry | Field |
|---|---|---|
| Skill level | ☐ Beginner ☐ Intermediate ☐ Advanced | `player_snapshot.level` |
| Successful return rate in the previous session (0–1) | | `player_snapshot.return_rate` |
| Mean time from release to racket contact (ms) | | `player_snapshot.reaction_time_ms` |
| Injury or restriction relevant to the drills | | `player_snapshot.limitations` |
| Coach notes from the previous session | | `player_snapshot.notes` |

Use results from the previous session when available. Record relevant restrictions before selecting drills and approving the plan.

## C. Coach-approved limits

| Item | Entry | Field |
|---|---|---|
| Maximum feed speed (km/h) | | `constraints.max_speed_kmh` |
| Permitted target zones | | `constraints.allowed_zones` |
| Maximum session duration (min) | | `constraints.max_session_min` |
| Maximum number of consecutive drills at intensity 4 or above | | `constraints.max_consecutive_high_intensity` |
| Required rest after a high-intensity set | ☐ Yes ☐ No | `constraints.mandatory_rest` |

## D. Drill sequence

| Order | Drill ID and name | Repetitions | Speed (km/h) | Target zones | Feed interval (s) | Rest (s) | Rule IDs |
|---|---|---|---|---|---|---|---|
| 1 | | | | | | | |
| 2 | | | | | | | |
| 3 | | | | | | | |
| 4 | | | | | | | |
| 5 | | | | | | | |
| 6 | | | | | | | |

Each row corresponds to an item in `drills[]` with fields `order`, `drill_id`, `name_vi`, `reps`, `speed_range_kmh`, `target_zones`, `interval_s`, `rest_s`, and `progression_rules`. Use the drill ID to look up the Vietnamese or English name in B4.

| Drill order | Rationale for selection and position in the session (`rationale`) |
|---|---|
| 1 | |
| 2 | |
| 3 | |
| 4 | |
| 5 | |
| 6 | |

## E. Progression rules

| Rule ID | Applicable drill | Trigger and parameters that may change | Adjustment bounds | Coach approved |
|---|---|---|---|---|
| | | | | ☐ |
| | | | | ☐ |
| | | | | ☐ |

The coach confirms which rules may be applied within the bounds of B4, B9, and the training plan.

## F. Decision and approval

| Item | Entry |
|---|---|
| Decision | ☐ Approved as submitted ☐ Approved with edits ☐ Rejected |
| Number of fields edited | |
| Time spent reading, editing, and deciding (min) | |
| Main reasons or coach notes | |
| Coach ID | |
| Approval signature | |
| Approval date and time | |

Record field-level edits and reasons in B6. Send the approved plan to the robot controller after checking the applicable limits.
