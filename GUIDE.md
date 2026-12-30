# Reviewing a handoff in one OBS recording

A useful review starts with a question someone can answer from observable evidence. For the [Shuttle 42 exercise](https://vlibuilds.github.io/OBS-Audit/), the question is **did the first alert give passengers the gate the coordinator approved?**

## 1. Define what counts

Write down the trigger, the required action and the evidence that would settle it. Agree on these before opening the case. Split checks that could have different outcomes.

| Check | Trigger | Evidence to seek |
| --- | --- | --- |
| Confirm the change | A new gate is requested | Operator repeats the shuttle and gate, coordinator confirms |
| Update the record | Approval is given | Saved entry and board history agree |
| Notify passengers | A gate change affects boarding | First delivery receipt and exact gate in that message |
| Contact the desk | A follow-up call is required | Connection record or an audible response |
| Announce cancellation | Service is cancelled | Notice delivered for that service |

Use the [worksheet](https://vlibuilds.github.io/OBS-Audit/worksheet.html) to tailor the starter questions or enter the five checks above. Save a template to reuse the questions and the time margins. A template excludes case details and ratings. Keep the question text itself free of identifying details.

## 2. Choose the smallest useful window

Use **one dispatcher workstation**. In OBS Studio, place both of its displays side by side in one scene. Record a short test with fictional content. Play it back and check that you can read both screens and hear the intended audio. In the exercise, screen 1 shows the dispatch board and screen 2 shows delivery receipts.

Follow both screens on the same recording clock. If a receipt, reply or final status falls outside the recording, record the gap as **Unclear**.

1. **Locate the cue.** Start with the call time or first alert in the original recording. For stations streaming to a host, use [OBS YANK](https://github.com/vlibuilds/OBS-YANK) to browse one station by UTC time or search across ready transcripts. Play the recording to confirm the event. Note the station, segment start and offset.
2. **Keep enough context.** Include three minutes before the call, the full call and five to eight minutes after. Extend the window as needed to see the trigger and final action. With no call, use the first relevant alert or request. The example uses 09:03:00–09:08:00 with margins of 3 and 7 minutes, for a 09:00–09:15 review.
3. **Clip only if useful.** Open one finished MP4 manually in [VLip](https://github.com/vlibuilds/VLip). Use the full OBS file for a continuous clip across several YANK segments. Otherwise, check adjacent files separately. Verify the actual screen or audio before citing a transcript match.
4. **Use one clock.** In the worksheet enter a neutral source reference and the clock used. For a YANK segment that starts at 09:05:00 UTC, the first alert at file offset 04:30 is cited as 09:09:30 UTC. Check the time zone when using a local call log. A clip timer starts over, and a recording played back later can show a different date.

## 3. Follow the decision through the outcome

**Did the dispatcher understand the issue, choose an appropriate action and follow through?** Trace the first visible cue, the first observable response, the facts checked, the action and the result. Distinguish a message sent from a handoff acknowledged. Record who accepted the next step, or specify the evidence still needed. Keep the original alert and the later correction separate.

In the [YANK exercise](https://vlibuilds.github.io/OBS-YANK/) and the full practice case, the alerts occur at 09:09:30 and 09:11:55. The [VLip demo](https://vlibuilds.github.io/VLip/) uses a shorter example with different elapsed times. Use the timeline of the source you are reviewing.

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

[Practice case](https://vlibuilds.github.io/OBS-Audit/) · [Review worksheet](https://vlibuilds.github.io/OBS-Audit/worksheet.html) · [Return to OBS Audit](README.md)
