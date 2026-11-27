# B3. Three Badminton Training Plan Outlines by Skill Level

Choose an outline based on the player’s skill level, goals, and current condition. Complete B2 with drill IDs from B4, calibrated feed settings, and coach-approved progression rules from B9.

## Instructions for GenAI

1. Select an outline below based on the player’s profile, goals, and condition. Use the previous session’s results and coach feedback when available.
2. Select drill IDs from B4, give a rationale for each drill, and apply the plan limits. Use calibrated settings and rules from B9. Identify any required information the coach needs to provide.
3. Use `B2_Training_Plan_Template.json` to identify the fields to complete. Return a completed draft as a JSON object that matches `B2TrainingPlan` in `Research_Data_Schemas.json`. Keep `coach_decision`, `coach_id`, and `approved_at` set to `null` until coach review.

## 1. Beginner becoming familiar with the shuttlecock feeder

**Objective.** Become familiar with the feed rhythm and practice sending high clears deep into a target zone.

| Order | Activity | Selection guidance | B4 drill ID |
|---|---|---|---|
| 1 | Warm-up and practice with the feed rhythm | Choose one accessible landing zone and an interval appropriate for a beginner. | |
| 2 | High clears from one feed zone | Keep the landing zone consistent so the coach can observe the stroke and guide the contact point. | |
| 3 | Expand the feed zones | Progress to two zones once the player can perform the drill consistently. Allow sufficient time to move and recover position. | |
| 4 | Reduce workload and cool down | Finish with a light drill and record how well the player kept up with the feed rhythm. | |

## 2. Intermediate player practicing footwork and deep clears

**Objective.** Maintain stroke depth and accuracy while moving across several zones.

| Order | Activity | Selection guidance | B4 drill ID |
|---|---|---|---|
| 1 | Warm-up and diagonal footwork | Use an early footwork drill aligned with the skill that needs improvement. | |
| 2 | Lifts | Set an interval that allows the player to recover position before the next feed. | |
| 3 | Deep clears across multiple zones | Choose the number of zones based on court coverage and previous-session results. | |
| 4 | Drop shots and active recovery | Use a lighter drill as a transition between sets. | |
| 5 | Technique consolidation | Repeat the main objective at a coach-approved workload and record consistency. | |

## 3. Advanced player requiring a workload adjustment

**Objective.** Maintain stroke technique and depth at a workload appropriate for the player’s current condition.

| Order | Activity | Selection guidance | B4 drill ID |
|---|---|---|---|
| 1 | Warm-up and readiness check | The coach reviews fatigue, discomfort, and ability to perform the movement before setting the workload. | |
| 2 | Deep clears under time pressure | Start at an appropriate point within the permitted range and prioritize rules that reduce workload if performance declines. | |
| 3 | Active recovery and supplementary technique | The coach decides whether to include a smash or high-intensity drill after observing recovery. | |
| 4 | Cool-down | Finish with light movement and record the player’s condition for the next training plan. | |

## Information to complete when applying an outline

| Item | Entry |
|---|---|
| Player ID, session number, and date | |
| Observable objective and completion criterion | |
| Current condition and relevant restrictions | |
| Duration, feed settings, repetitions, rest, and rules for each drill | Record in B2. |
| Coach-defined conditions for reducing workload or stopping a drill | |
| Approving coach and approval date | |
