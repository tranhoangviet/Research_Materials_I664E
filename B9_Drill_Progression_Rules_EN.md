# B9. Drill Progression Rules

A progression rule defines the condition and limits for adjusting difficulty. GenAI selects rules from the catalog when preparing the plan. The coach approves the rules and their settings in B2. The controller applies the within-session rules at the feed, set, or drill level, depending on the trigger.

## Rule specification and entry form

| Component | Information to record | Entry |
|---|---|---|
| `rule_id` | Rule ID | |
| `applies_to` | B4 drill IDs or session scope | |
| `trigger` | Signal, comparison, threshold, and observation window | |
| `action` | Parameter to change, direction, step size, and lower and upper bounds | |
| `guard` | Feed cooldown, maximum applications per drill, and reset condition to prevent oscillation | |
| `rationale_template` | Reason for selecting the rule and conditions in which it suits the player | |
| Coach approval | Approval of the settings and scope in B2 | |

Use calibration data and coach-approved limits to set thresholds and step sizes. The same input signals and preceding state must produce the same decision.

## Within-session rules

| ID | Rule | Trigger | Permitted change |
|---|---|---|---|
| `PR-01` | Hold settings | The drill requires stable settings | Keep the approved initial settings. |
| `PR-02` | Progress by one step | The successful return streak reaches the approved length | Increase difficulty by changing one parameter, such as increasing speed or shortening the feed interval. |
| `PR-03` | Increase difficulty after stable performance | The return rate meets the threshold within the specified window | Shorten the feed interval and expand the target zones by the approved amounts. |
| `PR-04` | Expand target zones | The return rate is stable in a footwork drill | Add approved target zones and keep the feed speed. |
| `PR-05` | Reduce workload after a decline | A streak of missed returns or a low return rate meets the approved condition | Reduce speed, lengthen the feed interval, and narrow the target zones by the approved amounts. |
| `PR-06` | Adjust to reaction time | Mean reaction time exceeds the player-specific threshold | Lengthen the feed interval and log the event for the coach. |
| `PR-07` | Change the feed pattern | The specified number of feeds has been delivered | Switch between coach-approved feed patterns. |
| `PR-08` | Progress between sets | A set ends and meets the rule criterion | Adjust difficulty by one step for the next set. |
| `PR-09` | Stop an overly demanding drill | The return rate remains below the approved threshold | End the drill, begin the rest period in the plan, and alert the coach. |

## Between-session rules

| ID | Rule | Input | Proposed change in the plan |
|---|---|---|---|
| `PR-10` | Adjust starting difficulty | Trend across the three most recent sessions when sufficient data are available | Baseline feed speed and distribution of drills by intensity. |
| `PR-11` | Allocate time by stroke type | Return outcomes by `stroke_type` | Proportion of session time for each stroke group. |
| `PR-12` | Adjust rest periods | Recovery information between sets across sessions | Rest duration `rest_s` for coach approval in the next session. |

## Signals and operating bounds

- Derive the return rate for each rule’s observation window and consecutive successes or failures from `player_return` in B5. Use `player_reaction_time_ms` when sufficient observations are available.
- Use self-reported fatigue from B7 to inform planning by the coach and GenAI. The coach may reduce workload or stop a drill based on observations of the player.
- Check each change against the intersection of equipment limits, the B4 drill range, the rule bounds, and the limits approved in B2. When a required signal is missing or the intersection has no valid setting, keep the approved setting in use or pause as specified in the session protocol.

## Adjustment event record

| Field | Information to record |
|---|---|
| `session_id`, `plan_id`, `drill_id`, `shot_index` | Session, approved plan version, drill, and feed. |
| `rule_id` | ID of the rule evaluated. |
| `trigger_snapshot` | Signal values and observation window at evaluation. |
| `action_applied` | Parameter, original and final values, bounds check, and application status. |
| `bounds_source` | Source of the bounds and plan version used for the check. |
| `fires_this_drill` | Number of times the rule has been applied during the drill. |

Record when a trigger is met and the value remains unchanged because it has reached a bound. Use this record with B5 to compare actual adjustments with the approved rules.
