# OBS Audit

[1. OBS YANK · Find the recording](https://github.com/vlibuilds/OBS-YANK) → [2. VLip · Clip the incident](https://github.com/vlibuilds/VLip) → **3. OBS Audit · Review the evidence**

**[Try the practice case](https://vlibuilds.github.io/OBS-Audit/)** · [Open the review worksheet](https://vlibuilds.github.io/OBS-Audit/worksheet.html) · [Read the review guide](GUIDE.md)

**Designed and led by [Vincent Li](https://github.com/vlibuilds)** · Operations case study and quality review toolkit

A coordinator calls to move Shuttle 42 from Gate 4 to Gate 7. The operator repeats the new gate, saves it and ends the call. Ninety seconds later, the first delivery receipt shows an alert directing passengers to Gate 4.

**Did the dispatcher understand the issue, choose an appropriate action and follow through?** In this case, the board was correct. The first alert was wrong. A second receipt shows the correction, while the separate desk call remains unverified.

[![A 15-minute fictional case. Gate 4 closes at 09:02. The operator saves Gate 7 at 09:06:10, sends an alert naming Gate 4 at 09:09:30 and corrects it at 09:11:55.](preview.png)](https://vlibuilds.github.io/OBS-Audit/)

## From OBS recording to audit

**One dispatcher workstation, two monitors, one recording.** OBS Studio captures both displays side by side with the selected audio. The reviewer follows the cue, the dispatcher’s response and the result on that single timeline. In the practice case, the dispatch board and the delivery receipt appear on different monitors at the same desk.

| Stage | What a reviewer does |
| --- | --- |
| **1 · Find** | Use the call log or first alert to find the incident in the OBS recording. If the station streamed to [OBS YANK](https://github.com/vlibuilds/OBS-YANK), search by station, UTC time or a spoken phrase. Confirm the match in the recording. |
| **2 · Clip if needed** | Open a full OBS MP4 or one downloaded YANK segment in [VLip](https://github.com/vlibuilds/VLip). Keep the first cue, call and follow-through in a continuous clip when available. If the source is already short, review it directly. |
| **3 · Review** | Play the footage alongside the [worksheet](https://vlibuilds.github.io/OBS-Audit/worksheet.html). Cite the source and event time for each finding. Export the report with a strength, a coaching point and any follow-up owner. |

The practice case and worksheet run in your browser without a sign-in. The practice case uses scripted events. The worksheet takes manual entries and never receives your footage, transcript or ratings from another project.

## What I led

I redesigned a call-based quality audit after seeing how much of an operator’s work happened outside the call. One screen might show a warning before the phone rang. A second could show whether a change reached the next person.

I piloted a dual-screen review with OBS Studio, developed a scorecard and training example, and worked with operations leadership, IT, quality assurance and training on the first rollout.

One decision mattered especially for coaching. **Insufficient evidence gets its own finding.** Missing audio cannot tell a reviewer whether someone completed a call.

## Try the method in five minutes

1. Open the [practice case](https://vlibuilds.github.io/OBS-Audit/). Start at the **09:02** closure. Follow the full call from **09:03 to 09:08**. Which details did the operator confirm?
2. Move to **09:09:30**. Compare the saved board with the delivery receipt. What was delivered to the passenger list? Check the correction at **09:11:55** separately.
3. At **09:13:40**, decide whether you can tell if the accessibility desk answered.
4. Select a finding and a supporting event, then **Check my decision** for each of the five questions. Export your report before closing the page.
5. Use the [worksheet](https://vlibuilds.github.io/OBS-Audit/worksheet.html) to write your own questions and save a reusable template.

<details>
<summary>Check your reasoning against the reference review</summary>

| Finding | Evidence in the fictional case |
| --- | --- |
| Met | The operator confirmed the change at 09:04:20 and saved Gate 7 at 09:06:10. These are two separate checks. |
| Missed | The first delivered alert at 09:09:30 named Gate 4. The correction came 2 minutes and 25 seconds later. |
| Unclear | The desk contact opened, but the audio and line history cannot establish a connection. |
| N/A | The shuttle boarded at Gate 7, so no cancellation notice was due. |

Of five checks, four applied and three had conclusive evidence. Evidence coverage was **3/4 (75%)**. The operator met **2/3** of the conclusive checks. These figures describe the exercise only.

</details>

## Follow the same case in all three demos

Search **gate** in the [YANK replay](https://vlibuilds.github.io/OBS-YANK/) to inspect the alert at 09:09:30 and the correction at 09:11:55. In the [VLip tutorial](https://vlibuilds.github.io/VLip/), select **Find incident** and search **alert**. It compresses the example into a 36-second selection, with matches at 04:00 and 04:15 elapsed. Use the 15-minute OBS Audit timeline for the exercise and cite the original recording clock for your own reviews.

The shuttle story and public tools were created for this portfolio. The repository contains no workplace footage, internal forms or staff records. Vincent Li led the project and used ChatGPT and Codex to help implement, document and test the public examples. This independent project has no affiliation with OBS Studio.
