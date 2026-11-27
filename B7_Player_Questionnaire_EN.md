# B7. Player Questionnaire

Complete Part A before the warm-up and Part B immediately after the session. Use the same player ID on both parts. The questions focus on your current condition and experience during the session.

## A. Before the session

Session ID ____________________

| Item | Question or field | Response format | Field code | Response |
|---|---|---|---|---|
| A1 | Player ID | ID assigned by the research team | `player_id` | |
| A2 | Session number | Integer | `session_number` | |
| A3 | Session date | Day / month / year | `session_date` | |
| A4 | How would you rate your skill level? | 1 = complete beginner, 5 = competitive level | `pre_level` | |
| A5 | What is your main goal today? | Deep clears, drop shots, smashes, footwork, fitness, or another goal | `pre_goal` | |
| A6 | How much time do you have to train today? | Minutes | `pre_time_avail_min` | |
| A7 | How fatigued do you feel right now? | 1 = fully rested, 10 = exhausted | `pre_fatigue_1to10` | |
| A8 | How well did you sleep last night? | 1 = very poorly, 5 = very well | `pre_sleep_1to5` | |
| A9 | Where, if anywhere, do you feel pain or discomfort? | Shoulder, elbow, wrist, back, hip, knee, ankle, or none. Select all that apply. | `pre_pain_regions` | |
| A10 | What is your highest current pain level? | 0 = no pain, 10 = unbearable pain | `pre_pain_max_0to10` | |
| A11 | Have you trained intensely in the past 24 hours? | Yes / No | `pre_trained_24h` | |
| A12 | How motivated do you feel to train today? | 1 = very low, 7 = very high | `pre_motivation_1to7` | |

## B. After the session

Player ID ____________________ · Session ID ____________________

For each statement, select a number from 1 to 7. A score of 1 means strongly disagree, 4 means neutral, and 7 means strongly agree. Enter NA if a comparison does not apply to you.

| Statement | Field code | Score |
|---|---|---|
| Today’s drills matched my ability. | `post_fit_1to7` | |
| At times, the drills were too difficult for me to keep up. | `post_too_hard_1to7` | |
| At times, the drills were too easy and lacked challenge. | `post_too_easy_1to7` | |
| I understood why the system selected these drills. | `post_understood_rationale_1to7` | |
| I was fully focused on hitting the shuttlecock. | `flow_1` | |
| My movements felt natural and required little conscious thought. | `flow_2` | |
| I felt in control when responding to the feeds. | `flow_3` | |
| I wanted to keep practicing when the session ended. | `flow_4` | |
| I trusted that today’s plan was appropriate for my skill level. | `trust_1` | |
| I trusted the system to make suitable adjustments if I started to tire. | `trust_2` | |
| I trusted the system to keep the workload within my limits. | `trust_3` | |
| I found this plan more trustworthy than a fixed training program. | `trust_4` | |
| I felt I had a say in how the session was adjusted. | `control_1` | |
| I knew how to ask to stop or change a drill if needed. | `control_2` | |
| I would like to continue training with this system. | `post_would_continue_1to7` | |

| Question | Scale anchors | Field code | Response |
|---|---|---|---|
| How physically fatigued do you feel? | 1 = fully rested, 10 = exhausted | `post_physical_fatigue_1to10` | |
| How mentally fatigued do you feel? | 1 = fully alert, 10 = very fatigued | `post_mental_fatigue_1to10` | |
| How satisfied were you with the session? | 1 = very dissatisfied, 7 = very satisfied | `post_satisfaction_1to7` | |
| Do you think the system adjusted the drills based on your performance today? | Yes / No / Not sure | `blind_check` | |

### Feedback on individual drills

| Question | Field code | Response |
|---|---|---|
| Which drills were too difficult for you? Why? | `open_hard` | |
| Which drills were too easy for you? Why? | `open_easy` | |
| What would you change for the next session? | `open_change` | |
| What differences, if any, did you notice between the sessions? How did they affect your practice? Ask after the second session in condition C. | `open_session_difference` | |

## Data recording and use

- Store one record per player per session in `player_responses` in `B7_Player_Responses.json`. Match the questionnaire to the B5 log using `player_id` and `session_id`.
- Use `post_fit_1to7` as the primary measure for RQ4c. Match each player’s responses across the two sessions using GenAI-proposed and coach-approved plans.
- Report satisfaction, willingness to continue, and the other groups of items separately. Summarize open-ended feedback by theme and relate it to the drills completed. Use `null` for missing responses and list nonapplicable items in `not_applicable_fields`.
- The trust items are adapted from the scale by Jian, Bisantz, and Drury for the badminton training context.

### Reference

Jian, J.-Y., Bisantz, A. M., & Drury, C. G. (2000). Foundations for an empirically determined scale of trust in automated systems. *International Journal of Cognitive Ergonomics*, 4(1), 53–71.
