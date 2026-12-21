# Reviewing a handoff with two views

A useful review starts with a question someone can answer from observable evidence. For the [Shuttle 42 exercise](index.html), the question is **did the first alert give passengers the gate the coordinator approved?**

## 1. Define what counts

Write down the trigger, the required action and the evidence that would settle it. Agree on these before opening the case. Split checks that could have different outcomes.

| Check | Trigger | Evidence to seek |
| --- | --- | --- |
| Confirm the change | A new gate is requested | Operator repeats the shuttle and gate, coordinator confirms |
| Update the record | Approval is given | Saved entry and board history agree |
| Notify passengers | A gate change affects boarding | First delivery receipt and exact gate in that message |
| Contact the desk | A follow-up call is required | Connection record or an audible response |
| Announce cancellation | Service is cancelled | Notice delivered for that service |

Use the [worksheet](worksheet.html) to edit these questions. Save a template to reuse the questions and the time margins. A template excludes case details and ratings. Keep the question text itself free of identifying details.

## 2. Choose the smallest useful window

For a practice setup, use mock windows showing the operator’s work and an independent outcome, such as a message receipt. In OBS Studio, place the two window sources side by side. Keep both readable at playback size. Hide unrelated windows and notifications. Use an approved test scene with fictional data and consenting participants.

Show a shared cue at the start and end of the test. Confirm that the two views agree on both cues and that any required audio is present. Document clock differences. If timing drift makes the sequence uncertain, mark that check unclear and repeat the test before drawing conclusions.

In the worksheet, enter **09:03:00** and **09:08:00** for the call. Add **3 minutes before** and **7 minutes after** to include the closure and boarding. This creates a 09:00–09:15 review window. For other cases, choose margins that include the trigger and the expected outcome.

## 3. Review in two passes

First, follow the call on its own. Write down what you could verify by the time it ended. Then follow the full interval and compare the two views at each decision. Keep the original alert and its correction as distinct events.

For each check, record the time, the view and the observation. Mark **Met** when the evidence supports the action and **Missed** when it shows an error. Use **Unclear** when an applicable question cannot be settled. Use **N/A** only if the trigger never occurred. Leave unfinished checks pending.

## 4. Give useful feedback

> At 09:06:10 you saved Gate 7 correctly. At 09:09:30 the first delivery receipt still showed Gate 4. You corrected it at 09:11:55. On the next change, compare the draft against the saved board just before sending. We’ll check the first receipt together.

Keep technical follow-up separate. The reviewer can ask the desk lead to check the line log for 09:13:40. Until that evidence is available, leave the connection unclear.

## 5. Calibrate with another reviewer

Have two people review the same window independently. Compare each finding and the events they cited. If they disagree, decide whether the rule needs clearer wording, the evidence is incomplete or one person overlooked an event. Retest the revised check on a fresh example.

| Measure | How to calculate it |
| --- | --- |
| Evidence coverage | (Met + Missed) ÷ (Met + Missed + Unclear) |
| Met among conclusive checks | Met ÷ (Met + Missed) |
| Reviewer agreement | Identical findings ÷ checks both reviewers completed |

Exclude pending checks from all three measures. Exclude N/A from coverage and performance. Include N/A in agreement so differences about whether a check applies stay visible. Leave a measure unscored if its denominator is zero. Compare like windows and question sets, and keep counts next to percentages.

## 6. Close the review

Export a Markdown report before refreshing or closing the worksheet. A draft can contain pending checks. For a new case, use **Clear case, keep checks**. Work only with material you have permission to review. Keep any exports and source media in approved storage, limit access and follow the applicable retention schedule. Never upload your case material to this repository.

[Return to OBS Audit](README.md)
